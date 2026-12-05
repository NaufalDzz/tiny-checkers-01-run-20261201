# Tiny Checkers V4 — 4KB 18H Dual-Perspective SCReLU SWAR-NNUE

[![make.fun competition](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![make.fun rank](https://make.fun/badge/tiny-checkers-01-run-20261201/NaufalDzz/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![make.fun reward](https://make.fun/badge/tiny-checkers-01-run-20261201/NaufalDzz/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

Deterministic 8x8 English Draughts (OpenSpiel rules) engine in 4,007 bytes of Python 3.13 stdlib (`main.py`, built from `source.py` with `makefun compress`). It uses 36-bit ghost-square bitboards and a distilled 18-neuron (36-unit) dual-perspective SCReLU NNUE. The NNUE keeps its accumulator in a 1-byte SWAR integer that is updated incrementally on each move (`to_bytes` + `translate` + `math.sumprod`, 4 material buckets). Search is iterative-deepening PVS with a TT, aspiration windows, and a unified quiet-move table. Pruning and reductions: capture-safe RFP, razoring, and futility pruning, plus history-clamped LMR that never reduces PV nodes. Move ordering uses killers and gravity history. It also has crowning and single-reply extensions, exact search in endgames of 6 pieces or fewer, king mop-up, and handicap-aware draw contempt. Node budgets are fully deterministic: no wall-clock or RNG calls. MIT licensed.

Local audit against the kit's `server.mjs`/`score.mjs` (V3 in brackets): 1547.6 practice (7 trials) [1487.0], 1553.5 unseen (6 trials) [1513.8], 0 weak-rung losses [6]. Single-CPU time is 123–135 s per trial [181–282 s], with max 0.28 s per move and RSS about 93 MB.
