# Users Service
 
The `users` service is the persistence layer of the application. It manages user accounts and game history, and is the only service that talks directly to the MongoDB database.
 
---
 
## Overview
 
| Property | Value |
| --- | --- |
| Technology | Node.js + Express |
| Port | `3000` (internal, not exposed to the public) |
| Database | MongoDB via Mongoose |
| Metrics | `express-prom-bundle` → `/metrics` |
| Docker image | `ghcr.io/arquisoft/yovi_en2c-users:latest` |
 
The service is **not reachable from the public internet**. All external traffic goes through the gateway, which calls this service internally over `monitor-net`.
 
---
 
## Architecture
 
```
gateway  ─────────────────────────►  users:3000
                                         │
                                    MongoDB (MONGODB_URI)
```
 
---
 
## Data Models
 
### `User`
 
Stored in the `users` collection. Passwords are always stored as bcrypt hashes (10 salt rounds) — the plain-text password is never persisted.
 
| Field | Type | Notes |
| --- | --- | --- |
| `username` | String | Required, unique, min 3 chars |
| `email` | String | Optional, sparse unique index, lowercased |
| `password` | String | Required, bcrypt hash, min 4 chars |
| `realName` | String | Optional, max 60 chars |
| `bio` | String | Optional, max 280 chars |
| `location.city` | String | Optional, max 60 chars |
| `location.country` | String | Optional, max 60 chars |
| `preferredLanguage` | `'en'` \| `'es'` | Default `'en'` |
| `createdAt` | Date | Set automatically on creation |
 
### `GameResult`
 
Stores one document per finished game.
 
| Field | Type | Notes |
| --- | --- | --- |
| `username` | String | Required, indexed |
| `opponent` | String | Required |
| `result` | `'win'` \| `'loss'` | Required |
| `winner` | String | Optional |
| `score` | Number | Min 0, default 0 |
| `boardSize` | Number | Min 1, default 7 |
| `gameMode` | `'pvb'` \| `'pvp'` | Default `'pvb'` |
| `date` | Date | Set automatically |
 
---
 
## API Endpoints
 
### User management
 
| Method | Path | Description |
| --- | --- | --- |
| `POST` | `/createuser` | Create a new user account |
| `GET` | `/users` | List all users (passwords excluded) |
| `GET` | `/users/:username` | Get one user by username |
 
#### `POST /createuser`
 
**Request body**
```json
{
  "username": "alice",
  "email": "alice@example.com",
  "password": "secret"
}
```
`email` is optional. Returns `201` on success or `400` if the username/email is already taken or validation fails.
 
---
 
### Game history
 
| Method | Path | Description |
| --- | --- | --- |
| `POST` | `/gameresult` | Save a finished game result |
| `GET` | `/history/:username` | Paginated game history |
| `GET` | `/ranking` | Global ranking sorted by win rate |
| `GET` | `/stats/:username` | Aggregated stats + paginated history |
 
#### `GET /stats/:username`
 
Accepts optional query params `page` (default `1`) and `pageSize` (default `10`).
 
Response includes:
- `stats.totalGames`, `stats.wins`, `stats.losses`, `stats.winRate`
- `stats.pvbGames`, `stats.pvpGames`
- `stats.lastFive` — last 5 games (for backwards compatibility)
- `games` — the paginated slice for the current page
---
 
### Profile
 
| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/profile/:username` | Public profile with aggregated stats |
| `PATCH` | `/profile/:username` | Update editable profile fields |
 
The `GET /profile` endpoint never returns the password hash. The `PATCH` endpoint only updates fields that are explicitly included in the request body — omitted fields are left unchanged.
 
**Editable fields via `PATCH`:** `realName`, `bio`, `city`, `country`, `preferredLanguage`.
 
---
 
### Health & Metrics
 
| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/health` | Returns server and database status |
| `GET` | `/metrics` | Prometheus metrics (scraped by Prometheus every 15 s) |
 
#### `/health` response
```json
{
  "status": "OK",
  "server": "running",
  "database": "connected",
  "timestamp": "2026-04-20T..."
}
```
 
---
 
## Prometheus Instrumentation
 
The service uses [`express-prom-bundle`](https://www.npmjs.com/package/express-prom-bundle), which automatically instruments every route and exposes `/metrics`. The middleware is configured with path normalisation to avoid label cardinality explosion from user-specific URLs:
 
```
/users/alice   →  /users/:username
/history/bob   →  /history/:username
/stats/carol   →  /stats/:username
/profile/dave  →  /profile/:username
```
 
Metrics exposed:
 
| Metric | Type | Description |
| --- | --- | --- |
| `http_requests_total` | Counter | Requests by method, path, status code |
| `http_request_duration_seconds` | Histogram | Response times by method, path, status code |
 
---
 
## Database Connection
 
The connection URI is read from the `MONGODB_URI` environment variable. In test environments (`NODE_ENV=test`), the service automatically appends `_test` to the database name to keep tests fully isolated from production data — no configuration change is needed.
 
---
 
## Environment Variables
 
| Variable | Required | Default | Description |
| --- | --- | --- | --- |
| `MONGODB_URI` | Yes | — | Full MongoDB connection string |
| `PORT` | No | `3000` | Listening port |
| `NODE_ENV` | No | — | Set to `test` to use the isolated test database |
 
---
 
## Running Locally
 
```bash
cd users
npm install
npm start
```
 
The service will be available at `http://localhost:3000`.
 
For tests:
```bash
npm test
```
 
---