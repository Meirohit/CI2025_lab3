# Shortest Path Analysis: Comparing Search Algorithms

This project implements and compares various search algorithms for finding the shortest path between cities in a weighted graph. The problem instances are generated with the following parameters:

- **Graph sizes**: 10, 20, 50, 100, 200, 500, 1000 nodes
- **Density**: 0.2, 0.5, 0.8, 1.0 (percentage of edges that exist)
- **Noise level**: 0.0, 0.1, 0.5, 0.8 (random perturbation added to edge costs)
- **Negative values**: False, True (whether edges can have negative costs)

Edge costs are computed as: `cost(A, B) = noise + euclidean_distance(A, B) × 1000`

## Implemented Algorithms and logic

I reused the code from class exercises, for me it seemed comfortable for this task. But I changed the logic of functions: finding possible actions, heuristics, cost calculation and validation of results according to the task requirements.

### 1. A* (A-Star)
**Priority**: `f(n) = g(n) + h(n)` where g(n) is actual cost and h(n) is Euclidean distance heuristic.
- Guaranteed optimal with admissible heuristic
- As a heuristic I used the euclidean_distance between the nodes
- Best balance of speed and optimality for positive values

### 2. Greedy Best-First Search
**Priority**: `f(n) = h(n)` (heuristic only)
- Fastest algorithm, rushes directly toward goal
- Not guaranteed optimal
- Faster for larger problems

### 3. Dijkstra's Algorithm
**Priority**: `f(n) = g(n)` (actual cost only)
- Guaranteed optimal
- Usually, slower than A*

### 4. Experiment: DFS + A* with Bound
Two-phase approach: I wanted to experiment using DFS first, for its speed, to find initial solution as upper bound, then implement A* with setting of upper bound of DFS outcome. What I observed:
- DFS provides poor quality bounds (often too far from optimal)
- Overall performance similar or even, slightly worse than pure A*
- It was just curiosity

## What I observe

**A*** was the best choice, finding optimal solutions efficiently:
- Size <=50: Completes in under a 1 minute (faster for smaller problems) for all densities
- Size 50-100: Completes in ~2-2:30 minutes depending on density
- Performance degrades with higher density (more edges to explore)
- Takes too much time for the >100 sized problems

**Greedy Best-First** was 5-10× faster but found suboptimal paths:
- Typical solution quality is worse than A*
- Completed larger sized problem instances faster than A* 

**Dijkstra** consistently performed slower than A* and Greedy Best-First, but optimal solutions.

### Impact of Parameters

**Density**: Effects more on performance. Low density (0.2) keeps all algorithms fast. High density (0.8-1.0) makes A* impractical for large problems.

**Noise Level**: Low noise (0.0-0.1) makes the heuristic highly accurate, improving A* performance. High noise (0.5-0.8) weakens the heuristic, slowing A* toward Dijkstra's performance.

**Graph Size**: A* remains optimal and practical up to size 100. Beyond that, only Greedy Best-First completes reliably.

## Negative Values Limitation

**This implementation does not properly handle negative edge costs.** 

With negative noise values, edge costs can be less than Euclidean distance, making the heuristic non-admissible (may overestimate). This violates A*'s optimality guarantee. The current implementation just discards paths with negative total costs. All reported results are for positive values only (`negative_values=False`).

## How to run
You can tweak the configurations of the problem in "Problem Configurations" cell. Then simply run the program.