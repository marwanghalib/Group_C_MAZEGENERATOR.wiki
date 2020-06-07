## Overview
This Maze Generator creates a maze with a specified size using a specified algorithm and displayed using a specified tile set as text.

The algorithms planned for the first release are recursive backtracking, and sidewinder

Planned future improvements include more generation modes, more tile sets, and the ability to solve a maze.

[comment]: <## Requirements>
[comment]: <### Algorithm Sets>
### Usage
cmaze [OPTION]... [FILE]

## OPTION

| Short | Long        | Description                                                                   | Default        | Arguments |
|-------|-------------|-------------------------------------------------------------------------------|----------------|-----------|
| -h    | --help      | print a help message                                                          |                | 0         |
|       | --width     | How wide is the maze                                                          | 10             | 1         |
|       | --height    | How tall is the maze                                                          | 5              | 1         |
| -s    | --size      | how wide and tall is the maze                                                 | 10 5           | 2         |
| -b    | --bias      | How biased is the maze: >1 more horizontal hallways <1 more vertical hallways | 1.0            | 1         |
| -a    | --alg<br>--algorithm       | Which algorithm to use                                         | backtrack      | 1         |
| -t    | --tileset   | What characters to use to represent the walls of the maze in the output       | hedge          | 1         |
| -o    | --output    | Where to send the output                                                      | stdout is used | 1         |
|       | --solve     | Solve the maze [NOT IMPLEMENTED]                                              |                | 0         |
| -i    | --input     | Read stdin as FILE [NOT IMPLEMENTED]                                          |                | 1         |


## FILE [NOT INPLEMENTED]

Where to read a maze from to be solved
The presence of file implies -s and supersedes -w -h -b -a and -t 

## Algorithms
| Number | Name       | Description                                                                    |
|--------|------------|--------------------------------------------------------------------------------|
| 0      | backtrack  | A Randomized recursive depth first search maze generator                       |
| 1      | sidewinder | A maze generator characterized by a long hallway at the north edge of the maze |

## Tile Sets
| Number | name    | tiles | Description                                         |
|--------|---------|-------|-----------------------------------------------------|
| 0      | hedge   | #     | # for walls, and space for non-walls                |
| 1      | dungeon | \|-   | \| for North-South walls, and - for all other walls |

## Release Plan
### 0.1
* Generation mode must be present
* Recursive Backtracking algorithm and one other must be present
* Size selection must be fully implemented
* All mazes must be solvable
* No cycles
* Hedge and dungeon tile set must be present
* Bias should be implemented
* Should fail gracefully on invalid or unexpected input.
### 1.0
* All algorithms must be present
* Size, bias, and tile set must be implemented
* All mazes must be solvable
* No cycles
* All tile sets must be present
* Should fail gracefully on invalid or unexpected input
* Be able to load a text file containing a maze for solve mode
* Be able to save to a file instead of printing to stdout with -o
* Have a fully detailed --help option

## Planned Design

![Flow chart describing the general flow through the program](https://imgur.com/zKyRkZy.png)

Blue is not planned for V0.1
