# Send Ugc opcode family

## Ugc

- Direction: client->server send
- KMS2 value: 0x38
- GMS2 value: 0x39
- Opcode status: confirmed
- Handler: `CSceneStateGame::vfunc_1` (src/ms2/client/ms2/scenestategame.cpp:1999; VA 0x14170d9f0)
- Layout status: partial
- Ordered fields: WriteUInt8 0x12, WriteInt32 nParam
- Opaque/helper calls: COutPacket::WriteInt32, COutPacket::WriteUInt8, FUN_140710590, FUN_141739450, FUN_141889150
- Evidence: CSceneStateGame,CUgcManager; edge +1: CUgcManager
- Aliases: UGC

