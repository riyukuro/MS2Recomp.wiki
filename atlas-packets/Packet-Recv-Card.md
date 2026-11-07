# Recv Card opcode family

## CardReverseGame

- Direction: server->client receive
- KMS2 value: 0xda
- GMS2 value: 0xdc
- Opcode status: by-model
- Handler: `UICardReverseGameDialog::vfunc_79` (src/ms2/client/ms2/uicardreversegamedialog.cpp:175; VA 0x140f26e00)
- Layout status: partial
- Ordered fields: ReadUInt8  [branch/loop context], ReadInt32 , ReadInt32 , ReadInt32 , ReadInt32 , ReadUInt8 , ReadInt32 , ReadInt32 , ReadUInt8  [branch/loop context]
- Opaque/helper calls: FUN_140523c40, FUN_14070fe80, FUN_1407cb9c0, FUN_1407cba60, FUN_1407cbb20, FUN_1409c0d20, FUN_140d73aa0, FUN_140f28b30, FUN_141415450, FUN_141415600, FUN_141811980, GFx::Value, UIDialog::vfunc_79
- Evidence: no dispatcher case; user; shift +2
- Aliases: —

