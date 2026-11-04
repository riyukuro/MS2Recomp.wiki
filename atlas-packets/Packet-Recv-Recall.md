# Recv Recall opcode family

## RecallUser

- Direction: server->client receive
- KMS2 value: 0x8c
- GMS2 value: 0x8e
- Opcode status: by-model
- Handler: `CSceneStateGame::FUN_141731c10` (src/ms2/client/ms2/scenestategame.cpp:4739; VA 0x141731c10)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadUInt8  [branch/loop context], ReadUnicodeString , ReadInt32 , ReadUnicodeString  [branch/loop context], ReadUInt8 , ReadUnicodeString  [branch/loop context], ReadUnicodeString  [branch/loop context], ReadUInt8 
- Opaque/helper calls: FUN_140714f90, FUN_140d73c60, FUN_140d73d20, FUN_1412751b0, FUN_141a02460, FUN_141a02480, FUN_141a024a0
- Evidence: game:FUN_141731c10; user; shift 2
- Aliases: —

## RecallScroll

- Direction: server->client receive
- KMS2 value: 0xbc
- GMS2 value: 0xbe
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnRecallScroll` (src/ms2/client/ms2/scenestategame.cpp:8044; VA 0x141734530)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadUInt8 , ReadUnicodeString , ReadInt32 , ReadInt32 , ReadInt32 , ReadInt64 
- Opaque/helper calls: FUN_140bc1870, FUN_1412751f0, FUN_141276180, FUN_14129c920, FUN_14129caa0
- Evidence: game:FUN_141734530; user; shift 2; s_cash_recall_wedding_notice
- Aliases: —

