# Experiment 7: Leaky Bucket Algorithm

## Aim

To implement congestion control using
the Leaky Bucket Algorithm in C++ and
demonstrate how network traffic can
be regulated at a fixed output rate.

## Software Requirements

- C++17 compatible compiler
- Visual Studio Code or any C++ IDE
- Command Prompt or Terminal

## Theory

### Network Congestion

Network congestion occurs when the
amount of traffic entering a network
exceeds its available processing,
buffering or transmission capacity.

Congestion can result in:

- Packet loss
- Increased transmission delay
- Buffer overflow
- Reduced throughput
- Excessive retransmissions
- Poor network performance

## Causes of Network Congestion

- Excessive incoming traffic.
- Limited network bandwidth.
- Insufficient router buffer capacity.
- Slow network devices.
- Bursty data transmission.
- Network resource limitations.
- Excessive packet retransmissions.

## Congestion Control

Congestion control refers to mechanisms
used to prevent or reduce excessive
traffic within a communication network.

Its objectives include:

- Reducing packet loss.
- Improving network performance.
- Managing available bandwidth.
- Preventing excessive queue buildup.
- Maintaining stable data transmission.

## Traffic Shaping

Traffic shaping is a technique used
to regulate the rate and timing of
network traffic.

It helps smooth irregular or bursty
traffic before transmission.

Two commonly studied traffic
regulation algorithms are:

1. Leaky Bucket Algorithm
2. Token Bucket Algorithm

## Leaky Bucket Algorithm

The Leaky Bucket Algorithm is a
traffic shaping mechanism that
regulates irregular incoming traffic
using a finite-capacity buffer and
a configured output rate.

The algorithm can be understood
using the analogy of a bucket
with a small hole at its bottom.

Water may enter the bucket at
different rates, but it leaves
at a controlled rate whenever
water is available.

If the bucket becomes full,
additional incoming water overflows.

Similarly, network traffic enters
a finite-capacity buffer and is
transmitted at a controlled rate.

Traffic exceeding the available
buffer capacity is discarded.

## Working Principle

    Incoming Network Traffic
             |
             v
      +-------------+
      |             |
      |   Packets   | ----> Overflow
      |             |       (Dropped Data)
      |   Bucket    |
      |             |
      +------+------+
             |
             v
       Controlled Rate
             |
             v
           Network

## Important Terminology

### Bucket Capacity

The maximum amount of data that
can be stored in the bucket.

### Incoming Traffic

The amount of data arriving during
a particular time interval.

### Output Rate

The maximum amount of data that
can be transmitted during each
time interval.

### Buffer Occupancy

The amount of data currently
stored inside the bucket.

### Overflow

The condition in which incoming
data exceeds the available
buffer capacity.

### Dropped Data

Incoming data that cannot be
accepted because the buffer
does not have sufficient space.

### Traffic Burst

A sudden increase in incoming
network traffic during a short
period of time.

## Mathematical Representation

Let:

    B = Bucket capacity
    R = Output rate per interval
    Q = Current bucket occupancy
    A = Incoming data

Available space:

    Available = B - Q

Accepted data:

    Accepted = min(A, Available)

Dropped data:

    Dropped = A - Accepted

Updated bucket occupancy:

    Q = Q + Accepted

Transmitted data:

    Sent = min(Q, R)

Remaining bucket occupancy:

    Q = Q - Sent

These calculations ensure that
bucket occupancy never exceeds
the configured capacity.

## Working Example

Consider:

    Bucket Capacity = 10 units
    Output Rate = 4 units per interval

Incoming traffic:

    6, 8, 3, 12, 2

### Time Interval 1

Initial bucket occupancy:

    0

Incoming data:

    6

Accepted data:

    6

Dropped data:

    0

Transmitted data:

    4

Remaining data:

    6 - 4 = 2

### Time Interval 2

Initial bucket occupancy:

    2

Incoming data:

    8

Available space:

    10 - 2 = 8

Accepted data:

    8

Dropped data:

    0

Bucket occupancy before transmission:

    2 + 8 = 10

Transmitted data:

    4

Remaining data:

    10 - 4 = 6

### Time Interval 3

Initial bucket occupancy:

    6

Incoming data:

    3

Accepted data:

    3

Dropped data:

    0

Bucket occupancy:

    6 + 3 = 9

Transmitted data:

    4

Remaining data:

    9 - 4 = 5

### Time Interval 4

Initial bucket occupancy:

    5

Incoming data:

    12

Available space:

    10 - 5 = 5

Accepted data:

    5

Dropped data:

    12 - 5 = 7

Bucket occupancy:

    5 + 5 = 10

Transmitted data:

    4

Remaining data:

    10 - 4 = 6

### Time Interval 5

Initial bucket occupancy:

    6

Incoming data:

    2

Accepted data:

    2

Dropped data:

    0

Bucket occupancy:

    6 + 2 = 8

Transmitted data:

    4

Remaining data:

    8 - 4 = 4

### Time Interval 6

No additional data arrives.

Remaining buffered data:

    4

Transmitted data:

    4

Final bucket occupancy:

    0

## Observation Table

| Time | Incoming | Accepted | Dropped | Sent | Remaining |
|------|----------|----------|---------|------|-----------|
| 1 | 6 | 6 | 0 | 4 | 2 |
| 2 | 8 | 8 | 0 | 4 | 6 |
| 3 | 3 | 3 | 0 | 4 | 5 |
| 4 | 12 | 5 | 7 | 4 | 6 |
| 5 | 2 | 2 | 0 | 4 | 4 |
| 6 | 0 | 0 | 0 | 4 | 0 |

## Final Statistics

Total incoming data:

    6 + 8 + 3 + 12 + 2 = 31

Total accepted data:

    24

