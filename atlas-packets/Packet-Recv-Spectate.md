# Recv Spectate opcode family

## SpectateMushtopia

- Direction: server->client receive
- KMS2 value: 0x11a
- GMS2 value: 0x11c
- Opcode status: by-model
- Handler: `CSceneStateGame::OnSpectateMushtopia` (src/ms2/client/ms2/scenestategame.cpp:8717; VA 0x14173d180)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt64  [branch/loop context]
- Opaque/helper calls: FUN_141bd0cc0, WorldService::GetInstance
- Evidence: game:FUN_14173d180; user; shift +2
- Aliases: Spectate

