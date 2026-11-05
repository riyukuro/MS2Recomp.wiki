# Recv Fitting opcode family

## FittingDoll

- Direction: server->client receive
- KMS2 value: 0x7b
- GMS2 value: 0x7d
- Opcode status: by-model
- Handler: `CSceneStateGame::FUN_14172b350` (src/ms2/client/ms2/scenestategame.cpp:12127; VA 0x14172b350)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt32 , ReadInt64 , ReadInt32 , ReadUInt8 , ReadInt32  [branch/loop context], ReadInt32 , ReadInt64 , ReadUInt8 , ReadInt32 , ReadInt32  [branch/loop context], ReadInt64  [branch/loop context], ReadInt32 , ReadInt64 , ReadUInt8 , ReadInt32 , ReadInt64  [branch/loop context], ReadUInt8 , ReadInt64  [branch/loop context], ReadInt32 , ReadInt32  [branch/loop context]
- Opaque/helper calls: FUN_140166410, FUN_1401cd040, FUN_140523c40, FUN_140524eb0, FUN_140526c10, FUN_140527a20, FUN_140884db0, FUN_140d73bc0, FUN_1410cb4c0, FUN_14121b840, FUN_14121c710, FUN_14123c580, WorldService::GetInstance
- Evidence: game:FUN_14172b350; user; shift 2
- Aliases: —

