# Week 0: Setting up

This week has no reinforcement learning in it. The point is to get your tools working and to make sure the Python in later weeks does not slow you down. If you are already comfortable with Python and NumPy, you can go through these notebooks quickly, but please do run them, since they also check that your setup works.

## What you will do
1. Set up a Python environment (instructions below).
2. Work through three short notebooks:

| Notebook | What it covers |
|---|---|
| `01_python_refresher.ipynb` | lists, dictionaries, tuples as keys, functions, randomness, a small class |
| `02_numpy.ipynb` | arrays, masks, `argmax` and ties, random generators, running averages, solving a linear system |
| `03_plotting_and_pandas.ipynb` | line plots, bar charts, heatmaps, log scales, DataFrames, and a small slot machine experiment |

Each notebook has short gaps marked `...  # TODO` or `raise NotImplementedError`. Fill them in. The `assert` cell after each exercise tells you whether your answer is right.

## Setup
You need Python 3.10 or newer.

```bash
cd Learning_Through_Rewards_WiDS_2026
python3 -m venv .venv
source .venv/bin/activate          # on Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```

## Useful links

### Beginner friendly (W3Schools)
Short, example-based tutorials. Good if you are new to a library or want a quick refresher.
- Python: https://www.w3schools.com/python/
- NumPy: https://www.w3schools.com/python/numpy/default.asp
- Pandas: https://www.w3schools.com/python/pandas/default.asp
- Matplotlib: https://www.w3schools.com/python/matplotlib_intro.asp

### Official documentation
More detailed. Use these when you want to understand exactly how a function works.
- Python tutorial: https://docs.python.org/3/tutorial/
- NumPy quickstart: https://numpy.org/doc/stable/user/quickstart.html
- NumPy user guide: https://numpy.org/doc/stable/user/index.html
- Matplotlib tutorials: https://matplotlib.org/stable/tutorials/index.html
- Pandas in 10 minutes: https://pandas.pydata.org/docs/user_guide/10min.html
- Pandas user guide: https://pandas.pydata.org/docs/user_guide/index.html
- Jupyter Notebook docs: https://docs.jupyter.org/en/latest/

When the three notebooks run cleanly, move on to `Week1/`.