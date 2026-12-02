[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/ccxiaoba555/tiny-checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/ccxiaoba555/tiny-checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# Tiny Checkers Engine

A checkers engine in a single packed main.py (2,484 bytes), produced from
the readable source engine.py with the kit's own `makefun compress`.

Engine: alpha-beta negamax with a transposition table, capture
quiescence past the horizon, capture-first move ordering and iterative
deepening under a fixed node budget (16,000 nodes per move, never a
clock, so replays are deterministic). Evaluation: material (man 100,
king 300), advancement, centre control and back-rank guard.
Practice trial-0 (house ladder): 24 games, 6W / 10D / 8L, no early stop.

## Design notes

- Iterative deepening discards a partially searched depth whenever the
  node budget runs out mid-iteration; only fully searched depths replace
  the current best move, and the transposition table stores exact values
  only. An earlier build that trusted aborted iterations lost to the
  ladder's depth-1 engine; this one plays the full 24-game gauntlet.
- Captures are compulsory and are generated as complete jump sequences
  (men jump forward only, and a jump that crowns ends the move).
- The position string maps square i to rank i//4 and file
  (i%4)*2 + (i//4)%2, matching the environment's ordering.
