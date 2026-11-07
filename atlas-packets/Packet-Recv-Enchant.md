# Recv Enchant opcode family

## EnchantScroll

- Direction: server->client receive
- KMS2 value: 0xbf
- GMS2 value: 0xc1
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnEnchantScroll` (src/ms2/client/ms2/scenestategame.cpp:8080; VA 0x141734950)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt32  [branch/loop context], ReadInt32 , ReadInt16 
- Opaque/helper calls: FUN_140938cd0, FUN_140cd7aa0, FUN_140eb4ba0, FUN_140f3b920, FUN_140f3bd10, FUN_140f3c6c0, FUN_141abf6e0
- Evidence: game:FUN_141734950; user; shift 2; UIEnchantScrollDialog
- Aliases: —

