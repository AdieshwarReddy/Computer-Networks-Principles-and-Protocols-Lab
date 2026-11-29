# Experiment 4: Distance Vector Routing Algorithm

## Aim

To implement the Distance Vector Routing
algorithm using C++ and generate the
routing table at each node of a network.

## Software Requirements

- C++17 compatible compiler
- Visual Studio Code or any C++ IDE
- Command Prompt or Terminal

## Theory

### Distance Vector Routing

Distance Vector Routing is a dynamic
routing technique in which each router
maintains information about the minimum
known cost to every destination and
the corresponding next hop.

Routers exchange their distance vectors
with directly connected neighboring routers.

Each router updates its routing table
based on the information received from
its neighbors.

The algorithm is based on the
Bellman-Ford shortest path principle.

## Routing Table

A routing table contains information
required to forward packets toward
their destinations.

A routing table generally contains:

- Destination
- Next hop
- Routing metric
- Outgoing interface

In this experiment, the routing table
contains destination, next hop and
minimum routing cost.

## Distance Vector

A distance vector is an array containing
the currently known minimum costs from
a router to all destinations.

For example:

    Router A: [0, 2, 5, 8]

This represents the currently known
costs from router A to four nodes.

## Bellman-Ford Equation

    Dx(y) = min { c(x,v) + Dv(y) }

Where:

- Dx(y): Minimum cost from node x to y.
- c(x,v): Direct link cost from x to v.
- Dv(y): Advertised cost from v to y.
- v: A directly connected neighbor of x.

Each router examines its neighbors and
selects the neighbor that provides
the minimum total cost to a destination.

## Working Principle

### Step 1: Initialization

Every router initially knows:

- Its distance to itself is zero.
- The cost to directly connected neighbors.
- The distance to unknown destinations
  is infinity.

### Step 2: Information Exchange

Each router shares its distance vector
with directly connected neighbors.

### Step 3: Routing Table Update

Each router calculates alternative
paths through its neighbors.

If an alternative path has a smaller
cost, the router updates its distance
and next-hop information.

### Step 4: Repetition

Routers continue exchanging distance
vectors and updating routing tables.

### Step 5: Convergence

The network reaches convergence when
no routing costs change during an
update round.

## Network Representation

The network is represented using
an adjacency matrix.

Input conventions:

- Nodes are numbered from 0 to N - 1.
- Zero represents the cost to itself.
- Nonnegative values represent link costs.
- -1 represents no direct connection.
- Zero-cost links are supported.

## Example Network

Consider a network with four routers:

    0 -----2----- 1
    |             |
    7             3
    |             |
    2 -----1----- 3

Additional direct link:

    1 -- 2 : 4

Network links:

    0 -- 1 : 2
    0 -- 2 : 7
    1 -- 2 : 4
    1 -- 3 : 3
    2 -- 3 : 1

Initial cost matrix:

     0  2  7 -1
     2  0  4  3
     7  4  0  1
    -1  3  1  0

## Initial Distance Vectors

| Router | To 0 | To 1 | To 2 | To 3 |
|--------|------|------|------|------|
| 0 | 0 | 2 | 7 | INF |
| 1 | 2 | 0 | 4 | 3 |
| 2 | 7 | 4 | 0 | 1 |
| 3 | INF | 3 | 1 | 0 |

## First Update Round

Router 0 calculates the cost to router 2
through router 1:

    Cost(0,1) + Distance(1,2)

    = 2 + 4

    = 6

The existing cost is 7.

Since 6 is smaller than 7:

    Distance(0,2) = 6

    NextHop(0,2) = 1

Router 0 also discovers a path
to router 3 through router 1:

    Cost(0,1) + Distance(1,3)

    = 2 + 3

    = 5

Updated distance vectors:

| Router | To 0 | To 1 | To 2 | To 3 |
|--------|------|------|------|------|
| 0 | 0 | 2 | 6 | 5 |
| 1 | 2 | 0 | 4 | 3 |
| 2 | 6 | 4 | 0 | 1 |
| 3 | 5 | 3 | 1 | 0 |

## Second Update Round

All routers examine their neighbors'
updated distance vectors.

No smaller routing costs are found.

The routing tables have converged.

## Final Routing Table for Router 0

| Destination | Next Hop | Cost |
|-------------|----------|------|
| 0 | Local | 0 |
| 1 | 1 | 2 |
| 2 | 1 | 6 |
| 3 | 1 | 5 |

## Final Routing Table for Router 1

| Destination | Next Hop | Cost |
|-------------|----------|------|
| 0 | 0 | 2 |
| 1 | Local | 0 |
| 2 | 2 | 4 |
| 3 | 3 | 3 |

## Final Routing Table for Router 2

| Destination | Next Hop | Cost |
|-------------|----------|------|
| 0 | 1 | 6 |
| 1 | 1 | 4 |
| 2 | Local | 0 |
| 3 | 3 | 1 |

## Final Routing Table for Router 3

| Destination | Next Hop | Cost |
|-------------|----------|------|
| 0 | 1 | 5 |
| 1 | 1 | 3 |
| 2 | 2 | 1 |
| 3 | Local | 0 |

## Algorithm

