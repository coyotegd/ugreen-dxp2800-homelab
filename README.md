# Ugreen DXP 2800 Homelab — Docker on btrfs

A reference guide for running Docker and a home automation stack on the **Ugreen DXP 2800 NAS** (and likely other UGOS-based NAS devices).

## What This Repo Is

**This is not a "clone and run" project.** It's a reference guide for anyone who buys a Ugreen DXP 2800 (or similar UGOS NAS) and hits the same overlay-on-overlay wall that prevents Docker from working out of the box. The README is the product. The config files are supporting evidence.

If you're searching for "ugreen docker overlay btrfs" or "DXP 2800 homelab" — you're in the right place.

## What's Inside

| File | Purpose |
|------|---------|
| `README.md` | Full walkthrough — the problem, the fix, and 7 deployment steps |
| `docker/docker-compose.yml` | Single compose file for all services |
| `docker/daemon.json` | Docker engine config (btrfs driver + data-root) |
| `configs/homeassistant/configuration.yaml` | HA reverse-proxy trust config |
| `.env.example` | Template for your site-specific values |

## The Stack

| Service | Purpose |
|---------|---------|
| [Home Assistant](https://www.home-assistant.io/) | Home automation platform |
| [Nginx Proxy Manager](https://nginxproxymanager.com/) | Reverse proxy with auto TLS |
| [ESPHome](https://esphome.io/) | ESP32/ESP8266 firmware platform |
| [HACS](https://hacs.xyz/) | HA community integration store (not a container) |

---

## System Info

| Detail       | Value                          |
|--------------|--------------------------------|
| Device       | Ugreen DXP 2800 NAS           |
| OS           | Debian GNU/Linux 12 (bookworm) |
| Architecture | x86_64 (amd64)                 |
| CPUs         | 4                              |
| RAM          | 7.5 GiB                        |

---

## The Problem — Why Docker Doesn't Work Out of the Box

Docker fails on this NAS with a cryptic `mount: invalid argument`. A full day of debugging revealed a chain of three incompatibilities:

### 1. Overlay-on-overlay is illegal

The NAS root filesystem (`/`) is already a two-layer overlay:

```
Layer 2 (top):  overlay on /
                  upperdir = /overlay/upper  (ext4 on eMMC, 19 GB, writable, root-only)
                  lowerdir = /rom            (see below)

Layer 1 (base): overlay on /rom
                  upperdir = /tmp/rom_upper  (tmpfs, lost on reboot)
                  lowerdir = 5 stacked read-only squashfs images:
                    /rootfs/oem    ← 1 MB   Ugreen OEM customizations
                    /rootfs/fw     ← 114 MB Firmware/services
                    /rootfs/apt    ← 25 MB  APT package cache
                    /rootfs/kernel ← 69 MB  Kernel modules
                    /rootfs/base   ← 756 MB Debian 12 base system
```

Docker's default `overlay2` storage driver tries to create its own overlay mounts. The Linux kernel rejects overlay-on-overlay. This means **Docker's `overlay2` driver cannot work anywhere on this NAS**, regardless of which volume you point it to — the root overlay poisons the entire mount namespace.

### 2. The `btrfs` driver requires a btrfs filesystem

The only alternative storage driver that works without overlay is `btrfs`, but it requires the underlying filesystem to actually be btrfs. Docker refuses to start with `storage-driver: btrfs` on an ext4 partition.

### 3. Your NVMe volume might be ext4

If you formatted your NVMe pool as ext4 (the factory default on some UGOS versions), then:
- `overlay2` fails (overlay-on-overlay)
- `btrfs` fails (not a btrfs filesystem)
- Docker cannot run on that volume at all

### Decision Matrix

| Volume     | Filesystem | overlay2 driver      | btrfs driver    | Docker? |
|------------|------------|----------------------|-----------------|---------|
| `/` (root) | overlay    | ✗ overlay-on-overlay | ✗ not btrfs     | **No**  |
| Volume (ext4) | ext4    | ✗ overlay-on-overlay | ✗ not btrfs     | **No**  |
| Volume (btrfs) | btrfs  | ✗ overlay-on-overlay | **✓**           | **Yes** |

---

## The Fix

Reformat your storage pool(s) as **btrfs** through the UGOS management UI, then configure Docker to use the `btrfs` storage driver.

### Recommended Layout

| Pool   | RAID   | Drives       | Mount      | FS    | Purpose                                         |
|--------|--------|--------------|------------|-------|--------------------------------------------------|
| Pool 1 | RAID 0 | 2× NVMe SSD | `/volume1` | btrfs | Docker data, compose files, configs, active work |
| Pool 2 | RAID 1 | 2× SATA      | `/volume2` | btrfs | Backups, snapshots, video, long-term storage     |

**Why this split:**
- **RAID 0** on NVMe = maximum speed + full capacity. Ideal for Docker containers. Trade-off: no redundancy — if one NVMe dies, data is lost. Acceptable because containers rebuild from compose files.
- **RAID 1** on SATA = mirroring, survives a single drive failure. Ideal for data that can't be rebuilt.

### Docker Engine Config

**File:** `/etc/docker/daemon.json`

```json
{
  "data-root": "/volume1/@docker",
  "storage-driver": "btrfs"
}
```

See [`docker/daemon.json`](docker/daemon.json) for reference.

> **Lesson learned:** On this NAS, Docker can only use the `btrfs` storage driver on a btrfs-formatted volume. The `overlay2` driver will never work. Any new volume must be btrfs if Docker will use it.

---

## Storage Layout — 3 Hardware Tiers

```
TIER 1: eMMC (mmcblk0) — 32 GB internal soldered chip
  Partitions:
    p1  /boot          256 MB  vfat   ← EFI boot + kernel
    p2  /rootfs        2.0 GB  ext4   ← squashfs staging
    p3  /mnt/factory   8.6 MB  ext4   ← factory defaults
    p5  [SWAP]         swap
    p6  /ugreen        3.9 GB  ext4   ← Ugreen app store
    p7  /overlay       19 GB   ext4   ← Overlay upper (label: USER-DATA)
──────────────────────────────────────────────────────────
TIER 2: NVMe SSDs — RAID 0
    → /volume1         btrfs          ← Storage Pool 1 — Docker, active workloads
──────────────────────────────────────────────────────────
TIER 3: SATA drives — RAID 1
    → /volume2         btrfs          ← Storage Pool 2 — Backups, snapshots, video
    → /home            (btrfs subvolume @home on same pool)
```

### Where to Put Things

| What                                 | Where              | Why                                        |
|--------------------------------------|--------------------|--------------------------------------------|
| Docker data (images, containers)     | `/volume1/@docker` | Fast NVMe RAID 0, btrfs compatible         |
| Docker compose files & configs       | `/volume1/docker/` | Same fast pool as Docker data              |
| Backups, snapshots, media, big files | `/volume2/`        | Redundant SATA RAID 1                      |
| System configs (`daemon.json`)       | `/etc/docker/`     | Required location, use `sudo`              |
| Temporary/scratch                    | `/tmp`             | Auto-cleared, no sudo needed               |
| **NEVER** put data on               | `/` root directly  | Small eMMC, root-only, overlay quirks      |

### Path Duality — Same File, Two Paths

Any file written at `/` actually lives on the eMMC overlay upper. Both paths point to the same physical file:

| You write to              | Physically stored at                    | Lives on             |
|---------------------------|-----------------------------------------|----------------------|
| `/etc/docker/daemon.json` | `/overlay/upper/etc/docker/daemon.json` | eMMC p7 (19 GB ext4) |

VS Code Remote SSH may show files at their `/overlay/upper/` physical path rather than the virtual `/` path.

### Why VS Code Can't Create Files Everywhere

VS Code Remote SSH runs as your NAS user (uid 1000). This user **cannot write to** most of the filesystem because the overlay upper at `/overlay/upper` is owned by root (mode 755). The only default-writable location is `/tmp` (tmpfs, lost on reboot).

To create a user-writable area:

```bash
sudo mkdir -p /volume1/docker
sudo chown -R YOUR_USER:admin /volume1/docker
```

---

## Docker Installation

Install from **Docker's official APT repository** (not Debian's `docker.io` package):

### APT Repository

```bash
# Add Docker's official GPG key
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

# Add the repository
echo \
  "deb [arch=amd64 signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/debian \
  bookworm stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

### Install

```bash
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

> **Note:** `sudo apt install docker.io` does NOT work on this system. `docker.io` is the older Debian-packaged version.

### Add Your User to the Docker Group

```bash
sudo usermod -aG docker YOUR_USER
```

---

## Deployment — Step by Step

All services are managed from a single compose file: [`docker/docker-compose.yml`](docker/docker-compose.yml)

### Directory Layout

```
/volume1/docker/
├── compose/
│   └── docker-compose.yml        ← single compose file, all services
└── configs/
    ├── homeassistant/            ← HA config volume
    ├── nginx-proxy-manager/      ← NPM data + letsencrypt
    └── esphome/                  ← ESPHome config volume
```

### Rules

- **1 reverse proxy** — Nginx Proxy Manager only, no duplicates
- **1 compose file** — manages all services
- **No random ports** — all external access goes through the reverse proxy
- **All data on `/volume1/docker/`** — nothing on root overlay

---

### Step 1: Home Assistant

| Setting        | Value                                          |
|----------------|-------------------------------------------------|
| Container name | `homeassistant`                                |
| Image          | `ghcr.io/home-assistant/home-assistant:stable` |
| Network        | `host` (required for mDNS device discovery)    |
| Port           | 8123                                           |
| Config volume  | `/volume1/docker/configs/homeassistant:/config` |

```bash
sudo mkdir -p /volume1/docker/{compose,configs/homeassistant}
sudo chown -R YOUR_USER:admin /volume1/docker
cd /volume1/docker/compose && sudo docker compose up -d
```

Verify: `http://YOUR_NAS_IP:8123`

---

### Step 2: Nginx Proxy Manager

| Setting        | Value                                                    |
|----------------|----------------------------------------------------------|
| Container name | `npm`                                                    |
| Image          | `jc21/nginx-proxy-manager:latest`                        |
| Ports          | 80:80, 443:443, 8181:81 (admin UI)                       |
| Data volume    | `/volume1/docker/configs/nginx-proxy-manager/data:/data` |

```bash
sudo mkdir -p /volume1/docker/configs/nginx-proxy-manager/{data,letsencrypt}
sudo chown -R YOUR_USER:admin /volume1/docker/configs/nginx-proxy-manager
cd /volume1/docker/compose && sudo docker compose up -d
```

Default login: `admin@example.com` / `changeme` (change immediately)

> **Note:** HA uses `network_mode: host` for mDNS. NPM proxies to HA via `http://YOUR_NAS_IP:8123` (NAS IP directly, not a Docker internal address).

---

### Step 3: HTTPS — Cloudflare + NPM + Home Assistant

Route: `Browser → Cloudflare DNS → NPM (ports 80/443) → HA (port 8123)`

```
Browser → https://ha.yourdomain.com
           │
           ▼
  Cloudflare DNS (DNS only, gray cloud)
  A record: ha → YOUR_NAS_IP
           │
           ▼
  Nginx Proxy Manager (ports 80/443 on NAS)
  Proxy host: ha.yourdomain.com → http://YOUR_NAS_IP:8123
  SSL: wildcard cert *.yourdomain.com (Let's Encrypt via DNS challenge)
           │
           ▼
  Home Assistant (port 8123, host network)
  Trusts proxy headers from NPM via configuration.yaml
```

#### A. Cloudflare DNS

| Type | Name | Content       | Proxy status          |
|------|------|---------------|-----------------------|
| A    | `ha` | `YOUR_NAS_IP` | DNS only (gray cloud) |

> **DNS only (gray cloud) is required** — Cloudflare's proxy (orange cloud) cannot reach a private LAN IP.

#### B. SSL Certificate (in NPM UI)

| Setting              | Value                                |
|----------------------|--------------------------------------|
| Domain Names         | `*.yourdomain.com`, `yourdomain.com` |
| DNS Challenge        | Yes                                  |
| DNS Provider         | Cloudflare                           |
| Credentials Content  | `dns_cloudflare_api_token = YOUR_CF_API_TOKEN` |
| Propagation Seconds  | `250`                                |

#### C. NPM Proxy Host

| Setting              | Value               |
|----------------------|---------------------|
| Domain Names         | `ha.yourdomain.com` |
| Scheme               | `http`              |
| Forward Hostname/IP  | `YOUR_NAS_IP`       |
| Forward Port         | `8123`              |
| Websockets Support   | ON                  |
| SSL Certificate      | `*.yourdomain.com`  |
| Force SSL            | ON                  |
| HTTP/2 Support       | ON                  |

#### D. Home Assistant Trusted Proxy

Add to `configuration.yaml` (see [`configs/homeassistant/configuration.yaml`](configs/homeassistant/configuration.yaml)):

```yaml
http:
  use_x_forwarded_for: true
  trusted_proxies:
    - 172.16.0.0/12     # Docker bridge networks
    - 192.168.1.0/24    # LAN subnet (adjust to yours)
```

> **Without this**, HA returns `400: Bad Request` when accessed through a reverse proxy.

```bash
cd /volume1/docker/compose && sudo docker compose restart homeassistant
```

---

### Step 4: HACS — Home Assistant Community Store

HACS is a custom component installed **inside** Home Assistant's config directory — not a Docker container. No compose changes needed.

```bash
sudo docker exec -it homeassistant bash -c "wget -O - https://get.hacs.xyz | bash -"
cd /volume1/docker/compose && sudo docker compose restart homeassistant
```

Then in the HA UI:
1. **Settings → Devices & Services → Add Integration**
2. Search for **"HACS"**
3. Authorize with GitHub when prompted

---

### Step 5: ESPHome

| Setting        | Value                                    |
|----------------|------------------------------------------|
| Container name | `esphome`                                |
| Image          | `ghcr.io/esphome/esphome:stable`         |
| Port           | 6052                                     |
| Config volume  | `/volume1/docker/configs/esphome:/config` |

```bash
sudo mkdir -p /volume1/docker/configs/esphome
sudo chown -R YOUR_USER:admin /volume1/docker/configs/esphome
cd /volume1/docker/compose && sudo docker compose up -d
```

#### Cloudflare DNS + NPM Proxy

| DNS: Type A | Name `esphome` → `YOUR_NAS_IP` (DNS only) |
|---|---|
| NPM Proxy | `esphome.yourdomain.com` → `esphome:6052` (websockets ON, Force SSL) |

---

### Step 6: NPM Admin HTTPS Proxy

Proxy NPM's own admin UI for secure access:

| DNS: Type A | Name `npm` → `YOUR_NAS_IP` (DNS only) |
|---|---|
| NPM Proxy | `npm.yourdomain.com` → `npm:81` (websockets ON, Force SSL) |

---

### Step 7: HA Sidebar Links

Add ESPHome and NPM dashboards to the HA sidebar.

> **Do not** use `panel_iframe` in `configuration.yaml` — it conflicts with HACS and causes the HACS icon to disappear. Use HA's built-in Webpage dashboard feature instead.

1. **Settings → Dashboards → Add Dashboard → Webpage**
2. ESPHome: Title `ESPHome`, Icon `mdi:chip`, URL `https://esphome.yourdomain.com`
3. NPM: Title `NPM`, Icon `mdi:shield-lock`, URL `https://npm.yourdomain.com`
4. Check **"Show in sidebar"** for both

---

## Verification

```bash
docker --version                                          # Docker version 29.x
docker compose version                                    # Docker Compose version v5.x
sudo systemctl is-active docker                           # active
sudo docker run --rm hello-world                          # Hello from Docker!
sudo docker info | grep -E 'Storage Driver|Docker Root'   # btrfs, /volume1/@docker
sudo docker ps                                            # homeassistant, npm, esphome running
```

---

## License

This project is provided as-is for reference purposes. Use at your own risk.
