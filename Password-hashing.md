# Password hashing

## Example: create a master, long-term secret key
```c
uint8_t master_key[hydro_pwhash_KEYBYTES];
hydro_pwhash_keygen(master_key);
```

## Example: derive a high-entropy key from a password
```c
#define CONTEXT "Examples"
#define OPSLIMIT 10000
#define MEMLIMIT 0
#define THREADS  1
#define PASSWORD "test"
#define PASSWORD_LEN 4

uint8_t derived_key[32];
hydro_pwhash_deterministic(derived_key, sizeof derived_key, PASSWORD, PASSWORD_LEN,
                           CONTEXT, master_key, OPSLIMIT, MEMLIMIT, THREADS);
```

### Example: create a representative of the password, for database storage
```c
uint8_t stored[hydro_pwhash_STOREDBYTES];
hydro_pwhash_create(stored, PASSWORD, PASSWORD_LEN, master_key,
                    OPSLIMIT, MEMLIMIT, THREADS);
```

### Example: verify a password
```c
#define OPSLIMIT_MAX 50000
#define MEMLIMIT_MAX 0
#define THREADS_MAX  1

if (hydro_pwhash_verify(stored, PASSWORD, PASSWORD_LEN, master_key,
                        OPSLIMIT_MAX, MEMLIMIT_MAX, THREADS_MAX) != 0) {
  /* incorrect password */
}
```

### Example: generate a high-entropy, deterministic key from a stored password
```c
uint8_t derived_key[32];
if (hydro_pwhash_derive_static_key(derived_key, sizeof derived_key,
        stored, PASSWORD, PASSWORD_LEN, master_key,
        OPSLIMIT_MAX, MEMLIMIT_MAX, THREADS_MAX) != 0) {
  /* incorrect password */
} else {
  /* password verification passed; derived_key contains a derived key */
}
```