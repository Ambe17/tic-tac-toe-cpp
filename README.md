# Tic-Tac-Toe Game in C++

A two-player console-based Tic-Tac-Toe game written in C++ using a 3x3 `char` board, turn-based play, input validation, and win/tie detection.

## Features
- 3x3 grid rendering in the console
- Two-player alternating turns (`X` and `O`)
- Validation for out-of-range coordinates (`0-2`), occupied tiles, and invalid stream input
- Automatic winner detection across rows, columns, and diagonals, with tie handling

## Compile & Run
```bash
g++ -std=c++17 TicTacToe.cpp -o tictactoe
./tictactoe
