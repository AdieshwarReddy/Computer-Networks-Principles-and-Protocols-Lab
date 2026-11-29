# Experiment 2: Cyclic Redundancy Check

## Aim

To implement error detection on a given
set of characters using the following
CRC generator polynomials:

1. CRC-12
2. CRC-16
3. CRC-CCITT

## Software Requirements

- C++17 compatible compiler
- Visual Studio Code or any C++ IDE
- Command Prompt or Terminal

## Theory

### Transmission Errors

During data transmission, information
may become corrupted due to noise,
interference or other communication
channel disturbances.

Error detection techniques help identify
whether received data has been corrupted.

## Types of Transmission Errors

### Single-Bit Error

Only one bit of the transmitted data
is changed.

Original data:

    10110101

Received data:

    10100101

### Burst Error

Two or more bits are corrupted within
a sequence of transmitted bits.

Original data:

    10110101

Received data:

    10001101

The burst length is measured from the
first corrupted bit to the last
corrupted bit, inclusive.

## Error Detection Techniques

Common error detection techniques include:

- Parity Check
- Two-Dimensional Parity
- Checksum
- Cyclic Redundancy Check

## Cyclic Redundancy Check

Cyclic Redundancy Check (CRC) is an
error detection technique that uses
polynomial division over binary values.

The sender calculates a remainder using
a predefined generator polynomial.

This remainder is appended to the
original data before transmission.

The receiver divides the received
codeword by the same generator.

A nonzero remainder indicates that
an error has been detected.

A zero remainder means that no error
has been detected, but does not guarantee
that the data is error-free.

## Important Terminology

### Dataword

The original binary data that must
be transmitted.

### Generator Polynomial

A predefined binary polynomial used
to calculate the CRC remainder.

### CRC Remainder

The redundant bits obtained after
performing modulo-2 division.

### Codeword

The original dataword followed by
the calculated CRC remainder.

### Syndrome

The remainder obtained when the
receiver divides the received codeword
by the generator polynomial.

## Modulo-2 Arithmetic

CRC uses modulo-2 arithmetic.

Addition and subtraction are performed
using the XOR operation without carry
or borrow.

## XOR Truth Table

| A | B | A XOR B |
|---|---|---------|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

## Generator Polynomials

### CRC-12

Polynomial:

    G(x) = x^12 + x^11 + x^3 + x^2 + x + 1

Binary representation:

    1100000001111

Degree:

    12

CRC remainder length:

    12 bits

### CRC-16

Polynomial:

    G(x) = x^16 + x^15 + x^2 + 1

Binary representation:

    11000000000000101

Degree:

    16

CRC remainder length:

    16 bits

### CRC-CCITT

Polynomial:

    G(x) = x^16 + x^12 + x^5 + 1

Binary representation:

    10001000000100001

Degree:

    16

CRC remainder length:

    16 bits

## Polynomial Comparison

| CRC Type | Polynomial Hex Value | Degree | Generator Length |
|----------|----------------------|--------|------------------|
| CRC-12 | 0x80F | 12 | 13 bits |
| CRC-16 | 0x8005 | 16 | 17 bits |
| CRC-CCITT | 0x1021 | 16 | 17 bits |

The hexadecimal values omit the
implicit highest-degree coefficient.

## Implementation Convention

These programs demonstrate direct
polynomial division with:

- Initial remainder: zero
- Input reflection: disabled
- Output reflection: disabled
- Final XOR: zero
- Input bytes processed most significant bit first

Named CRC standards can use different
initial values, reflection settings
and final XOR values.

Therefore, these educational polynomial
implementations may produce different
results from other named CRC variants.

## Character-to-Binary Conversion

The input characters are converted
into their 8-bit byte representations.

Example:

    Character: A
    Decimal value: 65
    Binary value: 01000001

    Character: B
    Decimal value: 66
    Binary value: 01000010

Combined binary data:

    0100000101000010

## CRC Generation at Sender

1. Read the original character data.
2. Convert each character into 8 bits.
3. Select the generator polynomial.
4. Determine the generator degree r.
5. Append r zero bits to the dataword.
6. Perform modulo-2 division.
7. Obtain the r-bit CRC remainder.
8. Append the remainder to the original dataword.
9. Transmit the resulting codeword.

## CRC Verification at Receiver

1. Receive the transmitted codeword.
2. Divide it using the same generator.
3. Obtain the remainder.
4. If all remainder bits are zero,
   report that no error was detected.
