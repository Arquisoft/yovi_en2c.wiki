
 
`gamey` is the game engine of the application, written in **Rust**. It implements the rules of the [Game of Y](https://en.wikipedia.org/wiki/Y_(game)), exposes an HTTP API for bot moves and game state management, and is the only service in the system with no external dependencies beyond its own runtime.
 
---
 
## Overview
 
| Property | Value |
| --- | --- |
| Technology | Rust 2024 edition + Axum 0.8 |
| Port | `4000` (internal, not exposed to the public) |
| Metrics | `axum-prometheus` → `/metrics` |
| Docker image | `ghcr.io/arquisoft/yovi_en2c-gamey:latest` |
| API version | `v1` (enforced on all versioned routes) |
 
---
 
## Architecture
 
```
gateway  ──►  gamey:4000
                  │
         ┌────────┴─────────┐
      HTTP API           Bot engine
      (Axum)           (Rust library)
                            │
               ┌────────────┴──────────────┐
           RandomBot   HeuristicBot   MinimaxBot
           AlfaBetaBot  MonteCarloBot
```
 
The service is both a binary (`gamey`) and a Rust library (`libgamey`). The library exposes the game engine, bots, and notation types. The binary starts the HTTP server.
 
---
 
## The Game of Y
 
Y is a two-player connection game played on a triangular board. The win condition is: **connect all three sides of the triangle** with a single connected group of your pieces.
 
The board is described using **YEN (Y English Notation)**, a compact string format where rows are separated by `/` and each cell is a character: `.` for empty, `B` for Player 0 (Blue), `R` for Player 1 (Red). Positions use barycentric coordinates `(x, y, z)`.
 
---
 
## Modules
 
| Module | Description |
| --- | --- |
| `core` | Board representation, coordinates, game logic, move validation |
| `bot` | All bot implementations and the `YBotRegistry` |
| `game_server` | Axum HTTP server, route handlers, shared state |
| `notation` | YEN parsing and serialization |
| `cli` | Interactive terminal game (Human vs Human / vs Bot) |
| `gamey_error` | Unified error type for the entire library |
 
---
 
## Available Bots
 
| Bot ID | Algorithm | Notes |
| --- | --- | --- |
| `random_bot` | Random selection | Picks any available cell at random |
| `heuristic_bot` | Greedy heuristic | Scores cells by center control, blocking, bridges |
| `minimax_bot` | Minimax | Classic tree search with configurable depth |
| `alfa_beta_bot` | Minimax + alpha-beta pruning | Adds transposition table and move ordering |
| `mote_carlo_bot` | Monte Carlo simulation | Runs random playouts; quality scales with simulation count |
 
The registry is populated at startup. All bots are available via API by their ID string above.
 
---
 
## HTTP API
 
All endpoints return JSON. Versioned routes require `v1` as the `{api_version}` path segment — any other value returns `400`.
 
### `GET /status`
 
Health check. Returns the string `"OK"`.
 
---
 
### `GET /metrics`
 
Prometheus metrics endpoint. Scraped by Prometheus every 15 seconds.
 
Metrics exposed:
 
| Metric | Type | Description |
| --- | --- | --- |
| `axum_http_requests_total` | Counter | Requests by method, path, status |
| `axum_http_requests_duration_seconds` | Histogram | Response times |
| `axum_http_requests_pending` | Gauge | In-flight requests |
 
---
 
### `POST /game/new`
 
Creates a new empty game and returns its state in YEN format.
 
**Request body**
```json
{ "size": 7 }
```
 
**Response — `200`**
```json
{
  "size": 7,
  "move_number": 0,
  "players": ["B", "R"],
  "layout": "../../../../../../../..."
}
```
 
---
 
### `POST /{api_version}/ybot/choose/{bot_id}`
 
Asks a bot to choose the next move given a game state. Used for the Hint system and direct bot queries.
 
**Request body** — a YEN object representing the current board state.
 
**Response — `200`**
```json
{
  "api_version": "v1",
  "bot_id": "alfa_beta_bot",
  "coords": { "x": 3, "y": 2, "z": 1 }
}
```
 
| Error condition | Status |
| --- | --- |
| Unsupported API version | `400` |
| Bot ID not found | `400` |
| Invalid YEN format | `400` |
| No valid moves available | `400` |
 
---
 
### `POST /{api_version}/game/pvb/{bot_id}`
 
Player vs Bot endpoint. Receives the human player's move (as `row` + `col` in the triangular layout), applies it, then computes and applies the bot's response. Returns the updated game state and win detection.
 
**Request body**
```json
{
  "yen": { "size": 7, "move_number": 4, "players": ["B","R"], "layout": "..." },
  "row": 2,
  "col": 3
}
```
 
**Response — `200`**
```json
{
  "yen": { "size": 7, "move_number": 6, "players": ["B","R"], "layout": "..." },
  "finished": false,
  "winner": null,
  "winning_edges": []
}
```
 
When the game ends:
```json
{
  "yen": { ... },
  "finished": true,
  "winner": "B",
  "winning_edges": [[[0,0],[1,0]], [[1,0],[2,0]], ...]
}
```
 
`winning_edges` is a list of adjacent cell pairs `[[r1,c1],[r2,c2]]` forming the winning connected path — used by the frontend to highlight the winning group.
 
| Error condition | Status |
| --- | --- |
| Game already finished | `400` |
| Invalid YEN | `400` |
| `row`/`col` out of bounds | `400` |
| Human move illegal (occupied cell etc.) | `400` |
| Bot not found | `400` |
 
---
 
## Win Detection
 
Win detection runs on the **YEN layout string** (not the internal game engine state) to stay aligned with how the frontend renders the board. It uses a BFS over the triangular adjacency graph to find a connected component of a player's pieces that simultaneously touches the **left edge**, **right edge**, and **bottom edge** of the triangle.
 
---
 
## Environment Variables
 
| Variable | Required | Default | Description |
| --- | --- | --- | --- |
| `PORT` | No | `4000` | Listening port (set via `--port` CLI flag in server mode) |
 
---
 
## Running Locally
 
```bash
cd gamey
 
# Run the HTTP server
cargo run -- --mode server --port 4000
 
# Play Human vs Human in the terminal
cargo run
 
# Play against the minimax bot
cargo run -- --mode computer --bot minimax_bot
 
# Run tests
cargo test
 
# Run benchmarks
cargo bench
```
 
---
 
## CLI Modes
 
The binary supports three modes via the `--mode` flag:
 
| Mode | Description |
| --- | --- |
| `human` (default) | Two players take turns at the same terminal |
| `computer` | Human plays against a bot (`--bot` selects which one) |
| `server` | Starts the HTTP API on the specified `--port` |
 
Default board size is **7** (configurable with `--size`).