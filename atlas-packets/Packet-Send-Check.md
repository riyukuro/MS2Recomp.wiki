# Send Check opcode family

## CheckCharName

- Direction: client->server send
- KMS2 value: 0x7d
- GMS2 value: 0x7e
- Opcode status: by-model
- Handler: `UIMessageBox::FUN_1419feae0` (src/ms2/client/ms2/uimessagebox.cpp:2085; VA 0x1419feae0)
- Layout status: partial
- Ordered fields: WriteUnicodeString strName, Encode8 nUid
- Opaque/helper calls: COutPacket::WriteUnicodeString, FUN_140710590, FUN_141276a30, FUN_14151f890, FUN_1419f82b0, FUN_141a02c00
- Evidence: UIMessageBox; shift +1
- Aliases: —

## CheckDeleteAccount

- Direction: client->server send
- KMS2 value: 0xbe
- GMS2 value: 0xc0
- Opcode status: confirmed
- Handler: `UICharacterListDialog::CheckDeleteAccount` (src/ms2/client/ms2/uicharacterlistdialog.cpp:1728; VA 0x1418f2120)
- Layout status: partial
- Ordered fields: Encode8 DAT_143ab2820
- Opaque/helper calls: FUN_140710590
- Evidence: UICharacterListDialog::CheckDeleteAccount 0x1418f2120 sends int64 account id; KMS-only; shift +2
- Aliases: —

