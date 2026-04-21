
The `authentication` service is the security boundary of the application. It handles user registration and login, validates credentials, and issues JWT tokens that the rest of the system trusts. It never touches the database directly — all persistence is delegated to the `users` service.
 
---
 
## Overview
 
| Property | Value |
| --- | --- |
| Technology | Node.js + Express 5 (ESM) |
| Port | `5000` (internal, not exposed to the public) |
| Depends on | `users` service (`http://users:3000`) |
| Token format | JWT (HS256) |
| Docker image | `ghcr.io/arquisoft/yovi_en2c-authentication:latest` |
 
The service is **not reachable from the public internet**. All external traffic goes through the gateway, which forwards auth-related requests to this service internally over `monitor-net`.
 
---
 
## Architecture
 
```
webapp  ──►  gateway  ──►  authentication:5000
                                    │
                            users:3000  (user lookup / creation)
```
 
The authentication service acts as a stateless intermediary: it validates input, calls the users service for data, and either returns an error or a signed JWT. It holds no database connection of its own.
 
---
 
## JWT Tokens
 
Tokens are signed with **HS256** using the `JWT_SECRET` environment variable. The payload contains:
 
```json
{
  "id": "<user _id from MongoDB>",
  "username": "alice",
  "email": "alice@example.com",
  "iat": 1710000000,
  "exp": 1710086400
}
```
 
Expiry is controlled by `JWT_EXPIRES` (default `24h`). The `x-powered-by` header is disabled on startup to avoid leaking implementation details.
 
---
 
## API Endpoints
 
### `POST /register`
 
Validates the registration payload and delegates user creation to the users service. On success, returns a JWT so the user is immediately logged in after registering.
 
**Request body**
 
```json
{
  "username": "alice",
  "email": "alice@example.com",
  "password": "secret",
  "repeatPassword": "secret"
}
```
 
`email` is optional. `repeatPassword` is required and must match `password`.
 
**Validation rules**
 
| Rule | HTTP status |
| --- | --- |
| `username` missing or empty | `400` |
| `password` missing | `400` |
| `repeatPassword` missing | `400` |
| `password` shorter than 4 characters | `400` |
| `password` ≠ `repeatPassword` | `400` |
| `email` present but not a string | `400` |
| Username or email already taken (from users service) | `400` / `409` |
 
**Success response — `201`**
 
```json
{
  "success": true,
  "message": "User registered successfully",
  "token": "<JWT>",
  "user": { "id": "...", "username": "alice", "email": "...", "createdAt": "..." }
}
```
 
> Error responses from the users service are forwarded as-is with their original HTTP status code.
 
---
 
### `POST /login`
 
Looks up the user in the users service, compares the submitted password against the stored bcrypt hash, and returns a JWT on success.
 
**Request body**
 
```json
{
  "username": "alice",
  "password": "secret"
}
```
 
**Validation rules**
 
| Rule | HTTP status |
| --- | --- |
| `username` missing or empty | `400` |
| `password` missing | `400` |
| User does not exist | `404` |
| Password does not match | `401` |
 
**Success response — `200`**
 
```json
{
  "success": true,
  "message": "Welcome alice",
  "token": "<JWT>",
  "user": { "id": "...", "username": "alice", "email": "...", "createdAt": "..." }
}
```
 
> The password hash is fetched from the users service internally and **never** returned to the client.
 
---
 
### `GET /verify`
 
Validates a JWT and returns the decoded payload. Used by the gateway to authenticate protected routes.
 
**Request header**
 
```
Authorization: Bearer <JWT>
```
 
| Condition | HTTP status |
| --- | --- |
| Header missing or not `Bearer ...` | `401` |
| Token invalid or expired | `401` |
 
**Success response — `200`**
 
```json
{
  "success": true,
  "message": "Token valid",
  "user": { "id": "...", "username": "alice", "email": "...", "iat": ..., "exp": ... }
}
```
 
---
 
### `GET /health`
 
```json
{
  "status": "OK",
  "server": "running",
  "service": "auth-service",
  "timestamp": "2026-04-20T..."
}
```
 
---
 
## Environment Variables
 
| Variable | Required | Default | Description |
| --- | --- | --- | --- |
| `JWT_SECRET` | **Yes** | — | Secret key used to sign and verify tokens. The service throws on startup if this is missing. |
| `JWT_EXPIRES` | No | `24h` | Token expiry. Accepts any value supported by `jsonwebtoken` (e.g. `1h`, `7d`). |
| `USERS_SERVICE_URL` | No | `http://localhost:3000` | Base URL of the users service. |
| `PORT` | No | `5000` | Listening port. |
 
---
 
## Running Locally
 
```bash
cd authentication
npm install
npm start
```
 
The service will be available at `http://localhost:5000`.
 
For tests:
```bash
npm test
```
 
Tests use [Vitest](https://vitest.dev/) with `supertest`. The `axios` module is fully mocked so tests run without a real users service.
 
---
 
## Design Decisions
 
| Decision | Reason |
| --- | --- |
| No database connection | Keeps the service stateless and easy to scale. All persistence stays in the users service. |
| `repeatPassword` validated here, not in users service | Password confirmation is a UX/auth concern, not a storage concern. |
| Errors from users service forwarded as-is | Avoids hiding the real cause (e.g. duplicate username) and makes debugging easier. |
| `x-powered-by` disabled | Avoids leaking the Express version to potential attackers. |
| bcrypt comparison done here, not in users service | The auth service is the right place for credential verification; the users service is pure storage. |