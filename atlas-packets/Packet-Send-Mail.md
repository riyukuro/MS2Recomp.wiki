# Send Mail opcode family

## Mail

- Direction: client->server send
- KMS2 value: 0x2d
- GMS2 value: 0x2d
- Opcode status: confirmed
- Handler: `UIMailListDialog::FUN_1419e6410` (src/ms2/client/ms2/uimaillistdialog.cpp:1011; VA 0x1419e6410)
- Layout status: partial
- Ordered fields: Encode1 0xd, Encode4 1
- Opaque/helper calls: FUN_140690350, FUN_140691220, FUN_140710590, FUN_140b76940, FUN_140d73bc0, FUN_140d73c60, FUN_140d73d20, FUN_1419ead90, FUN_1419eadd0
- Evidence: UIMailListDialog,UIMailSendDialog; send KMS 0x2d -> GMS 0x2d Mail (shift +0); senders UIMailListDialog
- Aliases: —

