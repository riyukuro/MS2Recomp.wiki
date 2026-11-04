# Send Meso opcode family

## MesoMarket

- Direction: client->server send
- KMS2 value: 0x81
- GMS2 value: 0x82
- Opcode status: confirmed
- Handler: `BlackMarketPageMesoSearch::SendMesoMarketMode7` (src/ms2/client/ms2/uiblackmarketpagemeso.cpp:405; VA 0x140f1ad40)
- Layout status: partial
- Ordered fields: WriteUInt8 7, WriteInt64 nBegin, WriteInt64 nEnd
- Opaque/helper calls: FUN_140710590
- Evidence: BlackMarketPageMesoRegister,BlackMarketPageMesoSearch,CMesoMarketMan; send KMS 0x81 -> GMS 0x82 MesoMarket (shift +1); senders CMesoMarketMan/BlackMarketPageMeso*
- Aliases: —

