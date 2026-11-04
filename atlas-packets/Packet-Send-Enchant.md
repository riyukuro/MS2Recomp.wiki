# Send Enchant opcode family

## EnchantScroll

- Direction: client->server send
- KMS2 value: 0x71
- GMS2 value: 0x72
- Opcode status: confirmed
- Handler: `UIMasteryDialog::OnCastingFinished` (src/ms2/client/ms2/uimasterydialog.cpp:587; VA 0x140eaf840)
- Layout status: partial
- Ordered fields: Encode1 2, Encode4 m_craft.m_nId, Encode1 4, Encode4 m_craft.m_nId
- Opaque/helper calls: FUN_140710590, FUN_140eadda0, FUN_140eaddf0, FUN_140eade30, FUN_140eb6d40
- Evidence: EnchantScrollSlot,UIEnchantScrollDialog,UIMasteryDialog; send KMS 0x71 -> GMS 0x72 EnchantScroll (shift +1); senders UIEnchantScrollDialog
- Aliases: —

