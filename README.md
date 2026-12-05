# 2-Player Door Race to 20

A browser-based two-player probability game built for **MDM 4U0** featuring safe moves, dynamic door counts, limited bonus power-ups, empirical tracking, and a 50-game simulation.

## Objective
Be the first player to reach **20 points** to win immediately. Scores cannot drop below **0**.

## Turn Choices & Rules
- **Safe (+1 pt):** Always adds **+1 point** with no risk.
- **Doors (+3 or -1 pt):** Pick one of the available doors:
  - **Under 10 points:** **2 doors** available (**50%** chance to win per door).
  - **10 or more points:** **3 doors** available (**33.3%** chance to win per door). If a player's score drops back below **10**, they return to **2 doors**.
  - **Correct door:** Gain **+3 points**.
  - **Wrong door:** Lose **-1 point** (score cannot go below **0**).
- **Bonus Power-Up (2 to 5 pts):** Each player can use this **twice per match**. Picking it rolls a random number from **2 to 5** and adds that many points to the player's score.

## Simulation & Tracking
- **Empirical Stats Table:** Tracks games played, Player 1 vs. Player 2 wins, Safe moves used, door tries vs. door hits, and Bonus Power-Ups used.
- **Play Log:** Shows each turn's choice, roll/door result, and updated score.
- **Run 50 Sim Games:** Runs 50 automated test games and adds the results to the empirical stats table.
- **Reset Everything:** Resets scores, turns, bonus counts, game state, play log, and empirical stats back to zero.

## How to Play
1. Open the live **GitHub Pages** link in a browser (or open `index.html` locally).
2. Player 1 and Player 2 take turns choosing **Safe (+1 pt)**, a **Door** button, or **Bonus Power-Up**.
3. Click **Run 50 Sim Games** to gather quick simulation data or **Reset Everything** to start fresh and clear stats.

## Files
- `index.html` — Complete game layout, styling, rules logic, 50-game simulator, and reset/stats code.
- `README.md` — Rules overview, simulation details, and play instructions.
