# Send Transfer opcode family

## TransferEnchant

- Direction: client->server send
- KMS2 value: 0x77
- GMS2 value: 0x78
- Opcode status: confirmed
- Handler: `UIItemEnchantTransformDialog::OnSubmitTransform` (src/ms2/client/ms2/uiitemenchanttransformdialog.cpp:346; VA 0x140c3e820)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: FUN_14025e7b0, FUN_140710590, FUN_140c02990, FUN_141275260, FUN_1422c1fe0
- Evidence: UIItemEnchantTransformDialog; send KMS 0x77 -> GMS 0x78 TransferEnchant (shift +1); senders UIItemEnchantTransformDialog
- Aliases: ItemEnchantTransform

