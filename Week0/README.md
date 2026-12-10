# Week 0: Setting up

This week has no reinforcement learning in it. The point is to get your tools working and to make sure the Python in later weeks does not slow you down. If you are already comfortable with Python and NumPy, you can go through these notebooks quickly, but please do run them, since they also check that your setup works.

## What you will do
1. Set up Git and your own copy of this repository (instructions below).
2. Set up a Python environment.
3. Work through three short notebooks:

| Notebook | What it covers |
|---|---|
| `01_python_refresher.ipynb` | lists, dictionaries, tuples as keys, functions, randomness, a small class |
| `02_numpy.ipynb` | arrays, masks, `argmax` and ties, random generators, running averages, solving a linear system |
| `03_plotting_and_pandas.ipynb` | line plots, bar charts, heatmaps, log scales, DataFrames, and a small slot machine experiment |

Each notebook has short gaps marked `...  # TODO` or `raise NotImplementedError`. Fill them in. The `assert` cell after each exercise tells you whether your answer is right.

## Git and GitHub
You will submit your work through GitHub, so it is worth getting comfortable with the basics. If you have never used Git before tou can go through one of the tutorials below first.

### Your own copy of the repo
1. Click **Fork** at the top right of this repository's page. This makes your own copy on your GitHub account.
2. Clone your fork to your laptop:
   ```bash
   git clone https://github.com/<your-username>/Learning_Through_Rewards_WiDS_2026.git
   cd Learning_Through_Rewards_WiDS_2026
   ```
3. After you finish some work, save it to GitHub:
   ```bash
   git add .
   git commit -m "Finish Week 0 notebooks"
   git push
   ```
4. New weeks are added to the main repo every week. To get them, click **Sync fork** on your fork's GitHub page, then run `git pull` on your laptop.

### Git tutorials
- GitHub Skills, interactive courses by GitHub (start with "Introduction to GitHub"): https://skills.github.com
- W3Schools Git tutorial: https://www.w3schools.com/git/
- Learn Git Branching, a visual game for understanding commits and branches: https://learngitbranching.js.org
- GitHub Docs, getting started: https://docs.github.com/en/get-started
- Personal access tokens: https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens
- Pro Git, a free book (chapters 1 to 3 are enough): https://git-scm.com/book/en/v2

## Python setup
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

When the three notebooks run cleanly, you are ready for Week 1, which will be added to this repo next week.
