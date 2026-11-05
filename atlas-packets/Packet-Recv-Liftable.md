# Recv Liftable opcode family

## Liftable

- Direction: server->client receive
- KMS2 value: 0x73
- GMS2 value: 0x75
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnLiftable` (src/ms2/client/ms2/scenestategame.cpp:11939; VA 0x141729250)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt32  [branch/loop context], ReadString , ReadUInt8 , ReadInt32 , ReadUInt8 , ReadBool , ReadString  [branch/loop context], ReadUInt8 , ReadInt32 , ReadUInt8 , ReadString  [branch/loop context]
- Opaque/helper calls: FUN_1401cd040, FUN_1401d3700, FUN_1408a1430, FUN_1410c4b50, FUN_1414477f0, FUN_141447850, FUN_141447aa0, WorldService::GetInstance
- Evidence: game:FUN_141729250; user; shift 2; modes 4/4
- Aliases: —

