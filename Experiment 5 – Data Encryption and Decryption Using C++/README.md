# Experiment 5: Data Encryption and Decryption

## Aim

To implement data encryption and decryption
using the Caesar Cipher algorithm in C++
and understand the fundamental principles
of cryptography and network security.

## Software Requirements

- C++17 compatible compiler
- Visual Studio Code or any C++ IDE
- Command Prompt or Terminal

## Theory

### Network Security

Network security refers to the techniques
and mechanisms used to protect network
resources and transmitted information
against unauthorized access, modification,
disclosure and disruption.

Important objectives of network security
include:

- Confidentiality
- Integrity
- Availability
- Authentication
- Access control

## Cryptography

Cryptography is the study and application
of mathematical techniques used to protect
information and communication.

Cryptographic techniques can provide
confidentiality, integrity, authentication
and other security properties.

## Important Terminology

### Plaintext

The original readable message before
encryption.

Example:

    HELLO

### Ciphertext

The transformed message produced by
an encryption algorithm.

Example:

    KHOOR

### Encryption

The process of converting plaintext
into ciphertext using an encryption
algorithm and a key.

    Ciphertext = Encrypt(Plaintext, Key)

### Decryption

The process of converting ciphertext
back into its original plaintext using
the appropriate decryption key.

    Plaintext = Decrypt(Ciphertext, Key)

### Cryptographic Key

A value used by a cryptographic algorithm
to control encryption or decryption.

### Cipher

An algorithm used to perform encryption
and decryption.

### Cryptanalysis

The study of methods for analyzing and
breaking cryptographic systems.

## Basic Communication Model

    Sender
       |
       v
    Plaintext
       |
       v
    Encryption Algorithm + Key
       |
       v
    Ciphertext
       |
       v
    Communication Channel
       |
       v
    Received Ciphertext
       |
       v
    Decryption Algorithm + Key
       |
       v
    Original Plaintext
       |
       v
    Receiver

## Types of Cryptography

### 1. Symmetric Key Cryptography

Symmetric encryption uses a shared
secret key for encryption and decryption.

Examples:

- AES
- DES (obsolete and insecure)
- Triple DES (legacy)

Advantages:

- Efficient for large amounts of data.
- Generally faster than asymmetric
  encryption.

Disadvantages:

- Secure key distribution is required.
- Compromise of the shared key can
  compromise protected information.

### 2. Asymmetric Key Cryptography

Asymmetric cryptography uses a pair
of mathematically related keys:

- Public key
- Private key

For public-key encryption, a message
can be encrypted using the recipient's
public key and decrypted using the
corresponding private key.

Examples:

- RSA encryption
- Elliptic-curve-based encryption schemes

Advantages:

- Supports secure communication without
  distributing the private key.
- Supports public-key security mechanisms.

Disadvantages:

- Generally more computationally expensive.
- Requires appropriate key management.

### 3. Cryptographic Hashing

Hashing converts input data into a
fixed-length digest for a given
hash algorithm.

Hashing is not encryption because
it is not designed to be reversible.

Examples:

- SHA-256
- SHA-512
- SHA-3

Applications:

- Data integrity verification
- Digital signatures
- File verification

Passwords should be stored using
dedicated password-hashing algorithms
such as Argon2id, bcrypt or scrypt.

## Caesar Cipher

The Caesar Cipher is a classical
substitution cipher in which every
alphabetic character is shifted by
a fixed number of positions.

It is named after Julius Caesar.

For example, with a shift key of 3:

    Plain Alphabet:
    ABCDEFGHIJKLMNOPQRSTUVWXYZ

    Cipher Alphabet:
    DEFGHIJKLMNOPQRSTUVWXYZABC

Each letter is replaced by another
letter located three positions ahead
in the alphabet.

## Mathematical Representation

Assign numerical values to letters:

    A = 0
    B = 1
    C = 2
    ...
    Z = 25

### Encryption Formula

    E(x) = (x + k) mod 26

Where:

- x = numerical value of plaintext letter
- k = shift key
- E(x) = encrypted letter value

### Decryption Formula

    D(y) = (y - k + 26) mod 26

Where:

- y = numerical value of ciphertext letter
- k = normalized shift key
- D(y) = decrypted letter value

## Key Normalization

The Caesar Cipher operates on an
alphabet containing 26 letters.

Therefore, keys are normalized using:

    k = ((key % 26) + 26) % 26

Examples:

| Original Key | Normalized Key |
|--------------|----------------|
| 3 | 3 |
| 26 | 0 |
| 29 | 3 |
| -3 | 23 |
| 52 | 0 |

## Encryption Example

Plaintext:

    HELLO

Key:

    3

| Plaintext | Value | Calculation | Ciphertext |
|-----------|-------|-------------|------------|
| H | 7 | (7 + 3) mod 26 = 10 | K |
| E | 4 | (4 + 3) mod 26 = 7 | H |
| L | 11 | (11 + 3) mod 26 = 14 | O |
| L | 11 | (11 + 3) mod 26 = 14 | O |
| O | 14 | (14 + 3) mod 26 = 17 | R |

Encrypted message:

    KHOOR

## Decryption Example

Ciphertext:

    KHOOR

Key:

    3

| Ciphertext | Value | Calculation | Plaintext |
|------------|-------|-------------|-----------|
| K | 10 | (10 - 3 + 26) mod 26 = 7 | H |
| H | 7 | (7 - 3 + 26) mod 26 = 4 | E |
| O | 14 | (14 - 3 + 26) mod 26 = 11 | L |
| O | 14 | (14 - 3 + 26) mod 26 = 11 | L |
| R | 17 | (17 - 3 + 26) mod 26 = 14 | O |

