# Maze

Navigate a randomized maze in the dark and compare your route with the shortest path.

- Randomized depth-first search (DFS) generates passages.
- Breadth-first search (BFS) finds the shortest route in the unweighted grid.
- Wall rules, movement, and pathfinding live in a separate model from the Tkinter interface.
- Arrow keys or WASD move the player. Difficulty presets, custom dimensions, and session stats are available.

## Run

Use Python 3.12 or later with Tkinter.

```bash
python3 app.py
```

## Model checks

```bash
python3 test_maze.py
```
