# Recv Meso opcode family

## Meso

- Direction: server->client receive
- KMS2 value: 0x39
- GMS2 value: 0x3a
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnMeso` (src/ms2/client/ms2/scenestategame.cpp:7012; VA 0x14171b630)
- Layout status: partial
- Ordered fields: ReadInt64 , ReadInt32 
- Opaque/helper calls: FUN_140764020, FUN_140a05550, FUN_1413612c0, FUN_141b0ce20, WorldService::GetInstance
- Evidence: game:FUN_14171b630; user; shift 1; layout 2
- Aliases: —

## MesoMarket

- Direction: server->client receive
- KMS2 value: 0x99
- GMS2 value: 0x9b
- Opcode status: confirmed
- Handler: `CMesoMarketMan::OnMesoMarket` (src/ms2/client/ms2/mesomarketproductcli.cpp:203; VA 0x140d6e490)
- Layout status: full
- Ordered fields: ReadUInt8 
- Opaque/helper calls: —
- Evidence: net:FUN_140d6e490; user; shift 2; modes 8/8; CMesoMarketMan
- Aliases: —