Decrypted message:

    HELLO

## Alphabet Wraparound

When a shifted character exceeds
the last letter of the alphabet,
the algorithm wraps around to the
beginning using modulo arithmetic.

Example:

    X + 3 = A
    Y + 3 = B
    Z + 3 = C

Similarly, during decryption:

    A - 3 = X
    B - 3 = Y
    C - 3 = Z

## Implementation Features

The program supports:

- Encryption of uppercase letters.
- Encryption of lowercase letters.
- Preservation of original letter case.
- Preservation of spaces.
- Preservation of numbers.
- Preservation of punctuation.
- Positive and negative shift keys.
- Automatic key normalization.
- Independent encryption.
- Independent decryption.
- Encryption followed by decryption.
- Menu-driven operation.

## Encryption Algorithm

1. Start.
2. Read the plaintext message.
3. Read the encryption key.
4. Normalize the key to the range 0-25.
5. Traverse every character.
6. If the character is uppercase:
   Apply the uppercase shift formula.
7. If the character is lowercase:
   Apply the lowercase shift formula.
8. Otherwise, preserve the character.
9. Construct the ciphertext.
10. Display the encrypted message.
11. Stop.

## Decryption Algorithm

1. Start.
2. Read the ciphertext.
3. Read the decryption key.
4. Normalize the key.
5. Traverse every character.
6. Shift alphabetic characters backward.
7. Apply modulo arithmetic to handle
   alphabet wraparound.
8. Preserve nonalphabetic characters.
9. Construct the plaintext.
10. Display the decrypted message.
11. Stop.

## Encryption Pseudocode

    Encrypt(message, key):

        key = normalize(key)

        result = empty string

        for each character ch in message:

            if ch is uppercase:

                ch = 'A' +
                     (ch - 'A' + key) mod 26

            else if ch is lowercase:

                ch = 'a' +
                     (ch - 'a' + key) mod 26

            append ch to result

        return result

## Decryption Pseudocode

    Decrypt(message, key):

        key = normalize(key)

        result = empty string

        for each character ch in message:

            if ch is uppercase:

                ch = 'A' +
                     (ch - 'A' - key + 26) mod 26

            else if ch is lowercase:

                ch = 'a' +
                     (ch - 'a' - key + 26) mod 26

            append ch to result

        return result

## Complexity Analysis

Let N represent the length of the
input message in bytes.

| Operation | Time Complexity | Auxiliary Space |
|-----------|-----------------|-----------------|
| Key Normalization | O(1) | O(1) |
| Encryption | O(N) | O(N) |
| Decryption | O(N) | O(N) |
| Encrypt and Decrypt | O(N) | O(N) |

The program constructs new strings
to store encrypted and decrypted data.

An in-place implementation could
perform the transformation using
O(1) additional working space.

## Advantages of Caesar Cipher

- Simple to understand.
- Easy to implement.
- Demonstrates substitution encryption.
- Requires minimal computational resources.
- Useful for learning modular arithmetic.
- Suitable for introductory cryptography.

## Disadvantages of Caesar Cipher

- Extremely small key space.
- Vulnerable to brute-force attacks.
- Vulnerable to frequency analysis.
- Preserves recognizable language patterns.
- Does not provide data integrity.
- Does not provide authentication.
- Unsuitable for protecting sensitive data.

## Caesar Cipher vs Modern Encryption

| Feature | Caesar Cipher | AES |
|---------|---------------|-----|
| Type | Classical substitution | Symmetric block cipher |
| Key Space | 26 shifts | 128, 192 or 256-bit keys |
| Security | Extremely weak | Strong when correctly used |
| Processing | Letter substitution | Multiple transformation rounds |
| Modern Usage | Education | Secure applications |
| Sensitive Data Protection | Unsuitable | Suitable with secure modes and key management |

## Applications of Modern Cryptography

- Secure web communication using HTTPS
- Online banking
- Digital payment systems
- Secure messaging
- Virtual private networks
- File encryption
- Database protection
- Wireless network security
- Cloud storage protection
- Digital signatures

These applications use modern
cryptographic algorithms and protocols,
not the Caesar Cipher.

## Security Considerations

The Caesar Cipher has only 26 possible
shift values, including the identity
shift of zero.

It is therefore easy to break by
testing all possible keys.

This implementation is intended only
for academic demonstrations.

It must not be used for:

- Password protection
- Banking applications
- Confidential communication
- Production authentication systems
- Sensitive file encryption

Modern applications should use trusted
cryptographic libraries and authenticated
encryption algorithms such as AES-GCM
or ChaCha20-Poly1305.

## Edge Cases

- Empty message.
- Single-character message.
- Uppercase letters.
- Lowercase letters.
- Mixed-case messages.
- Numbers and punctuation.
- Alphabet wraparound.
- Zero shift key.
- Negative shift key.
- Shift key greater than 26.
- Invalid menu selection.

## Learning Outcomes

- Understand basic cryptography.
- Differentiate plaintext and ciphertext.
- Understand encryption and decryption.
- Implement a substitution cipher.
- Apply modulo arithmetic.
- Understand key normalization.
- Understand alphabet wraparound.
- Compare classical and modern encryption.
- Recognize the security limitations
  of classical ciphers.

## Result

Data encryption and decryption using
the Caesar Cipher algorithm have been
implemented using C++.

The program demonstrates reversible
alphabetic substitution, key normalization
and recovery of the original plaintext.

## Verification

Compile and execute the program locally
to verify the documented expected outputs.

This program is an educational
cryptography demonstration and does
not provide modern cryptographic security.
