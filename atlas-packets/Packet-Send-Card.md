# Send Card opcode family

## CardReverseGame

- Direction: client->server send
- KMS2 value: 0x86
- GMS2 value: 0x87
- Opcode status: confirmed
- Handler: `UICardReverseGameDialog::vfunc_28` (src/ms2/client/ms2/uicardreversegamedialog.cpp:277; VA 0x140f27b50)
- Layout status: partial
- Ordered fields: WriteUInt8 1, WriteUInt8 2
- Opaque/helper calls: FUN_140523c40, FUN_140710590, FUN_1407cb9c0, FUN_1407cba60, FUN_1407cbb20, FUN_1409adc90, FUN_1409c0d20, FUN_140d73aa0, FUN_141415450, GFx::Value, UIDialog::vfunc_28
- Evidence: UICardReverseGameDialog; send KMS 0x86 -> GMS 0x87 CardReverseGame (shift +1); senders UICardReverseGameDialog
- Aliases: —

