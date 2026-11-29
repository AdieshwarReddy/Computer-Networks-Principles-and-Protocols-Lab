# Experiment 1: Data Link Layer Framing Methods

## Aim

To implement the following data link layer
framing techniques using C++:

1. Character Count
2. Character Stuffing
3. Bit Stuffing

## Software Requirements

- C++17 compatible compiler
- Visual Studio Code or any C++ IDE
- Command Prompt or Terminal

## Theory

### Data Link Layer

The Data Link Layer is the second layer
of the OSI reference model.

It is responsible for transferring frames
between directly connected network devices.

## Functions of the Data Link Layer

- Framing
- Physical addressing
- Error detection
- Flow control
- Media access control
- Link-level communication

## Framing

Framing is the process of dividing a
continuous stream of data into smaller
identifiable units called frames.

Each frame may contain control information
along with the actual data.

## General Frame Structure

    +--------+---------+---------+
    | Header | Payload | Trailer |
    +--------+---------+---------+

Header:
Contains control information such as
addresses and frame identification.

Payload:
Contains the actual transmitted data.

Trailer:
May contain error detection information.

## Need for Framing

- Identifies frame boundaries.
- Organizes continuous data streams.
- Supports reliable communication.
- Helps implement error detection.
- Enables efficient data transmission.
- Supports flow control.

## Framing Techniques

1. Character Count
2. Character Stuffing
3. Bit Stuffing
4. Physical Layer Coding Violations

This experiment implements the first
three framing techniques.

# Experiment 1(A): Character Count

## Definition

Character Count is a framing technique
in which a count field specifies the
length of the frame.

The receiver uses this count to identify
where the current frame ends and the
next frame begins.

In this implementation, the count includes
one logical count field and all payload
characters.

## Example

Payload:

    HELLO

Payload length:

    5

Frame count:

    5 + 1 = 6

Encoded frame:

    [6]HELLO

The square brackets are used only for
readable representation of the count field.

## Algorithm

1. Start.
2. Read the number of frames.
3. Read the data for each frame.
4. Calculate the length of the data.
5. Add one to include the count field.
6. Store the count and payload.
7. Display the encoded frames.
8. At the receiver, read the count field.
9. Extract count - 1 payload characters.
10. Display the recovered data.
11. Stop.

## Pseudocode

    for each frame:

        count = length(data) + 1

        transmit count and data

    at receiver:

        read count

        extract count - 1 characters

## Advantages

- Simple implementation.
- Easy to understand.
- Low framing overhead.
- No special flag characters required.

## Disadvantages

- Corruption of the count field may
  cause loss of frame synchronization.
- Recovery from incorrect counts
  can be difficult.
- Requires an agreed count-field format.

# Experiment 1(B): Character Stuffing

## Definition

Character Stuffing, also called Byte
Stuffing, is a framing technique that
uses special characters to identify
the beginning and end of a frame.

If a flag character appears inside
the payload, an escape character is
inserted before it.

Escape characters appearing inside
the payload are also escaped.

## Special Characters

For this implementation:

    FLAG = F
    ESC  = E

These are educational symbolic characters,
not actual protocol-specific byte values.

## Example

Original data:

    ABFEC

After stuffing:

    ABEFEEC

After adding frame boundaries:

    FABEFEECF

## Stuffing Rules

- Normal character: Copy directly.
- FLAG character: Insert ESC before FLAG.
- ESC character: Insert ESC before ESC.
- Add FLAG at the beginning and end.

## Destuffing Rules

- Remove the beginning and ending flags.
- If an ESC character is encountered,
  copy the following character as data.
- Otherwise, copy the character directly.

## Algorithm

1. Start.
2. Read the original data.
3. Initialize an empty frame.
4. Insert the starting FLAG.
5. Examine each data character.
6. If the character equals FLAG or ESC,
   insert an ESC character.
7. Append the original character.
8. Repeat until all characters are processed.
9. Append the ending FLAG.
10. Display the stuffed frame.
11. Remove the frame boundary flags.
12. Remove inserted escape characters.
13. Display the recovered data.
14. Stop.

