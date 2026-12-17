# Pinebox

Pinebox is a loopback-only, self-hosted control surface for a WiFi Pineapple Mark VII. The first release is a standalone, defensive Tier 1 console: device health, passive recon review, scan comparisons, local dossiers, probe observations, rogue-AP baselines, floorplan waypoints, configuration snapshots from safe read endpoints, audit history, and Mission Brief exports.

## Safety boundary

Tier 1 sends only documented `GET` requests to the device after `POST /api/login`. It never starts scans, changes PineAP settings, adds SSIDs, changes filters, kicks clients, captures handshakes, installs modules, or makes deauth/impersonation requests. The read-only switch starts ON. Tier 2 controls are not implemented in this release.

The requested raw config download is not included yet: Hak5 documents `POST /api/download` for `/etc/config/*`, which conflicts with the strict Tier 1 GET-only boundary. Current snapshots are assembled from explicitly allowlisted GET resources and omit password-bearing access-point configuration. No undocumented GET is substituted.

## Run locally

Requirements: Node.js 22+ and npm.

```sh
cp .env.example .env
npm install
npm run dev
```

The app binds to `127.0.0.1` on an ephemeral port by default and prints the local URL. `PINEBOX_PORT` can pin a port. The default mode is a deterministic mock Pineapple, so the full app can be explored without hardware.

### Docker Compose

```sh
cp .env.example .env
docker compose up --build -d
```

Open `http://127.0.0.1:3000` by default; if you change `PINEBOX_HOST_PORT`, use that port instead. Compose publishes the service only on the host loopback interface and keeps SQLite data in a named volume. The default mode remains mock; set `PINEBOX_MODE=real` in `.env` only when ready to connect to a Pineapple on a private management network. Stop with `docker compose down` (the named data volume is retained).

For a real device, set `PINEBOX_MODE=real` and `PINEAPPLE_BASE_URL=http://172.16.42.1:1471` (adjust for your network) in `.env`. Log in through the local UI. The Pineapple token and login credentials are held only in server memory for that process; do not put `.env` in source control. The local app itself never exposes a generic proxy route.

## Verify

```sh
npm test
npm run build
```

## Local data and reports

SQLite data and floorplan images live under `data/` (mode 0700 where supported). The audit log records endpoint, method, status and elapsed time but not auth headers, passwords, response bodies, or raw tokens. Mission Brief generates a PDF, JSON, and a manifest with SHA-256 digests.
