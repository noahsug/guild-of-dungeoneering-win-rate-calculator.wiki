To calculate win rate, we simulate thousands of games and return the average win rate. The algorithm runs iteratively and can return a result at any time. No heuristics or expert game knowledge is used.

Each game simulation works as follows:

1. **Fix deck order and outcome of every random event.** Meaning we know exactly which cards will be drawn and discarded during the game.

  * Predetermining every random outcome allows the simulation massively reduces the branching factor. Without it, the algorithm would takes hours to complete, rather than seconds.

2. **Brute force tree search every possible outcome to determine whether the player can win**. This is done by doing a depth first search, branching at each possible player move.

  * This gives the player algorithm an unfair advantage, as it has perfect knowledge of what cards will be drawn and played. To counter balance this issue, we go to our next step.

3. **Select the best move in a given situation, and stop considering the other moves.** A move is selected as the best after it results in a win for the player X number of times (depending on game complexity).
  
  * This is critical for accuracy (and performance), as it stops the player algorithm from always playing with perfect knowledge. Over time, more "best moves" are selected and the win rate drops until around ±5% of the actual value.

4. **Record the result, randomize deck order and random outcomes, and repeat.** A simple moving average is used to store the best estimate of the result at any given time.

### Optimizations

**Cache game state.** Ensures we don't reanalyze the same situation twice. See [hasher.js](/noahsug/guild-of-dungeoneering-win-rate-calculator/blob/master/src/lib/solver/hasher.js).

**Prune terrible moves.** A move is pruned after resulting in a player loss X times in a row (depending on game complexity).
