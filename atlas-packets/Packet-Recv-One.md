# Recv One opcode family

## OneTimeEffect

- Direction: server->client receive
- KMS2 value: 0xf1
- GMS2 value: 0xf3
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnOneTimeEffect` (src/ms2/client/ms2/scenestategame.cpp:8459; VA 0x14173a420)
- Layout status: partial
- Ordered fields: ReadInt32 , ReadBool , ReadUnicodeString  [branch/loop context]
- Opaque/helper calls: FUN_14016a600, FUN_140ad4b90
- Evidence: game:FUN_14173a420; user; shift 2; layout 2
- Aliases: —

