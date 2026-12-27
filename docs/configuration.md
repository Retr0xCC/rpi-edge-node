**Русский** | [English](en/configuration.md)

# Конфигурация и парсер Proton

## Публичные переменные (`ansible/group_vars/all/vars.yml`)

| Переменная | По умолчанию | Описание |
| :--- | :--- | :--- |
| `system_timezone` | `"Europe/Moscow"` | Часовой пояс хоста |
| `gai_prefer_ipv4` | `true` | Приоритет IPv4 через `/etc/gai.conf` |
| `smb_mount_enabled` | `true` | Включить автомонтирование SMB/CIFS |
| `smb_mount_point` | `"/storage/nas"` | Локальная точка монтирования на Raspberry Pi |
| `ssh_port` | `22` | Порт OpenSSH |
| `singbox_dns_remote` | `"9.9.9.9"` | Внешний DNS-резолвер для проксируемых доменов |
| `awg_interface_name` | `"awg0"` | Имя интерфейса AmneziaWG |
| `awg_listen_port` | `19302` | Входящий UDP-порт AmneziaWG |
| `awg_subnet_cidr` | `"10.9.9.1/24"` | Внутренняя подсеть IPv4 для VPN-клиентов |
| `awg_ipv6_subnet_cidr` | `"fd00:9:9::1/64"` | Внутренняя подсеть IPv6 для VPN-клиентов |
| `mc_stack` | `"pumpkin"` | Активный стек Minecraft (`"fabric"`, `"pumpkin"` или `"none"` — одновременно работает только один) |
| `mc_service_dir` | `"/opt/minecraft"` | Каталог контейнерного сервера Minecraft (Fabric) |
| `pumpkin_service_dir` | `"/opt/pumpkin"` | Каталог Docker Compose стека Pumpkin MC и Outpost Auth |
| `pumpkin_backup_destination` | `"/storage/nas/backups/pumpkin"` | Путь к Restic-репозиторию бэкапов Pumpkin на NAS |
| `pumpkin_image_tag` | `"0.3.1_26.4.1-26.70"` | Тэг официального ARM64 Docker-образа `ghcr.io/pumpkin-mc/pumpkin` |
| `pumpkin_bedrock_enabled` | `true` | Включить поддержку Bedrock Edition (`19132/udp`) |
| `outpost_auth_image_tag` | `"latest"` | Тэг мультиархитектурного образа `ghcr.io/retr0xcc/outpost-backend` (бэкенд + WASM-плагин) |
| `outpost_auth_listen_addr` | `"127.0.0.1:8585"` | Loopback-адрес внутреннего HTTP API Outpost Auth |

## Зашифрованные секреты (`ansible/group_vars/all/vault.yml`)

Скопируйте `ansible/group_vars/all/vault.example.yml` и зашифруйте через `ansible-vault encrypt`:

- `vault_smb_server_ip`, `vault_smb_share_name`, `vault_smb_username`, `vault_smb_password` — данные доступа к NAS.
- `vault_singbox_dns_local` — локальный роутер/DNS для `.lan`, `.local`, `.home`.
- `vault_singbox_hy2_server`, `vault_singbox_hy2_password`, `vault_singbox_hy2_obfs_password` — параметры Hysteria 2.
- `vault_singbox_warp_*` (включая `vault_singbox_warp_proxy_ip` и `proxy_ipv6`) — эндпоинты Cloudflare MASQUE (WARP).
- `vault_awg_server_private_key`, `vault_awg_jmin`, `vault_awg_h1`… — ключи и параметры обфускации AmneziaWG.
- `vault_mc_restic_password` — общий пароль Restic для бэкапов Fabric (`/storage/nas/backups/mc`) и Pumpkin (`/storage/nas/backups/pumpkin`).
- `vault_pumpkin_motd` — отдельный MOTD для Pumpkin (при отсутствии используется `vault_mc_motd`).
- `vault_outpost_telegram_bot_token`, `vault_outpost_internal_api_secret` — токен Telegram-бота и общий секрет между Outpost Auth и WASM-плагином Pumpkin.
- `vault_outpost_admin_telegram_ids` — список Telegram ID администраторов с доступом к `/admin` в боте.
- `vault_outpost_server_address` — публичный адрес Minecraft-сервера (`host:port`), отображаемый авторизованным игрокам в боте и опрашиваемый по SLP.

Чтобы не вводить пароль при каждом запуске, сохраните его в `ansible/.vault_pass` (в `.gitignore`) и передайте `--vault-password-file .vault_pass`.

## Генератор Proton WireGuard (`tools/proton-parser`)

Поместите скачанные `.conf`-файлы Proton в подпапки аккаунтов внутри `tools/proton-parser/configs/` (в `.gitignore`):

```text
tools/proton-parser/configs/
├── account1/
│   ├── wg-NL-FREE-101.conf
│   └── wg-NL-FREE-102.conf
└── account2/
    └── wg-NL-FREE-201.conf
```

Команды:

```bash
cd tools/proton-parser

# Тестовый вывод YAML без шифрования
go run main.go

# Парсинг и автошифрование с найденным .vault_pass
go run main.go --encrypt

# Явные пути и файл пароля
go run main.go -i ./configs -o ../../ansible/roles/singbox/vars/vault_proton.yml -e -p /path/to/.vault_pass
```

| Флаг | Короткий | По умолчанию | Описание |
| :--- | :--- | :--- | :--- |
| `--in` | `-i` | `./tools/proton-parser/configs` | Папка с исходными WireGuard `.conf` |
| `--out` | `-o` | `./ansible/roles/singbox/vars/vault_proton.yml` | Путь выходного YAML-файла |
| `--encrypt` | `-e` | `false` | Зашифровать результат через `ansible-vault` |
| `--vault-pass-file` | `-p` | `""` | Путь к файлу пароля Ansible Vault |
