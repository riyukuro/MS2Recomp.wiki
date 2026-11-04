# Send Dps opcode family

## DpsMode

- Direction: client->server send
- KMS2 value: 0x56
- GMS2 value: 0x57
- Opcode status: confirmed
- Handler: `UIDPSDialog::vfunc_65` (src/ms2/client/ms2/uidpsdialog.cpp:77; VA 0x141928da0)
- Layout status: partial
- Ordered fields: WriteUInt8 1
- Opaque/helper calls: CWnd::FromHandle, FUN_140710590, FUN_14192a1e0, FUN_14192a260, UIDialog::vfunc_65
- Evidence: UIDPSDialog; send KMS 0x56 -> GMS 0x57 DpsMode (shift +1); senders UIDPSDialog
- Aliases: DPSMode

