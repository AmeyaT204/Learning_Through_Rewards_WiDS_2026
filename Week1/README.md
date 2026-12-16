# Week 1: Multi-armed bandits

## The idea
A bandit problem is the simplest setting where an agent has to learn from trial and error. There is no "state" yet, just a set of actions (the arms), each with an unknown average reward. The agent must try arms to learn about them, but every pull spent on a bad arm is reward lost. This week you will see several ways to handle that trade-off and measure how well each one works.

## What you will learn
- How to keep a running estimate of each arm's value without storing every reward.
- Greedy and epsilon-greedy action selection, and why pure greed often fails.
- Two more ways to explore: decaying epsilon and optimistic initial values.
- Why a constant step size is better when the world changes over time.
- (Optional) Upper Confidence Bound (UCB) action selection.
- How to run a fair experiment: average over many runs and fix the random seeds.

## Reading
**Required**
- **Sutton and Barto**, Chapter 2, Sections 2.1 to 2.7 (pages 25 to 37), and the Summary in Section 2.10.
  - 2.1 to 2.3: the problem and the 10-armed testbed.
  - 2.4: the incremental update you implement in Part 1.
  - 2.5: constant step sizes (Task D).
  - 2.6: optimistic initial values (Task C).
  - 2.7: UCB (optional Task E).
- **Grokking Deep RL**, Chapter 4, "Balancing the gathering and use of information" (pages 97 to 130). It covers the same ideas with more code and introduces decaying epsilon (Task B).

**Optional**
- Sutton and Barto, Section 2.8 (Gradient bandit algorithms, page 37).
- Szepesvari, *Algorithms for Reinforcement Learning*, Section 4.2.1 (Online learning in bandits), for a more mathematical view.

## Files
| File | What it is |
|---|---|
| `slot_machines.py` | The bandit environment. Read it, do not change it. |
| `week1_bandits.ipynb` | The assignment. |

## Tasks at a glance
| Part | What you do | Difficulty |
|---|---|---|
| 1 | Incremental average | one line |
| 2 to 4 | Greedy, epsilon-greedy and the update rule | a few lines each |
| 6A | Greedy vs epsilon-greedy (Figure 2.2) | short experiment |
| 6B | Decaying epsilon | short experiment |
| 6C | Optimistic initial values (Figure 2.3) | short experiment + explanation |
| 6D | Non-stationary arms (Exercise 2.5) | short experiment + explanation |
| 6E | UCB (Figure 2.4), optional | write the rule + experiment |

## Deliverable
Your completed `week1_bandits.ipynb`, with all plots showing.
