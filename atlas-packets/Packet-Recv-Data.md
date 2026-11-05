# Recv Data opcode family

## DataPatch

- Direction: server->client receive
- KMS2 value: 0x3
- GMS2 value: 0x3
- Opcode status: confirmed
- Handler: `CNetworkService::FUN_14153af40` (src/ms2/client/ms2/networkservice.cpp:852; VA 0x14153af40)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: FUN_140a84960
- Evidence: net:FUN_14153af40; user; "./DataPatch/" handling in CNetworkService
- Aliases: ResponseLogin

