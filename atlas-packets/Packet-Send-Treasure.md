# Send Treasure opcode family

## TreasureMap

- Direction: client->server send
- KMS2 value: 0x9f
- GMS2 value: 0xa0
- Opcode status: confirmed
- Handler: `UIItemTreasureMapDialog::SendTreasureMapMode2` (src/ms2/client/ms2/uiitemtreasuremapdialog.cpp:232; VA 0x140c55ba0)
- Layout status: partial
- Ordered fields: WriteUInt8 2, WriteInt64 nUid, WriteBool m_bFree
- Opaque/helper calls: FUN_140710590
- Evidence: UIItemTreasureMapDialog; send KMS 0x9f -> GMS 0xa0 TreasureMap (shift +1); senders UIItemTreasureMapDialog
- Aliases: —

