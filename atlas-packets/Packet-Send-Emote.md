# Send Emote opcode family

## Emote

- Direction: client->server send
- KMS2 value: 0x13
- GMS2 value: 0x13
- Opcode status: confirmed
- Handler: `UICoupleActionDialog::vfunc_28` (src/ms2/client/ms2/uicoupleactiondialog.cpp:295; VA 0x140bec930)
- Layout status: partial
- Ordered fields: WriteUInt8 4, WriteInt32 nEmotion, WriteInt32 nLevel, WriteBool bFavorite
- Opaque/helper calls: FUN_140710590, FUN_140becef0, FUN_140bed1f0, FUN_1422b8f40, UIDialog::vfunc_28
- Evidence: StateSkill,UICoupleActionDialog,UIDynamicActionDialog,Unk_Inventory; send KMS 0x13 -> GMS 0x13 Emotion (shift +0); senders UICoupleActionDialog/UIDynamicActionDialog
- Aliases: Emotion

