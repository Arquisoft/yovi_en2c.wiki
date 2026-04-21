
 
Yovi currently supports one game mode: **Player vs Bot (PvB)**. The architecture is designed to add Player vs Player (PvP) in the future without changes to the backend services.
 
---
 
## Player vs Bot (PvB)
 
The player competes against a computer opponent. The player always moves first (Player 0, token `B`). The bot plays as Player 1 (token `R`).
 
### How a turn works
 
```
Player clicks a cell
        │
        ▼
webapp  →  POST /api/game/pvb/move  { yen, bot, row, col }
        │
        ▼
gateway →  POST /v1/game/pvb/{bot_id}  { yen, row, col }
        │
        ▼
gamey   →  1. Applies human move
           2. Checks if game over
           3. Asks bot for its move
           4. Applies bot move
           5. Checks if game over
        │
        ▼
gateway →  { ok, yen, finished, winner, winning_edges }
        │
        ▼
webapp  →  re-renders board from updated YEN
```
 
Both the human move and the bot response happen in a single HTTP round-trip. The frontend never calls the bot separately — the game engine handles the full turn atomically.
 
### Bot difficulty levels
 
The difficulty is selected by the player before starting a game. Each difficulty maps to a different bot in the game engine:
 
| Difficulty | Bot | Strategy |
| --- | --- | --- |
| Easy | `random_bot` | Picks any empty cell at random |
| Medium | `heuristic_bot` | Greedy scoring: center control, blocking, bridge patterns |
| Hard | `minimax_bot` | Minimax tree search |
| Expert | `alfa_beta_bot` | Minimax + alpha-beta pruning + transposition table |
| Monte Carlo Hard | `monte_carlo_hard` | Monte Carlo simulation (moderate number of playouts) |
| Monte Carlo Extreme | `monte_carlo_extreme` | Monte Carlo simulation (high number of playouts) |
 
### Win condition
 
A player wins by forming a single connected group of their pieces that simultaneously touches **all three sides** of the triangular board. The game engine detects this via BFS on the board layout.
 
When a winner is found, the response includes `winning_edges` — a list of adjacent cell pairs forming the winning path — which the frontend uses to highlight the winning group on the board.
 
### Game state format (YEN)
 
The board state is serialized as a **YEN (Y English Notation)** object, which is passed between the frontend and the game engine on every turn:
 
```json
{
  "size": 7,
  "move_number": 6,
  "players": ["B", "R"],
  "layout": "../../../B../...R../..BRB./......"
}
```
 
The `layout` field encodes the board row by row, separated by `/`. Each character represents one cell: `.` = empty, `B` = Player 0, `R` = Player 1.
 
---
 
## Hint system
 
At any point during their turn, the player can request a move suggestion by clicking the **💡 Hint** button. The hint always uses `alfa_beta_bot` regardless of the difficulty selected for the current game, to guarantee high-quality suggestions.
 
See the [Hint System](https://github.com/Arquisoft/yovi_en2c/wiki/Hint-System) page for the full flow and API details.
 
---
 
## Planned: Player vs Player (PvP)
 
PvP is not yet implemented. The data model already supports it: the `GameResult` schema has a `gameMode` field that accepts both `'pvb'` and `'pvp'`, and stats are already broken down by game mode in `/stats/:username`.
 
The main addition needed would be a real-time communication layer (e.g. WebSockets) between two browser clients, plus a matchmaking or room system. The game engine itself requires no changes — it already supports two human players via the CLI.