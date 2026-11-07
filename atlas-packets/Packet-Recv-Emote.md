# Recv Emote opcode family

## Emote

- Direction: server->client receive
- KMS2 value: 0x1f
- GMS2 value: 0x1f
- Opcode status: by-model
- Handler: `CSceneStateGame::FUN_141712a90` (src/ms2/client/ms2/scenestategame.cpp:2533; VA 0x141712a90)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt32 , ReadInt32 , ReadInt32 , ReadBool , ReadInt64 , ReadInt64 , ReadBool , ReadInt32  [branch/loop context], ReadInt32 , ReadInt64 , ReadInt64 , ReadUInt8  [branch/loop context]
- Opaque/helper calls: FUN_140939a10, FUN_140d73bc0, FUN_141523bc0, WorldService::GetInstance
- Evidence: game:FUN_141712a90; user; shift 0
- Aliases: Emotion

