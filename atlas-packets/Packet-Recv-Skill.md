# Recv Skill opcode family

## SkillUse

- Direction: server->client receive
- KMS2 value: 0x3c
- GMS2 value: 0x3d
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnSkillUse` (src/ms2/client/ms2/scenestategame.cpp:3297; VA 0x141717b40)
- Layout status: partial
- Ordered fields: ReadInt64 , ReadInt32 , ReadInt32 , ReadInt32 , ReadInt16 , ReadUInt8 , ReadBool , ReadBool  [branch/loop context], ReadInt32  [branch/loop context]
- Opaque/helper calls: FUN_140166410, FUN_14166cc40, FUN_141673b40, FUN_141676a10, FUN_141b0e1d0, WorldService::GetInstance
- Evidence: game:FUN_141717b40; user; shift 1; layout 15
- Aliases: —

## SkillDamage

- Direction: server->client receive
- KMS2 value: 0x3d
- GMS2 value: 0x3e
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnSkillDamage` (src/ms2/client/ms2/scenestategame.cpp:5440; VA 0x14171c0b0)
- Layout status: partial
- Ordered fields: ReadUInt8 
- Opaque/helper calls: FUN_14171c1d0, FUN_14171cdf0, FUN_14171d610, FUN_14171d820, FUN_14171dc40, FUN_14171e440, FUN_14171e860, FUN_14171e9a0
- Evidence: game:FUN_14171c0b0; user; shift 1; modes 8/8
- Aliases: —

## SkillSync

- Direction: server->client receive
- KMS2 value: 0x3e
- GMS2 value: 0x3f
- Opcode status: by-model
- Handler: `CSceneStateGame::FUN_141718150` (src/ms2/client/ms2/scenestategame.cpp:3361; VA 0x141718150)
- Layout status: partial
- Ordered fields: ReadInt64 , ReadInt32 , ReadInt32 , ReadInt16 , ReadUInt8 , ReadBool , ReadBool , ReadFloat 
- Opaque/helper calls: FUN_14166ccb0, FUN_141673b40, FUN_1417ec630, WorldService::GetInstance
- Evidence: game:FUN_141718150; user; shift 1
- Aliases: —

## SkillCancel

- Direction: server->client receive
- KMS2 value: 0x3f
- GMS2 value: 0x40
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnSkillCancel` (src/ms2/client/ms2/scenestategame.cpp:3409; VA 0x141718680)
- Layout status: partial
- Ordered fields: ReadInt64 , ReadInt32 
- Opaque/helper calls: FUN_14166ccb0, WorldService::GetInstance
- Evidence: game:FUN_141718680; user; shift 1; layout 2
- Aliases: —

## SkillUseFailed

- Direction: server->client receive
- KMS2 value: 0x40
- GMS2 value: 0x41
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnSkillUseFailed` (src/ms2/client/ms2/scenestategame.cpp:3425; VA 0x1417187b0)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt64 , ReadInt32 , ReadUInt8 , ReadInt32  [branch/loop context], ReadInt32 , ReadInt32 
- Opaque/helper calls: FUN_141523bc0, FUN_14166ccb0, WorldService::GetInstance
- Evidence: game:FUN_1417187b0; user; shift 1; layout 4; log OnSkillUseFailed
- Aliases: —

## SkillCooldown

- Direction: server->client receive
- KMS2 value: 0x42
- GMS2 value: 0x43
- Opcode status: by-model
- Handler: `CSceneStateGame::OnSkillCooldown` (src/ms2/client/ms2/scenestategame.cpp:7855; VA 0x14172f030)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt64 , ReadInt32 , ReadInt32 
- Opaque/helper calls: FUN_141523bc0, FUN_1419f37f0, WorldService::GetInstance
- Evidence: game:FUN_14172f030; user; shift 1
- Aliases: —

## SkillResetCooldown

- Direction: server->client receive
- KMS2 value: 0x43
- GMS2 value: 0x44
- Opcode status: by-model
- Handler: `CSceneStateGame::OnSkillResetCooldown` (src/ms2/client/ms2/scenestategame.cpp:4231; VA 0x14172f1c0)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: FUN_141523bc0, WorldService::GetInstance
- Evidence: game:FUN_14172f1c0; user; shift 1
- Aliases: —

## SkillPoint

- Direction: server->client receive
- KMS2 value: 0x44
- GMS2 value: 0x45
- Opcode status: by-model
- Handler: `CSceneStateGame::FUN_14172f210` (src/ms2/client/ms2/scenestategame.cpp:4241; VA 0x14172f210)
- Layout status: partial
- Ordered fields: ReadInt32 , ReadInt32 , ReadInt32 , ReadInt32 , ReadInt16 , ReadInt32 , ReadInt32 
- Opaque/helper calls: FUN_14174a510, FUN_141b0ce20, WorldService::GetInstance
- Evidence: game:FUN_14172f210; user; shift 1
- Aliases: —

## SkillMacro

- Direction: server->client receive
- KMS2 value: 0xd1
- GMS2 value: 0xd3
- Opcode status: by-model
- Handler: `CSceneStateGame::OnSkillMacro` (src/ms2/client/ms2/scenestategame.cpp:4675; VA 0x141737d60)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: FUN_141523bc0, WorldService::GetInstance
- Evidence: game:FUN_141737d60; user; shift 2
- Aliases: Macro

## SkillBookTree

- Direction: server->client receive
- KMS2 value: 0x10c
- GMS2 value: 0x10e
- Opcode status: by-model
- Handler: `UISkillBookTreeDialog::vfunc_79` (src/ms2/client/ms2/uiskillbookautodistributedialog.cpp:1962; VA 0x140ec7890)
- Layout status: partial
- Ordered fields: ReadUInt8  [branch/loop context], ReadInt32 , ReadInt64 , ReadInt32 , ReadInt32  [branch/loop context], ReadInt64  [branch/loop context], ReadInt64 , ReadInt32 , ReadInt64  [branch/loop context], ReadUnicodeString , ReadUInt8 
- Opaque/helper calls: FUN_14028dfa0, FUN_14070fe80, FUN_140d73aa0, FUN_1412751f0, UIDialog::vfunc_79
- Evidence: no dispatcher case; user; shift +2
- Aliases: —

