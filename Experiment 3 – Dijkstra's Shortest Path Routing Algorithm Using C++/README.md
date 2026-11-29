# Experiment 3: Dijkstra's Shortest Path Routing Algorithm

## Aim

To implement Dijkstra's shortest path
algorithm using C++ to determine the
minimum-cost paths from a source node
to all other nodes in a network graph.

## Software Requirements

- C++17 compatible compiler
- Visual Studio Code or any C++ IDE
- Command Prompt or Terminal

## Theory

### Routing

Routing is the process of determining
a suitable path for transferring packets
from a source to a destination through
a computer network.

Routers use routing algorithms to
determine appropriate forwarding paths.

## Routing Metrics

Routing algorithms may consider:

- Hop count
- Bandwidth
- Delay
- Link cost
- Reliability
- Network congestion

In this experiment, each network link
is assigned a nonnegative numerical cost.

## Types of Routing

### Static Routing

Routes are manually configured by
a network administrator.

### Dynamic Routing

Routes are calculated and updated
automatically using routing protocols.

## Dynamic Routing Algorithms

Two important approaches are:

1. Link State Routing
2. Distance Vector Routing

## Link State Routing

In link state routing, routers obtain
information about network topology
and calculate shortest paths.

Dijkstra's algorithm is commonly used
in link state routing protocols.

Examples:

- OSPF
- IS-IS

## Dijkstra's Algorithm

Dijkstra's algorithm is a greedy
algorithm used to calculate shortest
paths from a single source vertex
to all reachable vertices in a graph
with nonnegative edge weights.

The algorithm was developed by
Edsger W. Dijkstra.

## Graph Representation

A network can be represented as:

    G = (V, E)

Where:

- V represents the set of vertices.
- E represents the set of edges.
- Vertices represent network nodes.
- Edges represent communication links.
- Edge weights represent link costs.

## Adjacency Matrix

An adjacency matrix is a two-dimensional
matrix used to represent graph connections.

In this implementation:

- Diagonal values are zero.
- Nonnegative values represent link costs.
- -1 represents the absence of a link.
- Nodes are numbered from 0 to V - 1.

The implementation supports zero-cost links.

## Example Network

Consider the following weighted graph:

    0 -----4----- 1
    |            /|
    1           2 1
    |          /  |
    2 --------   3
    |             |
    5             3
    |             |
    +------4------+

Network links:

    0 -- 1 : 4
    0 -- 2 : 1
    1 -- 2 : 2
    1 -- 3 : 1
    2 -- 4 : 5
    3 -- 4 : 3

Adjacency matrix:

     0  4  1 -1 -1
     4  0  2  1 -1
     1  2  0 -1  5
    -1  1 -1  0  3
    -1 -1  5  3  0

Source node:

    0

## Working Principle

Dijkstra's algorithm maintains:

1. Distance array
2. Visited array
3. Parent array

### Distance Array

Stores the currently known minimum
distance from the source to each node.

Initially:

- Source distance is zero.
- All other distances are infinity.

### Visited Array

Indicates whether the shortest distance
to a vertex has been finalized.

### Parent Array

Stores the predecessor of each vertex
on its currently selected shortest path.

It is used to reconstruct the final path.

## Edge Relaxation

Edge relaxation is the process of
checking whether a shorter path to
a vertex can be obtained through
another vertex.

Relaxation condition:

    distance[u] + weight[u][v] < distance[v]

If the condition is true:

    distance[v] = distance[u] + weight[u][v]

    parent[v] = u

## Greedy Approach

At each iteration, Dijkstra's algorithm
selects the unvisited vertex with the
smallest known distance.

Because edge weights are nonnegative,
the selected vertex's shortest distance
can be finalized.

## Algorithm

1. Start.
2. Read the number of network nodes.
3. Read the adjacency matrix.
4. Read the source node.
5. Initialize all distances to infinity.
6. Initialize all vertices as unvisited.
7. Initialize all parents to -1.
8. Set the source distance to zero.
9. Select the unvisited vertex with
   the minimum known distance.
10. If no reachable unvisited vertex
    remains, terminate the algorithm.
11. Mark the selected vertex as visited.
12. Examine all adjacent vertices.
13. Perform edge relaxation whenever
    a shorter path is discovered.
14. Update the distance and parent arrays.
15. Repeat until all reachable vertices
    have been finalized.
16. Display shortest distances.
17. Reconstruct and display shortest paths.
18. Display the source routing table.
19. Stop.

