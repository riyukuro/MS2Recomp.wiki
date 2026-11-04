# Recv Show opcode family

## ShowVibrate

- Direction: server->client receive
- KMS2 value: 0x77
- GMS2 value: 0x79
- Opcode status: by-model
- Handler: `CSceneStateGame::OnShowVibrate` (src/ms2/client/ms2/scenestategame.cpp:6032; VA 0x14172a850)
- Layout status: partial
- Ordered fields: ReadString 
- Opaque/helper calls: WorldService::GetInstance
- Evidence: game:FUN_14172a850; user; shift 2
- Aliases: —

