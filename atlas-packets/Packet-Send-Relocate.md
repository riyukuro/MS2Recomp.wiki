# Send Relocate opcode family

## RelocateWorld

- Direction: client->server send
- KMS2 value: 0x3e
- GMS2 value: 0x3f
- Opcode status: by-model
- Handler: `CNetworkService::FUN_14153b010` (src/ms2/client/ms2/networkservice.cpp:861; VA 0x14153b010)
- Layout status: partial
- Ordered fields: WriteUInt8 5, WriteInt32 count
- Opaque/helper calls: FUN_1401f9d20, FUN_14067c080, FUN_140710590, FUN_140e800e0, FUN_1412672d0
- Evidence: CNetworkService; shift +1
- Aliases: —

