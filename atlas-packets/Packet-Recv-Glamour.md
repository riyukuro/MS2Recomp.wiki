# Recv Glamour opcode family

## GlamourAnvil

- Direction: server->client receive
- KMS2 value: 0x107
- GMS2 value: 0x109
- Opcode status: by-model
- Handler: `UIItemExtractionScrollDialog::vfunc_79` (src/ms2/client/ms2/uiitemextractionscrolldialog.cpp:235; VA 0x140e4a010)
- Layout status: partial
- Ordered fields: ReadUInt8  [branch/loop context], ReadInt64  [branch/loop context], ReadInt64 , ReadInt16 
- Opaque/helper calls: FUN_140166410, FUN_140527870, FUN_140527930, FUN_140529280, FUN_14070fe80, FUN_140a5d680, FUN_1412751f0, UIDialog::vfunc_79
- Evidence: no dispatcher case; user; shift +2
- Aliases: ItemExtraction

