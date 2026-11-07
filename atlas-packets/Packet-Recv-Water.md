# Recv Water opcode family

## WaterGunSkill

- Direction: server->client receive
- KMS2 value: 0x12f
- GMS2 value: 0x131
- Opcode status: confirmed
- Handler: `CSceneStateGame::FUN_14173f280` (src/ms2/client/ms2/scenestategame.cpp:6883; VA 0x14173f280)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt32  [branch/loop context], ReadInt32  [branch/loop context], ReadInt32 , ReadInt32  [branch/loop context], ReadInt32 
- Opaque/helper calls: FUN_141523bc0, WorldService::GetInstance
- Evidence: game:FUN_14173f280; updates water-gun state and guide-skill levels; captures share 0x12D sizes, but handler semantics distinguish it
- Aliases: —

