# Send Enter opcode family

## EnterEventField

- Direction: client->server send
- KMS2 value: 0x85
- GMS2 value: 0x86
- Opcode status: confirmed
- Handler: `UIEnterEventFieldDialog::OnEnterConfirm` (src/ms2/client/ms2/uientereventfielddialog.cpp:199; VA 0x140f40340)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: FUN_140710590
- Evidence: UIEnterEventFieldDialog; send KMS 0x85 -> GMS 0x86 EnterEventfield (shift +1); senders UIEnterEventFieldDialog
- Aliases: EnterEventfield

