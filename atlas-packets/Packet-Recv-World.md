# Recv World opcode family

## WorldShareInfo

- Direction: server->client receive
- KMS2 value: 0xb0
- GMS2 value: 0xb2
- Opcode status: by-model
- Handler: `CSceneStateGame::FUN_141733b30` (src/ms2/client/ms2/scenestategame.cpp:9755; VA 0x141733b30)
- Layout status: partial
- Ordered fields: ReadUInt8 
- Opaque/helper calls: FUN_1406cd330, FUN_14092c190, FUN_140930b10, FUN_14125c5d0, Unk_BmNewTag
- Evidence: game:FUN_141733b30; user; shift 2
- Aliases: —

## World

- Direction: server->client receive
- KMS2 value: 0xb9
- GMS2 value: 0xbb
- Opcode status: by-model
- Handler: `CSceneStateGame::FUN_1417343c0` (src/ms2/client/ms2/scenestategame.cpp:3883; VA 0x1417343c0)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: WorldService::GetInstance
- Evidence: game:FUN_1417343c0; user; shift 2
- Aliases: FinalizeServerEnter

## WorldTimeSync

- Direction: server->client receive
- KMS2 value: 0x110
- GMS2 value: 0x112
- Opcode status: confirmed
- Handler: `CNetworkService::FUN_14153a8a0` (src/ms2/client/ms2/networkservice.cpp:806; VA 0x14153a8a0)
- Layout status: partial
- Ordered fields: ReadInt32 
- Opaque/helper calls: WorldService::GetInstance
- Evidence: net:FUN_14153a8a0; int interval updates world clock at field entry; 597 x 4 B
- Aliases: —

## WorldChampion

- Direction: server->client receive
- KMS2 value: 0x11e
- GMS2 value: 0x120
- Opcode status: confirmed
- Handler: `UIWorldChampionRewardDialog::OnPacket` (src/ms2/client/ms2/uiworldchampionrewarddialog.cpp:243; VA 0x140feb1b0)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: FUN_1412751f0
- Evidence: game:UIWorldChampionRewardDialog::OnPacket RegisterHandler(0x11e) (uiworldchampionrewarddialog.cpp:195); shift +2
- Aliases: —

