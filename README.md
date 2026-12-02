# Tiny Checkers Engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/nuannan13579/tiny-checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/nuannan13579/tiny-checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers (English draughts) engine in under 4 KB of Python, written for
the make.fun bounty "The strongest checkers engine in 4 KB of Python".

`main.py` is the whole engine: bitboard move generation, alpha-beta search
with iterative deepening under a fixed node budget, a transposition table,
killer moves, a history heuristic, capture extension, and a material +
piece-square evaluation. It plays through the contest env over HTTP, is
fully deterministic (fixed node budget, no clock, no randomness in move
choice), and makes no model calls.

`main.py` holds a compressed payload plus a small unpacker; the payload
decompresses to the readable source of the engine.

## Practice results

Repacked with kit `makefun compress` from the readable source
`engine_min3.py` (173 authored lines), the engine scored Elo 1248 on
trial-0: 9 wins, 10 draws, 5 losses, no timeouts. The previous min3 build
scored 1194 on the same trial. On trial-1 it scored Elo 1154.

## Layout

- `main.py` — the engine
- `LICENSE` — MIT
- `.makefun/owner.json` — claim file naming the owner's Solana wallet

## Build / reproduce

The readable source is `engine_min3.py`. Rebuild the entrypoint with the
kit CLI:

```
node cli/makefun.mjs compress engine_min3.py --out main.py
```

Then run a trial in the kit practice env to reproduce the Elo numbers
above. `main.py` is only the packed form; all engine logic lives in
`engine_min3.py`.
