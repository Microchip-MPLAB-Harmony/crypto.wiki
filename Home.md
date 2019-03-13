# Crypto Overview
This Wiki provides a brief overview of MPLAB Harmony support for cryptography.

# Description
The Cryptographic Library includes functions to perform encryption, decryption, hashing, authentication, and compression within the embedded application. Random number generation (RNG) functions are also provided.
## Block Ciphers
The library provides DES, 3DES, and AES for block cipher needs. Depending on the algorithm in use, CBC and CTR modes are
supported.
## Public Key Cryptography
The library provides RSA and Elliptic Curve Cryptography (ECC) for Public Key Cryptography, and Diffie-Hellman (DH) for key agreement arrangements.
## Hash Functions
The library provides MD5, SHA, SHA-256, SHA-384, and SHA-512 for hashing. These functions do not require keys or
initialization vectors (IV).
## Random Number Generation Functions
The library provides functions to generate either a single pseudo-random number, or a block of such numbers.

MPLAB Harmony Crypto Demonstrations
* [Encrypt / Decrypt](https://github.com/Microchip-MPLAB-Harmony/crypto/wiki/Encrypt---Decrypt-Demonstration): Application that demonstrates the cryptographic algorithms available in the crypto library
* [Large Hash](https://github.com/Microchip-MPLAB-Harmony/crypto/wiki/Large-Hash-Demonstration.md): Application that demonstrates how to hash very large areas.
* [wolfSSL TCP Client](https://github.com/Microchip-MPLAB-Harmony/crypto/wiki/wolfSSL-TCP-Client-Demonstration.md): Application that demonstrates a simple web client using TLS
* [wolfSSL TCP Server](https://github.com/Microchip-MPLAB-Harmony/crypto/wiki/wolfSSL-TCP-Server-Demonstration.md): Application that demonstrates a simple web server using TLS.