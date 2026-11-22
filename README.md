# Door Race to 25

A browser-based, two-player probability game created for **MDM 4U0** featuring safe vs. risky choices, escalating door counts, score milestones, and built-in empirical data tracking.

## Objective
Be the first player to reach **25 points** to win immediately. Scores cannot drop below **0**.

## Turn Choices & Rules
- **Safe Move (`+1` point):** Gain 1 point with zero risk.
- **Door Move (`+3` or `-1` point):** Pick one of the available doors:
  - **Correct door:** Gain **+3 points**.
  - **Wrong door:** Lose **-1 point** (minimum score stays at **0**).
- **Escalating Door Counts (Based on Current Score):**
  - **0–9 points:** 3 doors (1/3 win chance per door)
  - **10–19 points:** 4 doors (1/4 win chance per door)
  - **20+ points:** 5 doors (1/5 win chance per door)
- **Milestone Events (`10`, `15`, and `20` points):** The first time a player reaches 10, 15, or 20 points during a game, a 50/50 event triggers:
  - **50% chance:** Double current points.
  - **50% chance:** Lose half current points (rounded down).

## Built-In Data & Simulation Tools
- **Empirical Stats Tracker:** Tracks completed games, wins per player, safe picks, door picks vs. correct door picks, and milestone triggers across matches.
- **Play Log:** Records each turn's outcome so players can review how scores changed.
- **500-Game Simulation:** Runs 500 simulated games automatically to generate extra empirical data for comparison against theoretical probability.

## How to Play
1. Open the live **GitHub Pages** link in any web browser (or open `index.html` locally in a browser).
2. Players take turns choosing **Safe (+1 pt)** or clicking one of the **Door** buttons.
3. Click **New Game** to start a fresh match while keeping cumulative stats, or **Reset Stats** to clear recorded counts.

## Project Files
- `index.html` — Complete game interface, styling, rules logic, empirical tracker, and simulation code.
- `README.md` — Project overview, rules, and usage instructions.