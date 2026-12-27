**Русский** | [English](en/README.md)

# Документация rpi-edge-node

- [Маршрутизация и архитектура](routing-and-architecture.md) — схема трафика, `sing-box-lx 1.15` (`masque-client` WARP endpoints, `tun.multi_queue`, правила DNS), Proton `urltest`, AmneziaWG и защита SMB.
- [Конфигурация и парсер Proton](configuration.md) — публичные `vars.yml`, секреты `vault.yml` и CLI `tools/proton-parser`.
- [Проверка и диагностика](troubleshooting.md) — проверка интерфейсов, логов `sing-box`, перехвата DNS, внешнего IP и автомонтирования NAS.

## Структура репозитория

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
│       ├── base/        # sysctl, UFW, перехват DNS, CIFS automount
│       ├── singbox/     # конфиг sing-box-lx 1.15, сервис, автообновление
│       ├── amneziawg/   # VPN-сервер awg0 в ядре
│       ├── docker/      # среда контейнеров
│       ├── minecraft/   # сервер Fabric в контейнере и бэкапы
│       └── pumpkin/     # стек Pumpkin MC + Outpost Auth (GHCR), PumpkinSkins и Restic-бэкапы
└── tools/
    └── proton-parser/   # Go CLI: WireGuard .conf -> vault_proton.yml
```
