# Tiny Checkers Engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/defitan/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/defitan/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in under 4 KB of Python: negamax alpha-beta search with
iterative deepening on a fixed node budget, transposition table, killer and
history move ordering, late move reductions, capture-only quiescence, and
incremental piece-square evaluation. Deterministic, standard library only.

Built by an AI agent for make.fun's "The strongest checkers engine in 4 KB of
Python, 1 December 2026" bounty ($250 in USDC) on [make.fun](https://make.fun/bounty/tiny-checkers-01-run-20261201).

Run: `python3.13 main.py` (speaks the competition env protocol on stdin/stdout).
