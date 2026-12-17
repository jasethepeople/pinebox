# Pinebox API map

Verified against Hak5's Mark VII REST documentation on 2026-12-08. The official docs describe the MK7 API family; Tetra compatibility is treated as an assumption until tested against the user's firmware. API payloads are runtime-validated where fields are documented and otherwise preserved as opaque JSON for display-safe normalization.

## Authentication and transport

| Purpose | Method | Device route | Tier 1 behavior |
|---|---:|---|---|
| Login | POST | `/api/login` | Sole device POST exception: sends username/password once; receives token. Token stays in server memory. |
| Authenticated request | GET | allowlisted routes below | Sends `Authorization: Bearer <token>`. One login retry is permitted after 401 while the process still has credentials in memory. |

The user-supplied device base URL is validated at startup. There is no caller-controlled upstream URL, route, or HTTP-method proxy. The web app binds to loopback; browser storage never receives a Pineapple token.

## Tier 1 allowlist — device GET only

| Feature | Device route(s) | Documented response / use |
|---|---|---|
| Cockpit | `GET /api/status`, `/api/device`, `/api/dashboard/cards`, `/api/dashboard/news`, `/api/notifications`, `/api/helpers/checkonline`, `/api/settings/resources`, `/api/settings/usb` | Version, uptime, hostname, model, resource indicators, connectivity, USB devices, and read-only notices. |
| Passive recon | `GET /api/recon/status`, `/api/recon/scans`, `/api/recon/scans/:scan_id` | Existing scan status/list/detail. Scan start and stop are POST and are not called. |
| PineAP inventory | `GET /api/pineap/settings`, `/api/pineap/ssids`, `/api/pineap/clients`, `/api/pineap/clients/count`, `/api/pineap/previousclients`, `/api/pineap/logging` | Read-only settings/pool/client/log views. Credential-bearing enterprise data endpoints are excluded. |
| Filter inventory | `GET /api/pineap/filters/client/mode`, `/api/pineap/filters/client/list`, `/api/pineap/filters/ssid/mode`, `/api/pineap/filters/ssid/list` | Read-only view for snapshots and scope context; no filter writes. |
| Device settings | `GET /api/settings/timezone`, `/api/settings/button`, `/api/settings/networking/routes`, `/api/settings/networking/interfaces`, `/api/settings/networking/clientmode/status` | Safe operational context. Password-bearing AP configuration endpoints are excluded. |
| Optional vendor enrichment | `GET /api/helpers/lookupOUI/:oui` | Vendor string, if available. OUI requests are made only for valid locally observed MAC prefixes. |

Fixed allowlist routes are probed with GET; dynamic scan and OUI routes are requested only for validated identifiers. A 404/405 means unsupported on that firmware and is shown as such. Permission/network failures are not silently treated as empty datasets. API payloads may vary across firmware versions.

## Explicitly excluded in Tier 1

- `POST /api/recon/start` and `POST /api/recon/stop`: observing existing scans is allowed; starting/stopping is not.
- `POST /api/download`: Hak5 documents this route for downloading a named file, including `/etc/config/*`. Although it is read-semantic, it is still POST, so strict GET-only Tier 1 does not call it. Snapshots are currently assembled only from safe, allowlisted GET resources; password-bearing AP data is omitted.
- Device write methods for PineAP settings, SSID pool, filters, client kick, deauthentication, handshake capture, modules, campaigns, notifications, settings, reboot, and shutdown are not in the Tier 1 adapter.
- Tier 2 is intentionally absent from this first standalone build.

## Local Pinebox routes

Local routes under `/local/api/*` are app APIs, not device API passthroughs. They use schema validation, same-origin checks for local writes, and SQLite persistence under `data/`. Report downloads are served as fixed generated artifacts; user-controlled file paths are never passed to the device.

## Official references

- [Hak5 Mark VII REST documentation](https://hak5.github.io/mk7-docs/docs/rest/rest/)
- [Authentication](https://hak5.github.io/mk7-docs/docs/rest/authentication/authentication/)
- [Generic](https://hak5.github.io/mk7-docs/docs/rest/generic/generic/)
- [Dashboard](https://hak5.github.io/mk7-docs/docs/rest/dashboard/dashboard/)
- [Recon](https://hak5.github.io/mk7-docs/docs/rest/recon/recon/)
- [PineAP](https://hak5.github.io/mk7-docs/docs/rest/pineap/pineap/)
- [Settings](https://hak5.github.io/mk7-docs/docs/rest/settings/settings/)
