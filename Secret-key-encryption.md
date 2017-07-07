# Secret-key authenticated encryption

## Example

```c
#define CONTEXT "Examples"
#define MESSAGE "test"
#define MESSAGE_LEN 4
#define CIPHERTEXT_LEN (hydro_secretbox_HEADERBYTES + MESSAGE_LEN)

uint8_t key[hydro_secretbox_KEYBYTES];
uint8_t ciphertext[CIPHERTEXT_LEN];

hydro_secretbox_keygen(key);
hydro_secretbox_encrypt(ciphertext, MESSAGE, MESSAGE_LEN, 0, CONTEXT, key);

char decrypted[MESSAGE_LEN];
if (hydro_secretbox_decrypt(decrypted, ciphertext, CIPHERTEXT_LEN, 0, CONTEXT, key) != 0) {
    /* message forged! */
}
```

## Purpose

This operation:
- Encrypts a message with a secret key to keep it confidential
- Computes a nonce and an authentication tag. This tag is used to make sure that the message hasn't been tampered with before decrypting it.

A single key is used both to encrypt/sign and verify/decrypt messages. For this reason, it is critical to keep the key confidential.

## Usage

```c
void hydro_secretbox_keygen(uint8_t key[hydro_secretbox_KEYBYTES]);
```

The `hydro_secretbox_keygen()` function generates a secret key suitable for the `secretbox` API.

```c
int hydro_secretbox_encrypt(uint8_t *c, const void *m_, size_t mlen,
    uint64_t msg_id, const char ctx[hydro_secretbox_CONTEXTBYTES],
    const uint8_t key[hydro_secretbox_KEYBYTES]);
```

The `hydro_secretbox_encrypt()` function encrypts a message `m_` of length `mlen` bytes using a [[context|Contexts]] `ctx`, a secret key `key` and a message counter `msg_id`.

It puts the ciphertext whose length is `hydro_secretbox_HEADERBYTES + mlen` into `c`.

The header includes an automatically-generated 160-bit nonce as well as a 128-bit authentication tag.

A nonce doesn't have to be provided: it is automatically computed using the output of the PRNG and a keyed hash of the message and its metadata. This prevents catastrophic failures even if the PRNG cannot be trusted. 

`msg_id` is an optional message tag. For example, if 3 messages are sent to the same recipient using the same key, these messages can sequentially use `0`, `1` and `2` as identifiers.

If the recipient expects message `2`, but receives a message with a different identifier, it will not decrypt it even if it was encrypted with the correct key.

This can be used to discard duplicate or old messages.

A `msg_id` doesn't have to be secret and it doesn't have to be sequential either. Some applications might prefer a coarse timestamp instead. Any value up to 2^64-1 is acceptable.

If this mechanism is not required by an application, using a constant `msg_id` such as `0` is also totally fine. Message identifiers are optional and do not have to be unique.

```c
int hydro_secretbox_decrypt(void *m_, const uint8_t *c, size_t clen,
    uint64_t msg_id, const char ctx[hydro_secretbox_CONTEXTBYTES],
    const uint8_t key[hydro_secretbox_KEYBYTES])
    __attribute__((warn_unused_result));
```

The `hydro_secretbox_decrypt()` function decrypts the ciphertext `c` of length `clen` (which includes the `hydro_secretbox_HEADERBYTES` bytes header) using the secret key `key`, the context `ctx` and the message identifier `msg_id`. 

If the authentication tag can be verified using these parameters, the function stores the decrypted message into `m_`. The length of this decrypted message is `clen - hydro_secretbox_HEADERBYTES`. It then returns `0`.

If the authentication tag doesn't appear to be valid for these parameters, the function returns `-1`.

## Constants

```c
#define hydro_secretbox_CONTEXTBYTES 8
#define hydro_secretbox_HEADERBYTES (20 + 16)
#define hydro_secretbox_KEYBYTES 32
```

## Algorithm

The construction is similar to the nonce misuse-resistant version of the NORX v3.0 AEAD construction, with the following differences:
- The header includes all the metadata, including the nonce
- Gimli is the permutation function
- Since this API doesn't delegate nonce generation to users, the synthetic nonce used for encryption is returned instead of the random nonce used to compute it.
