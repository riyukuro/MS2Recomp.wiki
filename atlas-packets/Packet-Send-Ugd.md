# Send Ugd opcode family

## Ugd

- Direction: client->server send
- KMS2 value: 0xae
- GMS2 value: 0xb0
- Opcode status: by-model
- Handler: `UIGameMakerMainDialog::vfunc_28` (src/ms2/client/ms2/uigamemakermaindialog.cpp:64; VA 0x140c19520)
- Layout status: partial
- Ordered fields: WriteInt16 0x1e, WriteString , WriteInt16 0x1e, WriteString strCommand
- Opaque/helper calls: FUN_140710590, FUN_1422b8d30, UIDialog::vfunc_28
- Evidence: UIGameMakerMainDialog; shift +2; kms2 branch has Lapenshard here (one behind: exe sender is semantic)
- Aliases: UGD

