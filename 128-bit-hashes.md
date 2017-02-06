# 128-bit hashes

## Single-part example without a key

```c
#define CONTEXT "Examples"
#define MESSAGE "Arbitrary data to hash"
#define MESSAGE_LEN 22

uint8_t hash[hydro_hash128_BYTES];

hydro_hash128_hash(hash, MESSAGE, MESSAGE_LEN, CONTEXT, NULL, 0);
```

## Single-part example with a key

```c
#define CONTEXT "Examples"
#define MESSAGE "Arbitrary data to hash"
#define MESSAGE_LEN 22

uint8_t hash[hydro_hash128_BYTES];
uint8_t key[hydro_hash128_KEYBYTES];

hydro_hash128_keygen(key);

hydro_hash128_hash(hash, MESSAGE, MESSAGE_LEN, CONTEXT, key);
```

## Multi-part example with a key

```c
#define CONTEXT "Examples"
#define MESSAGE_PART1 "Arbitrary data to hash"
#define MESSAGE_PART1_LEN 22
#define MESSAGE_PART2 "is longer than expected"
#define MESSAGE_PART2_LEN 23

uint8_t hash[hydro_hash128_BYTES];
uint8_t key[hydro_hash128_KEYBYTES];
hydro_hash128_state state;

hydro_hash128_keygen(key, sizeof key);

hydro_hash128_init(&state, CONTEXT, key, sizeof key);

hydro_hash128_update(&state, MESSAGE_PART1, MESSAGE_PART1_LEN);
hydro_hash128_update(&state, MESSAGE_PART2, MESSAGE_PART2_LEN);

hydro_hash128_final(&state, hash);
```

## Purpose

This API quickly computes a fingerprint for an arbitrary long message.

Unlike [[Generic hashing|Generic hashing]], this specialized API always produces 128-bit fingerprints and require a 128-bit key. However, it is faster and has a smaller footprint.

Sample use cases:
- Creating unique identifiers to index arbitrary long data
- Message authentication code

## Usage

This API requires a context. Refer to the documentation on [[contexts|Contexts]] for more information.

```c
void hydro_hash128_keygen(uint8_t key[hydro_hash128_KEYBYTES]);
```

The `hydro_hash128_keygen()` function creates a secret key suitable for use with the `hydro_hash128_*` API.

```c
int hydro_hash128_hash(uint8_t out[hydro_hash128_BYTES], const void *in_,
    size_t in_len, const char ctx[hydro_hash128_CONTEXTBYTES],
    const uint8_t key[hydro_hash128_KEYBYTES]);
```

The `hydro_hash128_hash()` function puts a fingerprint of the message `in_` whose length is `inlen` bytes into `out`.

`key` can be `NULL`. In this case, a message will always have the same fingerprint, similar to the `MD5` or `SHA-1` functions for which `hydro_hash128()` is a faster and more secure alternative.

But a key can also be specified. A message will always have the same fingerprint for a given key, but different keys used to hash the same message are very likely to produce distinct fingerprints.

```c
int hydro_hash128_init(hydro_hash128_state *state,
    const char                              ctx[hydro_hash128_CONTEXTBYTES],
    const uint8_t                           key[hydro_hash128_KEYBYTES]);

int hydro_hash128_update(
    hydro_hash128_state *state, const void *in_, size_t in_len);

int hydro_hash128_final(
    hydro_hash128_state *state, uint8_t out[hydro_hash128_BYTES]);
```

The message doesn't have to be provided as a single chunk. The `hash128` operation also supports a streaming API.

The `hydro_hash128_init()` function initializes a state `state` with a key `key` (that can be `NULL`).

Each chunk of the complete message can then be sequentially processed by calling `hydro_hash128_update()`, providing the previously initialized state `state`, a pointer to the chunk `in_` and the length of the chunk in bytes, `inlen`.

The `hydro_hash128_final()` function completes the operation and puts the final fingerprint into `out`.

After `hydro_hash128_final()` returns, the state should not be used any more.

This alternative API is especially useful to process very large files and data streams.

## Constants

```c
#define hydro_hash128_BYTES 16
#define hydro_hash128_CONTEXTBYTES 8
#define hydro_hash128_KEYBYTES 16
```

## Data types

- `hydro_hash128_state`

## Algorithm details

- `SipHash128/2-4(ctx || in_)`

## Notes

Unlike MD5, SHA-1 and SHA-256, this function is safe against hash length extension attacks.

However, this API is not suitable for hashing passwords.