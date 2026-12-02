# Tiny Checkers Engine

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

## Layout

- `main.py` — the engine
- `LICENSE` — MIT
- `.makefun/owner.json` — claim file naming the owner's Solana wallet
