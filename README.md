# Tiny Checkers

A deterministic English draughts engine for the make.fun
`tiny-checkers-01-run-20261201` bounty.

The engine uses compact bitboards, legal move generation, capture
quiescence, iterative alpha-beta search, a transposition table, and
piece-square evaluation. Search effort is bounded by a fixed node count;
it does not depend on wall-clock time or random input.

Run with Python 3.13:

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:18080 python -P -s main.py
```

MIT licensed.
