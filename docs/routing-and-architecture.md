**Русский** | [English](en/routing-and-architecture.md)

# Маршрутизация и архитектура

```text
Клиенты (LAN / удалённый AmneziaWG)
            │
            ▼
Raspberry Pi Edge Gateway (DietPi ARM64)
  ├── Ядро: IP forwarding, BBR, rp_filter=2, TCP MSS clamping
  ├── UFW: NAT PREROUTING перенаправляет транзитный UDP/TCP :53 в sing-box
  └── sing-box-lx 1.15 (tun0, multi_queue)
        ├── Частные подсети (RFC 1918, fd00::/8) ─────► direct
        ├── Рекламные домены (geosite-ads) ───────────► reject
        ├── ntc.party / Spotify (отдельные правила) ──► direct-warp (masque-client)
        ├── Google / Gemini / YouTube ────────────────► Proton urltest / группы аккаунтов
        ├── Заблокированные / Telegram / Ru-bundle ───► proxy (Hysteria 2)
        └── Остальной трафик ─────────────────────────► direct
            │
            ▼
Домашний роутер (провайдер) ──► Интернет / внешние VPN-узлы
```

## Особенности `sing-box-lx 1.15`

- **Эндпоинты `masque-client`:** `proxy-warp` и `direct-warp` вынесены из устаревших outbound в `masque-client` endpoints со списками адресов, MTU `1300`, автопереключением `h3` → `h2` и `lx.masque.receive_queue: 512`.
- **Оптимизация `tun0`:** включён `tun.multi_queue`; удалены устаревшие поля `tun.stack` и WireGuard `peers.allowed_ips`.
- **Правила DNS:** `match_response` использует `action: respond`, `strategy: "prefer_ipv4"`, а `/etc/gai.conf` задаёт приоритет IPv4 (`precedence ::ffff:0:0/96 100`). Конфликтующий `systemd-resolved` отключён и замаскирован.
- **Автообновление:** `update-sing-box-lx.sh.j2` отслеживает релизы `>= 1.15` с проверкой конфига (поддерживается `--skip-check`).

## Отказоустойчивость Proton VPN (`urltest`)

Для каждой папки аккаунта создаётся отдельная `urltest`-группа (например, `account1`, `account-usa`):
- URL проверки: `https://www.gstatic.com/generate_204`
- Интервал: `1m` (`idle_timeout: 30m`)
- Порог переключения (`tolerance`): `50 мс`
- `interrupt_exist_connections: true` (сбрасывает зависшие HTTP/2-соединения при переключении)
- Если аккаунты Proton не настроены, используется fallback на `proxy`.

## AmneziaWG (`awg0`) и защита ядра

- Мягкая фильтрация обратного пути (`rp_filter = 2`) исключает потери пакетов при асимметричной маршрутизации между `eth0`, `tun0` и `awg0`.
- AmneziaWG применяет параметры обфускации WireGuard (`Jc`, `Jmin`, `Jmax`, `S1`–`S4`, `H1`–`H4`).

## Безопасное автомонтирование SMB/CIFS

- `/storage/nas` монтируется по требованию через `systemd-automount`.
- При размонтированной шаре каталог защищён `chattr +i`, чтобы запись случайно не заполнила SD-карту.
