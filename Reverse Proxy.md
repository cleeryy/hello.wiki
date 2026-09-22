# Reverse Proxy

TLS terminates at the proxy; the app serves plain HTTP. Trust only
your proxy IPs via `TRUSTED_PROXIES` and forward the standard headers.

## Caddy (same host)

```caddy
lan.example.com {
	reverse_proxy 127.0.0.1:8080
}
```

```bash
TRUSTED_PROXIES=127.0.0.1/32,::1/128
CORS_ORIGINS=https://lan.example.com
```

## Generic (Nginx / Traefik on LAN)

```bash
TRUSTED_PROXIES=10.0.0.0/8,172.16.0.0/12,192.168.0.0/16
CORS_ORIGINS=https://lan.example.com
```

Forward `X-Forwarded-For`, `X-Forwarded-Proto` and `Host`, and strip
any forwarding headers arriving from clients. WebSocket (`/ws`) needs
a proxy that passes `Upgrade` through (Caddy/Nginx/Traefik all do).
