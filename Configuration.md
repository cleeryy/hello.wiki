# Configuration

All settings come from the environment (`.env` supported, never committed).

| Variable | Required | Default | Description |
|---|---|---|---|
| `DEFAULT_MAC` | yes | — | MAC woken by `GET /wake` |
| `API_TOKEN` | yes | — | Bearer token, min 16 chars, never `change-me` |
| `PORT` | no | `8080` | Listen port |
| `BROADCAST_IP` | no | `255.255.255.255` | Fallback broadcast; per-device `/24` broadcast is derived from its IP first |
| `DEVICES_FILE` | no | `devices.json` | Device registry file |
| `HISTORY_FILE` | no | `wake-history.json` | Wake log file (last 200 events) |
| `SCHEDULES_FILE` | no | `schedules.json` | Schedules file |
| `MONITOR_INTERVAL_SEC` | no | `30` | Reachability poll interval |
| `TRUSTED_PROXIES` | no | `127.0.0.1,::1` | Reverse-proxy IPs/CIDRs for `X-Forwarded-For` |
| `CORS_ORIGINS` | no | same-origin | Extra browser origins, comma-separated |

The server refuses to boot without `API_TOKEN`, with a weak token,
or with unreadable/corrupt state files (fail-fast).
