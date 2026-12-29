# Flip 7 Tracker and Draw/Stay Calculator

A terminal companion for the physical Flip 7 card game, including the Deluxe
edition. You enter cards as they are flipped. It tracks the whole game and
advises you whether to hit or stay. It is not a digital version of the game.

This is an unofficial fan project, not affiliated with the publisher.

## Features
- 3 to 18 players, with automatic busts, scoring and running totals
- Freeze, Flip Three, Second Chance, modifiers and the Flip 7 bonus
- Deck tracking across rounds, including reshuffles
- Advice based on your estimated chance of reaching 200 and winning
- Optional expected-points advice
- Bust chance, undo and autosave

## Requirements
Python 3 (tested on 3.12). No external packages.

## Usage
    python3 flip7.py            # play, with win-chance advice
    python3 flip7.py --points   # play, with expected-points advice
    python3 flip7.py --test     # run the tests

Setup asks for the number of players, their names in clockwise order, your
seat and the first dealer. If a saved game exists, you can resume it.

| Input | Meaning |
|---|---|
| `0` to `12` | Number card |
| `+2` `+4` `+6` `+8` `+10` `x2` | Modifier card |
| `freeze`, `flip3`, `sc` | Action card |
| `h`, `s` | Hit or stay |
| `u` | Undo the last answer |
| `q` | Quit (progress is saved) |

When asked to choose a player, enter their seat number.

## How the advice works
On your hit-or-stay turns, the program compares staying with hitting and then
making the best choice after each further card. On forced draws (the deal and
Flip Three) there is no choice; during Flip Three it shows your outlook.

- **Default:** estimated chance of winning the game.
- **`--points`:** expected score for the current round.

If there are too many possibilities to search them all, it uses a Monte Carlo
simulation and labels the result. Advice can take around 10 seconds.

## Assumptions and limitations
**Opponents (win-chance mode)**
- They stay once their round score reaches 25, even if they are behind.
- Future rounds, including yours, follow the same strategy with a fresh deck.
- Strategic use of action cards is not modelled.

**Your turn (both modes)**
- Opponents do not draw between your cards, target you or end the round.
  Advice is recalculated on each of your turns.
- When others are active, you give your Freeze and Flip Three cards away.
  The program does not advise which player to target.

**Accuracy**
- "Exact" refers to the search of your own draws. Win percentages are always
  model estimates.
- Monte Carlo results use a simpler playing strategy and can vary between runs.
  Treat close calls with caution.

**Rule interpretations**
- Dealing starts with the player to the dealer's left.
- A tie for the lead at 200 or more plays another round.
- If you are alone and reveal both a Freeze and a Flip Three during a Flip
  Three, the calculator assumes you resolve the Freeze first.

**Input**
- Enter every revealed card correctly. A wrong card affects the deck count and
  the advice until you undo it.

## Privacy
The save file, `flip7_save.json`, is stored next to the program and contains
player names. Do not commit it to a public repository.
