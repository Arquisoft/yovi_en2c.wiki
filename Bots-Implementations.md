
## 1. RandomBot (`random.rs`)

### Algoritmo
El algoritmo más simple posible: **elección aleatoria**. No hay estrategia ni evaluación.

### Flujo de ejecución
1. Obtener todas las celdas vacías del tablero.
2. Seleccionar una al azar.
3. Devolver sus coordenadas.

### Funciones principales
- **`choose_move`**: Función principal del bot. Llama a `available_cells()` para obtener las celdas libres y usa `rand::rng().choose()` para seleccionar una aleatoriamente.
- **`name`**: Devuelve el identificador del bot (`"random_bot"`).

----

## 2. HeuristicBot (`heuristic_bot.rs`)

### Algoritmo
**Evaluación greedy por heurísticas**. El bot asigna una puntuación a cada celda vacía basándose en múltiples criterios y elige la de mayor puntuación. No mira hacia el futuro, solo evalúa el beneficio inmediato.

### Flujo de ejecución
1. Obtener todas las celdas disponibles.
2. Para cada celda, calcular su puntuación llamando a `evaluate_cell`.
3. Seleccionar la celda con mayor puntuación.
4. Devolver sus coordenadas.

### Funciones principales de evaluación
- **`evaluate_cell`**: Función central que calcula la puntuación total de una celda sumando todas las heurísticas.
- **`calculate_center_balance_score`**: Puntúa la celda según su proximidad al centro del tablero. A más cerca del centro, más puntos.
- **`calculate_proximity_to_bot_cells`**: Suma puntos por cada celda del bot adyacente (distancia 1) o cercana (distancia 2) a la celda evaluada.
- **`calculate_blocking_score`**: Similar a la anterior, pero con las celdas del oponente. Sirve para valorar movimientos que bloquean al rival.
- **`calculate_edge_bonus`**: Da puntos si la celda toca uno o dos lados del tablero.
- **`calculate_side_connection_bonus`**: Bonificación especial por tocar lados, especialmente si ya tenemos celdas cerca.
- **`calculate_bridge_potential`**: Detecta patrones de "puente" (distancias específicas entre celdas) que pueden ser útiles para futuras conexiones.
- **`calculate_central_control`**: Otra métrica de control del centro, similar a `center_balance_score` pero con diferente fórmula.
- **`calculate_block_opponent_connection`**: Evalúa si la celda puede interrumpir una posible conexión del oponente hacia la victoria.
- **`calculate_winning_block_bonus`**: Da una puntuación muy alta si la celda completa una línea ganadora para el bot o bloquea la del oponente.
- **`check_winning_line`**: Verifica si un conjunto de celdas (las del bot más la candidata) forman una línea ganadora que toca los tres lados.

----

## 3. MinimaxBot (`minimax_bot.rs`)

### Algoritmo
**Minimax clásico**. El bot simula el juego hasta una profundidad determinada, asumiendo que el oponente siempre elegirá el movimiento que minimiza la puntuación del bot (y maximiza la suya). El bot elige el movimiento que maximiza su puntuación futura.

### Flujo de ejecución (en `choose_move`)
1. Obtener todas las celdas disponibles.
2. Para cada celda candidata:
   - Simular colocar una ficha del bot en esa celda.
   - Llamar a `minimax` sobre el nuevo tablero, con profundidad `max_depth - 1` y turno del humano (`is_bot_turn = false`).
   - Guardar la puntuación devuelta.
3. Elegir la celda con la puntuación más alta.

### Flujo de ejecución (en `minimax`)
1. **Condiciones de parada:**
   - Si `depth == 0`, evaluar el tablero con `evaluate_board` y devolver la puntuación.
   - Si el bot ha ganado, devolver `WIN_SCORE`.
   - Si el humano ha ganado, devolver `LOSE_SCORE`.
   - Si no hay movimientos, devolver 0 (empate).
2. **Turno del bot (maximizar):**
   - Para cada movimiento posible:
     - Simular el movimiento.
     - Llamar recursivamente a `minimax` con `depth-1` y turno del humano.
     - Quedarse con el valor máximo (`max_eval`).
3. **Turno del humano (minimizar):**
   - Para cada movimiento posible:
     - Simular el movimiento.
     - Llamar recursivamente a `minimax` con `depth-1` y turno del bot.
     - Quedarse con el valor mínimo (`min_eval`).
4. Devolver el valor calculado.

### Funciones principales
- **`minimax`**: Implementación recursiva del algoritmo. Alterna entre maximizar y minimizar según el turno.
- **`evaluate_board`**: Evalúa un tablero desde la perspectiva del bot. Considera:
  - Cuántos lados diferentes tocan las fichas del bot.
  - El tamaño del grupo conexo más grande.
  - El control del centro.
  - El bloqueo al oponente.
