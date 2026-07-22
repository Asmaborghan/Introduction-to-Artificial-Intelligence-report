# Sudoku Solver Using Breadth-First Search (BFS)

A mini-project for *Introduction to Artificial Intelligence* (CSDS3203), where I built a Sudoku solver in Python using the Breadth-First Search algorithm to demonstrate uninformed search.

## Overview
Sudoku is a 9x9 grid logic puzzle where every row, column, and 3x3 box must contain the digits 1–9 exactly once. This project solves an incomplete Sudoku board by using BFS to explore possible board states level by level until a valid, fully filled solution is found.

## How It Works
- **Start Node:** the original, partially filled Sudoku grid (represented as a 9x9 matrix, with 0s for empty cells)
- **Successor Generation:** for the first empty cell, generate new states by trying every digit (1–9) that satisfies Sudoku's rules
- **Queue:** states are stored and explored level by level using a queue
- **Goal Test:** search stops once a complete board satisfying all Sudoku constraints is found

## Implementation
Built in **Python**, with two versions included:
- **Option A — Hard-coded Sudoku:** a pre-set puzzle baked into the source, used for the main demo/submission for consistent, error-free results
- **Option B — Interactive user input:** lets a user enter their own puzzle, included as an extension to show input handling and flexibility

The hard-coded version is used by default since it guarantees fast, repeatable results — keeping the focus on the BFS algorithm itself rather than input handling or long runtimes on harder puzzles.

## Limitations of BFS
BFS guarantees finding a solution if one exists, but it stores every generated state in memory. Since Sudoku can have up to 9 branching possibilities per empty cell, the number of states grows exponentially — making BFS slow and memory-heavy for harder puzzles. More efficient approaches like Depth-First Search with backtracking or Constraint Propagation are better suited for real-world Sudoku solving, though BFS remains a clear way to illustrate uninformed search.

## Conclusion
While not the most efficient method for solving Sudoku, this project demonstrates the core mechanics of BFS as a foundational AI search technique — methodically exploring board states until a valid solution is found.

## Team
- Asma Mohamed Borghan
- Rayyan Aljabri
- Rand Al Alawi

## Course
CSDS3203 — Introduction to Artificial Intelligence, University of Technology and Applied Sciences
