# Recv Card opcode family

## CardReverseGame

- Direction: server->client receive
- KMS2 value: 0xda
- GMS2 value: 0xdc
- Opcode status: by-model
- Handler: `UICardReverseGameDialog::OnLoadInit` (src/ms2/client/ms2/uicardreversegamedialog.cpp:149; VA 0x140f26cd0)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: CUserMail::FUN_1408e57f0, FUN_140710590, FUN_141901470, FUN_141ad9e50, FUN_141ada6f0, UIObject::OnLoadInit
- Evidence: no dispatcher case; user; shift +2
- Aliases: —

