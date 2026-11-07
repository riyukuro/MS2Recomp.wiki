# Recv Worldmap opcode family

## Worldmap

- Direction: server->client receive
- KMS2 value: 0x84
- GMS2 value: 0x86
- Opcode status: by-model
- Handler: `UIWorldMapDialog::vfunc_79` (src/ms2/client/ms2/uiworldmapdialog.cpp:400; VA 0x141b54d50)
- Layout status: partial
- Ordered fields: ReadUInt8  [branch/loop context], ReadUInt8  [branch/loop context]
- Opaque/helper calls: FUN_14070fe80, FUN_140d73bc0, UIDialog::vfunc_79
- Evidence: no dispatcher case; user; shift +2
- Aliases: WorldMap

