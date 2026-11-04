# Send Pc opcode family

## PcBangBonus

- Direction: client->server send
- KMS2 value: 0x67
- GMS2 value: 0x68
- Opcode status: confirmed
- Handler: `UIPcBangDialog::vfunc_28` (src/ms2/client/ms2/uipcbangdialog.cpp:247; VA 0x141323e20)
- Layout status: partial
- Ordered fields: WriteUInt8 2, WriteInt32 nIndex
- Opaque/helper calls: FUN_140710590, UIDialog::vfunc_28
- Evidence: UIPcBangDialog,UIUpperHudDialog; send KMS 0x67 -> GMS 0x68 PcBangBonus (shift +1); senders UIPcBangDialog
- Aliases: PCCafeBonus

