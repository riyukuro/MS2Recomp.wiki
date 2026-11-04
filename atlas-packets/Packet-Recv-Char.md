# Recv Char opcode family

## CharMaxCount

- Direction: server->client receive
- KMS2 value: 0xb8
- GMS2 value: 0xba
- Opcode status: confirmed
- Handler: `CNetworkService::OnCharMaxCount` (src/ms2/client/ms2/networkservice.cpp:1071; VA 0x14153e050)
- Layout status: full
- Ordered fields: ReadInt32 , ReadInt32 
- Opaque/helper calls: —
- Evidence: net:FUN_14153e050; user; shift 2; layout 2
- Aliases: —

