<div align="center">

# rpi-edge-node

Home L3 edge gateway on Raspberry Pi with automated routing (`sing-box-lx 1.15`), AmneziaWG remote access, and Ansible deployment.

[![Ansible](https://img.shields.io/badge/Ansible-2.15+-EE0000.svg?logo=ansible&logoColor=white)](https://www.ansible.com/)
[![sing-box-lx](https://img.shields.io/badge/sing--box--lx-1.15+-black.svg)](docs/en/routing-and-architecture.md)
[![DietPi](https://img.shields.io/badge/DietPi-Debian%20Bookworm-blue.svg?logo=debian)](https://dietpi.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

[Русский](README.ru.md) • [Quick Start](#quick-start) • [Docs](docs/en/README.md) • [Codeberg](https://codeberg.org/Retr0xCC/rpi-edge-node) • [GitHub](https://github.com/Retr0xCC/rpi-edge-node)

</div>

## Why

Maintaining proxy and VPN clients separately on every laptop, phone, TV, and console wastes time and often is not possible on locked-down devices. **rpi-edge-node** turns a single Raspberry Pi running DietPi into a transparent gateway configured once via Ansible.

- **Policy-based routing:** domestic traffic and LAN stay direct; blocked services route via Hysteria 2, Google/Gemini via Proton VPN `urltest` groups, and Spotify/selected domains via Cloudflare WARP (`masque-client`).
- **DNS interception:** firewall `PREROUTING` rules capture transit port 53 traffic so clients with hardcoded DNS still resolve through `sing-box`.
- **Remote access:** in-kernel AmneziaWG (`awg0`) provides obfuscated WireGuard access back to the home LAN.
- **Safe NAS mounting:** SMB/CIFS shares automount on demand with `chattr +i` protection when offline.
- **Reproducible setup:** kernel parameters, firewall rules, services, and credentials are managed with Ansible and Ansible Vault.

## Quick Start

Prerequisites: Ansible `>= 2.15` and Python 3 on the control host; Raspberry Pi with clean DietPi (ARM64) and SSH key access.

### 1. Clone the repository

```bash
git clone https://github.com/Retr0xCC/rpi-edge-node.git
cd rpi-edge-node/ansible
```

### 2. Configure encrypted secrets

```bash
cp group_vars/all/vault.example.yml group_vars/all/vault.yml
ansible-vault encrypt group_vars/all/vault.yml
```

Optional: generate encrypted Proton VPN nodes (`tools/proton-parser`):

```bash
cd ../tools/proton-parser
go run main.go --encrypt
cd ../../ansible
```

### 3. Set inventory and deploy

Edit `inventory.ini` with the Raspberry Pi IP/user:

```ini
[gateway]
rpi-node ansible_host=192.168.1.20 ansible_user=dietpi
```

Run the playbook:

```bash
ansible-playbook -i inventory.ini site.yml --ask-vault-pass
```

## Documentation

| Page | Description |
| :--- | :--- |
| [docs/en/README.md](docs/en/README.md) | Documentation index and repository layout |
| [docs/en/routing-and-architecture.md](docs/en/routing-and-architecture.md) | Routing diagram, `sing-box-lx 1.15`, WARP endpoints, Proton `urltest`, AmneziaWG, SMB protection |
| [docs/en/configuration.md](docs/en/configuration.md) | `vars.yml`, `vault.yml`, and `tools/proton-parser` CLI reference |
| [docs/en/troubleshooting.md](docs/en/troubleshooting.md) | Interface checks, logs, DNS verification, outbound IP checks, NAS mount checks |

## License

[MIT](LICENSE)
