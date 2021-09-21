## Question from the sample test and 26 mins into Search Workshop

Four people come to a narrow bridge, that can only hold two people at a time. They have one torch and the torch has to be used when crossing the bridge. Annie can cross the bridge in 1 minute, Bill can cross the bridge in 2 minutes, Collin in 5 minutes, and Dave in 8 minutes. 

Very much like the missionaries and the cannible.

### Variation 1

When two people cross together, they must move at the slower person's pace. Can they all get across the bridge if the torch lasts only 15 minutes?

What is our search space?
- The configuration of the people on each side. 
- The amount of time it too to get there.
- The location of the torch. 

What is out state space?
- Denote B as the set of all people who on the wrong side of the bridge plus whether or not this side as the torch, and R as the set of people who are on the right side of the bridge and whether or not this side has the torch. 
- The initial state is when B={a,b,c,d,e,torch}, R={}
- The goal state is B = {} and R = {a,b,c,d,e,torch}

What is the neighbourhood relation? 
- The neighbourhood of states is defined by the possible actions from any given state. The allowed actions are to move 1 or 2 people, with the torch from one side of the bridge to the other. 

What search strategies should we use? 
1. Could use brute force and just go through every possibility (since the state space is small)
2. Bidirectional search (breadth first search from both ends).  
3. Uniform cost search ( this is good because the question is whether or not we can do it under 15 minutes). Con takes too much memory (queue)
4. Depth limited search, where you cut off the search as soon as you get above 15 mins. This is the best one because it is pretty. (stack)

5. A* search
- heuristic:
a. estimated time remaining that is yet to cross the bridge.
b. could remove the constraint that only two people can cross the bridge of the time, just have it so that you take the min of the people that are on one side. 


## Knights

In chess, a knight can move two squares forward, then one square across. It can jump other pieces, but not land on top of them. Given a large chess board, with pieces on the board, is it possible for the knight to reach a given square. 

What sort of search should we use?
- Bidirectional search because you know the start tile and the end tiles so you may as well work forwards and backwards at the same time. 

You could still use a Manhattan distance for the heuristic of an A*

## 12 "identical" balls and a scale

You are given 12 identical looking balls. One of them is fake (heavier or lighter), then the rest of the balls are exactly the same. You are provided with a simple mechanical balance and you are restricted to only 3 uses. 

How do we turn this into a search problem? 

What are our states? {12 balls of different colours -> 1,2,3,4,5,6,7,8,9,10,11,12}
We might have a set of possibly heavier balls: { 1,2,3,4 }
and a set of possible lighter balls {5,6,7,8} and a set of balls with same weight {9,10,11,12}.

At each point we are trying to maximise the amount of information we get each time. 

This is kind of getting into game playing terretory because we dont know what the information we will get from the scale. 

Representing it as uninformed:

State space: Set of same weight, set of possible heavier, set of possible lighter

Then you choose a weighing (action) and each weighing will have 3 outcomes... side A lighter, or side A heavier or both weigh the same and the unweighed group must have the fake. 

The heuristic could be the number of balls that we know the information about. 


















