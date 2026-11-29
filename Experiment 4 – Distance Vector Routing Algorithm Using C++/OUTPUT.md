# Experiment 4: Distance Vector Routing - Output

## Test Case 1: Connected Network

### Input

    4
    0 2 7 -1
    2 0 4 3
    7 4 0 1
    -1 3 1 0

### Initial Distance Matrix

    0   2   7   INF
    2   0   4   3
    7   4   0   1
    INF 3   1   0

### Final Distance Matrix

    0 2 6 5
    2 0 4 3
    6 4 0 1
    5 3 1 0

### Expected Routing Table for Router 0

| Destination | Next Hop | Cost |
|-------------|----------|------|
| 0 | Local | 0 |
| 1 | 1 | 2 |
| 2 | 1 | 6 |
| 3 | 1 | 5 |

### Expected Routing Table for Router 1

| Destination | Next Hop | Cost |
|-------------|----------|------|
| 0 | 0 | 2 |
| 1 | Local | 0 |
| 2 | 2 | 4 |
| 3 | 3 | 3 |

### Expected Routing Table for Router 2

| Destination | Next Hop | Cost |
|-------------|----------|------|
| 0 | 1 | 6 |
| 1 | 1 | 4 |
| 2 | Local | 0 |
| 3 | 3 | 1 |

### Expected Routing Table for Router 3

| Destination | Next Hop | Cost |
|-------------|----------|------|
| 0 | 1 | 5 |
| 1 | 1 | 3 |
| 2 | 2 | 1 |
| 3 | Local | 0 |

### Convergence

    Network converged after 2 update round(s).

## Test Case 2: Linear Network

### Input

    4
    0 1 -1 -1
    1 0 2 -1
    -1 2 0 3
    -1 -1 3 0

### Expected Final Distance Matrix

    0 1 3 6
    1 0 2 5
    3 2 0 3
    6 5 3 0

### Routing Table for Router 0

| Destination | Next Hop | Cost |
|-------------|----------|------|
| 0 | Local | 0 |
| 1 | 1 | 1 |
| 2 | 1 | 3 |
| 3 | 1 | 6 |

### Convergence

    Network converged after 3 update round(s).

## Test Case 3: Disconnected Network

### Input

    4
    0 2 -1 -1
    2 0 -1 -1
    -1 -1 0 3
    -1 -1 3 0

### Expected Final Distance Matrix

    0   2   INF INF
    2   0   INF INF
    INF INF 0   3
    INF INF 3   0

### Routing Table for Router 0

| Destination | Next Hop | Cost |
|-------------|----------|------|
| 0 | Local | 0 |
| 1 | 1 | 2 |
| 2 | - | INF |
| 3 | - | INF |

### Observation

Unreachable destinations retain
an infinite routing cost.

## Test Case 4: Single-Node Network

### Input

    1
    0

### Expected Routing Table

| Destination | Next Hop | Cost |
|-------------|----------|------|
| 0 | Local | 0 |

### Convergence

    Network converged after 1 update round(s).

## Test Case 5: Zero-Cost Links

### Input

    3
    0 0 5
    0 0 2
    5 2 0

### Expected Final Distance Matrix

    0 0 2
    0 0 2
    2 2 0

### Routing Table for Router 0

| Destination | Next Hop | Cost |
|-------------|----------|------|
| 0 | Local | 0 |
| 1 | 1 | 0 |
| 2 | 1 | 2 |

## Test Case 6: Equal-Cost Paths

### Input

    4
    0 1 1 -1
    1 0 -1 2
    1 -1 0 2
    -1 2 2 0

### Expected Final Distance Matrix

    0 1 1 3
    1 0 2 2
    1 2 0 2
    3 2 2 0

Router 0 has two minimum-cost paths
to router 3:

    0 -> 1 -> 3

    0 -> 2 -> 3

Both paths have cost 3.

The implementation retains the first
minimum-cost route discovered.

## Test Case 7: Directed Network

### Input

    3
    0 2 10
    -1 0 3
    -1 -1 0

### Expected Final Distance Matrix

    0   2   5
    INF 0   3
    INF INF 0

## Test Case 8: Invalid Network Size

### Input

    0

### Expected Output

    Invalid number of nodes.

## Test Case 9: Invalid Link Cost

### Input

    2
    0 -5
    -5 0

### Expected Output

    Invalid link cost.

## Test Case 10: Invalid Diagonal Entry

### Input

    2
    1 5
    5 0

### Expected Output

    Diagonal entries must be zero.

## Convergence Observation Table

| Network Type | Expected Update Rounds |
|--------------|------------------------|
| Example connected network | 2 |
| Four-node linear network | 3 |
| Disconnected network with two pairs | 1 |
| Single-node network | 1 |
| Example zero-cost network | 2 |

The round count includes the final
round in which no changes occur.

## Complexity Analysis

| Operation | Complexity |
|-----------|------------|
| Initialization | O(N^2) |
| Single Update Round | O(N^3) |
| R Update Rounds | O(R * N^3) |
| Worst-Case Time | O(N^4) |
| Space Complexity | O(N^2) |

## Observations

- Each router initially knows its
  direct link costs.
- Routers exchange distance vectors
  with directly connected neighbors.
- Alternative paths are evaluated
  using the Bellman-Ford equation.
- Routing costs decrease whenever
  a better route is discovered.
- Next-hop information is updated
  along with the routing cost.
- Unreachable destinations retain
  an infinite distance.
- Routing tables stabilize after
  repeated update rounds.
- The program calculates routing
  tables for every network node.
- The implementation assumes a fixed
  network topology.

## Result

The Distance Vector Routing algorithm
has been implemented using C++.

The expected outputs demonstrate
neighbor-based routing updates,
minimum routing cost calculation,
network convergence and routing
table generation.

## Verification Status

The documented outputs are expected
results based on logical dry runs.

Actual compilation and execution
are required for verification.





How to compile and execute
Open the terminal inside your repository.
cd 04_Distance_Vector_Routing


Compile the program:
g++ -std=c++17 DistanceVectorRouting.cpp -o DistanceVectorRouting


Execute on Linux or macOS:
./DistanceVectorRouting


Execute on Windows PowerShell:
.\DistanceVectorRouting.exe
