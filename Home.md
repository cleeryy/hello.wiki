# hello — Wake-on-LAN service

`hello` registers machines, sends magic packets (manual or cron),
tracks reachability, discovers LAN hosts and pushes live status over
WebSocket. Single binary, file persistence, one shared Bearer token,
TLS terminated at your reverse proxy.

## Pages

- [[Installation]] — run it with Go or Docker
- [[Configuration]] — every env var
- [[API]] — endpoints, auth, WebSocket, OpenAPI
- [[Reverse Proxy]] — Caddy + generic (TLS, trusted proxies, origins)
- [[Dashboard]] — the Tailwind UI (wake, edit, discover)

Source of truth for behavior: the OpenAPI doc at `/openapi.yaml`
and Swagger UI at `/docs`.
