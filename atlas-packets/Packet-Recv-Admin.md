# Recv Admin opcode family

## AdminBlock

- Direction: server->client receive
- KMS2 value: 0x62
- GMS2 value: 0x64
- Opcode status: by-model
- Handler: `CSceneStateGame::OnAdminBlock` (src/ms2/client/ms2/scenestategame.cpp:3713; VA 0x141721c90)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: FUN_140a6a830
- Evidence: game:FUN_141721c90; user; shift +2
- Aliases: —

## Admin

- Direction: server->client receive
- KMS2 value: 0x67
- GMS2 value: 0x69
- Opcode status: by-model
- Handler: `CSceneStateGame::OnAdmin` (src/ms2/client/ms2/scenestategame.cpp:5852; VA 0x1417232a0)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadUInt8  [branch/loop context]
- Opaque/helper calls: FUN_140930150
- Evidence: game:FUN_1417232a0; user; shift 2
- Aliases: —

