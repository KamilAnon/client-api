# Card Game Rules Engine Client API

`openapi.yaml` defines version `1` of the HTTP/JSON client protocol for the trial edition of the rules engine (`0.1.0`). The OpenAPI 3.1 specification covers how to discover server capabilities, create a duel, read the game state visible to your seat, submit choices, and retrieve events.

Set the `X-API-Version` header to `1`. When creating a duel, use `06bc4a5729080128ab5e085a15f40c9b2ff1d2ad` as the `coreVersion` value.

Licensed under the PolyForm Noncommercial License 1.0.0 (`PolyForm-Noncommercial-1.0.0`).
