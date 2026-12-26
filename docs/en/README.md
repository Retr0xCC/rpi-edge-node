[Русский](../README.md) | **English**

# rpi-edge-node Documentation

- [Routing & Architecture](routing-and-architecture.md) — traffic flow diagram, `sing-box-lx 1.15` (`masque-client` WARP endpoints, `tun.multi_queue`, DNS rules), Proton `urltest`, AmneziaWG, and SMB protection.
- [Configuration & Proton Parser](configuration.md) — public `vars.yml`, secret `vault.yml`, and `tools/proton-parser` CLI options.
- [Verification & Troubleshooting](troubleshooting.md) — interface checks, `sing-box` logs, DNS interception checks, outbound IP tests, and NAS automount.

## Repository Layout

```text
rpi-edge-node/
├── ansible/
│   ├── ansible.cfg
│   ├── inventory.ini
│   ├── site.yml
│   ├── group_vars/all/
│   │   ├── vars.yml
│   │   ├── vault.example.yml
│   │   └── vault.yml
│   └── roles/
│       ├── base/        # sysctl, UFW, DNS redirect, CIFS automount
│       ├── singbox/     # sing-box-lx 1.15 config, service, updater
│       ├── amneziawg/   # in-kernel awg0 VPN server
│       ├── docker/      # container runtime
│       └── minecraft/   # containerized server & backups
└── tools/
    └── proton-parser/   # Go CLI converting WireGuard .conf -> vault_proton.yml
```
