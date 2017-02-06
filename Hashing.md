# Hashing

## Single-part example without a key

```c
#define CONTEXT "Examples"
#define MESSAGE "Arbitrary data to hash"
#define MESSAGE_LEN 22

uint8_t hash[hydro_hash_BYTES];

hydro_hash_hash(hash, sizeof hash, MESSAGE, MESSAGE_LEN, CONTEXT, NULL, 0);
```

## Single-part example with a key

```c
#define CONTEXT "Examples"
#define MESSAGE "Arbitrary data to hash"
#define MESSAGE_LEN 22

uint8_t hash[hydro_hash_BYTES];
uint8_t key[hydro_hash_KEYBYTES];

hydro_hash_keygen(key, sizeof key);

hydro_hash_hash(hash, sizeof hash, MESSAGE, MESSAGE_LEN, CONTEXT, key, sizeof key);
```

## Multi-part example with a key

```c
#define CONTEXT "Examples"
#define MESSAGE_PART1 "Arbitrary data to hash"
#define MESSAGE_PART1_LEN 22
#define MESSAGE_PART2 "is longer than expected"
#define MESSAGE_PART2_LEN 23

uint8_t hash[crypto_generichash_BYTES];
uint8_t key[crypto_generichash_KEYBYTES];
hydro_hash_state state;

hydro_hash_keygen(key, sizeof key);

hydro_hash_init(&state, CONTEXT, key, sizeof key, sizeof hash);

hydro_hash_update(&state, MESSAGE_PART1, MESSAGE_PART1_LEN);
hydro_hash_update(&state, MESSAGE_PART2, MESSAGE_PART2_LEN);

hydro_hash_final(&state, hash, sizeof hash);
```

## Purpose

This API computes a fixed-length fingerprint for an arbitrary long message.

Sample use cases:
- File integrity checking
- Creating unique identifiers to index arbitrary long data