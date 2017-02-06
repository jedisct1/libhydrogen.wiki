# Key derivation

## Example
```c
#define CONTEXT "Examples"

uint8_t master_key[hydro_kdf_KEYBYTES];
uint8_t subkey1[32];
uint8_t subkey2[32];
uint8_t subkey3[64];

hydro_kdf_keygen(master_key);

hydro_kdf_derive_from_key(subkey1, sizeof subkey1, CONTEXT, 1, master_key);
hydro_kdf_derive_from_key(subkey2, sizeof subkey2, CONTEXT, 2, master_key);
hydro_kdf_derive_from_key(subkey3, sizeof subkey3, CONTEXT, 3, master_key);
```

## Purpose

Multiple secret subkeys can be derived from a single, high-entropy master key.

With the master key and a key identifier, a subkey can be deterministically computed. However, given a subkey, an attacker cannot compute the master key nor any other subkeys.

The `hydro_kdf` API can derive up to 2^64 keys from a single master key and [[context|Contexts]], and individual subkeys can have an arbitrary length between 128 (16 bytes) and 524,280 bits (65535 bytes).

## Usage

```c
void hydro_kdf_keygen(uint8_t key[hydro_kdf_KEYBYTES]);
```

The `hydro_kdf_keygen()` function creates a master key.

```c
int hydro_kdf_derive_from_key(uint8_t *subkey, size_t subkey_len,
    const char ctx[hydro_kdf_CONTEXTBYTES], uint64_t subkey_id,
    const uint8_t key[hydro_kdf_KEYBYTES]);
```

The `hydro_kdf_derive_from_key()` function derives a `subkey_id`-th subkey `subkey` of length `subkey_len` bytes using the master key `key` and the context `ctx`.

`subkey_id` can be any value up to `(2^64)-1`.

## Constants

```c
#define hydro_kdf_CONTEXTBYTES 8
#define hydro_kdf_KEYBYTES 32
#define hydro_kdf_SUBKEYBYTES_MAX 65535
#define hydro_kdf_SUBKEYBYTES_MIN 16
```

## Algorithm

```
H = BLAKE2S if subkey_len <= 32, BLAKE2XS if subkey_len > 32
subkey = H(k=key, m={}, salt=subkey_id)
``` 

## Notes

This function requires a high-entropy master key. It is not suitable for deriving keys from a password.
