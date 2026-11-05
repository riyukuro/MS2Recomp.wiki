# Send Name opcode family

## NameChange

- Direction: client->server send
- KMS2 value: 0x98
- GMS2 value: 0x99
- Opcode status: by-model
- Handler: `UIInventoryDialog::FUN_14199b4e0` (src/ms2/client/ms2/uiinventorydialog.cpp:1394; VA 0x14199b4e0)
- Layout status: partial
- Ordered fields: WriteInt64 nItemUid, WriteUnicodeString strName
- Opaque/helper calls: FUN_140225630, FUN_140710590, FUN_14151f890, FUN_141a02d50, FUN_141a02f10, FUN_141a02fd0
- Evidence: UIInventoryDialog; shift +1
- Aliases: —

