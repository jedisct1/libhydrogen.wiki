# Key exchange

## Example

Client: generate a long-term key pair
```c
hydro_kx_keypair client_static_kp;

hydro_kx_keygen(&client_static_kp);
```

Server: generate a long-term key pair
```c
hydro_kx_keypair client_static_kp;

hydro_kx_keygen(&server_static_kp);
```

Client: initiate a key exchange
```c
hydro_kx_state st_client;

hydro_kx_xx_1(&st_client, response1, NULL);
```

Server: process the initial request from the client
```c
hydro_kx_state st_server;

if (hydro_kx_xx_2(&st_server, response2, response1, NULL,
                  &server_static_kp) != 0) {
  // abort
}
```

Client: process the server response and compute the session keys
```c
hydro_kx_session_keypair session_kp;

if (hydro_kx_xx_3(&st_client, &session_kp, response3, NULL, response2, NULL,
                  &client_static_kp) != 0) {
  // abort
}
// Done! session_kp.tx is the key for sending data to the server,
// and session_kp.rx is the key for receiving data from the server.
```

Server: process the client response and compute the session keys:
```c
hydro_kx_session_keypair session_kp;

if (hydro_kx_xx_4(&st_server, &kp_server, NULL, response3, NULL) != 0) {
  // abort
}
// Done! session_kp.tx is the key for sending data to the client,
// and session_kp.rx is the key for receiving data from the client.
// The session keys are the same as those computed by the client, but swapped.
```

Annex: declarations
```c
uint8_t response1[hydro_kx_RESPONSE1BYTES];
uint8_t response2[hydro_kx_RESPONSE2BYTES];
uint8_t response3[hydro_kx_RESPONSE3BYTES];
```

## Purpose

Using this API, a client and a server can securely exchange ephemeral session keys.

This API is designed for online protocols, and requires two round trips:
- The initiator (client) sends a key exchange request.
- The listener (server) receives the request, validates it, and sends a response to the client. The server learns the client public key as well, and can drop the connection if it doesn't match an expected public key.
- The client validates the response, compute the session keys, and sends a last packet to the server. The client learns the server public key as well, and can drop the connection if it doesn't match an expected public key.
- The server use this packet and previous data in order to compute the same session keys.

Two sessions keys are eventually computed. The former can be used to encrypt data sent from the client to the server, the later can be used in the other direction.

The underlying protocol is based on the [Noise](http://noiseprotocol.org/) specification.

## Usage

```c
void hydro_kx_keygen(hydro_kx_keypair *kp);
```

The `hydro_kx_keygen()` function generates a long-term key pair. `kp->pk` contains the public key (`hydro_kx_PUBLICKEYBYTES` long) and `kp->sk` contains the secret key (`hydro_kx_SECRETKEYBYTES` long).
