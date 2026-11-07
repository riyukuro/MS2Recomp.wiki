# Recv Mastery opcode family

## Mastery

- Direction: server->client receive
- KMS2 value: 0xcd
- GMS2 value: 0xcf
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnMastery` (src/ms2/client/ms2/scenestategame.cpp:3920; VA 0x141735440)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadUInt8  [branch/loop context], ReadInt32 , ReadInt32 , ReadInt32  [branch/loop context], ReadInt32 , ReadInt32 , ReadInt16 , ReadInt16  [branch/loop context], ReadInt32 , ReadInt32 , ReadInt16 , ReadInt16  [branch/loop context]
- Opaque/helper calls: FUN_1401c0d90, FUN_1403b2240, FUN_140938b90, FUN_140938cd0, FUN_1409670b0, FUN_1409670c0, FUN_140b6d710, FUN_140eb0bf0, FUN_140eb4be0, FUN_140eb4c10, FUN_1412751b0, FUN_141924630, FUN_141938190, FUN_141abf6e0, WorldService::GetInstance
- Evidence: game:FUN_141735440; user; shift 2; s_pettaming_mastery, s_fishing_grade_up
- Aliases: —

