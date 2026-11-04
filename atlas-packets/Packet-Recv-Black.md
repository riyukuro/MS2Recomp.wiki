# Recv Black opcode family

## BlackMarket

- Direction: server->client receive
- KMS2 value: 0x98
- GMS2 value: 0x9a
- Opcode status: confirmed
- Handler: `CBlackMarketMan::OnBlackMarket` (src/ms2/client/ms2/blackmarketman.cpp:115; VA 0x140a20650)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadUInt8  [branch/loop context], ReadInt64 , ReadInt64 
- Opaque/helper calls: FUN_140a211a0, FUN_140a21340, FUN_140a21460, FUN_140a216b0, FUN_140a21930, FUN_140a21be0, FUN_140a21ca0, FUN_1412751b0, FUN_141276180, FUN_141adc890
- Evidence: net:FUN_140a20650; user; shift 2; CBlackMarketMan
- Aliases: —

