# Computer Networks: Principles and Protocols Lab

## Overview

This repository contains implementations of
fundamental Computer Networks concepts,
algorithms and communication protocols
using the C++ programming language.

The experiments cover data link layer
framing, error detection, routing,
data encryption and decryption,
flow control and congestion control.

The repository is organized experiment-wise
with source code, theoretical explanations,
algorithms, sample inputs, expected outputs
and viva questions.

## Laboratory Information

| Particular | Details |
|------------|---------|
| Subject | Computer Networks: Principles and Protocols |
| Programming Language | C++ |
| Total Experiments | 7 |
| Total Programs | 11 |
| Compiler | GNU G++ |
| Language Standard | C++17 |

## Objectives

- Understand fundamental computer networking concepts.
- Study the functions of different network layers.
- Implement data link layer framing techniques.
- Understand error detection using CRC.
- Implement shortest path routing algorithms.
- Construct routing tables using distance vector routing.
- Understand basic encryption and decryption.
- Simulate sliding window flow control.
- Implement congestion control using the Leaky Bucket algorithm.
- Develop practical programming and problem-solving skills.

## List of Experiments

| No. | Experiment | Implementation |
|-----|------------|----------------|
| 01 | Data Link Layer Framing | [View Experiment](01_Data_Link_Layer_Framing/) |
| 02 | Cyclic Redundancy Check | [View Experiment](02_Cyclic_Redundancy_Check/) |
| 03 | Dijkstra's Shortest Path Algorithm | [View Experiment](03_Dijkstra_Routing/) |
| 04 | Distance Vector Routing Algorithm | [View Experiment](04_Distance_Vector_Routing/) |
| 05 | Data Encryption and Decryption | [View Experiment](05_Data_Encryption_Decryption/) |
| 06 | Sliding Window Protocol | [View Experiment](06_Sliding_Window_Protocol/) |
| 07 | Leaky Bucket Algorithm | [View Experiment](07_Leaky_Bucket_Algorithm/) |

## Experiment Details

### Experiment 1: Data Link Layer Framing

Implementation of three fundamental
framing techniques:

- Character Count
- Character Stuffing
- Bit Stuffing

These techniques demonstrate how a
continuous stream of data can be divided
into identifiable frames for transmission.

### Experiment 2: Cyclic Redundancy Check

Implementation of error detection
using three CRC generator polynomials:

- CRC-12
- CRC-16
- CRC-CCITT

The programs demonstrate modulo-2
division, CRC generation and error
detection at the receiver.

### Experiment 3: Dijkstra's Shortest Path Algorithm

Implementation of Dijkstra's algorithm
to calculate shortest paths from a
source node to other nodes in a
weighted network graph.

Concepts covered:

- Weighted graphs
- Greedy algorithms
- Edge relaxation
- Shortest path calculation
- Path reconstruction
- Link-state routing fundamentals

### Experiment 4: Distance Vector Routing

Implementation of the Distance Vector
Routing algorithm to construct routing
tables for network nodes.

Concepts covered:

- Routing tables
- Distance vectors
- Bellman-Ford recurrence
- Next-hop selection
- Routing information exchange
- Routing convergence

### Experiment 5: Data Encryption and Decryption

Implementation of an educational
encryption and decryption technique
to demonstrate basic cryptographic
principles.

Concepts covered:

- Plaintext
- Ciphertext
- Encryption
- Decryption
- Cryptographic keys
- Data confidentiality

Educational encryption algorithms
are not suitable for protecting
real-world sensitive information.

### Experiment 6: Sliding Window Protocol

Simulation of data link layer flow
control using a sliding window mechanism.

Concepts covered:

- Sender window
- Receiver acknowledgements
- Frame sequence numbers
- Flow control
- Window movement
- Reliable transmission concepts

### Experiment 7: Leaky Bucket Algorithm

Implementation of the Leaky Bucket
algorithm to demonstrate traffic shaping
and congestion control.

Concepts covered:

- Bucket capacity
- Incoming packets
- Fixed output rate
- Buffer management
- Packet overflow
- Traffic regulation

## Computer Networking Fundamentals

A computer network is a collection
of interconnected devices that exchange
data and share resources using
communication protocols.

## OSI Reference Model

The Open Systems Interconnection
model consists of seven layers.

| Layer | Name | Primary Function |
|-------|------|------------------|
| 7 | Application | Network services for applications |
| 6 | Presentation | Data representation and transformation |
| 5 | Session | Session establishment and management |
| 4 | Transport | End-to-end communication |
| 3 | Network | Logical addressing and routing |
| 2 | Data Link | Framing and link-level communication |
| 1 | Physical | Transmission of raw bits |

