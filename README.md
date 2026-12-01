# tiny-checkers-01

[![tiny-checkers-01](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/avisii1680769-cell/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/avisii1680769-cell/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

A 4 KB Python checkers engine for the make.fun tiny-checkers-01-run-20261201
bounty: the strongest 8x8 English-draughts engine in 4,096 bytes.

Engine: 32-square bitboards, negamax alpha-beta with PVS, transposition
table, killer + history move ordering, capture extension (quiescence through
forced captures), material + piece-square + mobility eval with a phase-scaled
king value, fixed node budget per move. Deterministic: no clock, no
randomness, no model calls. `main.py` (4,072 bytes) is the kit's `makefun
compress` packing of the readable `engine.py`, which is kept beside the
build sessions and is not committed (the repo snapshot cap is 8,192 bytes).

## The game

8x8 English draughts as OpenSpiel plays it: captures are compulsory, a
multi-jump must continue with the same piece, crowning ends the move, no
legal move loses, 40 plies without a capture draws, 400 plies draws.

## Grade it locally

From inside the competition's dev kit:

    makefun grade-local --kit . --bot <this repository> --driver docker
