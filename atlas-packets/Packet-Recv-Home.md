# Recv Home opcode family

## HomeCommand

- Direction: server->client receive
- KMS2 value: 0xb7
- GMS2 value: 0xb9
- Opcode status: by-model
- Handler: `CSceneStateGame::FUN_1417340f0` (src/ms2/client/ms2/scenestategame.cpp:7981; VA 0x1417340f0)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt32  [branch/loop context], ReadInt64 , ReadInt32 , ReadInt32 , ReadInt64  [branch/loop context], ReadInt64 , ReadInt64  [branch/loop context], ReadInt64 
- Opaque/helper calls: FUN_140938c30, FUN_141662640, FUN_141662690, FUN_141662710, FUN_141a5a560, WorldService::GetInstance
- Evidence: game:FUN_1417340f0; user; shift 2
- Aliases: —

## HomeBank

- Direction: server->client receive
- KMS2 value: 0xdc
- GMS2 value: 0xde
- Opcode status: by-model
- Handler: `CSceneStateGame::OnHomeBank` (src/ms2/client/ms2/scenestategame.cpp:6553; VA 0x141738290)
- Layout status: partial
- Ordered fields: ReadInt64 
- Opaque/helper calls: FUN_140bbea00, FUN_140de48d0, FUN_1412c5330, FUN_141662850, FUN_141b10ba0, WorldService::GetInstance
- Evidence: game:FUN_141738290; user; shift 2
- Aliases: —

## HomeDoctor

- Direction: server->client receive
- KMS2 value: 0xdd
- GMS2 value: 0xdf
- Opcode status: by-model
- Handler: `CSceneStateGame::OnHomeDoctor` (src/ms2/client/ms2/scenestategame.cpp:6572; VA 0x141738380)
- Layout status: partial
- Ordered fields: ReadInt64 
- Opaque/helper calls: FUN_140bbea00, FUN_1412c54e0, FUN_141662890, WorldService::GetInstance
- Evidence: game:FUN_141738380; user; shift 2
- Aliases: —

## HomeAction

- Direction: server->client receive
- KMS2 value: 0xea
- GMS2 value: 0xec
- Opcode status: by-model
- Handler: `CSceneStateGame::FUN_141738b40` (src/ms2/client/ms2/scenestategame.cpp:8327; VA 0x141738b40)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadUInt8  [branch/loop context], ReadUInt8  [branch/loop context], ReadInt32  [branch/loop context], ReadUnicodeString , ReadUInt8 , ReadUInt8  [branch/loop context]
- Opaque/helper calls: FUN_1401cd040, FUN_1409c1730, FUN_140ae51b0, FUN_140ae5240, FUN_140dee4a0, FUN_140dff600, FUN_140eda1b0, FUN_140faf900, FUN_140fb0290, FUN_140fb5650, FUN_1412751b0, FUN_1412751f0, FUN_141739220, Unk_AkoHouseSvc::GetInstance
- Evidence: game:FUN_141738b40; user; shift 2; UIUGCCubeNoticeDialog
- Aliases: HomeGame,ResponseHomeAction

## HomeInvite

- Direction: server->client receive
- KMS2 value: 0xf8
- GMS2 value: 0xfa
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnHomeInvite` (src/ms2/client/ms2/scenestategame.cpp:6597; VA 0x14173a990)
- Layout status: partial
- Ordered fields: ReadUInt8 
- Opaque/helper calls: FUN_14173aa10, FUN_14173ad60
- Evidence: game:FUN_14173a990; user; shift 2; modes 2/2
- Aliases: InviteToHome

## HomeBlock

- Direction: server->client receive
- KMS2 value: 0x138
- GMS2 value: 0x13a
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnHomeBlock` (src/ms2/client/ms2/scenestategame.cpp:5438; VA 0x14173fc00)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: FUN_140a46b90
- Evidence: game:FUN_14173fc00; HomeBlockManager mode 4 adds home-block records
- Aliases: —

