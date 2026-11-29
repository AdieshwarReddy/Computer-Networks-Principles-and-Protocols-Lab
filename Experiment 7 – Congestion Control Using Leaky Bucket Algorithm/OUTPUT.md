# Experiment 7: Leaky Bucket Algorithm - Output

## Test Case 1: Normal Traffic with Overflow

### Input

    Bucket Capacity: 10
    Output Rate: 4
    Number of Intervals: 5

    Incoming Traffic:
    6 8 3 12 2

### Expected Output

| Time | Incoming | Accepted | Dropped | Sent | Remaining |
|------|----------|----------|---------|------|-----------|
| 1 | 6 | 6 | 0 | 4 | 2 |
| 2 | 8 | 8 | 0 | 4 | 6 |
| 3 | 3 | 3 | 0 | 4 | 5 |
| 4 | 12 | 5 | 7 | 4 | 6 |
| 5 | 2 | 2 | 0 | 4 | 4 |
| 6 | 0 | 0 | 0 | 4 | 0 |

### Transmission Summary

    Total Incoming Data: 31
    Total Accepted Data: 24
    Total Dropped Data: 7
    Total Transmitted Data: 24
    Final Bucket Occupancy: 0
    Total Time Intervals: 6
    Data Drop Percentage: 22.58%
    Successful Transmission: 77.42%
    Data Accounting: Verified

## Test Case 2: Traffic Without Overflow

### Input

    10
    5
    4
    2
    4
    3
    5

### Expected Output

| Time | Incoming | Accepted | Dropped | Sent | Remaining |
|------|----------|----------|---------|------|-----------|
| 1 | 2 | 2 | 0 | 2 | 0 |
| 2 | 4 | 4 | 0 | 4 | 0 |
| 3 | 3 | 3 | 0 | 3 | 0 |
| 4 | 5 | 5 | 0 | 5 | 0 |

### Expected Summary

    Total Incoming Data: 14
    Total Accepted Data: 14
    Total Dropped Data: 0
    Total Transmitted Data: 14
    Final Bucket Occupancy: 0
    Total Time Intervals: 4
    Data Drop Percentage: 0.00%
    Successful Transmission: 100.00%

## Test Case 3: Heavy Traffic

### Input

    10
    3
    3
    15
    12
    20

### Expected Output

| Time | Incoming | Accepted | Dropped | Sent | Remaining |
|------|----------|----------|---------|------|-----------|
| 1 | 15 | 10 | 5 | 3 | 7 |
| 2 | 12 | 3 | 9 | 3 | 7 |
| 3 | 20 | 3 | 17 | 3 | 7 |
| 4 | 0 | 0 | 0 | 3 | 4 |
| 5 | 0 | 0 | 0 | 3 | 1 |
| 6 | 0 | 0 | 0 | 1 | 0 |

### Expected Summary

    Total Incoming Data: 47
    Total Accepted Data: 16
    Total Dropped Data: 31
    Total Transmitted Data: 16
    Final Bucket Occupancy: 0
    Total Time Intervals: 6
    Data Drop Percentage: 65.96%
    Successful Transmission: 34.04%

## Test Case 4: No Incoming Traffic

### Input

    10
    4
    3
    0
    0
    0

### Expected Summary

    Total Incoming Data: 0
    Total Accepted Data: 0
    Total Dropped Data: 0
    Total Transmitted Data: 0
    Final Bucket Occupancy: 0
    Total Time Intervals: 3
    Data Drop Percentage: N/A
    Successful Transmission: N/A

## Test Case 5: Output Rate Greater Than Capacity

### Input

    5
    10
    3
    4
    8
    2

### Expected Output

| Time | Incoming | Accepted | Dropped | Sent | Remaining |
|------|----------|----------|---------|------|-----------|
| 1 | 4 | 4 | 0 | 4 | 0 |
| 2 | 8 | 5 | 3 | 5 | 0 |
| 3 | 2 | 2 | 0 | 2 | 0 |

