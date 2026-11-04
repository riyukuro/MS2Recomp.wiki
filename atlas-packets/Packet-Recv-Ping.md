# Recv Ping opcode family

## Ping

- Direction: server->client receive
- KMS2 value: 0x6
- GMS2 value: 0x6
- Opcode status: by-model
- Handler: `CNetworkService::OnPingRequest` (src/ms2/client/ms2/networkservice.cpp:878; VA 0x14153b220)
- Layout status: partial
- Ordered fields: ReadInt32 
- Opaque/helper calls: FUN_140710590
- Evidence: net:FUN_14153b220; user; shift +0
- Aliases: —

