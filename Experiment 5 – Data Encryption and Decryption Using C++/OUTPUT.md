# Experiment 5: Data Encryption and Decryption - Output

## Algorithm

Caesar Cipher

## Test Case 1: Encryption and Decryption

### Input

    3
    Hello World
    3
    4

### Expected Output

    Normalized Key: 3

    Encryption and Decryption Result:
    Original Message: Hello World
    Encrypted Message: Khoor Zruog
    Decrypted Message: Hello World
    Verification: Successful

## Test Case 2: Encryption Only

### Input

    1
    NETWORK
    3
    4

### Expected Output

    Normalized Key: 3

    Encryption Result:
    Original Message: NETWORK
    Encrypted Message: QHWZRUN

## Test Case 3: Decryption Only

### Input

    2
    QHWZRUN
    3
    4

### Expected Output

    Normalized Key: 3

    Decryption Result:
    Encrypted Message: QHWZRUN
    Decrypted Message: NETWORK

## Test Case 4: Alphabet Wraparound

### Input

    3
    XYZ xyz
    3
    4

### Expected Output

    Normalized Key: 3

    Original Message: XYZ xyz
    Encrypted Message: ABC abc
    Decrypted Message: XYZ xyz
    Verification: Successful

## Test Case 5: Numbers and Special Characters

### Input

    3
    Hello123! @World
    3
    4

### Expected Output

    Normalized Key: 3

    Original Message: Hello123! @World
    Encrypted Message: Khoor123! @Zruog
    Decrypted Message: Hello123! @World
    Verification: Successful

## Test Case 6: Zero Shift Key

### Input

    3
    COMPUTER
    0
    4

### Expected Output

    Normalized Key: 0

    Original Message: COMPUTER
    Encrypted Message: COMPUTER
    Decrypted Message: COMPUTER
    Verification: Successful

## Test Case 7: Shift Key Greater Than 26

### Input

    3
    HELLO
    29
    4

### Expected Output

    Normalized Key: 3

    Original Message: HELLO
    Encrypted Message: KHOOR
    Decrypted Message: HELLO
    Verification: Successful

## Test Case 8: Negative Shift Key

### Input

    3
    HELLO
    -3
    4

### Expected Output

    Normalized Key: 23

    Original Message: HELLO
    Encrypted Message: EBIIL
    Decrypted Message: HELLO
    Verification: Successful

## Test Case 9: Full Alphabet Rotation

### Input

    3
    NETWORK
    26
    4

### Expected Output

    Normalized Key: 0

    Original Message: NETWORK
    Encrypted Message: NETWORK
    Decrypted Message: NETWORK
    Verification: Successful

## Test Case 10: Single Character

### Input

    3
    Z
    1
    4

### Expected Output

    Normalized Key: 1

    Original Message: Z
    Encrypted Message: A
    Decrypted Message: Z
    Verification: Successful

## Test Case 11: ROT13

### Input

    3
    HELLO
    13
    4

### Expected Output

    Normalized Key: 13

    Original Message: HELLO
    Encrypted Message: URYYB
    Decrypted Message: HELLO
    Verification: Successful

## Test Case 12: Empty Message

Select option 3 and press Enter
without entering a plaintext message.

Enter shift key 3.

Expected Behavior:

- Original message is empty.
- Encrypted message is empty.
- Decrypted message is empty.
- Verification is successful.

## Test Case 13: Invalid Menu Selection

### Input

    8
    4

### Expected Output

    Invalid choice.

The program displays the menu again.

## Test Case 14: Invalid Key

### Input

    1
    HELLO
    abc
    4

### Expected Output

    Invalid key.

The program displays the menu again.

## Observation Table

| Plaintext | Key | Ciphertext | Decrypted Text |
|-----------|-----|------------|----------------|
| HELLO | 3 | KHOOR | HELLO |
| NETWORK | 3 | QHWZRUN | NETWORK |
| ABC | 1 | BCD | ABC |
| XYZ | 3 | ABC | XYZ |
| HELLO | -3 | EBIIL | HELLO |
| HELLO | 29 | KHOOR | HELLO |
| HELLO | 13 | URYYB | HELLO |
| COMPUTER | 0 | COMPUTER | COMPUTER |
| NETWORK | 26 | NETWORK | NETWORK |
| Hello World | 3 | Khoor Zruog | Hello World |

## Complexity Analysis

| Operation | Time Complexity | Auxiliary Space |
|-----------|-----------------|-----------------|
| Encryption | O(N) | O(N) |
| Decryption | O(N) | O(N) |
| Key Normalization | O(1) | O(1) |

## Observations

- Encryption converts plaintext into ciphertext.
- Decryption recovers the original plaintext.
- Caesar Cipher shifts alphabetic characters.
- The shift key determines the substitution.
- Modulo arithmetic handles alphabet wraparound.
- Uppercase and lowercase letters are preserved.
- Spaces, numbers and punctuation are unchanged.
- Negative and large keys are normalized.
- A zero shift does not modify the message.
- Caesar Cipher is not suitable for
  protecting sensitive information.

## Result

Data encryption and decryption using
the Caesar Cipher algorithm have been
implemented using C++.

The expected outputs demonstrate
successful encryption, decryption,
key normalization and plaintext recovery.

## Verification Status

The documented outputs are expected
results based on logical dry runs.

Actual compilation and execution are
required for verification.
