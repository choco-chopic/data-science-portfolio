# Data Science Portfolio

Academic Python exercises in algorithmic problem solving and exploratory data analysis.

## Projects

| Project | Description | Files |
| --- | --- | --- |
| Number guessing | Compare random guessing and binary-search strategies using a reproducible experiment | [project_0](project_0/) |
| Melbourne housing data | Explore a tabular real-estate dataset with pandas | [DSPR_python_10](DSPR_python_10/) |

The number-guessing exercise uses NumPy and a fixed random seed to estimate average attempts. Its binary-search implementation illustrates logarithmic search complexity; the current counter counts unsuccessful guesses, so its score should not be interpreted as the total number of comparisons.

## Getting started

```bash
git clone https://github.com/choco-chopic/data-science-portfolio.git
cd data-science-portfolio
python -m venv .venv
```

Activate the environment and install the minimal packages for the documented exercises:

```bash
python -m pip install numpy pandas jupyter
python -m jupyter notebook
```

Open `project_0/game.ipynb` or `DSPR_python_10/test.ipynb` from its respective directory. The housing CSV is included alongside the notebook.

To run the number-guessing baseline:

```bash
python project_0/game_v2.py
```

## Technology and scope

Python · NumPy · pandas · Jupyter

The repository also contains a larger experimental requirements file; its listed ML and CV dependencies do not by themselves establish implemented ML models. This repository documents the exercises currently present, rather than claiming trained models or production pipelines.

## Status

Educational portfolio. Notebooks and scripts were inspected, not executed during this documentation update.
