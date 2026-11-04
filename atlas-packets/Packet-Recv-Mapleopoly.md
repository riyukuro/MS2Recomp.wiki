# Recv Mapleopoly opcode family

## Mapleopoly

- Direction: server->client receive
- KMS2 value: 0xe5
- GMS2 value: 0xe7
- Opcode status: by-model
- Handler: `UIBlueMarbleGameDialog::vfunc_79` (src/ms2/client/ms2/uibluemarblegamedialog.cpp:185; VA 0x140f21850)
- Layout status: partial
- Ordered fields: ReadUInt8  [branch/loop context], ReadInt32 , ReadInt32 , ReadInt32 , ReadInt32 , ReadUInt8  [branch/loop context], ReadInt32 , ReadInt32 , ReadInt32 , ReadInt32 , ReadInt16 , ReadInt32 , ReadInt32 , ReadInt32 , ReadInt32 , ReadUInt8  [branch/loop context]
- Opaque/helper calls: CUserMail::FUN_1408e57f0, FUN_14025e7c0, FUN_14070fe80, FUN_140710590, FUN_140cfee80, FUN_140f227a0, FUN_140f22bb0, FUN_140f22fe0, FUN_140f23200, FUN_140f23590, FUN_140f237e0, FUN_140f23940, FUN_140f23b90, FUN_140f23ca0, FUN_140f24140, FUN_1412751f0, FUN_141901470, FUN_141ad9e50, FUN_141ada6f0, UIDialog::vfunc_79
- Evidence: no dispatcher case; user; shift +2
- Aliases: DiceGame

