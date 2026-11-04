# Send Birthday opcode family

## BirthdayCard

- Direction: client->server send
- KMS2 value: 0xa6
- GMS2 value: 0xa7
- Opcode status: confirmed
- Handler: `UIBirthdayCardDialog::SendBirthdayCard` (src/ms2/client/ms2/uibirthdaycarddialog.cpp:96; VA 0x140bb9900)
- Layout status: partial
- Ordered fields: WriteUInt8 0
- Opaque/helper calls: FUN_140710590
- Evidence: UIBirthdayCardDialog; send KMS 0xa6 -> GMS 0xa7 BirthdayCard (shift +1); senders UIBirthdayCardDialog
- Aliases: —

