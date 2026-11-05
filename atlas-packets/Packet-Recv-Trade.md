# Recv Trade opcode family

## Trade

- Direction: server->client receive
- KMS2 value: 0x82
- GMS2 value: 0x84
- Opcode status: confirmed
- Handler: `CTradeManagerEx::OnTrade` (src/ms2/client/ms2/trademanagerex_1.cpp:336; VA 0x14185bd20)
- Layout status: partial
- Ordered fields: ReadUInt8 
- Opaque/helper calls: FUN_14185bec0, FUN_14185c230, FUN_14185c2a0, FUN_14185cc60, FUN_14185cd10, FUN_14185cee0, FUN_14185d020, FUN_14185d380, FUN_14185d4f0, FUN_14185d590, FUN_14185d610, FUN_14185d720, FUN_14185d750
- Evidence: net:FUN_14185bd20; user; shift 2; modes 13/13; CTradeManagerEx
- Aliases: —

