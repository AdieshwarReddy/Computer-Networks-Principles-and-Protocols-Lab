# Experiment 6: Sliding Window Protocol

## Aim

To implement a simple data link layer
flow control mechanism using the
Sliding Window Protocol in C++.

## Software Requirements

- C++17 compatible compiler
- Visual Studio Code or any C++ IDE
- Command Prompt or Terminal

## Theory

### Data Link Layer

The Data Link Layer is the second layer
of the OSI reference model.

It is responsible for transferring
frames between directly connected
network devices.

Major functions include:

- Framing
- Physical addressing
- Flow control
- Error control
- Media access control

## Flow Control

Flow control is a mechanism that
regulates the rate of data transmission
between a sender and a receiver.

It prevents a fast sender from
overwhelming a slow receiver.

Without flow control, the receiver
may experience buffer overflow and
frame loss.

## Flow Control Techniques

Two fundamental flow control techniques are:

1. Stop-and-Wait Protocol
2. Sliding Window Protocol

## Stop-and-Wait Protocol

In the Stop-and-Wait Protocol, the sender
transmits one frame and waits for its
acknowledgment before transmitting the
next frame.

Example:

    Sender                  Receiver
       |                       |
       |------ Frame 1 ------->|
       |<------- ACK 1 --------|
       |------ Frame 2 ------->|
       |<------- ACK 2 --------|
       |------ Frame 3 ------->|
       |<------- ACK 3 --------|

Advantages:

- Simple implementation.
- Requires limited buffering.

Disadvantages:

- Low channel utilization when
  propagation delay is significant.
- Only one unacknowledged frame
  can be outstanding at a time.

## Sliding Window Protocol

The Sliding Window Protocol allows
the sender to transmit multiple frames
before receiving acknowledgments.

The sender maintains a window of
frames that are permitted to be sent
but have not yet been acknowledged.

When acknowledgments are received,
the window moves forward, allowing
additional frames to be transmitted.

This improves communication efficiency
through pipelining.

## Important Terminology

### Frame

A unit of data transmitted at the
Data Link Layer.

### Acknowledgment (ACK)

A control message indicating that
one or more frames have been received.

### Sequence Number

A numerical identifier assigned
to a frame.

### Sender Window

The range of frames that the sender
is currently permitted to transmit.

### Receiver Window

The range of sequence numbers that
the receiver is currently prepared
to accept.

### Window Size

The maximum number of unacknowledged
frames permitted by the sender window.

### Timeout

The expiration of a waiting period
for an expected acknowledgment.

### Retransmission

Sending a frame again when reliable
delivery requires it.

### Pipelining

Transmitting multiple frames without
waiting for an acknowledgment after
each individual frame.

## Working Principle

Consider:

    Total Frames = 8
    Window Size = 3

Initially, the sender can transmit:

    [1, 2, 3]

After these frames are acknowledged,
the window advances.

    [4, 5, 6]

After receiving the next acknowledgments:

    [7, 8]

The final window contains only two
frames because no additional frames
remain to be transmitted.

## Window Movement

Initial state:

    [1  2  3] 4  5  6  7  8

After acknowledgment of frame 1:

     1 [2  3  4] 5  6  7  8

After acknowledgment of frame 2:

     1  2 [3  4  5] 6  7  8

After acknowledgment of frame 3:

     1  2  3 [4  5  6] 7  8

The window advances as acknowledged
frames are removed from its beginning.

## Sender Window Variables

### Base

The sequence number of the oldest
unacknowledged frame.

### Next Frame

The sequence number of the next
frame that has not been transmitted.

### Window Size

The maximum number of outstanding
unacknowledged frames.

The sender can transmit another frame
when:

    nextFrame < base + windowSize

and additional frames remain.

## Types of Sliding Window ARQ Protocols

### 1. Go-Back-N ARQ

Go-Back-N allows the sender to transmit
multiple frames without waiting for
individual acknowledgments.

The receiver generally accepts frames
in sequence.

If a frame is lost, the sender
retransmits that frame and subsequent
outstanding frames when required.

Characteristics:

- Sender window can contain multiple frames.
- Receiver window size is typically one.
- Uses cumulative acknowledgments.
- May retransmit successfully received
  frames unnecessarily.

### 2. Selective Repeat ARQ

Selective Repeat allows the receiver
to accept and buffer out-of-order frames.

Only frames that require retransmission
are retransmitted.

Characteristics:

- Sender and receiver maintain windows.
- Supports out-of-order reception.
- Requires additional receiver buffering.
- Reduces unnecessary retransmissions.
- More complex than Go-Back-N.

## Automatic Repeat Request (ARQ)

ARQ is an error control mechanism
that uses acknowledgments, timers
and retransmissions to achieve
reliable data transmission.

Common ARQ protocols:

- Stop-and-Wait ARQ
- Go-Back-N ARQ
- Selective Repeat ARQ

This experiment demonstrates basic
sliding window flow control without
simulating transmission errors or
ARQ retransmission behavior.

## Sequence Number Limits

For an m-bit sequence number field:

    Sequence Number Space = 2^m

For standard Go-Back-N ARQ:

    Maximum Sender Window = 2^m - 1

For standard Selective Repeat ARQ
with equal sender and receiver windows:

    Maximum Window = 2^(m - 1)

These restrictions help distinguish
new frames from older retransmitted
frames when sequence numbers wrap.

This educational program uses increasing
integer frame numbers rather than
a fixed-width sequence number field.

## Channel Utilization

Let:

    Tt = Frame transmission time
    Tp = One-way propagation time
    W  = Sender window size

Define:

    a = Tp / Tt

