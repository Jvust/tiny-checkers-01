# Tiny Checkers Engine

Deterministic 8x8 English draughts engine in <= 4,096 bytes of standard-library Python 3.13.
Uses 32-bit bitboard move generation, iterative deepening PVS with transposition table, LMR, single-reply extensions, and bitwise positional/endgame evaluation.
