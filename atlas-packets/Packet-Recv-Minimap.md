# Recv Minimap opcode family

## MinimapPing

- Direction: server->client receive
- KMS2 value: 0x121
- GMS2 value: 0x123
- Opcode status: by-model
- Handler: `CSceneStateGame::OnMinimapPing` (src/ms2/client/ms2/scenestategame.cpp:6805; VA 0x14173de10)
- Layout status: partial
- Ordered fields: ReadInt64 , ReadUInt8 
- Opaque/helper calls: FUN_140c9b540, FUN_141a3b130
- Evidence: game:FUN_14173de10; user; shift 2
- Aliases: No

