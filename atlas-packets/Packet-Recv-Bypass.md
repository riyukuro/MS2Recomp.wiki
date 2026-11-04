# Recv Bypass opcode family

## BypassKey

- Direction: server->client receive
- KMS2 value: 0xe6
- GMS2 value: 0xe8
- Opcode status: confirmed
- Handler: `CNetworkService::OnBypassKey` (src/ms2/client/ms2/networkservice.cpp:893; VA 0x14153b3b0)
- Layout status: partial
- Ordered fields: ReadInt32 , ReadInt64 
- Opaque/helper calls: FUN_140d86260
- Evidence: net:FUN_14153b3b0; user; shift 2; layout 2
- Aliases: —

