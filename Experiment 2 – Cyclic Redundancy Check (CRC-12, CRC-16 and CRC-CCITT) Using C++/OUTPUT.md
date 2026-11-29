# Experiment 2: Cyclic Redundancy Check - Output

## Program 2(A): CRC-12

Generator:

    1100000001111

Polynomial:

    x^12 + x^11 + x^3 + x^2 + x + 1

### Test Case 1: Single Character

Input:

    A
    0

Expected Output:

    Original Data: A
    Binary Data: 01000001
    CRC Remainder: 001111110011
    Transmitted Codeword: 01000001001111110011
    Receiver Remainder: 000000000000
    No error detected.

### Test Case 2: Single-Bit Error

Input:

    A
    1
    19

Expected Output:

    Corrupted Codeword: 01000001001111110010
    Receiver Remainder: 000000000001
    Error detected in received data.

### Test Case 3: Multiple Characters

Input:

    NETWORK
    0

Expected Behavior:

- Convert seven characters into 56 bits.
- Generate a 12-bit CRC remainder.
- Construct a 68-bit codeword.
- Receiver remainder contains 12 zeros.
- No error detected.

## Program 2(B): CRC-16

Generator:

    11000000000000101

Polynomial:

    x^16 + x^15 + x^2 + 1

### Test Case 1: Single Character

Input:

    A
    0

Expected Output:

    Original Data: A
    Binary Data: 01000001
    CRC Remainder: 0000000110000110
    Transmitted Codeword: 010000010000000110000110
    Receiver Remainder: 0000000000000000
    No error detected.

### Test Case 2: Single-Bit Error

Input:

    A
    1
    23

Expected Output:

    Corrupted Codeword: 010000010000000110000111
    Receiver Remainder: 0000000000000001
    Error detected in received data.

### Test Case 3: Multiple Characters

Input:

    NETWORK
    0

Expected Behavior:

- Convert seven characters into 56 bits.
- Generate a 16-bit CRC remainder.
- Construct a 72-bit codeword.
- Receiver remainder contains 16 zeros.
- No error detected.

## Program 2(C): CRC-CCITT

Generator:

    10001000000100001

Polynomial:

    x^16 + x^12 + x^5 + 1

### Test Case 1: Single Character

Input:

    A
    0

Expected Output:

    Original Data: A
    Binary Data: 01000001
    CRC Remainder: 0101100011100101
    Transmitted Codeword: 010000010101100011100101
    Receiver Remainder: 0000000000000000
    No error detected.

### Test Case 2: Single-Bit Error

Input:

    A
    1
    23

Expected Output:

    Corrupted Codeword: 010000010101100011100100
    Receiver Remainder: 0000000000000001
    Error detected in received data.

### Test Case 3: Multiple Characters

Input:

    NETWORK
    0

Expected Behavior:

- Convert seven characters into 56 bits.
- Generate a 16-bit CRC remainder.
- Construct a 72-bit codeword.
- Receiver remainder contains 16 zeros.
- No error detected.

## Common Edge Cases

### Empty Input

Input:

    Press Enter without entering data.

Expected Output:

    Input cannot be empty.

### Invalid Bit Position

Input:

    A
    1
    100

Expected Output:

    Invalid bit position.

### Negative Bit Position

Input:

    A
    1
    -1

Expected Output:

    Invalid bit position.

### Invalid Simulation Choice

Input:

    A
    5

Expected Output:

    Invalid choice.

### Input Containing Spaces

Input:

    HELLO WORLD
    0

Expected Behavior:

- Convert all 11 ASCII characters,
  including the space, into 88 bits.
- Generate the corresponding CRC.
- Receiver remainder contains only zeros.
- No error detected.

## Observation Table

| CRC Type | Data Bits for A | CRC Bits | Codeword Bits |
|----------|-----------------|----------|---------------|
| CRC-12 | 8 | 12 | 20 |
| CRC-16 | 8 | 16 | 24 |
| CRC-CCITT | 8 | 16 | 24 |

## Generator Comparison

| CRC Type | Generator | Remainder Length |
|----------|-----------|------------------|
| CRC-12 | 1100000001111 | 12 |
| CRC-16 | 11000000000000101 | 16 |
| CRC-CCITT | 10001000000100001 | 16 |

## Error Detection Observation

| Transmission Condition | Expected Result |
|------------------------|-----------------|
| Unchanged codeword | No error detected |
| Single-bit error | Error detected |
| Burst error of length at most generator degree | Error detected |
| Arbitrary multi-bit error | Detection depends on error pattern |

## Complexity Analysis

| Algorithm | Time Complexity | Working Space |
|-----------|-----------------|---------------|
| CRC-12 | O(nr) | O(n+r) |
| CRC-16 | O(nr) | O(n+r) |
| CRC-CCITT | O(nr) | O(n+r) |

For fixed generator degree r,
the time complexity is O(n).

## Observations

- CRC uses modulo-2 polynomial division.
- XOR replaces ordinary subtraction.
- The generator degree determines
  the number of CRC bits.
- Different generators may produce
  different remainders for the same data.
- An unchanged codeword produces
  a zero receiver remainder.
- A single-bit error produces a
  nonzero receiver remainder.
- CRC detects errors but does not
  normally correct them.
- A zero remainder does not guarantee
  the absence of all possible errors.

## Result

CRC-12, CRC-16 and CRC-CCITT algorithms
have been implemented using C++.

The expected outputs demonstrate CRC
generation, codeword construction,
receiver verification and simulated
transmission error detection.

## Verification Status

The documented outputs are expected
results for the specified polynomial
division conventions.

Actual compilation and execution are
required for verification.



How to compile and execute
Open your terminal inside the repository.
cd 02_Cyclic_Redundancy_Check


Program 2(A): CRC-12
g++ -std=c++17 CRC12.cpp -o CRC12
./CRC12


Program 2(B): CRC-16
g++ -std=c++17 CRC16.cpp -o CRC16
./CRC16


Program 2(C): CRC-CCITT
g++ -std=c++17 CRC_CCITT.cpp -o CRC_CCITT
./CRC_CCITT


For Windows PowerShell:
.\CRC12.exe
.\CRC16.exe
.\CRC_CCITT.exe
