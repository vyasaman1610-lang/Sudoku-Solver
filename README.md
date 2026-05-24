# Simple Sudoku Solver

A simple Sudoku Solver built in Java using the Backtracking Algorithm.

This program solves a standard 9x9 Sudoku puzzle where empty cells are represented using `-1`.

---

## Features

- Solves 9x9 Sudoku puzzles
- Uses recursive backtracking
- Validates:
  - Rows
  - Columns
  - 3x3 subgrids
- Prints both:
  - Unsolved puzzle
  - Solved puzzle

---

## Algorithm

The solver uses the **Backtracking Algorithm**:

1. Find an empty cell (`-1`)
2. Try placing numbers from `1` to `9`
3. Check if the placement is valid
4. Recursively solve the remaining puzzle
5. Backtrack if no valid number works

---

## Project Structure

```text
SimpleSudokuSolver.java
