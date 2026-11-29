# Experiment 3: Dijkstra's Shortest Path Algorithm - Output

## Test Case 1: Connected Network

### Input

    5
    0 4 1 -1 -1
    4 0 2 1 -1
    1 2 0 -1 5
    -1 1 -1 0 3
    -1 -1 5 3 0
    0

### Expected Routing Table

| Destination | Next Hop | Cost | Shortest Path |
|-------------|----------|------|---------------|
| 0 | Local | 0 | 0 |
| 1 | 2 | 3 | 0 -> 2 -> 1 |
| 2 | 2 | 1 | 0 -> 2 |
| 3 | 2 | 4 | 0 -> 2 -> 1 -> 3 |
| 4 | 2 | 6 | 0 -> 2 -> 4 |

### Distance Array

    [0, 3, 1, 4, 6]

### Vertex Selection Order

    0 -> 2 -> 1 -> 3 -> 4

## Test Case 2: Disconnected Network

### Input

    4
    0 2 -1 -1
    2 0 -1 -1
    -1 -1 0 3
    -1 -1 3 0
    0

### Expected Routing Table

| Destination | Next Hop | Cost | Shortest Path |
|-------------|----------|------|---------------|
| 0 | Local | 0 | 0 |
| 1 | 1 | 2 | 0 -> 1 |
| 2 | - | INF | Unreachable |
| 3 | - | INF | Unreachable |

### Distance Array

    [0, 2, INF, INF]

## Test Case 3: Single-Node Network

### Input

    1
    0
    0

### Expected Routing Table

| Destination | Next Hop | Cost | Shortest Path |
|-------------|----------|------|---------------|
| 0 | Local | 0 | 0 |

## Test Case 4: Zero-Cost Links

### Input

    3
    0 0 5
    0 0 2
    5 2 0
    0

### Expected Routing Table

| Destination | Next Hop | Cost | Shortest Path |
|-------------|----------|------|---------------|
| 0 | Local | 0 | 0 |
| 1 | 1 | 0 | 0 -> 1 |
| 2 | 1 | 2 | 0 -> 1 -> 2 |

## Test Case 5: Multiple Shortest Paths

### Input

    4
    0 1 1 -1
    1 0 -1 2
    1 -1 0 2
    -1 2 2 0
    0

### Expected Routing Table

| Destination | Next Hop | Cost | Shortest Path |
|-------------|----------|------|---------------|
| 0 | Local | 0 | 0 |
| 1 | 1 | 1 | 0 -> 1 |
| 2 | 2 | 1 | 0 -> 2 |
| 3 | 1 | 3 | 0 -> 1 -> 3 |

The alternative path 0 -> 2 -> 3
also has a total cost of 3.

The implementation selects the
lower-indexed vertex first when
tentative distances are equal.

## Test Case 6: Directed Network

### Input

    3
    0 2 10
    -1 0 3
    -1 -1 0
    0

### Expected Routing Table

| Destination | Next Hop | Cost | Shortest Path |
|-------------|----------|------|---------------|
| 0 | Local | 0 | 0 |
| 1 | 1 | 2 | 0 -> 1 |
| 2 | 1 | 5 | 0 -> 1 -> 2 |

## Test Case 7: Invalid Source Node

### Input

    2
    0 5
    5 0
    3

### Expected Output

    Invalid source node.

## Test Case 8: Negative Edge Weight

### Input

    2
    0 -5
    -5 0

### Expected Output

    Invalid edge weight.

The value -1 is reserved to indicate
the absence of a direct connection.

## Test Case 9: Invalid Number of Nodes

### Input

    0

### Expected Output

    Invalid number of nodes.

## Test Case 10: Invalid Diagonal Entry

### Input

    2
    1 5
    5 0

### Expected Output

    Diagonal entries must be zero.

## Iteration Observation Table

For Test Case 1:

| Iteration | Selected Node | Distance Array |
|-----------|---------------|----------------|
| Initial | None | [0, INF, INF, INF, INF] |
| 1 | 0 | [0, 4, 1, INF, INF] |
| 2 | 2 | [0, 3, 1, INF, 6] |
| 3 | 1 | [0, 3, 1, 4, 6] |
| 4 | 3 | [0, 3, 1, 4, 6] |
| 5 | 4 | [0, 3, 1, 4, 6] |

## Complexity Analysis

| Operation | Complexity |
|-----------|------------|
| Dijkstra Algorithm | O(V^2) |
| Path Reconstruction for One Destination | O(V) |
| All Path Reconstructions | O(V^2) |
| Auxiliary Space | O(V) |
| Adjacency Matrix Storage | O(V^2) |

## Observations

- The source node has a distance of zero.
- Unreachable nodes retain infinite distance.
- The algorithm selects the unvisited
  node with the smallest known distance.
- Edge relaxation improves tentative
  shortest distances.
- Parent information reconstructs paths.
- The next hop is the first node after
  the source in the selected shortest path.
- Negative edge weights are not supported.
- Zero-cost edges are supported.
- Multiple equally optimal paths may exist.
- The routing table provides forwarding
  information for the selected source.

## Result

Dijkstra's shortest path routing algorithm
has been implemented using C++.

The expected outputs demonstrate minimum
routing costs, shortest path reconstruction
and routing table generation.

## Verification Status

The documented outputs are expected
results based on logical dry runs.

Actual compilation and execution are
required for verification.




How to compile and execute
Open your terminal inside the repository.
cd 03_Dijkstra_Routing


Compile:
g++ -std=c++17 Dijkstra.cpp -o Dijkstra


Execute on Linux or macOS:
./Dijkstra


Execute on Windows PowerShell:
.\Dijkstra.exe
