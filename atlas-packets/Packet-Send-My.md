# Send My opcode family

## MyInfo

- Direction: client->server send
- KMS2 value: 0x3d
- GMS2 value: 0x3e
- Opcode status: confirmed
- Handler: `UIPCInfoDialog::OnMessage` (src/ms2/client/ms2/uipcinfodialog.cpp:629; VA 0x14132e4d0)
- Layout status: partial
- Ordered fields: WriteUInt8 0, WriteUnicodeString strMemo
- Opaque/helper calls: CommonString::GetInstance, FUN_1402260c0, FUN_14028cb70, FUN_140710590, FUN_14151f200, FUN_1422b8f40, FUN_1422e4520, UIDialog::OnMessage
- Evidence: UIPCInfoDialog; send KMS 0x3d -> GMS 0x3e MyInfo (shift +1); senders UIPCInfoDialog
- Aliases: —

