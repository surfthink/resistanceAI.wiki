LP is a general approach for formulating constrained optimisation problems, and there are many industrial strength LP solvers available

These are for solving simple state problems. 

The job is the find real numbers that maximise the sum of ci xi from 1 to n such that the sum of aixi is less than bm

Its basically the fractional knapsack problem. 

If there were a bunch more constraints it would still be a linear programming problem. Mathematically it is nice to solve. These problems give us a simplex. These algorithms are able to be computed relatively simply in practice. If you can reduce a problem down to this form then there are some nice algorithms to deal with it. 

- simplex algorithm (which are polynomial)

# Integer Linear Programming
- much harder. We have to pick a single int as the answer. 
- these are quite common in industry. There are lots of big tools for using these things. CSIRO will have a whole bunch of different variables, and throw all these problems into the mixed integer linear programmer for weeks and eventually it will spit out an answer. 