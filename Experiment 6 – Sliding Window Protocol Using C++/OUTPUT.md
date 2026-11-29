# Experiment 6: Sliding Window Protocol - Output

## Test Case 1: Normal Sliding Window

### Input

    5
    3

### Expected Output

    Total Frames: 5
    Window Size: 3

    Sender: Frame 1 transmitted.
    Outstanding Window: [1]

    Sender: Frame 2 transmitted.
    Outstanding Window: [1, 2]

    Sender: Frame 3 transmitted.
    Outstanding Window: [1, 2, 3]

    Receiver: ACK 1 received by sender.
    Sender: Window slides forward.
    Outstanding Window: [2, 3]

    Sender: Frame 4 transmitted.
    Outstanding Window: [2, 3, 4]

    Receiver: ACK 2 received by sender.
    Sender: Window slides forward.
    Outstanding Window: [3, 4]

    Sender: Frame 5 transmitted.
    Outstanding Window: [3, 4, 5]

    Receiver: ACK 3 received by sender.
    Sender: Window slides forward.
    Outstanding Window: [4, 5]

    Receiver: ACK 4 received by sender.
    Sender: Window slides forward.
    Outstanding Window: [5]

    Receiver: ACK 5 received by sender.
    Sender: Window slides forward.
    Outstanding Window: []

    TRANSMISSION SUMMARY

    Total Frames: 5
    Window Size: 3
    Frames Transmitted: 5
    Frames Acknowledged: 5
    Maximum Outstanding Frames: 3
    Frames Remaining: 0
    Transmission Status: Successful

## Test Case 2: Window Size Equal to One

### Input

    4
    1

### Expected Transmission Sequence

    Send Frame 1
    Receive ACK 1

    Send Frame 2
    Receive ACK 2

    Send Frame 3
    Receive ACK 3

    Send Frame 4
    Receive ACK 4

### Expected Summary

    Total Frames: 4
    Window Size: 1
    Frames Transmitted: 4
    Frames Acknowledged: 4
    Maximum Outstanding Frames: 1
    Frames Remaining: 0
    Transmission Status: Successful

### Observation

A window size of one demonstrates
Stop-and-Wait flow control behavior.

## Test Case 3: Window Equal to Total Frames

### Input

    5
    5

### Expected Initial Transmission

    Frame 1
    Frame 2
    Frame 3
    Frame 4
    Frame 5

### Expected Summary

    Total Frames: 5
    Window Size: 5
    Frames Transmitted: 5
    Frames Acknowledged: 5
    Maximum Outstanding Frames: 5
    Frames Remaining: 0
    Transmission Status: Successful

## Test Case 4: Window Greater Than Total Frames

### Input

    3
    5

### Expected Summary

    Total Frames: 3
    Window Size: 5
    Frames Transmitted: 3
    Frames Acknowledged: 3
    Maximum Outstanding Frames: 3
    Frames Remaining: 0
    Transmission Status: Successful

### Observation

The sender transmits only the
available frames, even when the
window size is larger.

## Test Case 5: Single Frame

### Input

    1
    3

### Expected Summary

    Total Frames: 1
    Window Size: 3
    Frames Transmitted: 1
    Frames Acknowledged: 1
    Maximum Outstanding Frames: 1
    Frames Remaining: 0
    Transmission Status: Successful

## Test Case 6: Larger Frame Sequence

### Input

    10
    4

### Expected Summary

    Total Frames: 10
    Window Size: 4
    Frames Transmitted: 10
    Frames Acknowledged: 10
    Maximum Outstanding Frames: 4
    Frames Remaining: 0
    Transmission Status: Successful

## Test Case 7: Invalid Frame Count

### Input

    0

### Expected Output

    Invalid number of frames.

## Test Case 8: Negative Frame Count

### Input

    -5

### Expected Output

    Invalid number of frames.

## Test Case 9: Invalid Window Size

### Input

    5
    0

### Expected Output

    Invalid window size.

## Test Case 10: Negative Window Size

### Input

    5
    -2

### Expected Output

    Invalid window size.

## Test Case 11: Non-Numeric Input

### Input

    abc

### Expected Output

    Invalid number of frames.

## Observation Table

| Total Frames | Window Size | Transmitted | Acknowledged | Maximum Outstanding | Status |
|--------------|-------------|-------------|--------------|---------------------|--------|
| 5 | 3 | 5 | 5 | 3 | Successful |
| 4 | 1 | 4 | 4 | 1 | Successful |
| 5 | 5 | 5 | 5 | 5 | Successful |
| 3 | 5 | 3 | 3 | 3 | Successful |
| 1 | 3 | 1 | 1 | 1 | Successful |
| 10 | 4 | 10 | 10 | 4 | Successful |

## Window Movement Observation

For five frames and a window size of three:

| Event | Outstanding Frames |
|-------|--------------------|
| Initial transmission | 1, 2, 3 |
| ACK 1 | 2, 3 |
| Send Frame 4 | 2, 3, 4 |
| ACK 2 | 3, 4 |
| Send Frame 5 | 3, 4, 5 |
| ACK 3 | 4, 5 |
| ACK 4 | 5 |
| ACK 5 | Empty |

## Complexity Analysis

| Operation | Complexity |
|-----------|------------|
| Frame Transmission | O(N) |
| ACK Processing | O(N) |
| Core Simulation | O(N) |
| Full Window Display | O(N * min(N, W)) |
| Auxiliary Working Space | O(1) |

## Observations

- Multiple frames can be transmitted
  without waiting for individual ACKs.
- The number of outstanding frames
  never exceeds the window size.
- Acknowledgments move the sender
  window forward.
- Newly available window space allows
  additional frames to be transmitted.
- A window size of one demonstrates
  Stop-and-Wait behavior.
- A window larger than the frame count
  does not generate additional frames.
- All frames are acknowledged in the
  reliable transmission model.
- No actual frame buffers are allocated.
- The simulation does not model
  frame loss or retransmissions.

## Result

The Sliding Window Protocol has been
implemented using C++.

The expected outputs demonstrate
successful frame transmission,
acknowledgment processing and
sender window movement.

## Verification Status

The documented outputs are expected
results based on logical dry runs.

Actual compilation and execution
are required for verification.
