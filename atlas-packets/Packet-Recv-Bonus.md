# Recv Bonus opcode family

## BonusGame

- Direction: server->client receive
- KMS2 value: 0x7c
- GMS2 value: 0x7e
- Opcode status: by-model
- Handler: `UIRouletteDialog::FUN_141ac5e70` (src/ms2/client/ms2/uirewardnotify.cpp:1062; VA 0x141ac5e70)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadUInt8 , ReadInt32 , ReadInt32 , ReadUInt8 , ReadInt32 , ReadInt32 , ReadInt32 , ReadInt32 , ReadInt32 , ReadInt32 , ReadInt16 
- Opaque/helper calls: FUN_14025e7c0, FUN_1411a5a60, FUN_141924630, FUN_141b21ae0
- Evidence: no dispatcher case; user; shift +2
- Aliases: RouletteGame

