<div align="center">

# rpi-edge-node

Домашний L3-шлюз на Raspberry Pi с умной маршрутизацией (`sing-box-lx 1.15`), AmneziaWG и деплоем через Ansible.

[![CI](https://github.com/Retr0xCC/rpi-edge-node/actions/workflows/ci.yml/badge.svg)](https://github.com/Retr0xCC/rpi-edge-node/actions/workflows/ci.yml)
[![Ansible](https://img.shields.io/badge/Ansible-2.15+-EE0000.svg?logo=ansible&logoColor=white)](https://www.ansible.com/)
[![sing-box-lx](https://img.shields.io/badge/sing--box--lx-1.15+-black.svg)](docs/routing-and-architecture.md)
[![DietPi](https://img.shields.io/badge/DietPi-Debian%20Bookworm-blue.svg?logo=debian)](https://dietpi.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

[English](docs/en/README.md) • [Быстрый старт](#быстрый-старт) • [Документация](docs/README.md) • [Codeberg](https://codeberg.org/Retr0xCC/rpi-edge-node) • [GitHub](https://github.com/Retr0xCC/rpi-edge-node)

</div>

## Зачем

Настраивать прокси и VPN отдельно на каждом ноутбуке, телефоне, телевизоре и консоли трудоёмко, а на части устройств невозможно. **rpi-edge-node** превращает Raspberry Pi с DietPi в единый прозрачный шлюз, полностью описываемый в Ansible.

- **Умное разделение трафика:** локальная сеть и обычные сайты идут напрямую; заблокированные ресурсы — через Hysteria 2, Google/Gemini — через `urltest`-группы Proton VPN, Spotify и отдельные домены — через Cloudflare WARP (`masque-client`).
- **Перехват DNS:** правила UFW `PREROUTING` перенаправляют транзитный порт 53 в `sing-box`, даже если клиент использует зашитый DNS вроде `8.8.8.8`.
- **Удалённый доступ:** AmneziaWG (`awg0`) обеспечивает защищённый доступ в домашнюю сеть с обфускацией WireGuard.
- **Безопасное монтирование NAS:** SMB/CIFS-шары подключаются по требованию через `systemd-automount` с защитой точкой `chattr +i` при недоступности NAS.
- **Игровой сервер Minecraft (`mc_stack`):** взаимоисключающее переключение между [Pumpkin MC](https://github.com/Pumpkin-MC/Pumpkin) (+ [outpost-backend](https://github.com/Retr0xCC/outpost-backend) из GHCR и `PumpkinSkins` в Docker Compose) и Fabric, с автоматическими Restic-бэкапами на NAS.
- **Воспроизводимый деплой:** параметры ядра, файрвол, сервисы и секреты управляются через Ansible и Ansible Vault.

## Быстрый старт

Требования: Ansible `>= 2.15` и Python 3 на управляющей машине; Raspberry Pi с чистым DietPi (ARM64) и доступом по SSH-ключу.

### 1. Клонирование репозитория

```bash
git clone https://github.com/Retr0xCC/rpi-edge-node.git
cd rpi-edge-node/ansible
```

### 2. Настройка секретов (`vault.yml`)

```bash
cp group_vars/all/vault.example.yml group_vars/all/vault.yml
ansible-vault encrypt group_vars/all/vault.yml
```

Опционально — генерация зашифрованного списка узлов Proton VPN (`tools/proton-parser`):

```bash
cd ../tools/proton-parser
go run main.go --encrypt
cd ../../ansible
```

### 3. Инвентарь и запуск

Укажите адрес и пользователя Raspberry Pi в `inventory.ini`:

```ini
[gateway]
rpi-node ansible_host=192.168.1.20 ansible_user=dietpi
```

Запустите плейбук:

```bash
ansible-playbook -i inventory.ini site.yml --ask-vault-pass
```

## Документация

| Раздел | Описание |
| :--- | :--- |
| [docs/README.md](docs/README.md) | Оглавление и структура репозитория |
| [docs/routing-and-architecture.md](docs/routing-and-architecture.md) | Схема маршрутизации, `sing-box-lx 1.15`, WARP endpoints, Proton `urltest`, AmneziaWG, SMB |
| [docs/configuration.md](docs/configuration.md) | Таблицы `vars.yml`, ключи `vault.yml` и CLI `tools/proton-parser` |
| [docs/troubleshooting.md](docs/troubleshooting.md) | Проверка интерфейсов, логов, DNS, внешнего IP и NAS |

## Лицензия

[MIT](LICENSE)
