# API

Machine-readable contract: `/openapi.yaml` (OpenAPI 3.1). Interactive
docs: `/docs` (Swagger UI). Public, no token: `/`, `/health`, `/docs`,
`/openapi.yaml`, `/dashboard`.

## Auth

Every other route needs `Authorization: Bearer <token>`.
`/ws` also accepts `Sec-WebSocket-Protocol` or legacy `?token=`
(deprecated, leaks in proxy logs — prefer the header).

## Endpoints

| Method | Path | Notes |
|---|---|---|
| POST/GET | `/wake`, `/wake/{mac}` | Send a magic packet (GET kept for legacy) |
| GET/POST | `/devices` | List / create |
| GET/PUT/DELETE | `/devices/{id}` | Full replacement on PUT |
| POST | `/devices/{id}/wake` | Wake a registered device |
| GET | `/history` | Bounded wake log (`?device_id=`, `?limit=`) |
| GET/POST | `/schedules` | Cron wakes (`@daily`, `@every 1h`…) |
| PUT/DELETE | `/schedules/{id}` | Pause, edit, delete |
| POST | `/discover` | LAN scan (30s cooldown, `429` + `Retry-After`) |
| POST | `/discover/adopt` | Atomic import (all-or-nothing) |
| GET | `/ws` | `{"type":"device.status","device":{…}}` pushes |

Abuse guards: wake 10/min/IP (plus 30s wake/scan cooldown),
adopt 5/min/IP. Errors use `application/problem+json`.
