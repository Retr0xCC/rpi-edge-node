**Русский** | [English](en/troubleshooting.md)

# Проверка и диагностика

Выполните проверки на Raspberry Pi по SSH после деплоя:

```bash
# 1. Интерфейсы
ip addr show tun0
ip addr show awg0

# 2. Состояние сервиса и логи
systemctl status sing-box
journalctl -u sing-box -f -n 50

# 3. Перехват DNS
dig @127.0.0.1 ntc.party
dig @127.0.0.1 google.com

# 4. Внешний доступ
curl -s https://api.ipify.org
curl -I https://www.google.com

# 5. Автомонтирование сетевой шары
ls -la /storage/nas

# 6. Стек Pumpkin MC + Outpost Auth (при mc_stack: "pumpkin")
docker ps
curl -s http://127.0.0.1:8585/healthz
ss -tulpn | grep -E '25565|19132|8585'
docker logs --tail 30 outpost-auth
docker logs --tail 50 pumpkin-server
systemctl status pumpkin-backup.timer
```

## Безопасность

- Шаблоны с секретами разворачиваются с `mode: '0600'` и `diff: false`.
- Не коммитьте `ansible/.vault_pass`, `vault.yml`, `vault_proton.yml` и `tools/proton-parser/configs/`.
- Если после обновления не проходит проверка конфига `sing-box-lx`, флаг `--skip-check` используйте только для просмотра вывода ошибок — перед перезапуском в продакшене исправьте устаревшие поля в шаблоне.
