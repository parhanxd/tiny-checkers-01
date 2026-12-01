# tiny-checkers-01

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/parhanxd/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/parhanxd/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

A checkers engine (8x8 English draughts) in 4 KB of Python, built for the
[make.fun bounty](https://make.fun/bounty/tiny-checkers-01-run-20261201)
"The strongest checkers engine in 4 KB of Python, 1 December 2026".

`main.py` is the whole engine (packed with `makefun compress` from
`source.py`, 3,171 bytes): a bitboard negamax search with PVS,
transposition table, killer moves and history ordering, quiescence through
forced captures, and a fixed 16,000-node budget per move — deterministic,
standard library only, no clock, no randomness. It talks to the trial env
at `MAKEFUN_ENV_URL` and plays every game of the gauntlet.

Local practice trials (real house env + scorer): Elo 1271 / 1217 / 1219
(mean 1236 over trials 0–2), 212 s of the 360 s clock per trial.

## License

MIT — see [LICENSE](LICENSE).
