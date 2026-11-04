# Recv Local opcode family

## LocalCamera

- Direction: server->client receive
- KMS2 value: 0xe9
- GMS2 value: 0xeb
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnLocalCamera` (src/ms2/client/ms2/scenestategame.cpp:6586; VA 0x14173a370)
- Layout status: partial
- Ordered fields: ReadInt32 , ReadBool , ReadInt32 
- Opaque/helper calls: FUN_140aecbb0
- Evidence: game:FUN_14173a370; user; shift 2; layout 3
- Aliases: —

