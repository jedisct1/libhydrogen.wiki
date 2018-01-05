# Key exchange

Using the key exchange API, two parties can securely compute a set of ephemeral, shared secret keys, that can be used to securely exchange messages.

Libhydrogen implements three key exchange mechanisms, based on the NOISE framework, to fulfill different use cases:

# The N key exchange variant

- What the client needs to know about the server: the server's public key
- What the server needs to know about the client: nothing

This variant is designed to anonymously send messages to a recipient using its public key.

[[N variant API documentation|N variant]]

# The KK key exchange variant

- What the client needs to know about the server: the server's public key
- What the server needs to know about the client: the client's public key

This variant is designed to exchange messages between two parties that already know each other's public key.

[[KK variant API documentation|KK variant]]

# The XX key exchange variant

- What the client needs to know about the server: nothing
- What the server needs to know about the client: nothing

This is the most versatile variant, but it requires two round trips.

In this variant, the client and the server don't need to share any prior data.

However, the peers public keys will be exchanged. Discovered public keys can then be discarded, used for authentication, or reused later with the KK variant.

[[XX variant API documentation|XX variant]]

## Algorithm

These protocols using constructions from the NOISE framework, with the Gimli construction used for hashing and encryption.

The AEAD construction is similar to the NORX v3.0 AEAD construction, with the following differences:
- The header includes all the metadata, including the nonce
- Gimli is the permutation function