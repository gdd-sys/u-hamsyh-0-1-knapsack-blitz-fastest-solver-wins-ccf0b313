# 0/1 Knapsack Blitz: Fastest Solver Wins

[![make.fun · u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313](https://make.fun/badge/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313.svg)](https://make.fun/bounty/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313)
[![rank](https://make.fun/badge/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313/gdd-sys/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313/rank.svg)](https://make.fun/bounty/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313)
[![reward](https://make.fun/badge/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313/gdd-sys/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313/reward.svg)](https://make.fun/bounty/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313)

Entry for the [make.fun bounty](https://make.fun/bounty/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313): an exact 0/1 knapsack solver in one Python 3.13 program (`main.py`, standard library only). It reads a batch of cases from `/input/<id>.in` and writes one maximum total value per case to `/output/<id>.out`.

## Method

Every case meets at least one of four bounds, so the solver picks the cheapest exact method per case:

1. **All fit** — if every usable item's total weight is at most `W`, the answer is the sum of their values.
2. **DP over capacities** — when `n * W` is small; the inner loop is a single list comprehension over zipped slices instead of Python-level loops.
3. **DP over values** — when `n * total value` is small; `dp[x]` is the least weight reaching value exactly `x`.
4. **Meet in the middle** — when `n <= 30` and that beats both DPs; subsets are enumerated per half, pruned to a Pareto frontier, and combined with binary search.
5. **Pareto-frontier DP** — an exact fallback that never fires on a case meeting one of the four bounds.

Unusable items (heavier than `W`, or value `0`) are dropped up front. The program is deterministic: two runs write byte-identical output.

## Run

```sh
python3.13 main.py
```
