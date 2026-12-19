# Game of Sim

A two-player game played on the edges of a hexagon, with a computer opponent that never loses.

**Play it online:** https://cath17pham.github.io/small_projects/game_of_sim/

## The game

Six points are arranged as a hexagon, giving 15 possible edges between them. Two players, Red and Blue, take turns claiming an edge in their own colour.

The first player who completes a triangle in their own colour loses. So every move is a balance: claim edges to limit your opponent, without closing a triangle yourself.

There are no draws. Ramsey theory guarantees that a fully coloured hexagon always contains a triangle in one colour, so someone must lose.

## This project

This started as a research project at Imperial College London (November 2023 – April 2024), mentored by Professor Richard Craster. The question was simple: can the second player, Blue, always avoid losing?

The answer is yes. This repository contains the strategy, a playable game, and the written research.

- `sim.py` — the game engine and Blue's strategy
- `GameOfSim.py` — the original playable game, built with Pygame
- `sim.cpp` — a C++ version of the engine
- `strategy.pdf` — the research write-up of the winning strategy
- `The_Game_of_Sim_ImperialMathsSchool_2024.pdf` — the full group research report (M. Ali, W. Bayston, T. Morisaki-Waygood, C. Pham, March 2024)

## The web version

The game is also playable in the browser, against the machine or against another person, with a move list, score, undo and analysis:

https://cath17pham.github.io/small_projects/game_of_sim/

When the web version was built, exhaustive testing checked every possible line of play. It found a small number of lines where the original strategy has no safe move on move 14, so the web version verifies the strategy move with a small solver and substitutes a winning line only there. Blue still never loses.

## Author

Catherine Pham — Mathematics & Computer Science, École Polytechnique
[github.com/cath17pham](https://github.com/cath17pham) · [cath17pham.github.io](https://cath17pham.github.io/)

Copyright © 2026 Catherine Pham
