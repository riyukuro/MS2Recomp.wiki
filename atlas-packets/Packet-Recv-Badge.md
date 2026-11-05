# Recv Badge opcode family

## BadgeEquip

- Direction: server->client receive
- KMS2 value: 0x7f
- GMS2 value: 0x81
- Opcode status: by-model
- Handler: `CSceneStateGame::FUN_141730920` (src/ms2/client/ms2/scenestategame.cpp:11004; VA 0x141730920)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt32  [branch/loop context], ReadInt32 , ReadInt64 , ReadInt32 , ReadUInt8 , ReadInt32  [branch/loop context], ReadUInt8 , ReadInt16  [branch/loop context]
- Opaque/helper calls: ClassInfo::IsKindOf, FUN_140166410, FUN_140523c40, FUN_140524eb0, FUN_140526b70, FUN_1409613d0, FUN_140a6a840, FUN_141275260, FUN_14165f460, FUN_14166ccb0, FUN_141ad9c40, WorldService::GetInstance
- Evidence: game:FUN_141730920; user; shift 2
- Aliases: Gem

