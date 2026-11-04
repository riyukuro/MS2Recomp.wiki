# Recv Transfer opcode family

## TransferEnchant

- Direction: server->client receive
- KMS2 value: 0x104
- GMS2 value: 0x106
- Opcode status: by-model
- Handler: `UIItemEnchantTransformDialog::OnSubmitTransform` (src/ms2/client/ms2/uiitemenchanttransformdialog.cpp:346; VA 0x140c3e820)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: FUN_14025e7b0, FUN_140710590, FUN_140c02990, FUN_141275260, FUN_1422c1fe0
- Evidence: no dispatcher case; user; shift +2
- Aliases: ItemEnchantTransform

