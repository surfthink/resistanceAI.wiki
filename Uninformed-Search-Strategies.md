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

Always expands the deepest node in the frontier first. 

- not systematic so can be screwed in infinite search spaces (never reaches the bottom)
- it will waste time on nodes its already seen before.  

Advantages
- good for problems where a tree-like search is feasible, DFS has much smaller memory needs. This is because we dont keep a table of all the reached nodes, and the frontier is small. 


## Depth limited

Used to stop the depth-first search from wandering down an infinite path. We supply a depth l and treat all nodes at depth l as if they dont have any successors. Time complexity is O(b^l) and space is O(bl)

If we make a poor choice of l then the algorithm will fail to reach the solution, making it incomplete again. 

Sometimes you can use information from the question to pick l. For example if the diameter of a graph of cities (the longest distance from one part of the graph to another part) is 9 then the max depth to look for the shortest path from city a to city b is 9.



## Iterative deepening search 

Just repeated depth limited searches where l is increased if the depth limited search with depth l finds nothing. 

In general iterative deepening is the preferred uninformed search method when the search state is larger than can fit in memory and the depth of the solution is not known. 

# Bidirectional Search

So far we have started at an initial state and can reach any one of multiple possible goal states. 

We could do a bidirectional search instead... start at the inital and work forwards but also at the goal state(s) and work backwards and hope that the two searches meet each other. 

The motivation is b^d/2 + b^d/2 is much less than b^d.

Need to keep track of at least two frontiers and two tables of reached states, and need to be able to reason backwards. 



