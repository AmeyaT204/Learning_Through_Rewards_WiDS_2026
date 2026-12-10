# Learning Through Rewards: An Introduction to Reinforcement Learning

*Winter in Data Science (WiDS), IIT Bombay*

How does a program learn to play a game, control a robot, or decide which ad to show, when nobody tells it the right answer and all it gets is a reward now and then? That is the question of **reinforcement learning (RL)**. In this course you will build the core ideas of RL from scratch, in plain Python and NumPy, and use them to solve a real puzzle at the end.

No prior RL knowledge is needed. You should be comfortable with basic Python and with probability at the level of expected values.

## Books
We follow two books, and each week's README tells you exactly which sections to read.

- **Sutton and Barto**, *Reinforcement Learning: An Introduction* (2nd edition). The standard textbook. Clear, careful, and the source of most of our examples.
- **Miguel Morales**, *Grokking Deep Reinforcement Learning*. More informal and code-oriented. Good for a second explanation of the same idea.
- **Csaba Szepesvari**, *Algorithms for Reinforcement Learning*. Short and mathematical. Optional, for those who want the theory.

See [`Resources/`](Resources/) for where to get them.

## Getting started
```bash
git clone <this repository>
cd Learning_Through_Rewards_WiDS_2026
python3 -m venv .venv
source .venv/bin/activate          # on Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```
Then open `Week0/README.md` and follow along.

## How the notebooks work
- Gaps you need to fill look like `...  # TODO` or `raise NotImplementedError`.
- Most exercises are followed by a cell of `assert` statements. If it runs without an error, you are very likely on the right track.
- Experiment cells are left empty for you to write. Every plot should have axis labels, a title and a legend.
- Some questions ask you to explain a result in a few lines. These matter as much as the code: being able to say *why* something happens is the point of the course.

## Submitting your work
1. Fork this repository (or make your own copy).
2. Work in the notebooks for each week and push your progress regularly.
3. Share your repository link with your mentor at the end of each week.


Have fun, and ask questions early.
