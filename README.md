# tiny-checkers-01-run-20261201

[![bounty](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/mietrea519-cyber/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/mietrea519-cyber/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)

A checkers engine in at most 4,096 bytes of Python, written for the
[make.fun bounty](https://make.fun/c/tiny-checkers-01-run-20261201):
the strongest checkers engine in 4 KB of Python, 1 December 2026.

## Engine

`main.py` is the whole engine: 8x8 English draughts as OpenSpiel plays it
(compulsory capture, multi-jump must continue, crowning ends the move).
It talks to the contest env over HTTP at `MAKEFUN_ENV_URL`, searches to a
fixed node budget (never a clock, so replays are deterministic), and uses
alpha-beta with a transposition table, capture extension, move ordering and
a material + piece-square evaluation — Python 3.13 standard library only,
no model calls, no other files.

## Run

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 MAKEFUN_TRIAL_SEED=1 python3 main.py
```

## License

MIT — see [LICENSE](LICENSE).
