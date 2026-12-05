# Home Lab

My self-hosted home lab on **Ubuntu Server**, running containerised services with **Docker** and **Portainer**.
Remote access goes through a **Tailscale** VPN.

## Services

| Area | Service |
|---|---|
| Photo library | Immich |
| File sync | Nextcloud (MariaDB, Redis) |
| Backups | Duplicati |
| News | FreshRSS |
| PDF tools | Stirling-PDF |
| Start page | Homepage |
| Management | Portainer |

## How I run it

- **Backups before every change:** database dumps before upgrades; scheduled backups with Duplicati.
- **Planned upgrades:** OS packages and containers are updated on a schedule; major versions are upgraded step by step.
- **Safe network changes:** static-IP migration with netplan using an automatic rollback if the new config doesn't come up.

This repository documents the setup; credentials, internal addresses and personal data are intentionally left out.
