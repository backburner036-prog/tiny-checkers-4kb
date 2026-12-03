# tiny-checkers-4kb

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/backburner036-prog/tiny-checkers-4kb/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/backburner036-prog/tiny-checkers-4kb/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in 4 KB of Python: 32-square bitboards, alpha-beta with a transposition table, PVS, LMR, killer/history move ordering and capture-only quiescence, searching a deterministic node budget per move — no clock, fully deterministic. It plays English draughts against the make.fun house ladder over HTTP, with compulsory captures, multi-jumps and crowning. Readable source in `engine/checkers.py`; `main.py` is the kit-compressed entrypoint.

## v14final (3 Dec 2026)

- Speed: incremental capture generation, cheaper move ordering, adaptive node budget per phase — trial CPU down ~20%, 0 time losses on a quiet machine.
- Eval refit on 960 self-play games (800 Kaggle + 160 local): KING 139, MOBW 0, logistic-regression weights; decisive accuracy 0.797 → 0.837.
- Validated: kit trial pair Elo 1,255.5; Kaggle 200 games vs baseline +311.8 Elo. `main.py` 4,059 / 4,096 bytes, repo 7,603 / 8,192 bytes.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=szf4tywk&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