Total dropped data:

    7

Total transmitted data:

    24

Final bucket occupancy:

    0

Packet or data drop percentage:

    (Dropped / Incoming) * 100

    = (7 / 31) * 100

    = 22.58%

Successful transmission percentage:

    (Transmitted / Incoming) * 100

    = (24 / 31) * 100

    = 77.42%

## Algorithm

1. Start.
2. Read the bucket capacity.
3. Read the output rate.
4. Read the number of incoming
   traffic intervals.
5. Initialize bucket occupancy to zero.
6. Initialize transmission statistics.
7. Read incoming data for an interval.
8. Calculate available bucket space.
9. Accept data up to the available space.
10. Discard excess incoming data.
11. Add accepted data to the bucket.
12. Transmit data at the configured rate
    or less if insufficient data exists.
13. Update the bucket occupancy.
14. Display interval statistics.
15. Repeat for all incoming intervals.
16. Drain the remaining buffered data.
17. Display final transmission statistics.
18. Stop.

## Pseudocode

    read bucketCapacity
    read outputRate
    read intervals

    bucket = 0

    totalIncoming = 0
    totalAccepted = 0
    totalDropped = 0
    totalSent = 0

    for each interval:

        read incoming

        available = bucketCapacity - bucket

        accepted = min(incoming, available)

        dropped = incoming - accepted

        bucket = bucket + accepted

        sent = min(bucket, outputRate)

        bucket = bucket - sent

        update statistics

        display interval information

    while bucket > 0:

        sent = min(bucket, outputRate)

        bucket = bucket - sent

        totalSent = totalSent + sent

        display draining information

    display final statistics

## Complexity Analysis

Let:

    N = Number of incoming intervals
    B = Bucket capacity
    R = Output rate

| Operation | Complexity |
|-----------|------------|
| Processing one interval | O(1) |
| Processing N intervals | O(N) |
| Draining remaining data | O(ceil(B/R)) |
| Worst-case total time | O(N + ceil(B/R)) |
| Auxiliary space | O(1) |

The program uses counters rather than
storing individual network packets.

A practical packet-buffer implementation
requires additional memory.

## Leaky Bucket vs Token Bucket

| Feature | Leaky Bucket | Token Bucket |
|---------|--------------|--------------|
| Output behavior | Controlled rate | Allows bounded bursts |
| Main resource | Data buffer | Tokens |
| Burst handling | Buffers or drops excess data | Permits bursts when tokens exist |
| Idle periods | No unused output credit stored | Tokens can accumulate |
| Traffic pattern | Smoothed | More flexible |
| Overflow | Excess buffered traffic dropped | Depends on implementation |
| Complexity | Relatively simple | Relatively simple |

## Token Bucket Algorithm

The Token Bucket Algorithm generates
tokens at a configured rate.

Tokens accumulate up to a maximum
bucket capacity.

Transmitting data consumes tokens.

If sufficient tokens are available,
a burst of traffic may be transmitted.

Unlike the simple Leaky Bucket model,
unused transmission permission can
accumulate for later use.

## Flow Control vs Congestion Control

| Feature | Flow Control | Congestion Control |
|---------|--------------|--------------------|
| Objective | Protect receiver | Protect network |
| Main concern | Receiver capacity | Network capacity |
| Example | Sliding Window | TCP congestion control |
| Traffic shaping example | Not its primary purpose | Leaky Bucket |

## Advantages

- Smooths bursty network traffic.
- Provides a controlled output rate.
- Helps prevent excessive traffic bursts.
- Limits buffer occupancy.
- Simple to understand and implement.
- Helps manage network bandwidth.
- Supports predictable traffic behavior.

## Disadvantages

- Excess traffic may be discarded.
- Buffered data experiences delay.
- Does not accumulate unused
  transmission opportunities.
- Fixed output rate may be inflexible.
- Requires appropriate buffer sizing.
- Does not adapt automatically to
  changing network congestion.
- May be less suitable for applications
  requiring immediate burst transmission.

## Applications

- Network traffic shaping
- Router traffic management
- Bandwidth regulation
- Quality of Service mechanisms
- Telecommunications networks
- Traffic policing variants
- Network simulations
- Rate-controlled data transmission

## Quality of Service

Quality of Service, or QoS, refers
to mechanisms that manage network
resources and traffic behavior to
meet communication requirements.

Important QoS parameters include:

- Bandwidth
- Delay
- Jitter
- Packet loss
- Throughput

Traffic shaping can contribute
to improved QoS by regulating
the rate of outgoing traffic.

## Edge Cases

- No incoming traffic.
- Incoming traffic below output rate.
- Incoming traffic equal to output rate.
- Incoming traffic exceeding capacity.
- Bucket completely full.
- Bucket completely empty.
- Output rate greater than capacity.
- Invalid bucket capacity.
- Invalid output rate.
- Negative incoming traffic.
- Remaining data after final arrival.

## Learning Outcomes

- Understand network congestion.
- Understand traffic shaping.
- Implement the Leaky Bucket Algorithm.
- Calculate available buffer capacity.
- Identify and calculate dropped data.
- Regulate outgoing traffic.
- Understand buffer overflow.
- Calculate transmission statistics.
- Compare Leaky Bucket and Token Bucket.
- Differentiate flow control from
  congestion control.

## Result

The Leaky Bucket Algorithm has been
implemented using C++.

The program demonstrates controlled
data transmission, buffer management,
traffic overflow, data dropping and
draining of remaining buffered data.

## Verification

Compile and execute the program
locally to verify the expected outputs.

This implementation is a discrete-time
educational traffic shaping simulation.

It processes incoming data before
transmission during each interval.

It treats traffic as divisible data
units rather than individual packets.

It does not implement real network
communication or adaptive congestion
control.
