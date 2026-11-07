# Recv Gm opcode family

## GmCommand

- Direction: server->client receive
- KMS2 value: 0x106
- GMS2 value: 0x108
- Opcode status: by-model
- Handler: `CSceneStateGame::OnGmCommand` (src/ms2/client/ms2/scenestategame.cpp:5159; VA 0x14173c090)
- Layout status: partial
- Ordered fields: ReadUInt8 
- Opaque/helper calls: FUN_14173c0f0
- Evidence: game:FUN_14173c090; user; shift +2
- Aliases: GMCommand

