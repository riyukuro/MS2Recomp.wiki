# Recv Super opcode family

## SuperWorldChat

- Direction: server->client receive
- KMS2 value: 0x112
- GMS2 value: 0x114
- Opcode status: by-model
- Handler: `CNetworkService::FUN_14153f8c0` (src/ms2/client/ms2/networkservice.cpp:1204; VA 0x14153f8c0)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt32 , ReadInt32  [branch/loop context]
- Opaque/helper calls: FUN_140a3ab70, FUN_141663a00, FUN_141a23a70, WorldService::GetInstance
- Evidence: net:FUN_14153f8c0; user; shift 2
- Aliases: —

