# Recv Finalize opcode family

## FinalizeReconnect

- Direction: server->client receive
- KMS2 value: 0x8
- GMS2 value: 0x8
- Opcode status: by-model
- Handler: `CNetworkService::OnRetransmitRequest` (src/ms2/client/ms2/networkservice.cpp:884; VA 0x14153b310)
- Layout status: full
- Ordered fields: ReadInt32 , ReadInt32 
- Opaque/helper calls: —
- Evidence: net:FUN_14153b310; user; shift +0
- Aliases: —

