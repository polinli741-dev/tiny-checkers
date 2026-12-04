[![make.fun bounty](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/polinli741-dev/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/polinli741-dev/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

# Tiny Checkers

A checkers engine in at most 4,096 bytes of Python for the make.fun bounty
"The strongest checkers engine in 4 KB of Python": bitboard negamax
alpha-beta with a transposition table, killers and history ordering, PVS,
capture extension, and a fixed node budget (never a clock), packed with
`makefun compress` from a readable source.

## How it plays

Every move is chosen by iterative-deepening negamax over a 32-square
bitboard. The node budget is a fixed count per move — a base that grows
with the number of pieces on the board, multiplied in the endgame — drawn
from a per-trial bank split into equal per-game allowances, so a replayed
trial repeats the same moves byte for byte. Evaluation is material plus
piece-square tables (men advance, centre and back-rank guard values; king
centrality) with a small trade term.

## Build

`main.py` is the packed entry (4,007 bytes). The readable source it is
packed from is kept beside it during development and packed with
`node cli/makefun.mjs compress <source> --out main.py` as a step of its
own, after the source's last change, so the transcripts show the source
being written first and packed second.
