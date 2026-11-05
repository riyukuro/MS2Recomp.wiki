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

