# tiny-checkers-4kb

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/backburner036-prog/tiny-checkers-4kb/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/backburner036-prog/tiny-checkers-4kb/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in 4 KB of Python: 32-square bitboards, alpha-beta with a transposition table, PVS, LMR, killer/history move ordering and capture-only quiescence, searching a fixed 20,000 nodes per move — no clock, fully deterministic. It plays English draughts against the make.fun house ladder over HTTP, with compulsory captures, multi-jumps and crowning. Readable source in `engine/checkers.py`; `main.py` is the kit-compressed entrypoint.

## v1.1 (1 Dec 2026)

- Quiescence no longer stand-pats when a capture is available (captures are compulsory, so a forced capture may lose material) — the same fix the house engine's semantics use.
- Eval gains the house trade term: a material lead grows as pieces leave the board, `mat * (24 - pieces) / 96`.
- Quiescence orders captures by victim value (a captured king counts triple, MVV-LVA).

Validated 1 Dec 2026: kit practice trial Elo 1083 (5W/13D/6L — same record as v1's 1137, difference within trial noise); head-to-head vs v1 over 24 ballot games 6W/15D/3L (+44 Elo). `main.py` 3,713 / 4,096 bytes, repo 7,257 / 8,192 bytes.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=szf4tywk&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
