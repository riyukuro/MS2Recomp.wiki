# Recv Ui opcode family

## UiText

- Direction: server->client receive
- KMS2 value: 0x94
- GMS2 value: 0x96
- Opcode status: by-model
- Handler: `CSceneStateGame::FUN_141731190` (src/ms2/client/ms2/scenestategame.cpp:7884; VA 0x141731190)
- Layout status: partial
- Ordered fields: ReadInt32 , ReadInt32 , ReadInt32 
- Opaque/helper calls: WorldService::GetInstance
- Evidence: game:FUN_141731190; user; shift 2
- Aliases: UIText

