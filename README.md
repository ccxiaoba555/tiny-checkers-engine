# Tiny Checkers Engine

A checkers engine in a single packed main.py (2,484 bytes), produced from
the readable source engine.py with the kit's own `makefun compress`.

Engine: alpha-beta negamax with a transposition table, capture
quiescence past the horizon, capture-first move ordering and iterative
deepening under a fixed node budget (16,000 nodes per move, never a
clock, so replays are deterministic). Evaluation: material (man 100,
king 300), advancement, centre control and back-rank guard.
Practice trial-0 (house ladder): 24 games, 6W / 10D / 8L, no early stop.
