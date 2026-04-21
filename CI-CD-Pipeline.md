
 
The pipeline is defined in `.github/workflows/release-deploy.yml` and runs automatically whenever a **GitHub Release is published**. It follows a strict sequential flow: tests must pass before images are built, and images must be published before the app is deployed.
 
---
 
## Trigger
 
```
GitHub Release published  →  pipeline starts
```
 
The pipeline does **not** run on every push or pull request — only on release events. This means deploying to production is always a deliberate action: create a release on GitHub.
 
---
 
## Pipeline overview
 
```
┌─────────────────────────────────────────────────┐
│  test-node (matrix: webapp, users, gateway,     │
│             authentication, botapi)             │  ◄── parallel
│  test-rust  (gamey)                             │
└────────────────────┬────────────────────────────┘
                     │  both must pass
                     ▼
              ┌─────────┐
              │   e2e   │  (Playwright + Cucumber)
              └────┬────┘
                   │  must pass
                   ▼
┌──────────────────────────────────────────────────┐
│  docker-push-users        docker-push-botapi (*) │
│  docker-push-authentication                      │  ◄── parallel
│  docker-push-gateway                             │
│  docker-push-webapp                              │
│  docker-push-gamey                               │
└────────────────────┬─────────────────────────────┘
                     │  all must complete
                     ▼
                 ┌────────┐
                 │ deploy │
                 └────────┘
```
 
> (*) `docker-push-botapi` skips the E2E gate — it only needs `test-node` and `test-rust` to pass.
 
---
 
## Jobs
 
### `test-node` — Node.js unit tests
 
Runs in parallel across 5 services using a matrix strategy:
 
| Service | Test command |
| --- | --- |
| `webapp` | `npm test` |
| `users` | `npm test` |
| `gateway` | `npm test` |
| `authentication` | `npm test` |
| `botapi` | `npm test` |
 
Node.js version: **22**. Dependencies installed with `npm ci` for reproducible installs. Secrets `MONGODB_URI`, `JWT_SECRET`, and `JWT_EXPIRES` are injected as environment variables.
 
### `test-rust` — Rust unit tests
 
Installs the stable Rust toolchain via `dtolnay/rust-toolchain` and runs `cargo test` inside `gamey/`. Runs in parallel with `test-node`.
 
### `e2e` — End-to-end tests
 
Requires both `test-node` and `test-rust` to succeed. Sets up all services (users, authentication, gateway, botapi, webapp), installs Playwright browsers, and runs the full Cucumber/Playwright test suite via `npm run test:e2e` from the `webapp` directory. This command uses `start-server-and-test` to boot all services before running the tests.
 
### `docker-push-*` — Build and publish Docker images
 
Each service has its own publish job, all running in parallel after the E2E gate. Images are pushed to **GitHub Container Registry (GHCR)** using `elgohr/Publish-Docker-Github-Action@v5` with `GITHUB_TOKEN` for authentication.
 
| Job | Image name | Notes |
| --- | --- | --- |
| `docker-push-users` | `…-users` | — |
| `docker-push-authentication` | `…-authentication` | — |
| `docker-push-gateway` | `…-gateway` | — |
| `docker-push-webapp` | `…-webapp` | Built with `VITE_API_URL=/api` build arg |
| `docker-push-gamey` | `…-gamey` | — |
| `docker-push-botapi` | `…-botapi` | Only needs unit tests, skips E2E |
 
The webapp build arg `VITE_API_URL=/api` is what tells the React app to prefix all API calls with `/api`, which nginx then strips before proxying to the gateway.
 
### `deploy` — Deploy to VM
 
Requires all six image jobs to complete. Runs three steps:
 
**1. Prepare deployment bundle** — assembles a minimal set of files from the repo (no source code, only what the VM needs):
```
deploy_bundle/
├── docker-compose.yml          (from docker-compose.deploy.yml)
├── nginx/conf.d/default.conf
└── users/monitoring/
    ├── prometheus/
    └── grafana/provisioning/
```
 
**2. Upload bundle to VM** — copies the bundle to the server via SCP using `appleboy/scp-action`. The VM address, SSH user, and private key are stored as GitHub secrets.
 
**3. Start the app** — SSHs into the VM and runs:
```bash
echo "MONGODB_URI=..." > .env
echo "JWT_SECRET=..."  >> .env
echo "JWT_EXPIRES=..." >> .env
 
docker compose down || true
docker compose up -d --pull always
```
 
`--pull always` ensures Docker pulls the freshly published images from GHCR rather than using cached ones.
 
---
 
## Required GitHub Secrets
 
| Secret | Used in |
| --- | --- |
| `MONGODB_URI` | Unit tests, E2E tests, deploy `.env` |
| `JWT_SECRET` | Unit tests, E2E tests, deploy `.env` |
| `JWT_EXPIRES` | Unit tests, E2E tests, deploy `.env` |
| `DEPLOY_HOST` | SSH/SCP to VM |
| `DEPLOY_USER` | SSH/SCP to VM |
| `DEPLOY_KEY` | SSH/SCP private key |
| `DEPLOY_PATH` | Working directory on the VM |
| `GITHUB_TOKEN` | Automatically provided by GitHub — no manual setup needed |
 
---
 
## How to trigger a deployment
 
1. Make sure all changes are merged to `master`.
2. Go to the repository → **Releases** → **Draft a new release**.
3. Create a new tag (e.g. `v1.2.0`), add a title and description, and click **Publish release**.
4. The pipeline starts automatically. Monitor it under **Actions**.