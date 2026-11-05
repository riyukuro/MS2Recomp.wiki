# Recv Dynamic opcode family

## DynamicChannel

- Direction: server->client receive
- KMS2 value: 0xa7
- GMS2 value: 0xa9
- Opcode status: by-model
- Handler: `CNetworkService::FUN_14153c4b0` (src/ms2/client/ms2/networkservice.cpp:977; VA 0x14153c4b0)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt16 , ReadInt16 , ReadInt16 
- Opaque/helper calls: FUN_140933230, FUN_14136f520, FUN_141ad3030
- Evidence: net:FUN_14153c4b0; user; shift 2
- Aliases: —

## DynamicBanword

- Direction: server->client receive
- KMS2 value: 0x124
- GMS2 value: 0x126
- Opcode status: by-model
- Handler: `CNetworkService::OnDynamicBanWords` (src/ms2/client/ms2/networkservice.cpp:1217; VA 0x14153f9d0)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: FUN_14034a2c0
- Evidence: net:FUN_14153f9d0; user; shift 2
- Aliases: —

