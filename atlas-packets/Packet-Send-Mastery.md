# Send Mastery opcode family

## Mastery

- Direction: client->server send
- KMS2 value: 0x92
- GMS2 value: 0x93
- Opcode status: confirmed
- Handler: `UIMasteryDialog::vfunc_28` (src/ms2/client/ms2/uimasterydialog.cpp:480; VA 0x140eaf090)
- Layout status: partial
- Ordered fields: Encode1 1, Encode4 nId, Encode1 0x29, Encode1 1, Encode4 nId
- Opaque/helper calls: FUN_140710590, FUN_140a3ab70, FUN_140eafde0, FUN_140eb3460, FUN_140eb53a0, FUN_140eb5450, FUN_140eb55e0, FUN_140eb5e30, FUN_140eb5e60, FUN_140eb86b0, FUN_141a25770, UIDialog::vfunc_28
- Evidence: UIMasteryDialog; send KMS 0x92 -> GMS 0x93 Mastery (shift +1); senders UIMasteryDialog
- Aliases: ConstructRecipe

