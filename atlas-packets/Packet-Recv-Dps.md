# Recv Dps opcode family

## DpsStat

- Direction: server->client receive
- KMS2 value: 0x86
- GMS2 value: 0x88
- Opcode status: by-model
- Handler: `CSceneStateGame::FUN_141731730` (src/ms2/client/ms2/scenestategame.cpp:4295; VA 0x141731730)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadUInt8  [branch/loop context], ReadInt32 , ReadInt32 , ReadInt32  [branch/loop context], ReadInt32 , ReadInt32 , ReadUInt8  [branch/loop context], ReadInt32 
- Opaque/helper calls: WorldService::GetInstance
- Evidence: game:FUN_141731730; user; shift 2
- Aliases: DPSStat

