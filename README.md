# Tiny Checkers V3 — 4KB 12H Dual-Perspective SCReLU SWAR-NNUE + 528x528 EGTB

[![make.fun competition](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![make.fun rank](https://make.fun/badge/tiny-checkers-01-run-20261201/NaufalDzz/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![make.fun reward](https://make.fun/badge/tiny-checkers-01-run-20261201/NaufalDzz/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

Deterministic 8x8 English Draughts (OpenSpiel rules) engine in 4,064 bytes of Python 3.13 stdlib (`main.py`), featuring 36-bit ghost-square bitboards, a Super-Teacher-distilled 12H (24-unit) Dual-Perspective SCReLU 1-byte SWAR-NNUE (`to_bytes` + `translate` + `math.sumprod`, 4 material buckets), exact startup-built 528x528 4-King DTC endgame tablebase (`1v1`, `2v1`, `1v2`, `2v2`), endgame mop-up (`EvMopup`), iterative-deepening PVS with TT, Gravity History Malus, history-modulated LMR, crowning/single-reply extensions, dynamic odds contempt, and 100% deterministic node budgets (zero wall-clock or RNG calls). MIT licensed.
