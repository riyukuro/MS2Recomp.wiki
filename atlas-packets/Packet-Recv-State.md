# Recv State opcode family

## StateSkill

- Direction: server->client receive
- KMS2 value: 0x41
- GMS2 value: 0x42
- Opcode status: by-model
- Handler: `CSceneStateGame::OnStateSkill` (src/ms2/client/ms2/scenestategame.cpp:3483; VA 0x141718b80)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt32  [branch/loop context], ReadInt64 , ReadInt32 , ReadInt32 
- Opaque/helper calls: FUN_14166ccb0, WorldService::GetInstance
- Evidence: game:FUN_141718b80; user; shift 1
- Aliases: —

## StateConsumeEp

- Direction: server->client receive
- KMS2 value: 0x64
- GMS2 value: 0x66
- Opcode status: by-model
- Handler: `CSceneStateGame::OnStateConsumeEp` (src/ms2/client/ms2/scenestategame.cpp:5805; VA 0x141722fb0)
- Layout status: partial
- Ordered fields: ReadInt32 
- Opaque/helper calls: FUN_14166ccb0, FUN_141670700, FUN_141b0ce20, WorldService::GetInstance
- Evidence: game:FUN_141722fb0; user; shift 2
- Aliases: —

## StateFallDamage

- Direction: server->client receive
- KMS2 value: 0x65
- GMS2 value: 0x67
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnStateFallDamage` (src/ms2/client/ms2/scenestategame.cpp:5821; VA 0x141723050)
- Layout status: partial
- Ordered fields: ReadInt32 , ReadInt32 
- Opaque/helper calls: FUN_1409331e0, FUN_140ac55a0, FUN_1411a4a00, FUN_14123c580, FUN_141658e60, FUN_1416764a0, UIDamageEffect::FUN_141910b10, WorldService::GetInstance
- Evidence: game:FUN_141723050; user; shift 2; layout 2
- Aliases: StateFallDmg

## StateFishingData

- Direction: server->client receive
- KMS2 value: 0xfa
- GMS2 value: 0xfc
- Opcode status: by-model
- Handler: `CSceneStateGame::OnStateFishingData` (src/ms2/client/ms2/scenestategame.cpp:8516; VA 0x14173b080)
- Layout status: partial
- Ordered fields: ReadInt32 , ReadInt32 , ReadInt32 
- Opaque/helper calls: WorldService::GetInstance
- Evidence: game:FUN_14173b080; user; shift +2
- Aliases: —