- **`find_largest_connected_group`**: Encuentra el grupo de fichas conectadas más grande para un jugador. Usa DFS (Depth-First Search) sobre las coordenadas.
- **`check_winner`**: Verifica si un jugador ha ganado comprobando si tiene fichas tocando los tres lados.

----

## 4. AlfaBetaBot (`alfa_beta_bot.rs`)

### Algoritmo
**Minimax con poda alfa-beta**. Es una optimización del Minimax que elimina ramas del árbol de juego que no pueden mejorar el resultado actual, ahorrando tiempo de cómputo. Además, incorpora una tabla de transposición para no reevaluar posiciones ya visitadas y ordena los movimientos para mejorar la poda.

### Flujo de ejecución (en `choose_move_internal`)
1. Obtener todas las celdas disponibles.
2. Ordenar los movimientos con `order_moves` (los más prometedores primero).
3. Para cada movimiento candidato (en orden):
   - Simular colocar una ficha del bot.
   - Llamar a `alphabeta` sobre el nuevo tablero, con profundidad `max_depth - 1`, alfa = `i32::MIN`, beta = `i32::MAX` y turno del humano (`is_bot_turn = false`).
   - Actualizar la mejor puntuación y el mejor movimiento.
4. Devolver el mejor movimiento.

### Flujo de ejecución (en `alphabeta`)
1. **Incrementar contador** de nodos evaluados.
2. **Consultar tabla de transposición**:
   - Calcular hash del tablero con `hash_board`.
   - Si existe una entrada con profundidad suficiente y el flag adecuado (`Exact`, `Lower` o `Upper`), devolver el score almacenado.
3. **Condiciones de parada:**
   - Si `depth == 0`, evaluar con `evaluate_board`.
   - Si el bot ha ganado, devolver `WIN_NOW`.
   - Si el humano ha ganado, devolver `-WIN_NOW`.
   - Si no hay movimientos, devolver 0.
4. **Ordenar movimientos** con `order_moves`.
5. **Turno del bot (maximizar):**
   - Inicializar `best_score` como `i32::MIN`.
   - Para cada movimiento en orden:
     - Simular el movimiento.
     - Llamar recursivamente a `alphabeta` con `depth-1`, alfa, beta y turno del humano.
     - Actualizar `best_score` y `alfa` (`alfa = alfa.max(eval)`).
     - **Poda alfa-beta**: Si `beta <= alfa`, romper el bucle (no explorar más movimientos).
6. **Turno del humano (minimizar):**
   - Inicializar `best_score` como `i32::MAX`.
   - Para cada movimiento en orden:
     - Simular el movimiento.
     - Llamar recursivamente a `alphabeta` con `depth-1`, alfa, beta y turno del bot.
     - Actualizar `best_score` y `beta` (`beta = beta.min(eval)`).
     - **Poda alfa-beta**: Si `beta <= alfa`, romper el bucle.
7. **Almacenar en tabla de transposición**:
   - Determinar el flag (`Exact`, `Lower`, `Upper`) comparando `best_score` con los alfa/beta originales.
   - Guardar entrada con `score`, `depth`, `flag`.
8. Devolver `best_score`.

### Funciones principales
- **`alphabeta`**: Implementación recursiva del algoritmo con poda.
- **`evaluate_board`**: Similar a la de `MinimaxBot` pero más compleja. Evalúa:
  - Victoria inmediata (devuelve `WIN_NOW` o `-WIN_NOW`).
  - Grupos conexos y su conexión a lados (`CONNECT_ONE_SIDE`, `CONNECT_TWO_SIDES`).
  - Patrones de puente (`bridge_patterns_score`).
  - Conexiones virtuales (`virtual_connections_score`).
  - Control del centro (`center_control_score`).
  - Movilidad (`mobility_score`).
  - Bloqueo al oponente (`blocking_score`).
  - Proximidad (`proximity_score`).
- **`order_moves`**: Ordena los movimientos para mejorar la poda. Da prioridad a:
  - Movimientos que dan la victoria inmediata.
  - Movimientos que bloquean la victoria del oponente.
  - Movimientos en lados o cerca del centro.
- **`hash_board`**: Genera un hash del estado del tablero (usando las celdas disponibles) para la tabla de transposición.
- **`check_winner`**: Verifica si un jugador ha ganado (similar a la de Minimax).
- **`find_all_connected_groups`**: Encuentra todos los grupos conexos de un conjunto de celdas.
- **`bridge_patterns_score`**: Detecta patrones específicos de distancia entre celdas que forman "puentes".
- **`virtual_connections_score`**: Puntúa las "conexiones virtuales" (celdas que no están ocupadas pero podrían ser importantes).
- **`get_virtual_neighbors`**: Calcula los vecinos virtuales de una celda (a distancia de salto).
- **`detect_winning_threat`**: Detecta si el oponente tiene una amenaza de victoria en su siguiente movimiento.