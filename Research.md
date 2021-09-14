# Investigating Approaches to AI for Trust-Based, Multi-Agent Board Games with Imperfect Information with Don Eskridge's "The Resistance"

[Read it here](https://teaching.csse.uwa.edu.au/units/CITS3001/Resistance.pdf)

This paper was the recommended reading for the project. Its 91 pages!

This paper provides:
- an overview of the game 
- reasons why its mechanics are interesting
- a review of related games and AI techniques
- descriptive analysis of existing agent implementations
- original investigation into analysis of "suspicion inaccuracies" and opponent modelling techniques. 
- suggests directions for future research

## Resources
[Github](https://github.com/dtConfect/resistance)
[Discussion Forum](https://groups.google.com/forum/#!forum/resistance-ai)

## Introduction to the game
This will just have research into 5 player games (2 spies, 3 resistance).
Mission sizes are 2,3,2,3,3.
Five failed votes results in the games being lost. 

## Why are is it interesting?
There is a strong focus on the other players rather than the mechanics. The game requires logical deduction of players identities. There is no random elements like a card draw or dice roll but the actions of the other players create uncertainty. 

Observant resistance members improve their chances of victory by identifying their enemies. 

There is a disconnect from the actions that we know must have happened, and who took those actions. The person that played the fail card could be anyone one the mission team. 

In games like warewolf and mafia there are no teams so the treachery is almost completely unobserved so you just rely on social ques. 

Playing strength in one role gives no indication to playing strength in another role

### The depth of the game tree

number of phases in a game = (x+(2*v))* m

m - number of missions
v - number of attempts to pick a team
x - execution phase (always one per mission

I still dont properly understand this. 

I am up to page 10.










