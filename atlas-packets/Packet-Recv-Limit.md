# Recv Limit opcode family

## LimitBreak

- Direction: server->client receive
- KMS2 value: 0x12e
- GMS2 value: 0x130
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnLimitBreak` (src/ms2/client/ms2/scenestategame.cpp:6857; VA 0x14173f1a0)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt16  [branch/loop context]
- Opaque/helper calls: FUN_140fb6310, FUN_140fb6b00, FUN_140fb6c30
- Evidence: game:FUN_14173f1a0; user; shift 2; UIUnlimitedEnchantDialog
- Aliases: —

