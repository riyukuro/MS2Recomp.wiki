# Send Limit opcode family

## LimitBreak

- Direction: client->server send
- KMS2 value: 0xbc
- GMS2 value: 0xbe
- Opcode status: confirmed
- Handler: `UIUnlimitedEnchantDialog::SendLimitBreakMode0` (src/ms2/client/ms2/uiunlimitedenchantdialog.cpp:363; VA 0x140fb7450)
- Layout status: partial
- Ordered fields: WriteUInt8 0
- Opaque/helper calls: FUN_140710590, FUN_140fb6c30, FUN_140fb7870, FUN_1419be700
- Evidence: UIUnlimitedEnchantDialog; send KMS 0xbc -> GMS 0xbe LimitBreak (shift +2); senders UIUnlimitedEnchantDialog; kms2 branch has WeddingBillboard here (one behind: exe sender is semantic)
- Aliases: —

