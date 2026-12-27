[Русский](../configuration.md) | **English**

# Configuration & Proton Parser

## Public Variables (`ansible/group_vars/all/vars.yml`)

| Variable | Default | Description |
| :--- | :--- | :--- |
| `system_timezone` | `"Europe/Moscow"` | Host system timezone |
| `gai_prefer_ipv4` | `true` | IPv4 precedence via `/etc/gai.conf` |
| `smb_mount_enabled` | `true` | Enable SMB/CIFS automounting |
| `smb_mount_point` | `"/storage/nas"` | Local mount point on the Raspberry Pi |
| `ssh_port` | `22` | OpenSSH listening port |
| `singbox_dns_remote` | `"9.9.9.9"` | Upstream resolver for proxied domains |
| `awg_interface_name` | `"awg0"` | AmneziaWG interface name |
| `awg_listen_port` | `19302` | Inbound UDP port for AmneziaWG |
| `awg_subnet_cidr` | `"10.9.9.1/24"` | Internal IPv4 subnet for VPN clients |
| `awg_ipv6_subnet_cidr` | `"fd00:9:9::1/64"` | Internal IPv6 subnet for VPN clients |
| `mc_stack` | `"pumpkin"` | Active Minecraft stack (`"fabric"`, `"pumpkin"`, or `"none"` — mutually exclusive) |
| `mc_service_dir` | `"/opt/minecraft"` | Base directory for containerized Minecraft (Fabric) server |
| `pumpkin_service_dir` | `"/opt/pumpkin"` | Base directory for Pumpkin MC and Outpost Auth Docker Compose stack |
| `pumpkin_backup_destination` | `"/storage/nas/backups/pumpkin"` | NAS Restic repository path for Pumpkin backups |
| `pumpkin_image_tag` | `"0.3.1_26.4.1-26.70"` | Official `ghcr.io/pumpkin-mc/pumpkin` ARM64 Docker image tag |
| `pumpkin_bedrock_enabled` | `true` | Enable Bedrock Edition support (`19132/udp`) |
| `outpost_auth_image_tag` | `"latest"` | Multi-arch `ghcr.io/retr0xcc/outpost-backend` GHCR image tag (Go backend + WASM plugin) |
| `outpost_auth_listen_addr` | `"127.0.0.1:8585"` | Loopback address for the internal Outpost Auth HTTP API |

## Encrypted Secrets (`ansible/group_vars/all/vault.yml`)

Copy from `ansible/group_vars/all/vault.example.yml` and encrypt with `ansible-vault encrypt`:

- `vault_smb_server_ip`, `vault_smb_share_name`, `vault_smb_username`, `vault_smb_password` — NAS credentials.
- `vault_singbox_dns_local` — local router/DNS for `.lan`, `.local`, `.home`.
- `vault_singbox_hy2_server`, `vault_singbox_hy2_password`, `vault_singbox_hy2_obfs_password` — Hysteria 2 upstream settings.
- `vault_singbox_warp_*` (including `vault_singbox_warp_proxy_ip` and `proxy_ipv6`) — Cloudflare MASQUE (WARP) endpoints.
- `vault_awg_server_private_key`, `vault_awg_jmin`, `vault_awg_h1`… — AmneziaWG keys and obfuscation parameters.
- `vault_mc_restic_password` — shared Restic repository password for Fabric (`/storage/nas/backups/mc`) and Pumpkin (`/storage/nas/backups/pumpkin`) backups.
- `vault_pumpkin_motd` — dedicated Pumpkin server MOTD (falls back to `vault_mc_motd` if omitted).
- `vault_outpost_telegram_bot_token`, `vault_outpost_internal_api_secret` — Telegram bot token and shared secret between Outpost Auth and the Pumpkin WASM plugin.
- `vault_outpost_admin_telegram_ids` — list of Telegram user IDs allowed to open `/admin` in the Outpost bot.
- `vault_outpost_server_address` — public Minecraft server address (`host:port`) shown to verified players in the bot and polled via SLP.

To avoid typing the vault password on every run, store it in `ansible/.vault_pass` (git-ignored) and pass `--vault-password-file .vault_pass`.

## Proton WireGuard Pipeline (`tools/proton-parser`)

Place downloaded Proton `.conf` files into account folders under `tools/proton-parser/configs/` (git-ignored):

```text
tools/proton-parser/configs/
├── account1/
│   ├── wg-NL-FREE-101.conf
│   └── wg-NL-FREE-102.conf
└── account2/
    └── wg-NL-FREE-201.conf
```

Commands:

```bash
cd tools/proton-parser

# Dry-run plain YAML output
go run main.go

# Parse and auto-encrypt using discovered .vault_pass
go run main.go --encrypt

# Explicit paths
go run main.go -i ./configs -o ../../ansible/roles/singbox/vars/vault_proton.yml -e -p /path/to/.vault_pass
```

| Flag | Short | Default | Description |
| :--- | :--- | :--- | :--- |
| `--in` | `-i` | `./tools/proton-parser/configs` | Source directory with WireGuard `.conf` files |
| `--out` | `-o` | `./ansible/roles/singbox/vars/vault_proton.yml` | Output YAML path |
| `--encrypt` | `-e` | `false` | Encrypt output with `ansible-vault` |
| `--vault-pass-file` | `-p` | `""` | Path to Ansible Vault password file |
