# Send Pong opcode family

## Pong

- Direction: client->server send
- KMS2 value: 0x6
- GMS2 value: 0x6
- Opcode status: by-model
- Handler: `CNetworkService::OnPingRequest` (src/ms2/client/ms2/networkservice.cpp:878; VA 0x14153b220)
- Layout status: partial
- Ordered fields: WriteInt32 m_socket.m_sequence
- Opaque/helper calls: FUN_140710590
- Evidence: CNetworkService; shift +0
- Aliases: —

