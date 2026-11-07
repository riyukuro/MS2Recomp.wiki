# Send Attribute opcode family

## AttributePoint

- Direction: client->server send
- KMS2 value: 0x99
- GMS2 value: 0x9a
- Opcode status: confirmed
- Handler: `CStatPointManager::RequestAdd` (src/ms2/client/ms2/statpointmanager.cpp:124; VA 0x140caa280)
- Layout status: partial
- Ordered fields: WriteUInt8 2, WriteInt32 nAmount
- Opaque/helper calls: FUN_140710590, FUN_1412751f0
- Evidence: CStatPointManager; send KMS 0x99 -> GMS 0x9a AttributePoint (shift +1); senders CStatPointManager
- Aliases: StatPoint

