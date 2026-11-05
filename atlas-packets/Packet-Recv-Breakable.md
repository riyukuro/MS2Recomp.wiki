# Recv Breakable opcode family

## Breakable

- Direction: server->client receive
- KMS2 value: 0x4f
- GMS2 value: 0x50
- Opcode status: by-model
- Handler: `CSceneStateGame::FUN_1417212d0` (src/ms2/client/ms2/scenestategame.cpp:3666; VA 0x1417212d0)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt32  [branch/loop context], ReadString , ReadUInt8 , ReadUInt8 , ReadInt32 , ReadInt32 
- Opaque/helper calls: FUN_1401cd040, FUN_140ade420, FUN_140adeaa0, FUN_1410caa60, WorldService::GetInstance
- Evidence: game:FUN_1417212d0; user; shift 1
- Aliases: —

