# Send Trade opcode family

## Trade

- Direction: client->server send
- KMS2 value: 0x49
- GMS2 value: 0x4a
- Opcode status: confirmed
- Handler: `CTradeManagerEx::SendTradeMode8` (src/ms2/client/ms2/trademanagerex_1.cpp:270; VA 0x14185b9d0)
- Layout status: partial
- Ordered fields: WriteUInt8 8, WriteInt64 uid, WriteInt32 a, WriteInt32 b
- Opaque/helper calls: FUN_140710590
- Evidence: CTradeManagerEx; send KMS 0x49 -> GMS 0x4a Trade (shift +1); senders CTradeManagerEx
- Aliases: —

