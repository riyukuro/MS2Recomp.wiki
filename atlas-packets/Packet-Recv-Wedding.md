# Recv Wedding opcode family

## Wedding

- Direction: server->client receive
- KMS2 value: 0x128
- GMS2 value: 0x12a
- Opcode status: by-model
- Handler: `CInstrumentManager::OnPacket` (src/ms2/client/ms2/instrumentmanager.cpp:334; VA 0x140d061b0)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt32  [branch/loop context], ReadInt32 , ReadInt32 , ReadInt32 , ReadInt32  [branch/loop context], ReadInt32 , ReadInt32 , ReadUInt8  [branch/loop context], ReadInt32 , ReadInt32 , ReadInt32 , ReadInt32 , ReadInt32 , ReadBool , ReadString  [branch/loop context], ReadInt32  [branch/loop context], ReadInt32 , ReadInt64  [branch/loop context], ReadInt64  [branch/loop context], ReadInt32 , ReadInt64  [branch/loop context], ReadString , ReadInt32  [branch/loop context], ReadUInt8  [branch/loop context]
- Opaque/helper calls: FUN_140524eb0, FUN_140527320, FUN_140a5d680, FUN_140a6a840, FUN_140fefd00, FUN_140ff0090, FUN_14100e9a0, FUN_1411a4a00, FUN_14123c580, FUN_141472bc0, Unk_EffectTarget, WorldService::GetInstance
- Evidence: game:FUN_1409eed90; user; shift 2
- Aliases: Marriage

## WeddingBillboard

- Direction: server->client receive
- KMS2 value: 0x12a
- GMS2 value: 0x12c
- Opcode status: by-model
- Handler: `UIWeddingBillboardDialog::OnLoadComplete` (src/ms2/client/ms2/uiweddingbillboarddialog.cpp:153; VA 0x140fc2e70)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: FUN_140710590, FUN_140bccd50, UIDialog::OnLoadComplete
- Evidence: no dispatcher case; user; shift +2
- Aliases: —

