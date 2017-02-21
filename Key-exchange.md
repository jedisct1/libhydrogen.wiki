# Key exchange

## Example

Client: generate a long-term key pair
```c
hydro_dh_keypair client_static_kp;

hydro_dh_keygen(&client_static_kp);
```

Server: generate a long-term key pair
```c
hydro_dh_keypair client_static_kp;

hydro_dh_keygen(&server_static_kp);
```

Client: initiate a key exchange
```c
hydro_dh_state st_client;

hydro_dh_xx_1(&st_client, response1, NULL);
```

Server: process the initial request from the client
```c
hydro_dh_state st_server;

if (hydro_dh_xx_2(&st_server, response2, response1, NULL,
                  &server_static_kp) != 0) {
  // abort
}
```

Client: process the server response and compute the session keys
```c
hydro_dh_session_keypair session_kp;

if (hydro_dh_xx_3(&st_client, &session_kp, response3, NULL, response2, NULL,
                  &client_static_kp) != 0) {
  // abort
}
// Done! session_kp.tx is the key for sending data to the server,
// and session_kp.rx is the key for receiving data from the server.
```

Server: process the client response and compute the session keys:
```c
hydro_dh_session_keypair session_kp;

if (hydro_dh_xx_4(&st_server, &kp_server, NULL, response3, NULL) != 0) {
  // abort
}
// Done! session_kp.tx is the key for sending data to the client,
// and session_kp.rx is the key for receiving data from the client.
// The session keys are the same as those computed by the client, only swapped.
```

Annex: declarations
```c
uint8_t response1[hydro_dh_RESPONSE1BYTES];
uint8_t response2[hydro_dh_RESPONSE2BYTES];
uint8_t response3[hydro_dh_RESPONSE3BYTES];
```