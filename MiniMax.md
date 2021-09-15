
A way to explicitly model the adversarial agents with the techniques of adversarial game-tree search. 

Pruning - ignore portions of the search tree that make no difference to the optimal move. 

Options:
- use a heuristic for each state
- play out the game from the state and average the results.. (this is kind of like what happens with a Monte Carlo Search Tree)

Most games played by AI are perfect information zero sum games. There is no win-win outcome. 

Zero sum game has two players: **MAX and MIN**

MIN wants the minimum minimax value, and MAX wants the maximum minimax value. (since the minimax value is already the max possible utility of that state assuming that MIN plays optimally. )

MAX moves first, then the players take turns. Points awarded to winner.
MAX wants to find the series of actions that lead him to win. MIN wants to stop this. 
MAX must have a conditional plan and know how to respond to MIN's possible move.

For just win or lose games you could use AND-OR search, but for any games with a range of utility outcomes then we need to use minimax search.

**ply** - one move by one player, bringing us one level deeper in the game tree.

**minimax value** - is the utility for MAX of being in that state, assuming that both players play optimally from there to the end of the game. 

Terminal nodes at the bottom level get their utility from the games utility function. 

## Minimax algorithm

Its basically a complete depth-first search of the game tree. If the max depth of the tree is m and b legal moves are at each point then
- the time complexity is O(b^m)
- space complexity is O(bm)

Minimax is impractical for complex games, but provides a basis for more practical algorithms.




 

 


