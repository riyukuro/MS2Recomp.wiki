# Recv User opcode family

## UserSync

- Direction: server->client receive
- KMS2 value: 0x1c
- GMS2 value: 0x1c
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnUserSync` (src/ms2/client/ms2/scenestategame.cpp:2468; VA 0x141712690)
- Layout status: partial
- Ordered fields: ReadInt32 
- Opaque/helper calls: FUN_1417127b0, WorldService::GetInstance
- Evidence: game:FUN_141712690; user; shift 0; layout 2
- Aliases: —

## UserChat

- Direction: server->client receive
- KMS2 value: 0x1d
- GMS2 value: 0x1d
- Opcode status: by-model
- Handler: `UIDebugPacketDialog::OnPacketCount` (src/ms2/client/ms2/uidebugpacketdialog.cpp:257; VA 0x141291240)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: FUN_1401fa700, FUN_140710590
- Evidence: no dispatcher case; user; shift +0
- Aliases: —

## UserBattle

- Direction: server->client receive
- KMS2 value: 0x2f
- GMS2 value: 0x30
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnUserBattle` (src/ms2/client/ms2/scenestategame.cpp:3276; VA 0x141717580)
- Layout status: partial
- Ordered fields: ReadInt32 , ReadUInt8 
- Opaque/helper calls: FUN_14166ce70, FUN_1416764a0, WorldService::GetInstance
- Evidence: game:FUN_141717580; user; edge +1: actor id + battle flag
- Aliases: —

## UserSkinColor

- Direction: server->client receive
- KMS2 value: 0x30
- GMS2 value: 0x31
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnUserSkinColor` (src/ms2/client/ms2/scenestategame.cpp:3246; VA 0x141717340)
- Layout status: partial
- Ordered fields: ReadInt32 , ReadInt32 , ReadInt32 
- Opaque/helper calls: FUN_1409613d0, FUN_140a6a840, FUN_141656780, FUN_1416591e0, FUN_141b6dea0, FUN_141b6f220, WorldService::GetInstance
- Evidence: game:FUN_141717340; user; edge +1: actor id + 2 skin colors
- Aliases: —

## UserState

- Direction: server->client receive
- KMS2 value: 0x36
- GMS2 value: 0x37
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnUserState` (src/ms2/client/ms2/scenestategame.cpp:5765; VA 0x141721940)
- Layout status: partial
- Ordered fields: ReadInt32 , ReadUInt8 
- Opaque/helper calls: WorldService::GetInstance
- Evidence: game:FUN_141721940; user; shift 1; layout 2
- Aliases: —

## UserMoveByPortal

- Direction: server->client receive
- KMS2 value: 0x5f
- GMS2 value: 0x60
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnUserMoveByPortal` (src/ms2/client/ms2/scenestategame.cpp:5781; VA 0x141721a30)
- Layout status: partial
- Ordered fields: ReadInt32 , ReadUInt8 
- Opaque/helper calls: CUserMail::FUN_1408e57f0, FUN_1409613d0, FUN_141528e50, FUN_1416629d0, FUN_141ac9270, WorldService::GetInstance
- Evidence: game:FUN_141721a30; user; edge +1: id, pos, rot, flag; MyPC teleport
- Aliases: —

## UserMaid

- Direction: server->client receive
- KMS2 value: 0x9e
- GMS2 value: 0xa0
- Opcode status: by-model
- Handler: `CSceneStateGame::FUN_141732af0` (src/ms2/client/ms2/scenestategame.cpp:3742; VA 0x141732af0)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: —
- Evidence: game:FUN_141732af0; user; shift 2
- Aliases: —

## UserEnv

- Direction: server->client receive
- KMS2 value: 0xa8
- GMS2 value: 0xaa
- Opcode status: by-model
- Handler: `CSceneStateGame::FUN_141736940` (src/ms2/client/ms2/scenestategame.cpp:4418; VA 0x141736940)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt32  [branch/loop context], ReadInt32 , ReadInt32  [branch/loop context], ReadInt32 , ReadInt32 , ReadInt32 , ReadInt32 , ReadUInt8 , ReadInt32 , ReadInt32 , ReadInt32 , ReadInt32 , ReadInt32 , ReadInt32 , ReadInt32 , ReadUInt8 , ReadInt32 , ReadInt16 , ReadInt32 , ReadInt16  [branch/loop context], ReadInt32 , ReadInt32 , ReadInt32 , ReadInt64 , ReadInt32  [branch/loop context], ReadInt64 
- Opaque/helper calls: FUN_140938cd0, FUN_1412751b0, FUN_141661c70, FUN_1418a8f80, FUN_141a60f00, FUN_141ac0ac0, WorldService::GetInstance
- Evidence: game:FUN_141736940; user; shift 2; s_fame_point_update, UIAchieveDialog
- Aliases: UserEnvironment

## UserConditionEvent

- Direction: server->client receive
- KMS2 value: 0xbd
- GMS2 value: 0xbf
- Opcode status: confirmed
- Handler: unmapped
- Layout status: none
- Ordered fields: —
- Opaque/helper calls: —
- Evidence: game:FUN_1412a53e0; user; shift 2; modes 2/2
- Aliases: —

