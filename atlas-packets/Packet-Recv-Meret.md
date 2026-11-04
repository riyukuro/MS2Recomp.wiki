# Recv Meret opcode family

## Meret

- Direction: server->client receive
- KMS2 value: 0x3a
- GMS2 value: 0x3b
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnMeret` (src/ms2/client/ms2/scenestategame.cpp:7031; VA 0x14171b750)
- Layout status: partial
- Ordered fields: ReadInt64 , ReadInt64 , ReadInt64 , ReadInt64 , ReadInt64 
- Opaque/helper calls: FUN_140166410, FUN_1409304d0, FUN_140938cd0, FUN_1409404f0, FUN_1412751b0, FUN_141276180, FUN_141b0ce20
- Evidence: game:FUN_14171b750; user; shift 1; layout 5; Merat_Get/Merat_Use
- Aliases: —

## MeretMarket

- Direction: server->client receive
- KMS2 value: 0x6c
- GMS2 value: 0x6e
- Opcode status: confirmed
- Handler: `CMeratMarketMan::OnMeretMarket` (src/ms2/client/ms2/meratmarketman.cpp:349; VA 0x140d53fb0)
- Layout status: partial
- Ordered fields: ReadUInt8 
- Opaque/helper calls: FUN_140d5d3e0, FUN_140d5f5b0, FUN_140d5f5e0
- Evidence: net:FUN_140d53fb0; user; shift 2; CMeratMarketMan
- Aliases: —

## MeretUse

- Direction: server->client receive
- KMS2 value: 0x117
- GMS2 value: 0x119
- Opcode status: by-model
- Handler: `CSceneStateGame::FUN_14171bad0` (src/ms2/client/ms2/scenestategame.cpp:7061; VA 0x14171bad0)
- Layout status: partial
- Ordered fields: ReadInt64 , ReadInt64 
- Opaque/helper calls: FUN_140166410, FUN_140930af0, FUN_140938cd0, FUN_1409404f0, FUN_1412751b0, FUN_141276180, FUN_141b0ce20
- Evidence: game:FUN_14171bad0; user; shift 2
- Aliases: —

