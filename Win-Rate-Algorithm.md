# Win Rate Algorithm

To calculate win rate, we simulate thousands of games and return the average win rate. No heuristics or game expertise is used.

A game simulation works as follows:

1. **Fix the deck order and outcome of every random event.** This means we know exactly which card each player will draw and discard during the game.

2. **Use brute force tree search to consider every possible outcome and return whether the player can win**. For example, if the enemy plays 'P', we consider every possible player response and enemy response to those player responses and so on.

  * Note: This gives the player an unfair advantage, as they have perfect knowledge. The algorithm knows exactly what cards will be drawn and which cards the enemy will play, and will always select the optimal move. Luckily, this problem is counter balanced by our next step.

3. **Track which moves are the best in a given situation, and prune the other options.** This is critical for the algorithm accuracy (and performance), as it stops the player from always playing with "perfect knowledge". For example, sometimes playing a move that draws you cards is best 

## Optimizations

### Hashing Game State

### Accuracy

Get result at any time