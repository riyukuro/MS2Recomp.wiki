# Recv Beauty opcode family

## Beauty

- Direction: server->client receive
- KMS2 value: 0x31
- GMS2 value: 0x32
- Opcode status: by-model
- Handler: `UIBeautyShopDialog::FUN_1418c80b0` (src/ms2/client/ms2/uibeautyshopdialog.cpp:1510; VA 0x1418c80b0)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadUInt8 , ReadUInt8 , ReadUInt8 , ReadInt64 , ReadInt16 , ReadInt32  [branch/loop context], ReadInt32 , ReadInt32  [branch/loop context], ReadInt32 , ReadInt32  [branch/loop context], ReadUInt8 , ReadInt32  [branch/loop context]
- Opaque/helper calls: FUN_1405276c0, FUN_1406e37f0, FUN_1406e5420, FUN_140d74390, FUN_140f011b0, FUN_140f01220, FUN_1412751f0, FUN_1412752d0, FUN_14134a120, FUN_14134a2e0, FUN_141811980, FUN_1418c74e0, FUN_1418c8ee0, FUN_1418ca380, FUN_1418cb6d0
- Evidence: no dispatcher case; user; shift +1
- Aliases: —

