# Pig Dice Game

A command-line implementation of the classic dice game Pig, supporting two to four players. On each turn, players choose to keep rolling and accumulate points or hold and bank their score — but rolling a 1 wipes out everything earned that turn. First to 50 wins.

---

## Features

- **Multiplayer Support:** Accepts two to four players, with each taking turns in sequence until a winner is declared.
- **Press-Your-Luck Mechanic:** Players decide each roll whether to keep going or hold — building tension with every dice throw.
- **Roll of 1 Penalty:** Rolling a 1 immediately ends the current turn and wipes out all points accumulated that round, adding genuine risk to every decision.
- **Running Score Display:** Shows each player's current turn score after every roll and their total score at the start and end of their turn.
- **Win Condition:** The game ends as soon as any player's total score reaches or exceeds 50, and the winner is announced immediately.
- **Input Validation:** Rejects non-numeric and out-of-range player counts, re-prompting until a valid number between 2 and 4 is entered.

---

## Tech Stack

- **Python 3:** Core language powering all game logic, input handling, and output formatting.
  - **`random` module:** Used to simulate a six-sided dice roll via `random.randint()` on each turn.
  - **List Comprehension:** `player_scores` is initialised as a zero-filled list using a compact one-liner, scaled to the number of players.
  - **`max()`:** Checks the highest score each round to determine when the win condition has been met, and identifies the winning player's score.
  - **`.index()`:** Locates the winning player's position in the scores list to announce them by name.
  - **Nested `while` Loops:** The outer loop runs the game until a winner is found; the inner loop manages each player's individual turn.

---

## How to Use

1. **Run the Script:** Execute the file from your terminal with `python pig.py`.
2. **Set Player Count:** Enter the number of players (2 to 4) when prompted.
3. **Take Your Turn:** On your turn, press `y` to roll the dice or any other key to hold and bank your current score.
4. **Avoid the 1:** If you roll a 1, your turn ends and you score nothing for that round.
5. **Race to 50:** Keep accumulating points across turns — the first player to reach 50 wins.

---

## Future Improvements

- **Custom Win Score:** Let players set their own target score before the game begins instead of the fixed 50.
- **Named Players:** Allow players to enter their names at the start so the game uses them throughout instead of numbered labels.
- **Turn History:** Display a summary of each player's score progression at the end of the game.
- **Computer Opponent:** Add an AI player with a simple hold strategy so the game can be played solo.
- **Rematch Option:** Prompt players to play again after the winner is announced without restarting the program.

---

## 👤 About

This project was developed as a Python exercise to demonstrate game loop design, multi-player state management, and risk-based decision mechanics. It prioritizes **interactive flow and player engagement** — showing how a classic game can be faithfully recreated with clean, straightforward logic.
