# Recv Legion opcode family

## LegionBattle

- Direction: server->client receive
- KMS2 value: 0xf4
- GMS2 value: 0xf6
- Opcode status: by-model
- Handler: `CSceneStateGame::FUN_14173a720` (src/ms2/client/ms2/scenestategame.cpp:8478; VA 0x14173a720)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt16  [branch/loop context], ReadInt32 , ReadInt32 , ReadInt64 , ReadInt32  [branch/loop context], ReadInt32 , ReadInt64 , ReadInt32  [branch/loop context]
- Opaque/helper calls: FUN_1406fc480, FUN_1406fc590
- Evidence: game:FUN_14173a720; user; shift 2
- Aliases: —

