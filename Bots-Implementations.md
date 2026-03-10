----

## 1. RandomBot (`random.rs`)

### Algorithm
The simplest possible algorithm: **random choice**. There is no strategy or evaluation involved.

### Execution Flow
1. Get all empty cells from the board.
2. Select one at random.
3. Return its coordinates.

### Main Functions
- **`choose_move`**: Main bot function. Calls `available_cells()` to get free cells and uses `rand::rng().choose()` to select one randomly.
- **`name`**: Returns the bot identifier (`"random_bot"`).

----

## 2. HeuristicBot (`heuristic_bot.rs`)

### Algorithm
**Greedy evaluation by heuristics**. The bot assigns a score to each empty cell based on multiple criteria and chooses the highest-scoring one. It does not look ahead, only evaluates immediate benefit.

### Execution Flow
1. Get all available cells.
2. For each cell, calculate its score by calling `evaluate_cell`.
3. Select the cell with the highest score.
4. Return its coordinates.

### Main Evaluation Functions
- **`evaluate_cell`**: Core function that calculates the total score for a cell by summing all heuristics.
- **`calculate_center_balance_score`**: Scores the cell based on its proximity to the board's center. The closer to the center, the more points.
- **`calculate_proximity_to_bot_cells`**: Adds points for each bot cell adjacent (distance 1) or close (distance 2) to the evaluated cell.
- **`calculate_blocking_score`**: Similar to the previous one, but with opponent cells. Used to value moves that block the rival.
- **`calculate_edge_bonus`**: Gives points if the cell touches one or two sides of the board.
- **`calculate_side_connection_bonus`**: Special bonus for touching sides, especially if we already have nearby cells.
- **`calculate_bridge_potential`**: Detects "bridge" patterns (specific distances between cells) that may be useful for future connections.
- **`calculate_central_control`**: Another center control metric, similar to `center_balance_score` but with a different formula.
- **`calculate_block_opponent_connection`**: Evaluates if the cell can interrupt a possible opponent connection towards victory.
- **`calculate_winning_block_bonus`**: Gives a very high score if the cell completes a winning line for the bot or blocks the opponent's.
- **`check_winning_line`**: Checks if a set of cells (bot's cells plus the candidate) form a winning line touching all three sides.

----

## 3. MinimaxBot (`minimax_bot.rs`)

### Algorithm
**Classic Minimax**. The bot simulates the game up to a certain depth, assuming the opponent will always choose the move that minimizes the bot's score (and maximizes their own). The bot chooses the move that maximizes its future score.

### Execution Flow (in `choose_move`)
1. Get all available cells.
2. For each candidate cell:
   - Simulate placing a bot piece on that cell.
   - Call `minimax` on the new board, with depth `max_depth - 1` and human's turn (`is_bot_turn = false`).
   - Store the returned score.
3. Choose the cell with the highest score.

### Execution Flow (in `minimax`)
1. **Stopping conditions:**
   - If `depth == 0`, evaluate the board with `evaluate_board` and return the score.
   - If the bot has won, return `WIN_SCORE`.
   - If the human has won, return `LOSE_SCORE`.
   - If there are no moves, return 0 (draw).
2. **Bot's turn (maximize):**
   - For each possible move:
     - Simulate the move.
     - Recursively call `minimax` with `depth-1` and human's turn.
     - Keep the maximum value (`max_eval`).
3. **Human's turn (minimize):**
   - For each possible move:
     - Simulate the move.
     - Recursively call `minimax` with `depth-1` and bot's turn.
     - Keep the minimum value (`min_eval`).
4. Return the calculated value.

### Main Functions
- **`minimax`**: Recursive implementation of the algorithm. Alternates between maximizing and minimizing depending on the turn.
- **`evaluate_board`**: Evaluates a board from the bot's perspective. Considers:
  - How many different sides the bot's pieces touch.
  - The size of the largest connected group.
  - Center control.
  - Blocking the opponent.
- **`find_largest_connected_group`**: Finds the largest connected group of pieces for a player. Uses DFS (Depth-First Search) on the coordinates.
- **`check_winner`**: Checks if a player has won by verifying if they have pieces touching all three sides.

----

## 4. AlfaBetaBot (`alfa_beta_bot.rs`)

### Algorithm
**Minimax with alpha-beta pruning**. It's an optimization of Minimax that eliminates branches of the game tree that cannot improve the current result, saving computation time. It also incorporates a transposition table to avoid re-evaluating already visited positions and orders moves to improve pruning.

### Execution Flow (in `choose_move_internal`)
1. Get all available cells.
2. Order the moves with `order_moves` (most promising first).
3. For each candidate move (in order):
   - Simulate placing a bot piece.
   - Call `alphabeta` on the new board, with depth `max_depth - 1`, alpha = `i32::MIN`, beta = `i32::MAX` and human's turn (`is_bot_turn = false`).
   - Update the best score and best move.
4. Return the best move.

### Execution Flow (in `alphabeta`)
1. **Increment counter** of evaluated nodes.
2. **Consult transposition table**:
   - Calculate board hash with `hash_board`.
   - If an entry exists with sufficient depth and the appropriate flag (`Exact`, `Lower`, or `Upper`), return the stored score.
3. **Stopping conditions:**
   - If `depth == 0`, evaluate with `evaluate_board`.
   - If the bot has won, return `WIN_NOW`.
   - If the human has won, return `-WIN_NOW`.
   - If there are no moves, return 0.
4. **Order moves** with `order_moves`.
5. **Bot's turn (maximize):**
   - Initialize `best_score` as `i32::MIN`.
   - For each move in order:
     - Simulate the move.
     - Recursively call `alphabeta` with `depth-1`, alpha, beta and human's turn.
     - Update `best_score` and `alpha` (`alpha = alpha.max(eval)`).
     - **Alpha-beta pruning**: If `beta <= alpha`, break the loop (stop exploring more moves).
6. **Human's turn (minimize):**
   - Initialize `best_score` as `i32::MAX`.
   - For each move in order:
     - Simulate the move.
     - Recursively call `alphabeta` with `depth-1`, alpha, beta and bot's turn.
     - Update `best_score` and `beta` (`beta = beta.min(eval)`).
     - **Alpha-beta pruning**: If `beta <= alpha`, break the loop.
7. **Store in transposition table**:
   - Determine the flag (`Exact`, `Lower`, `Upper`) by comparing `best_score` with the original alpha/beta.
   - Save entry with `score`, `depth`, `flag`.
8. Return `best_score`.

### Main Functions
- **`alphabeta`**: Recursive implementation of the algorithm with pruning.
- **`evaluate_board`**: Similar to MinimaxBot's but more complex. Evaluates:
  - Immediate victory (returns `WIN_NOW` or `-WIN_NOW`).
  - Connected groups and their connection to sides (`CONNECT_ONE_SIDE`, `CONNECT_TWO_SIDES`).
  - Bridge patterns (`bridge_patterns_score`).
  - Virtual connections (`virtual_connections_score`).
  - Center control (`center_control_score`).
  - Mobility (`mobility_score`).
  - Opponent blocking (`blocking_score`).
  - Proximity (`proximity_score`).
- **`order_moves`**: Orders moves to improve pruning. Prioritizes:
  - Moves that give immediate victory.
  - Moves that block opponent's victory.
  - Moves on sides or near the center.
- **`hash_board`**: Generates a hash of the board state (using available cells) for the transposition table.
- **`check_winner`**: Checks if a player has won (similar to Minimax's).
- **`find_all_connected_groups`**: Finds all connected groups from a set of cells.
- **`bridge_patterns_score`**: Detects specific distance patterns between cells that form "bridges".
- **`virtual_connections_score`**: Scores "virtual connections" (cells that are not occupied but could be important).
- **`get_virtual_neighbors`**: Calculates the virtual neighbors of a cell (at jump distance).
- **`detect_winning_threat`**: Detects if the opponent has a winning threat on their next move.

----

## 5. MoteCarloBot (`mote_carlo_bot.rs`)

**Algorithm**
Monte Carlo simulation. The bot evaluates moves by running multiple random playouts (simulations) from the current board state. It selects the move with the highest win rate based on these simulations.

**Execution Flow (in `choose_move`)**
1. Get all available cells from the board.
2. For each candidate cell:
   - Simulate placing the bot's piece there.
   - Run a large number (`num_simulations`) of random playouts from this state.
   - In each playout, both players make random moves until the game ends.
   - Record how many times this candidate move led to a win.
3. Calculate the win rate for each candidate (wins / simulations).
4. Choose the cell with the highest win rate.
5. If multiple cells have the same rate, select one randomly.

**Main Functions**
- **`choose_move`**: Main bot function. Orchestrates the simulation process for each possible move.
- **`simulate_game`**: Runs a single random playout from a given board state. It alternates turns randomly until a winner is determined or the board is full (draw).
- **`get_available_cells`**: Utility to fetch all empty cells on the board.
- **`place_piece`**: Simulates placing a piece on the board for a player during a playout.
- **`check_winner`**: Determines if a player has won in the current playout state.

This bot's performance depends heavily on the number of simulations (`num_simulations`). More simulations generally lead to better decisions but require more processing time.