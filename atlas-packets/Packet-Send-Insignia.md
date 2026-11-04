# Send Insignia opcode family

## Insignia

- Direction: client->server send
- KMS2 value: 0x6b
- GMS2 value: 0x6c
- Opcode status: confirmed
- Handler: `UINameTagSymbolSettingDialog::vfunc_28` (src/ms2/client/ms2/uinametagsymbolsettingdialog.cpp:159; VA 0x14131df40)
- Layout status: partial
- Ordered fields: WriteInt16 nId
- Opaque/helper calls: FUN_140710590, FUN_14131e120, UIDialog::vfunc_28
- Evidence: MyPC,UINameTagSymbolSettingDialog; send KMS 0x6b -> GMS 0x6c Nametag (shift +1); senders UINameTagSymbolSettingDialog
- Aliases: Nametag

