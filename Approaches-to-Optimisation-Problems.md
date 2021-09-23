Optimisation Problems are problems where we are trying to find solutions that perform well with respect to certain criteria. It does not have to be absolutely perfect solutions. It is using a certain criteria, find a solution and make it as good as possible.

For example, image that you are looking for a path from A to B through a complicated road network. There will be many different paths that get you from point A to B. All of these paths are **solutions*.

Some solutions get you from A to B quicker, safer, with less fuel etc (there are lots of different ways to define which path is better).

The optimisation problem would be find a path and make it as good as possible wrt. some criteria.

# Greedy Algorithms

Greedy algorithms build up the solution bit by bit by making the locally optimal choice. 

There are many different criteria that could be used to determine which path to take. (shortest path, least fuel, fastest etc)

## Problems
- Can lead you to make bad long term decisions for short term gains, and therefore does not guarantee finding a solution even if it exists. 
- Doesn't actually work for most problems. 

## Advantages

- Usually quite fast because they are simple.
- They are typically dominated by sorting O(nlogn)
- Matroids is a theorem that identifies which set of problems greedy algorithms work for (shortest path, min spanning tree and activity selection)

# Dynamic Programming

There are two essential features that let us know that dynamic programming can be applied: 
1. recursive sub-structure
2. overlapping sub-problems

*memorisation* - when we evaluate an application, remember the result so that we don't have to evaluate it again. 

One way to apply memorisation would be to maintain a table of applications that have been evaluated. For every new application, we check first to see if we have it in the table. Else we have to calculate it and store the result.

Dynamic programming applies this principle in a cleverer way, if we know what applications have to evaluated then we can order them in such a way that repetition is avoided and no checking is required. 

Fibonacci example

**Recursive**
fib(k) = fib(k-1) + fib(k-2) if k>1, else =1 if k <=1.

**Dynamic Programming**
fib(k) = d_fib(k,1,1)

def d_fib(k,x,y)
if k=0 return 1
else return d_fib(k-1, y, x+y)

Another way to do it would be go set up a table and compute all of the values in the table in such a way that the newly calculated values only depend on other previously already calculated values in the table. 

This is what they do with the lowest common sub-sequence and 0-1 knapsack problem in the lectures.

Why was the dynamic solution to the 01 knapsack problem not polynomial time? Is it not an NP-hard problem? 
Is the complexity polynomial? 

With big O what is n? (the size of the input) What is w? (the maximum weight) What is the size of w as an input? log(w).. The table grows exponentially as w grows.

# Approximation algorithms

Approximation algorithm is an algorithm that produces solutions to NP-hard problems (with no guarantee that the solutions are optimal).

## Performance
The performance of approx. alg. A on a given problem instane I is described by:

- A(I)/OPT(I) where OPT is the optimal solution (or some known bound for the solution)

Approximation algorithms focus on returning good solutions but not necessarily the best ones.

## Solving TSP

#### Greedy Approach 

This is building up a single solution form the problem space. 

Nearest Neighbour
1. Start at some random city
2. Always visit the next closest unvisited city

#### Minimum Spanning Tree TSP

Looking through the problem states

1. Calculate the minimum spanning tree of the graph
2. Take shortcuts to make the cycle

This is actually pretty good. 

#### Insertion algorithms for TSP

These are also looking through the problem space. 

Maintain a cycle through a subset of vertices, and insert new vertices into this cycle. (This kind of seems like Kruskal's alg.)

Define an insertion method M that inserts one vertex into a closed tour C. M must select an unused vertex x, then insert c into C at its best position.

There are different ways of determining the best insertions:
- nearest insertion: choose the x closest to C
- farthest insertion: choose the x furthest from C
- random insertions: choose x randomly

There is another way called cheapest insertion which looks at all of the possible x's, searches for each of their position, and then picks the x and location of the insertion to minimise the total length of the cycle. 


# Iterative improvement
- create a feasible solution (quickly) 
- modify it slightly and repeatedly to improve it

Iterative improvement needs: 
1. A rule for changing one feasible solution to another (a rule for finding the neighbours of the solution in the solution state space)
2. A schedule for deciding which changes to make (ie which neighbour to go to) 

We can think about the solution state space as a state space graph with neighbours defined by 2. For TSP we can think of the vertices as feasible tours for the problem instance. Each vertex is connected iff they can be obtained by applying rule 2. ( the neighbourhood relation).

## Gradient-based Search

Gradient-based search algorithms take known solutions and try to improve them. (slow but can be useful coz they work in tough situations).
These are versions of iterative improvement.


### Hill Climbing
- Calculate the neighbours to T and then move to the first one with a lower cost than T.
- Process terminates when it is at a T that has no neighbours of lower cost. (if we use the 2 opt neighbour relation from before then this point is 2-optimal)

### Greedy iterative improvement
- Instead of just going to the first neightbour that has a lower cost then the current solution, look at all neighbours and go to the best of those.

The above two search strategies will run into local optimum which are states that have a lower cost than its neighbours, but this does not mean its at the global optimum.

There are many techniques that try to avoid local optima

Do these techniques keep track of the best visited solution so far?

### Simulated annealing

Builds on  hill climbing
1. randomly generate a neighbour of T called T'
2. if the cost(T') <= cost(T) accept it and move there.
   else if the cost(T]) > cost(T) accept it p% of the time.

This means that some of the time you will do backwards moves and hopefully let you avoid getting stuck in local optima. Its much more random though. 

You must make it so that p gradually decreases as time goes on so that you do gradually approach some max. 

### Tabu (Taboo) search 

Builds on greedy iterative improvement.
Maintain a tabu list of the h last vertices that have been visited, and at each iteration: 
1. Select the best possible neighbour of T.
2. If that neighbour is not on the tabu list then go there and update the list. (you are allowed to take backwards steps) 

Good because it frees the search into other parts of the search space. 

HOWEVER its is expensive and tricky to implement. h is highly problem specific.

### Genetic Algorithms

GAs maintain a population of solutions that are distributed across the search space, (so that a local optima cannot trap them all)
At each generation (iteration) the population size of n is used to create n new solutions and the best n of these survives into the next generation.














