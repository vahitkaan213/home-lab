# Home Lab

My self-hosted home lab: a small Dell OptiPlex running **Ubuntu Server 24.04**, with every service in
**Docker** containers, managed through **Docker Compose** and **Portainer**, and reachable remotely over **Tailscale**.

## Services

| Area | Service | Notes |
|---|---|---|
| Photo library | **Immich** | phone backup and personal photo archive (PostgreSQL) |
| File sync | **Nextcloud** | with **MariaDB** and **Redis** |
| Backups | **Duplicati** | scheduled backups |
| News | **FreshRSS** | self-hosted RSS reader |
| PDF tools | **Stirling-PDF** | self-hosted PDF toolkit |
| Start page | **Homepage** | start page with links to every service |
| Management | **Portainer** | container management UI |

12 containers in total.

## Hardware and storage

- OS and containers on an **SSD**; photos and files on a separate **HDD** (`/mnt/depo`).
- The data disk is mounted by **UUID**, so a changed device name after reboot can't mount the wrong disk.
- **SMART** health checks on both drives; HDD power management (APM + spin-down) applied at boot by a small systemd service.

## Networking

- **Static IP** with netplan, applied with an **automatic rollback** timer in case the new config doesn't come up, plus a matching DHCP reservation on the router.
- Tracked down an outage where the server had taken an address from a **second, rogue DHCP server** on the LAN.
- Remote access to the services goes through **Tailscale**.

## How I maintain it

- **Database dumps before every change** (`pg_dumpall` for Immich, `mysqldump` for Nextcloud), checked with `gzip -t`.
- Compose files and app configs are backed up before images are updated.
- Major upgrades follow the supported version path instead of jumping versions.
- Long jobs run inside `tmux` on the server so a dropped SSH session can't interrupt them.

Credentials, internal addresses and personal data are intentionally left out of this repository.
