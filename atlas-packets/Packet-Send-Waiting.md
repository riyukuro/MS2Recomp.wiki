# Send Waiting opcode family

## WaitingTicket

- Direction: client->server send
- KMS2 value: 0x6d
- GMS2 value: 0x6e
- Opcode status: by-model
- Handler: `UIServerListDialog::FUN_141ad3260` (src/ms2/client/ms2/uiserverlistdialog.cpp:720; VA 0x141ad3260)
- Layout status: partial
- Ordered fields: WriteUInt8 1
- Opaque/helper calls: FUN_140710590, FUN_14136f520, FUN_141ad2ef0
- Evidence: UIServerListDialog; shift +1
- Aliases: —

