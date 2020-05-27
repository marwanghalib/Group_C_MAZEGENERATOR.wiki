## Overview
In the first release, Maze Generator collects and canonicalizes the input from the user for maze generation. When generating a maze, the user can specify the size, bias, algorithm, characters used to represent the walls of the maze in the output, as well as where to send the output (stdout or print to a file).

The different algorithm options used for generating a maze in the first release are Recursive Backtracking, and Sidewinder. The maze will be printed using ASCII form tile sets.

The second release will include the ability to solve a maze provided by the user as input. In this case, instead of providing console arguments, the user pipes a maze in on stdin or specifies a file path in the first argument. This maze solution will come in the form of a set of '.' marking the path form entrance to exit. This solution is put on stdout. Randomized Kruskal’s, Wilson’s, and Recursive Division algorithms will be added in the second release. It will be possible to get to solving a maze after generating it. The --solve or -s flag is used in this case. -i or --input points us to the file to read and implies -s, as does piping a maze in on stdin.

The second release will include the ability to print Unicode form tile sets.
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
