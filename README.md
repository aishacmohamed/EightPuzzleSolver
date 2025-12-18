# Project 1: 8-Puzzle Solver

## Overview
The project task as described is to solve the 8-puzzle. We want to rearrange a given initial configuration of eight
numbered tiles residing on a 3 x 3 board into a given final configuration called the goal state.
We use three heuristics described below to do so, for h3 there is seperate writeup.txt explaining it.
## Project Structure

### Classes

**`PuzzleSolver`** - Main class
- Contains the `main` method to run the solver
- Reads puzzle configurations from input files
- Coordinates the solving process across all three heuristics

**`EightPuzzle`** - Core solving class
- `solve8Puzzle()`: Validates solvability and solves using all three heuristics
- `AStar()`: Implements the A* search algorithm with configurable heuristics
- `solutionPath()`: Reconstructs and formats the solution path

**`State`** - Represents the puzzle board. Contains core components for setup
- Stores the 3x3 board state
- Implements state generation for `successor` and `predesssor`
- Contains heuristic evaluation methods (`h1`, `h2`, `h3`)
- Handles solvability checks and goal state checking.

**`OrderedStateList`** - Manages OPEN and CLOSED lists
- Maintains states for A* search
- OPEN list: sorted by f-value (cost + heuristic)
- CLOSED list: sorted lexicographically

**`StateComparator`** - For maintaining the CLOSED list used in the A* algorithm

**`Move`** - Enum for all possible moves (single and double)
- Single moves: LEFT, RIGHT, UP, DOWN
- Double moves: DBL_LEFT, DBL_RIGHT, DBL_UP, DBL_DOWN

**`Heuristic`** - Enum for heuristic strategies:
- TileMismatch, ManhattanDist, DoubleMoveHeuristic

## Heuristics Implemented

1. **h1** - Number of mismatched tiles (single moves only)
2. **h2** - Manhattan distance (single moves only)
3. **h3** - Custom admissible heuristic for double moves

## Input File Requirements

**Important**: The input file `8Puzzle.txt` must be in the **same directory** as the compiled classes. 
- The file must be named `8Puzzle.txt`, any changes can and should be applied there.

### Format for TXT:
- 3 lines with 3 numbers separated by single spaces
- Numbers 0-8, where 0 represents the empty tile
- No duplicate numbers
- **Example Input** :\
  8 1 2\
  0 4 3\
  7 6 5