## TCP/IP Reference Model

| Layer | Function |
|-------|----------|
| Application | Application-level network services |
| Transport | Process-to-process communication |
| Internet | IP addressing and routing |
| Network Access | Local network communication |

## Networking Concepts Covered

### Data Link Layer

- Framing
- Character counting
- Character stuffing
- Bit stuffing
- Error detection
- Cyclic Redundancy Check
- Flow control
- Sliding window protocols

### Network Layer

- Routing algorithms
- Shortest path calculation
- Link-state routing
- Distance vector routing
- Routing tables
- Congestion control

### Network Security

- Encryption
- Decryption
- Plaintext and ciphertext
- Cryptographic keys
- Confidentiality

### Traffic Management

- Traffic shaping
- Buffer capacity
- Packet transmission rate
- Congestion control
- Leaky Bucket algorithm

## Technologies Used

- C++
- Standard Template Library (STL)
- GNU G++ Compiler
- Visual Studio Code
- Git
- GitHub

## C++ Concepts Used

- Variables and data types
- Conditional statements
- Loops
- Functions
- Arrays
- Strings
- Vectors
- Queues
- Structures
- Classes
- Two-dimensional matrices
- Bitwise operations
- Standard Template Library

## Software Requirements

- C++ compiler supporting C++17
- Visual Studio Code or any C++ IDE
- Git
- Command Prompt or Terminal

## Getting Started

### Clone the Repository

Replace YOUR_USERNAME with your
actual GitHub username.

    git clone https://github.com/YOUR_USERNAME/Computer-Networks-Lab.git

### Navigate to the Repository

    cd Computer-Networks-Lab

### Navigate to an Experiment

    cd 01_Data_Link_Layer_Framing

### Compile a Program

    g++ -std=c++17 CharacterCount.cpp -o CharacterCount

### Execute on Linux or macOS

    ./CharacterCount

### Execute on Windows PowerShell

    .\CharacterCount.exe

## Repository Organization

Each experiment contains:

- README.md: Aim, theory, algorithms,
  complexity and implementation details.

- Source files: C++ implementations
  of networking algorithms and protocols.

- OUTPUT.md: Sample inputs, expected
  outputs, test cases and observations.

The root VIVA.md contains experiment-wise
viva questions and answers.

## Algorithm Complexity Overview

| Algorithm | Time Complexity | Auxiliary Space |
|-----------|-----------------|-----------------|
| Character Count | O(n) | O(n) including output |
| Character Stuffing | O(n) | O(n) including output |
| Bit Stuffing | O(n) | O(n) including output |
| CRC Division | O(nr) | O(n+r) |
| Dijkstra (Matrix) | O(V^2) | O(V) excluding graph |
| Distance Vector | Implementation dependent | O(V^2) routing tables |
| Basic Shift Encryption | O(n) | O(n) including output |
| Sliding Window Simulation | Implementation dependent | Implementation dependent |
| Leaky Bucket Simulation | O(T) for aggregate per-slot simulation | O(1) excluding input/output |

Where:

- n represents the input length.
- r represents the CRC generator degree.
- V represents the number of vertices.
- T represents the number of simulated time slots.

Complexities for individual implementations
are documented in their respective folders.

## Practical Applications

Computer networking concepts are used in:

- Internet communication
- Local area networks
- Network routers and switches
- Cloud computing infrastructure
- Distributed systems
- Wireless communication
- Network security
- Data transmission
- Traffic management
- Reliable communication protocols

## Learning Outcomes

After completing these experiments,
students should be able to:

- Explain the OSI and TCP/IP models.
- Understand network communication fundamentals.
- Implement framing techniques.
- Generate and verify CRC values.
- Calculate shortest network paths.
- Construct routing tables.
- Explain encryption and decryption.
- Simulate flow control mechanisms.
- Understand traffic shaping.
- Analyze networking algorithms.
- Debug C++ networking simulations.

## Viva Questions

Experiment-wise viva questions and
answers are available in:

[VIVA Questions and Answers](VIVA.md)

## Verification Status

The programs are educational simulations
of networking algorithms and protocols.

Sample outputs should be verified
through local compilation and execution.

These implementations are intended
for academic learning and are not
production networking software.

## Academic Purpose

This repository is maintained for
academic learning, laboratory practice,
technical interview preparation and
understanding computer networking concepts.
