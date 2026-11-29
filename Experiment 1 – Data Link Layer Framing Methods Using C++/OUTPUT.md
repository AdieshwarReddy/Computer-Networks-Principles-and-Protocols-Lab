# Experiment 1: Data Link Layer Framing - Output

## Program 1(A): Character Count

### Test Case 1: Multiple Frames

Input:

    3
    HELLO
    WORLD
    NETWORK

Expected Output:

    Sender Side:
    Frame 1 | Data: HELLO | Count: 6
    Frame 2 | Data: WORLD | Count: 6
    Frame 3 | Data: NETWORK | Count: 8

    Transmitted Frames:
    [6]HELLO [6]WORLD [8]NETWORK

    Receiver Side:
    Frame 1: HELLO
    Frame 2: WORLD
    Frame 3: NETWORK

### Test Case 2: Single Frame

Input:

    1
    COMPUTER

Expected Output:

    Transmitted Frames:
    [9]COMPUTER

    Receiver Side:
    Frame 1: COMPUTER

### Test Case 3: Data Containing Spaces

Input:

    1
    HELLO WORLD

Expected Output:

    Transmitted Frames:
    [12]HELLO WORLD

    Receiver Side:
    Frame 1: HELLO WORLD

### Test Case 4: Single Character

Input:

    1
    A

Expected Output:

    Transmitted Frames:
    [2]A

    Receiver Side:
    Frame 1: A

### Test Case 5: Empty Payload

Input:

    1

Enter an empty line for the payload.

Expected Output:

    Transmitted Frames:
    [1]

    Receiver Side:
    Frame 1:

### Test Case 6: Invalid Frame Count

Input:

    0

Expected Output:

    Invalid number of frames.

## Character Count Observation Table

| Payload | Payload Length | Frame Count |
|---------|----------------|-------------|
| HELLO | 5 | 6 |
| WORLD | 5 | 6 |
| NETWORK | 7 | 8 |
| COMPUTER | 8 | 9 |
| HELLO WORLD | 11 | 12 |
| A | 1 | 2 |
| Empty | 0 | 1 |

## Program 1(B): Character Stuffing

Special Characters:

    FLAG = F
    ESC = E

### Test Case 1: Flag and Escape Characters

Input:

    ABFEC

Expected Output:

    Original Data: ABFEC
    Stuffed Frame: FABEFEECF
    Original Length: 5
    Frame Length: 9
    Inserted Escape Characters: 2
    Destuffed Data: ABFEC
    Data recovered successfully.

### Test Case 2: No Reserved Characters

Input:

    ABCD

Expected Output:

    Stuffed Frame: FABCDF
    Inserted Escape Characters: 0
    Destuffed Data: ABCD

### Test Case 3: Flag Character Only

Input:

    F

Expected Output:

    Stuffed Frame: FEFF
    Inserted Escape Characters: 1
    Destuffed Data: F

### Test Case 4: Escape Character Only

Input:

    E

Expected Output:

    Stuffed Frame: FEEF
    Inserted Escape Characters: 1
    Destuffed Data: E

### Test Case 5: Multiple Flag Characters

Input:

    FFF

Expected Output:

    Stuffed Frame: FEFEFEFF
    Inserted Escape Characters: 3
    Destuffed Data: FFF

### Test Case 6: Multiple Escape Characters

Input:

    EEE

Expected Output:

    Stuffed Frame: FEEEEEEF
    Inserted Escape Characters: 3
    Destuffed Data: EEE

### Test Case 7: Empty Payload

Input:

    Press Enter without entering data.

Expected Output:

    Stuffed Frame: FF
    Inserted Escape Characters: 0
    Destuffed Data:

## Character Stuffing Observation Table

| Original Data | Stuffed Frame | Extra Escape Characters |
|---------------|---------------|-------------------------|
| ABFEC | FABEFEECF | 2 |
| ABCD | FABCDF | 0 |
| F | FEFF | 1 |
| E | FEEF | 1 |
| FFF | FEFEFEFF | 3 |
| EEE | FEEEEEEF | 3 |
| Empty | FF | 0 |

## Program 1(C): Bit Stuffing

Flag Pattern:

    01111110

### Test Case 1: Six Consecutive Ones

Input:

    111111

Expected Output:

    Original Data: 111111
    Stuffed Data: 1111101
    Transmitted Frame: 01111110111110101111110
    Original Length: 6
    Stuffed Data Length: 7
    Inserted Zero Bits: 1
    Destuffed Data: 111111
    Data recovered successfully.

### Test Case 2: Five Consecutive Ones

Input:

    11111

Expected Output:

    Stuffed Data: 111110
    Inserted Zero Bits: 1
    Destuffed Data: 11111

### Test Case 3: Four Consecutive Ones

Input:

    1111

Expected Output:

    Stuffed Data: 1111
    Inserted Zero Bits: 0
    Destuffed Data: 1111

### Test Case 4: Ten Consecutive Ones

Input:

    1111111111

Expected Output:

    Stuffed Data: 111110111110
    Inserted Zero Bits: 2
    Destuffed Data: 1111111111

### Test Case 5: Flag Pattern in Payload

Input:

    01111110

Expected Output:

    Stuffed Data: 011111010
    Inserted Zero Bits: 1
    Destuffed Data: 01111110

### Test Case 6: Alternating Bits

Input:

    10101010

Expected Output:

    Stuffed Data: 10101010
    Inserted Zero Bits: 0
    Destuffed Data: 10101010

### Test Case 7: All Zeros

Input:

    00000000

Expected Output:

    Stuffed Data: 00000000
    Inserted Zero Bits: 0
    Destuffed Data: 00000000

### Test Case 8: Five Ones Followed by Zero

Input:

    111110

Expected Output:

    Stuffed Data: 1111100
    Inserted Zero Bits: 1
    Destuffed Data: 111110

### Test Case 9: Invalid Binary Input

Input:

    110201

Expected Output:

    Invalid input. Enter only 0s and 1s.

### Test Case 10: Empty Payload

Input:

    Press Enter without entering data.

Expected Output:

    Stuffed Data:
    Transmitted Frame: 0111111001111110
    Inserted Zero Bits: 0
    Destuffed Data:

## Bit Stuffing Observation Table

| Original Data | Stuffed Data | Inserted Zeros |
|---------------|--------------|----------------|
| 111111 | 1111101 | 1 |
| 11111 | 111110 | 1 |
| 1111 | 1111 | 0 |
| 1111111111 | 111110111110 | 2 |
| 01111110 | 011111010 | 1 |
| 10101010 | 10101010 | 0 |
| 00000000 | 00000000 | 0 |
| 111110 | 1111100 | 1 |

## Complexity Analysis

| Algorithm | Time Complexity | Space Including Output |
|-----------|-----------------|------------------------|
| Character Count | O(n) | O(n) |
| Character Stuffing | O(n) | O(n) |
| Bit Stuffing | O(n) | O(n) |

## Observations

- Character Count uses a length field.
- Character Stuffing uses escape characters.
- Bit Stuffing inserts zeros after five
  consecutive one bits.
- Stuffing prevents reserved flag patterns
  from being confused with frame boundaries.
- Destuffing recovers the original payload.
- Framing overhead depends on the method
  and the contents of the payload.
- Invalid binary data is rejected.
- Empty payloads are supported by
  these educational implementations.

## Result

Character Count, Character Stuffing
and Bit Stuffing framing techniques
have been implemented using C++.

The expected outputs demonstrate
frame generation, transmission
representation and payload recovery.

## Verification Status

The documented outputs are expected
results based on logical dry runs.

Actual compilation and execution are
required for verification.
