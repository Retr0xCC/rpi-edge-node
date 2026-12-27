[Русский](../troubleshooting.md) | **English**

# Verification & Troubleshooting

Run these checks on the Raspberry Pi over SSH after deployment:

```bash
# 1. Interfaces
ip addr show tun0
ip addr show awg0

# 2. Service status and logs
systemctl status sing-box
journalctl -u sing-box -f -n 50

# 3. DNS interception
dig @127.0.0.1 ntc.party
dig @127.0.0.1 google.com

# 4. Outbound connectivity
curl -s https://api.ipify.org
curl -I https://www.google.com

# 5. Network storage automount
ls -la /storage/nas

# 6. Pumpkin MC + Outpost Auth stack (when mc_stack: "pumpkin")
docker ps
curl -s http://127.0.0.1:8585/healthz
ss -tulpn | grep -E '25565|19132|8585'
docker logs --tail 30 outpost-auth
docker logs --tail 50 pumpkin-server
systemctl status pumpkin-backup.timer
```

## Security Notes

- Secret templates are deployed with `mode: '0600'` and `diff: false`.
- Keep `ansible/.vault_pass`, `vault.yml`, `vault_proton.yml`, and `tools/proton-parser/configs/` out of git.
- If `sing-box-lx` config checks fail after an update, run the updater script with `--skip-check` only to inspect output; fix template deprecations before restarting in production.
