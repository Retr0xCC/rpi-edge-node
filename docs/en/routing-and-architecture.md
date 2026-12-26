[Русский](../routing-and-architecture.md) | **English**

# Routing & Architecture

```text
Clients (LAN / Remote AmneziaWG)
            │
            ▼
Raspberry Pi Edge Gateway (DietPi ARM64)
  ├── Kernel: IP forwarding, BBR, rp_filter=2, TCP MSS clamping
  ├── UFW: NAT PREROUTING redirects transit UDP/TCP :53 to sing-box
  └── sing-box-lx 1.15 (tun0, multi_queue)
        ├── Private subnets (RFC 1918, fd00::/8) ──► direct
        ├── Ad domains (geosite-ads) ──────────────► reject
        ├── ntc.party / Spotify (separate rules) ──► direct-warp (masque-client)
        ├── Google / Gemini / YouTube ─────────────► Proton urltest / account groups
        ├── Blocked / Telegram / Ru-bundle ────────► proxy (Hysteria 2)
        └── General traffic ───────────────────────► direct
            │
            ▼
Home Router (ISP) ──► Internet / Upstream VPN nodes
```

## `sing-box-lx 1.15` Details

- **`masque-client` endpoints:** `proxy-warp` and `direct-warp` run as `masque-client` endpoints (replacing legacy outbounds) using address lists, default MTU `1300`, automatic `h3` → `h2` fallback, and `lx.masque.receive_queue: 512`.
- **`tun0` optimization:** `tun.multi_queue` enabled; deprecated `tun.stack` and WireGuard `peers.allowed_ips` removed.
- **DNS rules:** `match_response` rule uses `action: respond`, `strategy: "prefer_ipv4"`, and `/etc/gai.conf` enforces IPv4 precedence (`precedence ::ffff:0:0/96 100`). Conflicting `systemd-resolved` is disabled and masked.
- **Updater:** `update-sing-box-lx.sh.j2` tracks `>= 1.15` releases with config check (`--skip-check` supported).

## Proton VPN Failover (`urltest`)

Each Proton account directory produces an isolated `urltest` group (e.g. `account1`, `account-usa`):
- Probe URL: `https://www.gstatic.com/generate_204`
- Interval: `1m` (`idle_timeout: 30m`)
- Tolerance: `50 ms`
- `interrupt_exist_connections: true` (drops stale HTTP/2 connections on failover)
- Falls back to `proxy` when no Proton accounts are configured.

## AmneziaWG (`awg0`) & Kernel Hardening

- Loose reverse path filtering (`rp_filter = 2`) prevents asymmetric drops across `eth0`, `tun0`, and `awg0`.
- AmneziaWG applies WireGuard obfuscation parameters (`Jc`, `Jmin`, `Jmax`, `S1`–`S4`, `H1`–`H4`).

## Safe SMB/CIFS Automount

- `/storage/nas` is mounted on demand via `systemd-automount`.
- When unmounted, `chattr +i` protects the underlying SD card from accidental writes.
