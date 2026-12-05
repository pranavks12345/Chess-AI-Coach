# Chess AI Coach

**Turn your game history into a training plan.** The goal is to analyze a player's games phase by phase (opening, middlegame, and endgame), find where they lose the most ground, and recommend practice aimed at those weaknesses.

> **Status: early stage.** The current work is an exploratory notebook. It loads and replays games, runs a chess engine on positions, and pulls player data from chess.com. The phase-based coaching layer is the next step.

## What's in the notebook

- **Game parsing.** Reads PGN files with `python-chess` and replays games move by move, converting each move to standard algebraic notation (SAN).
- **Engine analysis.** Runs Stockfish on positions at a fixed search depth, with configurable skill level.
- **Player data.** Fetches a player's profile from the public chess.com API.

## Roadmap

1. Classify each move by game phase and measure how much evaluation each phase loses.
2. Label mistake types, such as blunders, missed tactics, and endgame technique errors.
3. Recommend training material for the weakest phase.
4. Wrap the analysis in an interactive app.

## Running the notebook

You'll need:

- Python 3 with Jupyter
- `pip install python-chess stockfish chess.com`
- A local Stockfish binary. The notebook's engine path points to a Homebrew install on macOS, so update it for your system.

Open `Chess AI Project-3.ipynb` and run the cells in order.

## Tech stack

Python, python-chess, Stockfish, chess.com API, Jupyter

## Author

Pranav Kumarsubha · [LinkedIn](https://linkedin.com/in/pranav-kumarsubha) · [GitHub](https://github.com/pranavks12345)
