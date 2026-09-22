# Installation

## From source (Go 1.26+)

```bash
export DEFAULT_MAC=00:11:22:33:44:55
export API_TOKEN=$(openssl rand -hex 16)  # min 16 chars, never empty
go run ./cmd/api
```

## With Docker

```bash
export API_TOKEN=$(openssl rand -hex 16)
docker compose up --build
```

`devices.json`, `wake-history.json` and `schedules.json` persist in
bind-mounted files. On Linux, magic packets may need
`network_mode: host` (see `docker-compose.yml` comment).

## First check

```bash
curl http://localhost:8080/health
open http://localhost:8080/dashboard   # enter the Bearer token in-page
open http://localhost:8080/docs        # Swagger UI
```
