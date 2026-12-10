# Algorithms & Competitive Programming

A collection of algorithm implementations and problem-solving experiments written primarily in **C++**.

## Contents

The repository currently includes a grid shortest-path implementation using **Dijkstra's algorithm**.

### 2D Dijkstra

The program reads a weighted (n \times m) grid and calculates the minimum accumulated cost from the top-left cell to the bottom-right cell.

**Implementation notes**
- Uses a priority queue (min-heap) to select the next cell with the smallest known distance.
- Explores the four orthogonal neighbours of each cell.
- Stores shortest distances in a 2D distance matrix.
- Supports multiple test cases.

## Requirements

- A C++ compiler with C++17 support (or a compatible compiler supporting the used standard-library features).

## Build and Run

```bash
g++ -std=c++17 -O2 -o solution "2D Dijkstra.cpp"
./solution
```

On Windows, run `solution.exe` after compilation.

## Input Format

```text
T
N M
a11 a12 ... a1M
...
aN1 aN2 ... aNM
```

- `T`: number of test cases.
- `N M`: grid dimensions.
- The following `N) rows contain the cell costs.

The program prints the minimum cost for each test case.

## Complexity

For a grid with (N \times M) cells and at most four neighbours per cell, Dijkstra's algorithm runs in:

- **Time:** (O(NM \log(NM)))
- **Space:** (O(NM))

## Notes

This repository is a learning and practice collection. Each source file is intended to be compiled and run independently unless stated otherwise.
