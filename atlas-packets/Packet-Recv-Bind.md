# Recv Bind opcode family

## BindItem

- Direction: server->client receive
- KMS2 value: 0x103
- GMS2 value: 0x105
- Opcode status: by-model
- Handler: `CSceneStateGame::OnBindItem` (src/ms2/client/ms2/scenestategame.cpp:8548; VA 0x14173b420)
- Layout status: partial
- Ordered fields: ReadInt64 
- Opaque/helper calls: FUN_140524eb0, FUN_140a5d680, WorldService::GetInstance
- Evidence: game:FUN_14173b420; user; shift 2
- Aliases: Item