For an ideal Stop-and-Wait system:

    Efficiency = 1 / (1 + 2a)

For an ideal sliding window system:

    Efficiency = min(1, W / (1 + 2a))

These simplified formulas assume:

- Negligible acknowledgment transmission time.
- Negligible processing delay.
- No frame losses.
- No retransmissions.

## Efficiency Example

Consider:

    Transmission Time = 1 ms
    Propagation Time = 4 ms
    Window Size = 5

Then:

    a = 4 / 1 = 4

Stop-and-Wait efficiency:

    1 / (1 + 8)
    = 1 / 9
    = 11.11%

Sliding Window efficiency:

    min(1, 5 / 9)
    = 55.56%

A sufficiently large window can
improve channel utilization by
allowing multiple outstanding frames.

## Algorithm

1. Start.
2. Read the total number of frames.
3. Read the sender window size.
4. Validate the input.
5. Initialize base to 1.
6. Initialize nextFrame to 1.
7. Initialize the transmitted and
   acknowledged frame counters.
8. Transmit frames while the sender
   window has available space.
9. Receive acknowledgment for the
   oldest outstanding frame.
10. Increment the base.
11. Slide the sender window forward.
12. Transmit another frame if space
    becomes available.
13. Repeat until all frames have
    been acknowledged.
14. Display transmission statistics.
15. Stop.

## Pseudocode

    read totalFrames
    read windowSize

    base = 1
    nextFrame = 1

    while base <= totalFrames:

        while nextFrame <= totalFrames
              and nextFrame - base < windowSize:

            transmit nextFrame

            nextFrame = nextFrame + 1

        receive ACK for base

        base = base + 1

    display transmission statistics

## Dry Run

Input:

    Total Frames = 5
    Window Size = 3

Initial transmission:

    Frame 1 sent
    Frame 2 sent
    Frame 3 sent

Outstanding frames:

    [1, 2, 3]

Receive ACK 1:

    Base becomes 2

Transmit Frame 4:

    Outstanding frames: [2, 3, 4]

Receive ACK 2:

    Base becomes 3

Transmit Frame 5:

    Outstanding frames: [3, 4, 5]

Receive ACK 3:

    Outstanding frames: [4, 5]

Receive ACK 4:

    Outstanding frames: [5]

Receive ACK 5:

    Outstanding frames: []

All frames have been successfully
transmitted and acknowledged.

## Complexity Analysis

Let N represent the total number
of frames.

| Operation | Complexity |
|-----------|------------|
| Input validation | O(1) |
| Frame transmission | O(N) |
| Acknowledgment processing | O(N) |
| Core protocol simulation | O(N) |
| Auxiliary working space | O(1) |

Displaying the complete outstanding
window after every transmission
or acknowledgment requires up to
O(N * min(N, W)) time.

The program does not allocate actual
frame buffers.

A practical implementation may
require O(W) frame-buffer storage.

## Advantages

- Supports multiple outstanding frames.
- Improves channel utilization.
- Reduces unnecessary waiting.
- Supports pipelined communication.
- Provides a foundation for reliable
  data transmission protocols.
- Helps regulate sender transmission.

## Disadvantages

- More complex than Stop-and-Wait.
- Requires window management.
- Practical implementations require
  buffering and sequence numbers.
- Error recovery requires additional
  mechanisms.
- Poor window configuration can
  reduce communication efficiency.

## Stop-and-Wait vs Sliding Window

| Feature | Stop-and-Wait | Sliding Window |
|---------|---------------|----------------|
| Outstanding Frames | One | Multiple |
| Pipelining | No | Yes |
| Buffer Requirements | Low | Higher |
| Channel Utilization | Often lower | Generally higher |
| Implementation | Simple | More complex |
| Window Size | One | Configurable |

## Go-Back-N vs Selective Repeat

| Feature | Go-Back-N | Selective Repeat |
|---------|-----------|------------------|
| Retransmission | Lost frame and subsequent outstanding frames | Required frames only |
| Receiver Window | Typically one | Multiple frames |
| Out-of-Order Buffering | Generally no | Yes |
| Complexity | Lower | Higher |
| Buffer Requirements | Lower | Higher |

## Flow Control vs Congestion Control

Flow control prevents a sender from
overwhelming a receiver.

Congestion control regulates traffic
to prevent overloading the network.

Both mechanisms contribute to
efficient network communication,
but they solve different problems.

## Applications

Sliding window mechanisms are used in:

- Reliable data communication
- Data Link Layer protocols
- HDLC
- TCP flow control
- Network communication simulations
- Reliable file transfer
- Communication protocol design

TCP uses byte-oriented sliding windows
rather than the simple frame-oriented
model demonstrated in this experiment.

## Edge Cases

- Window size equal to one.
- Window size equal to total frames.
- Window size greater than total frames.
- Total frames equal to one.
- Final partially filled window.
- Invalid frame count.
- Invalid window size.
- Non-numeric input.

## Learning Outcomes

- Understand Data Link Layer flow control.
- Understand sender window management.
- Understand acknowledgments.
- Implement pipelined frame transmission.
- Understand window movement.
- Compare Stop-and-Wait and Sliding Window.
- Understand the fundamentals of ARQ.
- Distinguish flow control from
  congestion control.

## Result

A simple Sliding Window Protocol
has been implemented using C++.

The program demonstrates frame
transmission, acknowledgment processing
and sender window movement until
all frames are acknowledged.

## Verification

Compile and execute the program
locally to verify the expected outputs.

This program is an educational
simulation assuming reliable,
in-order frame delivery and
acknowledgment reception.

It does not implement real network
communication, frame loss, timers
or retransmission mechanisms.
