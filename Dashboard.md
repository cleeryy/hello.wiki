# Dashboard

`GET /dashboard` — public page (like `/docs`), no build step, Tailwind
via CDN. Enter the Bearer token in-page; it lives in memory only and
is sent as an `Authorization` header. Live status reuses the same
token over WebSocket.

- **Overview**: live Up / Down / Unknown counts from the monitor.
- **Devices**: filter by name/MAC/IP or status; **Wake**, **Edit**
  (name, MAC, IP, ping flag — full replacement via `PUT`), **Delete**.
- **Discover**: scan the LAN (one scan every 30s), tick the hosts you
  recognise, **Adopt selected**. Hosts without a MAC can't be adopted —
  add them manually (a MAC is required to wake).
- **Add a device**: ID and MAC are required.

If the page looks unstyled, hard-refresh: the Content-Security-Policy
only allows Tailwind, Swagger (`unpkg`) and same-origin resources.