5. Otherwise, report that an error
   was detected.

## General CRC Algorithm

1. Start.
2. Read the input character data.
3. Convert the data into binary.
4. Initialize the generator polynomial.
5. Append zeros according to the degree.
6. Examine each dividend bit.
7. If the current bit is one,
   XOR the generator with the
   corresponding dividend segment.
8. Move to the next bit.
9. Repeat until division is complete.
10. Extract the CRC remainder.
11. Construct the transmitted codeword.
12. Perform receiver-side verification.
13. Optionally simulate a bit error.
14. Display the verification result.
15. Stop.

## Pseudocode

    data = convertCharactersToBinary(message)

    r = length(generator) - 1

    dividend = data + r zero bits

    for i = 0 to length(data) - 1:

        if dividend[i] == 1:

            for j = 0 to length(generator) - 1:

                dividend[i + j] =
                    dividend[i + j] XOR generator[j]

    remainder = last r bits of dividend

    codeword = data + remainder

    syndrome = modulo2Division(codeword, generator)

    if syndrome contains only zeros:

        print "No error detected"

    else:

        print "Error detected"

## Simple CRC Division Example

Consider a smaller generator for
understanding the division process.

Dataword:

    1101

Generator:

    1011

Generator degree:

    3

Append three zeros:

    1101000

Modulo-2 division:

    1101000
    1011000
    -------
    0110000
    0101100
    -------
    0011100
    0010110
    -------
    0001010
    0001011
    -------
    0000001

CRC remainder:

    001

Transmitted codeword:

    1101001

Receiver remainder for an unchanged
codeword:

    000

## Error Detection Capability

CRC error detection depends on the
selected generator polynomial and
the structure of the error.

A suitable degree-r CRC generator
with a nonzero constant term detects
all burst errors of length at most r.

The generators used in this experiment
also detect all single-bit errors.

All three selected polynomials contain
the factor (x + 1), which allows them
to detect errors involving an odd
number of flipped bits.

However, some multi-bit error patterns
can remain undetected.

## Advantages

- Effective transmission error detection.
- Detects all single-bit errors with
  the selected generator polynomials.
- Strong burst error detection capability.
- Efficient hardware implementation.
- Widely used in communication systems.
- Supports verification of data integrity
  against accidental corruption.

## Disadvantages

- CRC does not normally correct errors.
- Adds redundant bits to transmitted data.
- Some error patterns remain undetected.
- Sender and receiver must agree on
  the CRC parameters.
- CRC does not provide cryptographic
  authentication or confidentiality.

## CRC vs Parity vs Checksum

| Feature | Parity | Checksum | CRC |
|---------|--------|----------|-----|
| Main Operation | Bit counting | Arithmetic addition | Polynomial division |
| Complexity | Low | Moderate | Moderate |
| Burst Error Detection | Limited | Depends on algorithm | Strong |
| Error Correction | No | No | No |
| Redundancy | Usually 1 bit | Variable | Generator degree |

## Complexity Analysis

Let:

- n = number of input data bits
- r = degree of generator polynomial

| Operation | Complexity |
|-----------|------------|
| Character-to-Binary Conversion | O(n) |
| CRC Generation | O(nr) |
| CRC Verification | O(nr) |
| Working Storage | O(n+r) |

For a fixed generator polynomial,
r is constant and the running time
is linear in the input length.

## Applications

- Ethernet frame error detection
- USB communication
- Storage devices
- Serial communication
- Wireless communication
- Industrial communication protocols
- File integrity checks
- Embedded systems
- Network packet transmission

Different protocols use different
CRC polynomials and parameter settings.

## Edge Cases

- Single-character input.
- Multiple-character input.
- Input containing spaces.
- Empty input.
- Single-bit corruption.
- Corruption of CRC bits.
- Invalid bit position.
- Unchanged transmitted codeword.

## Learning Outcomes

- Understand transmission errors.
- Understand polynomial representation.
- Perform modulo-2 division.
- Generate CRC check bits.
- Construct transmitted codewords.
- Verify received data.
- Simulate transmission errors.
- Compare different CRC polynomials.

## Result

CRC-12, CRC-16 and CRC-CCITT polynomial
division algorithms have been implemented
using C++.

The programs demonstrate character-to-binary
conversion, CRC generation, codeword
construction and receiver-side error
detection.

## Verification

Compile and execute all three programs
locally to verify the expected outputs.

These programs are educational CRC
implementations rather than complete
implementations of specific communication
protocol standards.
