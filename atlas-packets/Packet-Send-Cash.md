# Send Cash opcode family

## Cash

- Direction: client->server send
- KMS2 value: 0x6a
- GMS2 value: 0x6b
- Opcode status: confirmed
- Handler: `CCashMarketMan::SendCashMode4` (src/ms2/client/ms2/cashinventorybag.cpp:372; VA 0x140b063b0)
- Layout status: partial
- Ordered fields: WriteUInt8 4, WriteInt32 a, WriteInt32 b, WriteInt32 c
- Opaque/helper calls: FUN_140710590
- Evidence: CCashMarketMan; send KMS 0x6a -> GMS 0x6b Cash (shift +1); senders CCashMarketMan
- Aliases: —

