
The hint system allows the player to request a move suggestion during their turn. The suggestion is calculated by **alfa_beta_bot**, regardless of the difficulty selected for the game.
 
---
 
## General Flow
 
```
User clicks "💡 Hint"
        │
        ▼
webapp  →  POST /api/hint  { yen }
        │
        ▼
gateway →  POST /v1/ybot/choose/alfa_beta_bot  { yen }
        │
        ▼
gamey   →  calculates the best move and returns barycentric coordinates { x, y, z }
        │
        ▼
gateway →  { ok: true, coords: { x, y, z } }
        │
        ▼
webapp  →  converts coords to (row, column) and highlights the cell in amber
```
 
---
 
## Frontend Behaviour
 
- The **💡 Hint** button is only visible when it is the player's turn (board loaded, game active, no pending bot response).
- When clicked, the button is disabled while waiting for the response.
- The suggested cell is highlighted in **pulsing amber** for **2.5 seconds**.
- The highlight disappears automatically or as soon as the player makes a move.
- When starting a new game, the hint state is cleared.
- If the request fails, the error message is displayed on screen and the button is re-enabled.
---
 
## API
 
### `POST /hint`
 
**Gateway** — no authentication required.
 
**Request**
```json
{ "yen": { ... } }
```
 
The `bot_id` field is ignored even if sent. The gateway always uses `alfa_beta_bot`.
 
**Response (success)**
```json
{ "ok": true, "coords": { "x": 3, "y": 2, "z": 1 } }
```
 
**Response (error)**
```json
{ "ok": false, "error": "error description" }
```
 
| Code | Cause |
|------|-------|
| 400  | YEN missing from request body |
| 502  | Game engine is unavailable |
| 5xx  | Error propagated from gamey |
 
---
 
## Design Decisions
 
| Decision | Reason |
|----------|--------|
| Always `alfa_beta_bot` for hints | Provides high-quality suggestions regardless of the chosen difficulty |
| `bot_id` is not sent from the frontend | The hint bot is a server-side decision, not a client-side one |
| 2.5 s highlight with auto-clear | Long enough for the player to see it without blocking the game |
| Hint cleared on move | Avoids confusion if the suggested cell is no longer valid after the bot's move |