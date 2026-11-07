# Recv Smart opcode family

## SmartRecommendBilling

- Direction: server->client receive
- KMS2 value: 0xa0
- GMS2 value: 0xa2
- Opcode status: by-model
- Handler: `UISmartRecommendBillingDialog::vfunc_79` (src/ms2/client/ms2/uismartrecommendbillingdialog.cpp:145; VA 0x14134cbd0)
- Layout status: partial
- Ordered fields: ReadUInt8  [branch/loop context]
- Opaque/helper calls: FUN_14070fe80, FUN_140938cd0, FUN_141abf6e0, FUN_141adc940, UIDialog::vfunc_67, UIDialog::vfunc_79
- Evidence: no dispatcher case; user; shift +2
- Aliases: —

## SmartPush

- Direction: server->client receive
- KMS2 value: 0xd7
- GMS2 value: 0xd9
- Opcode status: by-model
- Handler: `CSceneStateGame::OnSmartPush` (src/ms2/client/ms2/scenestategame.cpp:7334; VA 0x141738120)
- Layout status: partial
- Ordered fields: ReadBool , ReadInt32  [branch/loop context], ReadInt32 , ReadBool  [branch/loop context], ReadInt32  [branch/loop context]
- Opaque/helper calls: FUN_140cea070, FUN_141275260, FUN_141add1f0
- Evidence: game:FUN_141738120; user; shift 2
- Aliases: —

