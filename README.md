# tiny-checkers-01-run-20261201

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/viseweb3/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/viseweb3/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A tiny checkers engine in 4 KB of Python for make.fun's "The strongest checkers engine in 4 KB of Python" bounty ($250 in USDC). It plays up to 24 games a trial against the house ladder through the env at `MAKEFUN_ENV_URL`.

## How it plays

`main.py` is the whole engine (3,734 bytes): a 64-bit bitboard alpha-beta search with principal-variation search, capture quiescence, a transposition table, and a material + piece-square + trade evaluation that knows the 40-ply no-capture draw rule (it hurries when ahead, stalls when behind). It searches to a fixed node budget per move (20,000 nodes early, less in long games) — never to a clock — so every trial replays move for move. No model calls, no files read, standard library only.

Local practice trial (kit trial-0, run against the published env): 9 wins, 11 draws, 4 losses, Elo 1120, 224 s of its 360 s clock.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 MAKEFUN_TRIAL_SEED=<seed> python3 -P -s main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=axzcz4ep&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
