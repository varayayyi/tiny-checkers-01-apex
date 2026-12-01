# Apex Checkers (4 KB Python)

Deterministic 8x8 English draughts (OpenSpiel rules) engine written in Python 3.13 standard library, packed within the 4,096-byte `main.py` cap for `tiny-checkers-01-run-20261201`.

## Highlights
- 36-bit ghost-square bitboard with uniform diagonal shifts and exact compulsory multi-jump / crowning-ends-jump move generation.
- Deterministic Principal Variation Search (PVS) with iterative deepening, aspiration windows, persistent exact-key transposition table, single-reply extensions, compulsory-capture quiescence, killers, history heuristic, and conservative LMR.
- Strategic evaluation covering king/man material, piece-square tables, dynamic back-rank defense, O(1) runaway detection, O(1) mobility, trade simplification, endgame king-chase / double-corner escape, and 40-ply no-capture decay with dynamic contempt.
- Deterministic adaptive node budget sized purely from game state (no wall clock or `clock_left_ms`).
