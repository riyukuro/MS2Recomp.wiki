# Send Shop opcode family

## Shop

- Direction: client->server send
- KMS2 value: 0x28
- GMS2 value: 0x28
- Opcode status: confirmed
- Handler: `UIShopDialog::SendPurchase` (src/ms2/client/ms2/uishopdialog.cpp:2838; VA 0x141b00060)
- Layout status: partial
- Ordered fields: Encode1 4, Encode4 nSerial, Encode4 nQuantity, Encode4 m_nShopId
- Opaque/helper calls: FUN_140710590, FUN_140db8580, FUN_141276180
- Evidence: UIShopDialog; send KMS 0x28 -> GMS 0x28 Shop (shift +0); senders UIShopDialog
- Aliases: —

