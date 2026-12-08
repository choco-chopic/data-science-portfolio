# Number Guessing Strategies

A NumPy-based educational exercise comparing random guessing and binary search over integers from 1 to 100.

## Implementation

`game_v2.py` defines `random_predict`, `game_core_v3` and `score_game`. The scoring function generates 1,000 targets with a fixed seed and reports an integer mean. Binary search halves the candidate interval after each unsuccessful guess.

## Run

From the repository root, install NumPy and execute `python project_0/game_v2.py` for the random baseline. Open `game.ipynb` to explore the exercise interactively.

The binary-search counter excludes the final successful comparison, unlike the random baseline. Adjust the metric before making a direct quantitative comparison. No benchmark was rerun for this documentation update.
