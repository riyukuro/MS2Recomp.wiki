# Recv Gamble opcode family

## Gamble

- Direction: server->client receive
- KMS2 value: 0x9c
- GMS2 value: 0x9e
- Opcode status: by-model
- Handler: `UIGambleDialog::vfunc_79` (src/ms2/client/ms2/uigambledialog.cpp:120; VA 0x1419354f0)
- Layout status: partial
- Ordered fields: ReadUInt8  [branch/loop context]
- Opaque/helper calls: FUN_14070fe80, FUN_141415600, FUN_141935710, UIDialog::vfunc_79
- Evidence: no dispatcher case; user; shift +2
- Aliases: —

