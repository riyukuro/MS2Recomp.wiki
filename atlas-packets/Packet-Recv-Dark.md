# Recv Dark opcode family

## DarkStream

- Direction: server->client receive
- KMS2 value: 0xc5
- GMS2 value: 0xc7
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnDarkStream` (src/ms2/client/ms2/scenestategame.cpp:8118; VA 0x141734ca0)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt32  [branch/loop context]
- Opaque/helper calls: FUN_140f34ab0, FUN_140f34cb0, FUN_140f9d8a0
- Evidence: game:FUN_141734ca0; user; shift 2; UIDarkStreamResultDialog
- Aliases: —

