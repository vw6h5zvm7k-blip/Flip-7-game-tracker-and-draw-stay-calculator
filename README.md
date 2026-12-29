**Overview**

This program produces the optimal guessing strategy for a player in the Game of Flip 7. 

The program has two halves: a tracker that follows the physical game, and a decision engine that works out your advice.

**The tracker**

It keeps count of the draw pile and discards, plus each player's cards, status and total score.
Each round it deals one card to everyone, then goes around asking hit or stay until everyone is out or someone gets Flip 7.
When you enter a card, it applies the rule (bust, Second Chance, Freeze, Flip Three), then removes that card from the deck.

**The engine**

It compares your score if you stay with your average score if you hit.
To value a hit, it tries every possible next card, weighted by how many copies remain. After each one it asks the same question again (stay or keep going?) and assumes you pick the better option.
It remembers positions it has already solved, so it doesn't redo them.
If there are more than 300,000 positions, it plays 5,000 random turns instead and labels the answer as an estimate.

**Undo and save**

The program saves every answer you type, not the game itself. To resume, it silently replays those answers to rebuild the game. To undo, it drops the last one and replays the rest.

**Tests**

Running it with --test checks the main rules and calculations against known situations.

In the code, Game is the tracker, advise is the engine's entry point, and solve and draw_value do the stay-or-hit search by calling each other.
