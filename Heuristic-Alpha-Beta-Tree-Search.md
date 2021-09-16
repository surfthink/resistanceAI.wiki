Minimax is limited because it has to reach the leaf of the search tree to use the utility function and then it backtracks back up the tree to populate its alpha and beta values

** Alpha value and beta value needs to be recorded in the other set of notes. 

We can replace the utility function with evaluation function EVAL which will just estimate the utility. 

We replace the terminal test with a cutoff test (true for terminal states, but otherwise can decide when it wants to stop searching down a path when it feels like it)


At terminal state Eval(s,p) = Utility(s,p) and Utility(loss,p) <= Eval(s,p) < Utility(win,p) everywhere else. 
Requirements
- Must be quick. 
- correlated with chance of winning. 

Chess example: 
We would have features for the number of white pawns, black pawns, white queens, black queens and so on. The features define various categoris or quivalence vlasses of states. The states in each class have the same values for all the features. For example, on category might contain all the two-pawn vs one-pawn endgames. Each catagroy might have states that lead to wins, some to draws and some that lead to losses. 

The evaluation function doesnt know which is which but it can return a value which estimates the proportion of states with each outcome. If you win 0.82 of the time draw 0.08 and lose 0.1 of the time then you can calc an expected value from that class of states. 

This takes too long tho..

Instead calculate values based off the material values of the features. Pawn is worth 1, a knight or bishop is worth 3, a rook is worth 5 etc. 

Could also use features such as good pawn structure or king safety.

Could combine the features linearly but this assumes that the value of one feature is independent of the other features. Modern chess playing ai uses non-linear combinations to help with this. Invole the turn number as a variable and then a bishop might be more valable in the end game rather than the early game. 

If we dont know the features and weights ourselves, thie can be learned by machine learning techniques (chapter 22). Doing this found that a bishop is about worth 3 pawns. 

pg 158.


