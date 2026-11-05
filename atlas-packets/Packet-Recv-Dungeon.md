# Recv Dungeon opcode family

## DungeonReward

- Direction: server->client receive
- KMS2 value: 0x1b
- GMS2 value: 0x1b
- Opcode status: by-model
- Handler: `UIDungeonRewardDialog::SendDungeonReward` (src/ms2/client/ms2/uidungeonrewarddialog.cpp:548; VA 0x140e25ff0)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: FUN_140710590
- Evidence: no dispatcher case; user; shift +0
- Aliases: Results

## DungeonMatch

- Direction: server->client receive
- KMS2 value: 0xef
- GMS2 value: 0xf1
- Opcode status: by-model
- Handler: `CSceneStateGame::OnDungeonMatch` (src/ms2/client/ms2/scenestategame.cpp:5183; VA 0x14173e4b0)
- Layout status: partial
- Ordered fields: ReadUInt8 
- Opaque/helper calls: FUN_140e146f0
- Evidence: game:FUN_14173e4b0; user; shift 2
- Aliases: ResetCamera

## DungeonWaiting

- Direction: server->client receive
- KMS2 value: 0xf0
- GMS2 value: 0xf2
- Opcode status: by-model
- Handler: unmapped
- Layout status: none
- Ordered fields: —
- Opaque/helper calls: —
- Evidence: no dispatcher case; user; shift +2
- Aliases: DungeonWait

## DungeonReviveCount

- Direction: server->client receive
- KMS2 value: 0xfb
- GMS2 value: 0xfd
- Opcode status: by-model
- Handler: `CSceneStateGame::OnDungeonReviveCount` (src/ms2/client/ms2/scenestategame.cpp:5073; VA 0x14173b1d0)
- Layout status: full
- Ordered fields: ReadInt32 
- Opaque/helper calls: —
- Evidence: game:FUN_14173b1d0; user; shift 2
- Aliases: —

## DungeonMission

- Direction: server->client receive
- KMS2 value: 0x100
- GMS2 value: 0x102
- Opcode status: by-model
- Handler: unmapped
- Layout status: none
- Ordered fields: —
- Opaque/helper calls: —
- Evidence: no dispatcher case; user; shift +2
- Aliases: —

## DungeonHelp

- Direction: server->client receive
- KMS2 value: 0x109
- GMS2 value: 0x10b
- Opcode status: by-model
- Handler: unmapped
- Layout status: none
- Ordered fields: —
- Opaque/helper calls: —
- Evidence: no dispatcher case; user; shift +2
- Aliases: DungeonHelper

