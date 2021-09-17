Search strategies that have no clue about how close a state is to the goals. 

Expanded state is a state that has had all of its actions looked at and the nodes resulting from those actions generated
Frontier states are the states that are the children of expanded states that have not been expanded themselves. 
Reached states is expanded + frontier. (any node that has had a state generated for it) 

# Breadth-first search

When a root node is expanded, all of the successors of the root node are expanded next and then their successors and so on. 

This is a systematic search strategy and so is complete.

Data structure - FIFO (first in first out) queue is better than the priority queue.

BFS always finds a solution in the minimal number of actions, because when it is generating nodes at depth d, it has already generated all the nodes at depth d-1 , so if one of them were a solution, it would have been found.

We can check whether or not a state is a goal as soon as it is generated. 

Have to search O(b^d) where b is the branching factor and d is the depth. All of the nodes will remain in memory. 

*The memory requirements are a bigger problem for breadth first search than the execution time.*

**Real life example**
Consider a problem with a branching factor b = 10. With the processing speed of 1 million nodes/second, and each node need 1 kbyte 

To go to a depth d = 10:
- Time: 10^10 nodes / 10^6 = 10^4 seconds
10^4/3600 - 2.77 hours ish

So it would take 3 hours just to go to a depth of 10. 

I wont do the calcs but to get to d=14 it would take the search 3.5 years. 

*In general, exponential complexity search problems cannot be solved by uninformed search for any but the smallest instances*

# Uniform-cost search = Dijkstra's algorithm

Well I did a lot of this last semester so it is good to know that this is what uniform cost search is. 

Its basically start somewhere, pop off the stack the neightbor that has the shortest total path to the current set of expanded nodes and then expand the neighbors of that and repeat. 

# Depth first search 

- not systematic so can be screwed in infinite search spaces (never reaches the bottom) 

Advantages


## Depth limited

## Iterative deepening search 

# Bidirectional Search