## Pseudocode

    Dijkstra(graph, source):

        for each vertex v:

            distance[v] = infinity
            visited[v] = false
            parent[v] = -1

        distance[source] = 0

        repeat V times:

            u = unvisited vertex with
                minimum distance

            if u does not exist:

                break

            visited[u] = true

            for each vertex v:

                if v is unvisited
                   and edge(u, v) exists:

                    newDistance =
                        distance[u] + weight[u][v]

                    if newDistance < distance[v]:

                        distance[v] = newDistance

                        parent[v] = u

        display distances and paths

## Dry Run

Source vertex: 0

Initial distance array:

    [0, INF, INF, INF, INF]

Iteration 1:

    Selected node: 0

    Updated distances:

    [0, 4, 1, INF, INF]

Iteration 2:

    Selected node: 2

    Updated distances:

    [0, 3, 1, INF, 6]

Iteration 3:

    Selected node: 1

    Updated distances:

    [0, 3, 1, 4, 6]

Iteration 4:

    Selected node: 3

    Candidate distance to node 4:

    4 + 3 = 7

    Existing distance to node 4:

    6

    No update is required.

    [0, 3, 1, 4, 6]

Iteration 5:

    Selected node: 4

    Final distances:

    [0, 3, 1, 4, 6]

## Final Shortest Paths

| Destination | Shortest Distance | Shortest Path |
|-------------|-------------------|---------------|
| 0 | 0 | 0 |
| 1 | 3 | 0 -> 2 -> 1 |
| 2 | 1 | 0 -> 2 |
| 3 | 4 | 0 -> 2 -> 1 -> 3 |
| 4 | 6 | 0 -> 2 -> 4 |

## Routing Table

A routing table contains information
used to determine how packets should
be forwarded toward destinations.

For source node 0:

| Destination | Next Hop | Cost |
|-------------|----------|------|
| 0 | Local | 0 |
| 1 | 2 | 3 |
| 2 | 2 | 1 |
| 3 | 2 | 4 |
| 4 | 2 | 6 |

## Complexity Analysis

This implementation uses an adjacency
matrix and linear minimum-distance
selection.

| Operation | Complexity |
|-----------|------------|
| Initialize arrays | O(V) |
| Select minimum vertex | O(V) |
| Examine adjacent vertices | O(V) |
| Dijkstra algorithm | O(V^2) |
| Adjacency matrix storage | O(V^2) |
| Auxiliary working space | O(V) |

Reconstructing and printing paths for
all destinations can require O(V^2)
additional time in the worst case.

With an adjacency list and binary heap,
Dijkstra's algorithm can be implemented
in O((V + E) log V) time.

## Advantages

- Calculates shortest paths correctly
  for nonnegative edge weights.
- Supports weighted network graphs.
- Determines routes from one source
  to all reachable destinations.
- Can reconstruct complete paths.
- Useful for link state routing.
- Relatively simple to implement.

## Disadvantages

- Does not support negative edge weights.
- Matrix representation requires O(V^2)
  storage.
- Large networks may require more
  efficient graph representations.
- Topology changes may require shortest
  paths to be recalculated.
- Requires knowledge of graph topology.

## Dijkstra vs Bellman-Ford

| Feature | Dijkstra | Bellman-Ford |
|---------|----------|--------------|
| Approach | Greedy | Repeated relaxation |
| Negative Edges | Not supported | Supported |
| Negative Cycle Detection | No | Yes, reachable cycles |
| Matrix Dijkstra Time | O(V^2) | O(VE) using edge list |
| Routing Association | Link State | Distance Vector |

## Applications

- OSPF routing
- IS-IS routing
- Network route optimization
- Transportation networks
- GPS navigation systems
- Communication networks
- Network topology analysis
- Resource optimization
- Robotics path planning

## Edge Cases

- Single-node network.
- Disconnected network.
- Multiple shortest paths.
- Zero-cost links.
- Invalid source node.
- Negative edge weights.
- Unreachable destinations.

## Learning Outcomes

- Understand routing algorithms.
- Represent networks using graphs.
- Understand the greedy approach.
- Implement Dijkstra's algorithm.
- Perform edge relaxation.
- Calculate minimum routing costs.
- Reconstruct shortest paths.
- Generate a source routing table.
- Analyze algorithm complexity.

## Result

Dijkstra's shortest path routing
algorithm has been implemented using C++.

The program calculates shortest distances,
reconstructs paths and generates a
routing table for the selected source node.

## Verification

Compile and execute the program locally
to verify the documented expected outputs.

This implementation is an educational
routing simulation and not a complete
OSPF or IS-IS protocol implementation.
