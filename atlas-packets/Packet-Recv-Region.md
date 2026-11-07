# Recv Region opcode family

## RegionSkill

- Direction: server->client receive
- KMS2 value: 0x4c
- GMS2 value: 0x4d
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnRegionSkill` (src/ms2/client/ms2/scenestategame.cpp:7717; VA 0x141720e50)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt32 , ReadInt32  [branch/loop context], ReadInt32 , ReadUInt8 , ReadInt32 , ReadInt16 , ReadFloat , ReadFloat 
- Opaque/helper calls: FUN_1416f6e40, WorldService::GetInstance
- Evidence: game:FUN_141720e50; user; shift 1; layout 2
- Aliases: —

