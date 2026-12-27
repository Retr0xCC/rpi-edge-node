[Русский](../../README.md) | **English**

<div align="center">

# rpi-edge-node

Home L3 edge gateway on Raspberry Pi with automated routing (`sing-box-lx 1.15`), AmneziaWG remote access, and Ansible deployment.

[![CI](https://github.com/Retr0xCC/rpi-edge-node/actions/workflows/ci.yml/badge.svg)](https://github.com/Retr0xCC/rpi-edge-node/actions/workflows/ci.yml)
[![Ansible](https://img.shields.io/badge/Ansible-2.15+-EE0000.svg?logo=ansible&logoColor=white)](https://www.ansible.com/)
[![sing-box-lx](https://img.shields.io/badge/sing--box--lx-1.15+-black.svg)](routing-and-architecture.md)
[![DietPi](https://img.shields.io/badge/DietPi-Debian%20Bookworm-blue.svg?logo=debian)](https://dietpi.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](../../LICENSE)

</div>

## Why

Maintaining proxy and VPN clients separately on every laptop, phone, TV, and console wastes time and often is not possible on locked-down devices. **rpi-edge-node** turns a single Raspberry Pi running DietPi into a transparent gateway configured once via Ansible.

- **Policy-based routing:** domestic traffic and LAN stay direct; blocked services route via Hysteria 2, Google/Gemini via Proton VPN `urltest` groups, and Spotify/selected domains via Cloudflare WARP (`masque-client`).
- **DNS interception:** firewall `PREROUTING` rules capture transit port 53 traffic so clients with hardcoded DNS still resolve through `sing-box`.
- **Remote access:** in-kernel AmneziaWG (`awg0`) provides obfuscated WireGuard access back to the home LAN.
- **Safe NAS mounting:** SMB/CIFS shares automount on demand with `chattr +i` protection when offline.
- **Minecraft server stack (`mc_stack`):** mutually exclusive switching between [Pumpkin MC](https://github.com/Pumpkin-MC/Pumpkin) (with [outpost-backend](https://github.com/Retr0xCC/outpost-backend) from GHCR and `PumpkinSkins` in Docker Compose) and Fabric, with automated Restic backups to NAS.
- **Reproducible setup:** kernel parameters, firewall rules, services, and credentials are managed with Ansible and Ansible Vault.

## Quick Start

```bash
git clone https://github.com/Retr0xCC/rpi-edge-node.git
cd rpi-edge-node/ansible
cp group_vars/all/vault.example.yml group_vars/all/vault.yml
ansible-vault encrypt group_vars/all/vault.yml
# Optional Proton VPN nodes:
# (cd ../tools/proton-parser && go run main.go --encrypt)
# Edit inventory.ini, then run:
ansible-playbook -i inventory.ini site.yml --ask-vault-pass
```

## Documentation

- [Routing & Architecture](routing-and-architecture.md) — traffic flow diagram, `sing-box-lx 1.15` (`masque-client` WARP endpoints, `tun.multi_queue`, DNS rules), Proton `urltest`, AmneziaWG, and SMB protection.
- [Configuration & Proton Parser](configuration.md) — public `vars.yml`, secret `vault.yml`, and `tools/proton-parser` CLI options.
- [Verification & Troubleshooting](troubleshooting.md) — interface checks, `sing-box` logs, DNS interception checks, outbound IP tests, and NAS automount.
