# MazeSolverX

MazeSolverX is a C++ application that generates mazes and visualizes different pathfinding algorithms using SFML.

## Features
- Random maze generation using recursive backtracking
- Graphical visualization of explored cells and final paths
- Interactive menu for algorithm selection
- Execution-time comparison

## Algorithms
- Recursive Backtracking
- Depth-First Search (DFS)
- Breadth-First Search (BFS)
- Dijkstra's Algorithm
- Greedy Best-First Search
- Wall Following
- A* Search
- Bidirectional Search

## Technologies
C++17 | SFML | MSYS2 | Data Structures and Algorithms

## How to Run
Install MSYS2 with the UCRT64 C++ compiler and a compatible SFML version. Open PowerShell in the project directory and run:

```powershell
$env:Path = "C:\msys64\ucrt64\bin;" + $env:Path
g++ -std=c++17 "Maze SolverX.cpp" -o maze.exe -lsfml-graphics -lsfml-window -lsfml-system
.\maze.exe
```

## Learning Outcomes
- Graph traversal and search algorithms
- Object-oriented programming
- Graphical visualization and algorithm comparison

## Project Context
Developed as a Data Structures and Algorithms academic project at JIIT, Noida.

## Application Preview

![MazeSolverX demonstration](maze-demo.png)

## Project Report

[View the detailed project report](MazeSolverX_Report.pdf)

## Team Credit

Developed collaboratively by a four-member student team at JIIT, Noida.

