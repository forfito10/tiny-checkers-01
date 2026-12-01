# Tiny Checkers Engine

A checkers engine (8x8 English draughts, OpenSpiel dialect) in 4 KB of
Python. It plays the make.fun house ladder through the env at
`MAKEFUN_ENV_URL`: `POST /game` serves the game, `POST /move` plays a
move, and the loop ends when the env answers `{"status": "done"}`.

## Design

- Bitboards over the 32 dark squares; a move is one int.
- Negamax alpha-beta with a transposition table, killer moves and a
  history table; capture quiescence (search continues through every
  forced capture); move ordering is TT move, captures, crowning,
  killers, history.
- Evaluation: man 100, king 130, piece-square terms (advancement,
  centre, back rank) and a trade term that rewards the side ahead as
  pieces come off.
- Iterative deepening to a fixed node budget of 9,000 nodes per move
  (never a clock, no randomness), so a replay plays the same moves.
  Killers/history reset each game; the transposition table is cleared
  at the start of each game too (an unbounded TT would OOM the 512 MB
  trial container).
- `main.py` is the engine packed with the kit's `makefun compress`
  (lzma + a tiny unpacker); the readable source it unpacks is the
  engine above, authored in its own agent session
  (`dev/engine_authored.py`).

## The lifecycle

1. `POST /game {}` serves the game in play (the first call starts it).
2. While its `status` is `your_move`, send one of its `legal_moves`.
3. Once the game is `over`, `POST /game {}` again starts the next one.
4. When `/game` answers `{"status": "done"}`, the trial is over: exit.

## Size

- `main.py` is the whole engine: 3,604 bytes, Python 3.13 standard
  library only. It reads, imports or execs no other file.
- The repository is at most 8,192 bytes in all, no file over 4,096.

## License

MIT, see LICENSE.

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![Rank](https://make.fun/badge/tiny-checkers-01-run-20261201/forfito10/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![Reward](https://make.fun/badge/tiny-checkers-01-run-20261201/forfito10/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
