
The `gateway` is the single entry point for all client requests. It sits between the webapp and the internal services, routing requests to the correct backend, enforcing input validation, and sanitizing headers before forwarding them upstream.
 
---
 
## Overview
 
| Property | Value |
| --- | --- |
| Technology | Node.js + Express 5 (ESM) |
| Port | `8080` (internal — exposed to the public via nginx) |
| Metrics | `express-prom-bundle` → `/metrics` |
| Docker image | `ghcr.io/arquisoft/yovi_en2c-gateway:latest` |
| Depends on | `authentication:5000`, `gamey:4000`, `users:3000` |
 
---
 
## Architecture
 
```
nginx:443/80
    │
    ▼
gateway:8080
    │
    ├──► authentication:5000  (register, login, verify)
    ├──► gamey:4000           (new game, moves, bot, hint)
    └──► users:3000           (game results, stats, profile)
```
 
The gateway is the only service in `monitor-net` that nginx proxies to. The three backend services are never reachable directly from outside the Docker network.
 
---
 
## Security
 
The gateway applies two security measures before forwarding any request upstream.
 
**Username validation** — all `:username` route parameters are checked against a strict allowlist regex (`/^[a-zA-Z0-9_-]{1,60}$/`) before being used to construct upstream URLs. Any value that does not match returns `400`. This prevents path traversal and SSRF attacks via manipulated usernames.
 
**Authorization header sanitization** — the `Authorization` header is never forwarded verbatim. It is matched against `/^Bearer\s+([A-Za-z0-9\-._~+/]+=*)$/` and reconstructed from the extracted token, breaking the direct taint flow from the raw request.
 
**Mass assignment prevention** — `PATCH /profile/:username` explicitly extracts only the five known editable fields (`realName`, `bio`, `city`, `country`, `preferredLanguage`) from the request body. Unknown fields are silently dropped before forwarding to the users service.
 
---
 
## Prometheus Instrumentation
 
Uses `express-prom-bundle` with path normalisation to avoid label cardinality issues:
 
```
/stats/alice  →  /stats/:username
/profile/bob  →  /profile/:username
```
 
---
 
## API Endpoints
 
### Game endpoints
 
| Method | Path | Forwards to | Description |
| --- | --- | --- | --- |
| `POST` | `/game/new` | `gamey /game/new` | Create a new empty game |
| `POST` | `/game/pvb/move` | `gamey /v1/game/pvb/{bot}` | Apply human move + bot response |
| `POST` | `/game/bot/choose` | `gamey /v1/ybot/choose/{bot}` | Ask a bot to choose a move |
| `POST` | `/hint` | `gamey /v1/ybot/choose/alfa_beta_bot` | Get a move suggestion (always uses `alfa_beta_bot`) |
| `GET` | `/game/status` | `gamey /status` | Check if the game engine is reachable |
 
#### `POST /game/pvb/move`
 
**Request body**
```json
{
  "yen": { ... },
  "bot": "minimax_bot",
  "row": 2,
  "col": 3
}
```
 
Valid `bot` values: `random_bot`, `heuristic_bot`, `minimax_bot`, `alfa_beta_bot`, `monte_carlo_hard`, `monte_carlo_extreme`.
 
**Response — `200`**
```json
{
  "ok": true,
  "yen": { ... },
  "finished": false,
  "winner": null,
  "winning_edges": []
}
```
 
| Error condition | Status |
| --- | --- |
| `yen` missing | `400` |
| `row` or `col` not a number | `400` |
| Unknown `bot` value | `400` |
| Gamey service unreachable | `502` |
 
#### `POST /hint`
 
Always routes to `alfa_beta_bot` regardless of what bot the player is currently facing. The `bot_id` field in the request body is intentionally ignored — this is a server-side decision to ensure hints are always high quality.
 
**Request body**
```json
{ "yen": { ... } }
```
 
**Response — `200`**
```json
{ "ok": true, "coords": { "x": 3, "y": 2, "z": 1 } }
```
 
---
 
### Auth endpoints
 
| Method | Path | Forwards to | Description |
| --- | --- | --- | --- |
| `POST` | `/register` | `authentication /register` | Register a new user |
| `POST` | `/login` | `authentication /login` | Login and get a JWT |
| `GET` | `/verify` | `authentication /verify` | Validate a JWT |
 
These endpoints forward the request body and response as-is. The `/verify` endpoint sanitizes the `Authorization` header before forwarding.
 
---
 
### Users endpoints
 
| Method | Path | Forwards to | Auth required | Description |
| --- | --- | --- | --- | --- |
| `POST` | `/gameresult` | `users /gameresult` | No | Save a finished game |
| `GET` | `/stats/:username` | `users /stats/:username` | Optional | Get aggregated stats + history |
| `GET` | `/profile/:username` | `users /profile/:username` | No | Public profile |
| `PATCH` | `/profile/:username` | `users /profile/:username` | Yes | Update profile fields |
 
---
 
## Error Handling
 
All upstream errors are caught and normalized by `forwardAxiosError`. The behaviour is:
 
- If the upstream service returned an HTTP error response, its status code and error message are forwarded to the client.
- If the upstream service is completely unreachable (network error, timeout), the gateway returns `502 Bad Gateway` with a descriptive message.
This means the webapp always receives a consistent `{ ok: false, error: "..." }` shape regardless of which backend failed.
 
---
 
## Environment Variables
 
| Variable | Required | Default | Description |
| --- | --- | --- | --- |
| `AUTH_BASE_URL` | No | `http://authentication:5000` | Base URL of the auth service |
| `GAMEY_BASE_URL` | No | `http://gamey:4000` | Base URL of the game engine |
| `USERS_BASE_URL` | No | `http://users:3000` | Base URL of the users service |
| `PORT` | No | `8080` | Listening port |
 
---
 
## Running Locally
 
```bash
cd gateway
npm install
npm start
```
 
The gateway will be available at `http://localhost:8080`. For tests (which do not start the server):
 
```bash
npm test
```
 
Tests use Vitest + supertest with `axios` mocked to avoid requiring real backend services.