# Recv Reconnect opcode family

## Reconnect

- Direction: server->client receive
- KMS2 value: 0x5
- GMS2 value: 0x5
- Opcode status: by-model
- Handler: `CNetworkService::FUN_14153b1c0` (src/ms2/client/ms2/networkservice.cpp:873; VA 0x14153b1c0)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: FUN_140e800e0
- Evidence: net:FUN_14153b1c0; user; shift +0
- Aliases: —

## ReconnectUnk

- Direction: server->client receive
- KMS2 value: 0x7
- GMS2 value: 0x7
- Opcode status: by-model
- Handler: `CNetworkService::FUN_14153b2d0` (src/ms2/client/ms2/networkservice.cpp:884; VA 0x14153b2d0)
- Layout status: full
- Ordered fields: ReadInt32 
- Opaque/helper calls: —
- Evidence: net:FUN_14153b2d0; user; shift +0
- Aliases: —

