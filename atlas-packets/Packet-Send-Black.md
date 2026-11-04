# Send Black opcode family

## BlackMarket

- Direction: client->server send
- KMS2 value: 0x5f
- GMS2 value: 0x60
- Opcode status: confirmed
- Handler: `CBlackMarketMan::SendBlackMarketMode2` (src/ms2/client/ms2/blackmarketman.cpp:171; VA 0x140a20a00)
- Layout status: partial
- Ordered fields: WriteUInt8 2, WriteInt64 qwA, WriteInt64 qwB, WriteInt32 nCount
- Opaque/helper calls: FUN_140710590
- Evidence: CBlackMarketMan; send KMS 0x5f -> GMS 0x60 BlackMarket (shift +1); senders CBlackMarketMan
- Aliases: —