1. Start.
2. Read the number of network nodes.
3. Read the network cost matrix.
4. Initialize the distance matrix.
5. Initialize the next-hop matrix.
6. Set each node's distance to itself
   as zero.
7. Initialize directly connected
   destinations using their link costs.
8. Initialize unreachable destinations
   with infinity.
9. Exchange distance vectors between
   neighboring routers.
10. Calculate alternative routing costs
    through each direct neighbor.
11. Compare alternative costs with
    existing routing costs.
12. Update the distance and next hop
    if a smaller cost is discovered.
13. Repeat the update process until
    no routing costs change.
14. Display the routing table for
    every router.
15. Stop.

## Pseudocode

    initialize distance and nextHop

    repeat:

        changed = false

        previousDistance = distance

        for each router i:

            for each destination j:

                for each direct neighbor k:

                    if k can reach j:

                        newCost =
                            cost[i][k]
                            + previousDistance[k][j]

                        if newCost < distance[i][j]:

                            distance[i][j] = newCost

                            nextHop[i][j] = k

                            changed = true

    until changed == false

    display routing tables

## Synchronous Updates

This implementation uses a copy of
the previous distance matrix during
each update round.

All routers calculate new distances
using information available at the
beginning of that round.

This simulates synchronous distance
vector exchanges.

## Convergence

Convergence is the condition in which
routing information becomes stable.

For a fixed network with nonnegative
link costs, shortest paths can be
represented using at most N - 1 edges.

Repeated distance vector updates
therefore converge for this model.

Real distributed routing protocols
may experience additional delays,
routing loops and topology changes.

## Count-to-Infinity Problem

The count-to-infinity problem occurs
when routers repeatedly increase their
estimated distance to an unreachable
destination after a network failure.

Routers may incorrectly believe that
another neighboring router still
provides a valid route.

This can cause:

- Slow convergence
- Routing loops
- Incorrect routing information
- Unnecessary network traffic

## Solutions to Count-to-Infinity

### Split Horizon

A router avoids advertising a route
back through the interface from
which that route was learned.

### Poison Reverse

A router advertises a route with an
infinite metric back toward the
neighbor from which it learned it.

### Route Poisoning

An unreachable route is advertised
using an infinite metric.

### Triggered Updates

Routing updates are transmitted
immediately after significant changes
instead of waiting for the next
periodic update.

### Hold-Down Timers

Some routing implementations temporarily
restrict acceptance of certain route
updates following a route failure.

## Routing Information Protocol

RIP stands for Routing Information
Protocol.

It is a distance vector routing protocol
that uses hop count as its routing metric.

Important characteristics:

- Maximum usable hop count: 15
- Hop count 16 represents infinity
- Periodic routing updates
- Supports dynamic routing
- Suitable mainly for smaller networks

This experiment implements the general
distance vector algorithm rather than
the complete RIP protocol.

## Distance Vector vs Link State Routing

| Feature | Distance Vector | Link State |
|---------|-----------------|------------|
| Algorithm | Bellman-Ford principle | Dijkstra |
| Network Knowledge | Neighbor distances | Network topology |
| Information Exchange | Distance vectors | Link state information |
| Convergence | Generally slower | Generally faster |
| Routing Loops | Possible | Transient loops possible |
| Count-to-Infinity | Possible | Not characteristic |
| Example Protocol | RIP | OSPF |

## Complexity Analysis

Let N represent the number of routers.

For this matrix-based implementation:

| Operation | Complexity |
|-----------|------------|
| Initialization | O(N^2) |
| One Update Round | O(N^3) |
| Maximum Update Rounds | O(N) |
| Worst-Case Total Time | O(N^4) |
| Space Complexity | O(N^2) |

If R represents the actual number
of update rounds, the running time
is O(R * N^3).

An implementation using adjacency
lists can avoid examining nonexistent
neighbor connections.

## Advantages

- Simple routing principle.
- Supports distributed route calculation.
- Routers need not know the entire topology.
- Automatically discovers indirect routes.
- Calculates routing tables for all nodes.
- Suitable for educational network simulations.

## Disadvantages

- May converge slowly in changing networks.
- Routing loops may occur.
- Count-to-infinity problem is possible.
- Periodic exchanges consume bandwidth.
- Less suitable for very large networks.
- Requires mechanisms to handle link failures.

## Applications

- Routing Information Protocol
- Distributed network routing
- Small computer networks
- Network routing simulations
- Communication network optimization
- Network topology analysis
- Routing protocol education

## Edge Cases

- Single-node network.
- Disconnected network.
- Unreachable destinations.
- Multiple equal-cost paths.
- Zero-cost links.
- Invalid link costs.
- Invalid network size.

## Learning Outcomes

- Understand dynamic routing.
- Understand distance vectors.
- Apply the Bellman-Ford equation.
- Perform neighbor-based relaxation.
- Generate routing tables at every node.
- Calculate minimum routing costs.
- Determine next-hop information.
- Understand routing convergence.
- Compare distance vector and link state routing.

## Result

The Distance Vector Routing algorithm
has been implemented using C++.

The program calculates minimum routing
costs and generates routing tables
for all network nodes.

## Verification

Compile and execute the program locally
to verify the expected outputs.

This program simulates a fixed network
with synchronous routing updates.

It does not implement real packet exchange,
dynamic link failures or the complete
RIP protocol.
