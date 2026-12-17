# Pinebox project guidance

- Tier 1 is device-read-only: the adapter allowlists fixed `GET` routes only, plus the documented `POST /api/login` authentication exception. Do not add device mutations to Tier 1.
- Never accept caller-supplied upstream URLs, paths, or methods. Keep Pineapple credentials/tokens in process memory or environment only; redact secrets from logs, audit rows, exports, and browser storage.
- Hak5 documents `/api/download` as `POST`; until scope explicitly changes, do not call it. Do not mislabel it as GET-only.
- Treat AP/client observations as sensitive. Show schema-backed fields only; label unavailable values rather than infer them. Use the mock device for tests and demos.
- Keep the service bound to loopback, keep local app persistence under `data/`, and do not commit local data or `.env` files.
- Read `README.md` and `docs/API-MAP.md` before changing device integrations.
