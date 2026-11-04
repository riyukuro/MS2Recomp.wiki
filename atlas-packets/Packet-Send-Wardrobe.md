# Send Wardrobe opcode family

## Wardrobe

- Direction: client->server send
- KMS2 value: 0xb4
- GMS2 value: 0xb6
- Opcode status: confirmed
- Handler: `UIClosetDialog::OnRenameConfirmed` (src/ms2/client/ms2/uiclosetdialog.cpp:1209; VA 0x140bdf9f0)
- Layout status: partial
- Ordered fields: WriteUInt8 6
- Opaque/helper calls: FUN_140202190, FUN_140710590, FUN_140d86260, FUN_141a04da0
- Evidence: UIClosetDialog; send KMS 0xb4 -> GMS 0xb6 Wardrobe (shift +2); senders UIClosetDialog; kms2 branch has MsgBox here (one behind: exe sender is semantic)
- Aliases: —

