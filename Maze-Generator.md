## Overview
In its first stage, the program collects and canonicalizes the input from the user. The user will specify whether they would like to generate a maze or solve one. When generating a maze, the user can specify the size, bias, algorithm, characters used to represent the walls of the maze in the output, as well as where to send the output.

The different algorithm options used for generating a maze are Recursive Backtracking, Randomized Kruskal’s, Wilson’s, Recursive Division, and Sidewinder.

If instead of providing console arguments, the user pipes a maze in on stdin or specifies a file path in the first argument, the program is instead to proceed in solve mode. This solution comes in the form of a set of '.' marking the path form entrance to exit. This solution is put on stdout.

In either generation or solving mode, the maze shall be printed in ASCII or Unicode form.

## Requirements
### Algorithm Sets
### Input Parameters
-w, --width
    How many tiles across is the maze, default: 10

-h, --height
    How many tiles tall is the maze, default: 5

-b, -bias
    How biased is the maze: >1 more horizontal hallways, <1 more vertical hallways, default: 1.0

-a, --alg, --algorithm
Which algorithm to use, default: backtrack

-t, --tileset
    What characters to use to represent the walls of the maze in the output, default: hedge

-o, --output
    Where to send the output, default: stdout
### Tile Sets
### Outputs
## Release Plan
### 1.0
* Generation mode must be present
* Recursive Backtracking algorithm and one other must be present
* Size selection must be fully implemented
* All mazes must be solvable
* No cycles
* Hedge and dungeon tile set must be present
* Bias should be implemented
* Should fail gracefully on invalid or unexpected input.
### 2.0
* All algorithms must be present
* Size, bias, and tile set must be implemented
* All mazes must be solvable
* No cycles
* All tile sets must be present
* Should fail gracefully on invalid or unexpected input
* Be able to load a text file containing a maze for solve mode
* Be able to save to a file instead of printing to stdout with -o
* Have a fully detailed --help option