## Pseudocode

    stuffed = FLAG

    for each character ch in data:

        if ch == FLAG or ch == ESC:

            stuffed = stuffed + ESC

        stuffed = stuffed + ch

    stuffed = stuffed + FLAG

## Advantages

- Supports arbitrary payload characters.
- Clearly identifies frame boundaries.
- Easy to implement in byte-oriented systems.
- Allows reserved characters in payloads.

## Disadvantages

- Increases frame length.
- Requires additional processing.
- Overhead depends on payload contents.
- Corrupted escape characters may
  affect frame interpretation.

# Experiment 1(C): Bit Stuffing

## Definition

Bit Stuffing is a framing technique
in which an additional zero bit is
inserted after every sequence of five
consecutive one bits in the payload.

This prevents the payload from
accidentally containing the flag pattern.

## Flag Pattern

    01111110

This flag pattern is commonly associated
with HDLC-style bit-oriented framing.

## Example

Original data:

    111111

After bit stuffing:

    1111101

Complete frame:

    01111110 1111101 01111110

The spaces are shown for readability
and are not transmitted bits.

## Bit Stuffing Rules

- Maintain a count of consecutive ones.
- Whenever five consecutive ones occur,
  insert an additional zero.
- Reset the consecutive-one counter.
- Reset the counter whenever an
  original zero is encountered.
- Add the starting and ending flags.

## Bit Destuffing Rules

- Remove the starting and ending flags.
- Count consecutive one bits.
- After five consecutive ones,
  remove the following stuffed zero.
- Continue until all bits are processed.

## Algorithm

1. Start.
2. Read the binary data.
3. Validate that the data contains
   only zeros and ones.
4. Initialize the consecutive-one count.
5. Examine each bit.
6. Append the current bit.
7. If the bit is one, increment the count.
8. If five consecutive ones occur,
   append an additional zero.
9. Reset the count after stuffing.
10. If the original bit is zero,
    reset the count.
11. Add the frame boundary flags.
12. Display the stuffed frame.
13. Perform bit destuffing.
14. Display the recovered data.
15. Stop.

## Pseudocode

    count = 0
    stuffed = empty string

    for each bit in data:

        append bit to stuffed

        if bit == 1:

            count = count + 1

            if count == 5:

                append 0 to stuffed

                count = 0

        else:

            count = 0

## Advantages

- Suitable for bit-oriented protocols.
- Prevents flag patterns within payloads.
- Does not depend on character encoding.
- Supports arbitrary binary data.

## Disadvantages

- Adds extra bits to the transmitted data.
- Requires stuffing and destuffing logic.
- Overhead depends on consecutive ones.
- Transmission errors may affect framing.

## Comparison of Framing Methods

| Feature | Character Count | Character Stuffing | Bit Stuffing |
|---------|-----------------|--------------------|--------------|
| Boundary Identification | Count field | Flag characters | Flag bit pattern |
| Additional Information | Count | Escape characters | Zero bits |
| Data Unit | Characters | Bytes or characters | Bits |
| Processing | Length calculation | Character inspection | Bit inspection |
| Overhead | Count field | Variable | Variable |
| Time Complexity | O(n) | O(n) | O(n) |

## Complexity Analysis

| Technique | Time | Space Including Output |
|-----------|------|------------------------|
| Character Count | O(n) | O(n) |
| Character Stuffing | O(n) | O(n) |
| Bit Stuffing | O(n) | O(n) |

Here, n represents the total length
of the input data.

## Applications

- Data link layer communication.
- Serial communication.
- HDLC-style framing.
- PPP framing mechanisms.
- Embedded communication systems.
- Network protocol implementations.
- Reliable frame transmission.

## Learning Outcomes

- Understand the purpose of framing.
- Identify frame boundaries.
- Implement character counting.
- Perform character stuffing and destuffing.
- Perform bit stuffing and destuffing.
- Understand framing overhead.
- Compare different framing techniques.

## Result

Character Count, Character Stuffing
and Bit Stuffing framing techniques
have been implemented using C++.

The programs demonstrate frame generation
and recovery of the original payload.

## Verification

Compile and execute the programs locally
to verify the documented expected outputs.

These programs are educational simulations
and do not implement complete network
protocol specifications.
