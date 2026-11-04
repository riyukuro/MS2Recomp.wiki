# Send Server opcode family

## ServerEnter

- Direction: client->server send
- KMS2 value: 0xb0
- GMS2 value: 0xb2
- Opcode status: by-model
- Handler: `CNetworkService::SendServerEnter` (src/ms2/client/ms2/networkservice.cpp:596; VA 0x141539260)
- Layout status: partial
- Ordered fields: WriteInt32 DAT_143ab0240
- Opaque/helper calls: FUN_140710590
- Evidence: CNetworkService; shift +2; kms2 branch has WorldChampion here (one behind: exe sender is semantic)
- Aliases: ResponseServerEnter

