# Send Delete opcode family

## DeleteAccount

- Direction: client->server send
- KMS2 value: 0xbf
- GMS2 value: 0xc1
- Opcode status: confirmed
- Handler: `UICharacterListDialog::SendDeleteAccountRequest` (src/ms2/client/ms2/uicharacterlistdialog.cpp:1747; VA 0x1418f2570)
- Layout status: partial
- Ordered fields: Encode8 DAT_143ab2820, WriteUnicodeString str1, WriteUnicodeString str2, WriteUnicodeString str3
- Opaque/helper calls: FUN_140710590
- Evidence: UICharacterListDialog::SendDeleteAccountRequest 0x1418f2570 sends account id + 3 strings; KMS-only; shift +2
- Aliases: —