### Expected Summary

    Total Incoming Data: 14
    Total Accepted Data: 11
    Total Dropped Data: 3
    Total Transmitted Data: 11
    Final Bucket Occupancy: 0
    Total Time Intervals: 3
    Data Drop Percentage: 21.43%
    Successful Transmission: 78.57%

## Test Case 6: Incoming Traffic Equal to Output Rate

### Input

    10
    4
    3
    4
    4
    4

### Expected Summary

    Total Incoming Data: 12
    Total Accepted Data: 12
    Total Dropped Data: 0
    Total Transmitted Data: 12
    Final Bucket Occupancy: 0
    Total Time Intervals: 3
    Data Drop Percentage: 0.00%
    Successful Transmission: 100.00%

## Test Case 7: Single Large Traffic Burst

### Input

    10
    3
    1
    20

### Expected Output

| Time | Incoming | Accepted | Dropped | Sent | Remaining |
|------|----------|----------|---------|------|-----------|
| 1 | 20 | 10 | 10 | 3 | 7 |
| 2 | 0 | 0 | 0 | 3 | 4 |
| 3 | 0 | 0 | 0 | 3 | 1 |
| 4 | 0 | 0 | 0 | 1 | 0 |

### Expected Summary

    Total Incoming Data: 20
    Total Accepted Data: 10
    Total Dropped Data: 10
    Total Transmitted Data: 10
    Final Bucket Occupancy: 0
    Total Time Intervals: 4
    Data Drop Percentage: 50.00%
    Successful Transmission: 50.00%

## Test Case 8: Invalid Bucket Capacity

### Input

    0

### Expected Output

    Invalid bucket capacity.

## Test Case 9: Invalid Output Rate

### Input

    10
    0

### Expected Output

    Invalid output rate.

## Test Case 10: Negative Incoming Data

### Input

    10
    4
    1
    -5

### Expected Output

    Invalid incoming data.

## Test Case 11: Invalid Number of Intervals

### Input

    10
    4
    0

### Expected Output

    Invalid number of intervals.

## Observation Table

| Test | Incoming | Transmitted | Dropped | Drop Percentage |
|------|----------|-------------|---------|-----------------|
| Normal Traffic | 31 | 24 | 7 | 22.58% |
| Light Traffic | 14 | 14 | 0 | 0.00% |
| Heavy Traffic | 47 | 16 | 31 | 65.96% |
| No Traffic | 0 | 0 | 0 | N/A |
| High Output Rate | 14 | 11 | 3 | 21.43% |
| Balanced Traffic | 12 | 12 | 0 | 0.00% |
| Single Burst | 20 | 10 | 10 | 50.00% |

## Complexity Analysis

| Operation | Complexity |
|-----------|------------|
| Process One Interval | O(1) |
| Process N Intervals | O(N) |
| Drain Remaining Data | O(ceil(B/R)) |
| Worst-Case Time | O(N + ceil(B/R)) |
| Algorithm Working Space | O(1) |
| Complete Program Space | O(N) |

The complete program stores the input
traffic in a vector of N elements.

## Observations

- Incoming traffic may vary across intervals.
- Outgoing traffic is limited by the
  configured output rate.
- Bucket occupancy never exceeds capacity.
- Excess incoming data is discarded.
- Buffered data is transmitted in
  subsequent intervals.
- Heavy traffic may increase data loss.
- Larger buffers can absorb larger bursts.
- Higher output rates can reduce
  accumulated traffic.
- All accepted data is eventually
  transmitted by the simulation.
- Final bucket occupancy becomes zero.
- Zero incoming traffic is handled
  without division by zero.

## Data Conservation

At every interval:

    Total Incoming =
        Total Dropped +
        Total Transmitted +
        Current Bucket Occupancy

After completely draining the bucket:

    Total Incoming =
        Total Dropped +
        Total Transmitted

This relationship is used to verify
the data accounting of the simulation.

## Result

The Leaky Bucket Algorithm has been
implemented using C++.

The expected outputs demonstrate
traffic shaping, buffer management,
controlled transmission, overflow
handling and data conservation.

## Verification Status

The documented outputs are expected
results based on logical calculations.

Actual compilation and execution are
required for verification.
