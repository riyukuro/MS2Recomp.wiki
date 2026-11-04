# Recv Mentor opcode family

## Mentor

- Direction: server->client receive
- KMS2 value: 0x10a
- GMS2 value: 0x10c
- Opcode status: confirmed
- Handler: `CInstrumentManager::OnPacket` (src/ms2/client/ms2/instrumentmanager.cpp:334; VA 0x140d061b0)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt32  [branch/loop context], ReadInt32 , ReadInt32 , ReadInt32 , ReadInt32  [branch/loop context], ReadInt32 , ReadInt32 , ReadUInt8  [branch/loop context], ReadInt32 , ReadInt32 , ReadInt32 , ReadInt32 , ReadInt32 , ReadBool , ReadString  [branch/loop context], ReadInt32  [branch/loop context], ReadInt32 , ReadInt64  [branch/loop context], ReadInt64  [branch/loop context], ReadInt32 , ReadInt64  [branch/loop context], ReadString , ReadInt32  [branch/loop context], ReadUInt8  [branch/loop context]
- Opaque/helper calls: FUN_140524eb0, FUN_140527320, FUN_140a5d680, FUN_140a6a840, FUN_140fefd00, FUN_140ff0090, FUN_14100e9a0, FUN_1411a4a00, FUN_14123c580, FUN_141472bc0, Unk_EffectTarget, WorldService::GetInstance
- Evidence: net:FUN_140b719e0; user; shift 2; CMentoringManager
- Aliases: —

