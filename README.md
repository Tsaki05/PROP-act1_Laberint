# Maze Solver: Search Algorithms in Java

Comparison of uninformed and informed search algorithms on multi-agent mazes with keys and doors. Built in a team of two for the **PROP** course at UPC (EPSEVG), 2025.

## The problem

Each maze is a grid (`src/main/resources/*.map`) with:

| Symbol | Meaning |
|---|---|
| `#` | Wall |
| `1`, `2`, … | Agents (one or more) |
| `a`–`z` | Keys |
| `A`–`Z` | Doors (door `A` opens with key `a`) |
| `@` | Exit |

Keys are shared by all agents. The goal is reached when any agent gets to the exit, and the search looks for the shortest sequence of moves to get there.

## Algorithms

| Algorithm | Class |
|---|---|
| Breadth-first search (BFS) | `cerca/CercaBFS.java` |
| Depth-first search (DFS), depth limit 50 | `cerca/CercaDFS.java` |
| Iterative deepening (IDS) | `cerca/CercaIDS.java` |
| A* with a basic heuristic (Manhattan distance to the nearest pending key, or to the exit once all keys are collected) | `cerca/CercaAStar.java` + `heuristica/HeuristicaBasica.java` |
| A* with an advanced heuristic (estimated cost of collecting every pending key and then reaching the exit) | `cerca/CercaAStar.java` + `heuristica/HeuristicaAvancada.java` |

Every algorithm can run with or without a closed list (visited-state detection). For each run, the program records the solution length, the nodes explored and pruned, peak memory and time.

## Results

Full results are in [`plantilla/results.csv`](plantilla/results.csv). Nodes explored on the two largest maps:

| Algorithm | Map C | Map D |
|---|---|---|
| BFS | 13,113 | 113,818 |
| DFS | 19,298 | no solution found within the depth limit |
| IDS | 832,021 | 51,763,685 |
| A* (basic) | 11,171 | 105,382 |
| A* (advanced) | **5,688** | **73,773** |

All complete algorithms find the optimal path (37 moves on map C, 79 on map D). The advanced heuristic roughly halves the nodes A* explores on map C and cuts them by about 30% on map D, compared with the basic one.

## Build and run

Requires Java 17+ and Maven.

```bash
cd plantilla
mvn test            # JUnit 5 tests (BFS, DFS, IDS, map loading)
mvn compile exec:java   # runs every algorithm on every map and writes results.csv
```

## Project structure

```
plantilla/src/main/java/edu/epsevg/prop/ac1/
├── Main.java              benchmark runner
├── cerca/                 search algorithms and search node
│   └── heuristica/        A* heuristics
├── model/                 map, positions, directions, moves
├── resultat/              metrics for each search
└── utils/                 CSV output
```

## Tech

Java · Maven · JUnit 5 · BFS / DFS / IDS / A* · admissible heuristics
