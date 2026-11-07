# Recv Task opcode family

## TaskEvent

- Direction: server->client receive
- KMS2 value: 0xf9
- GMS2 value: 0xfb
- Opcode status: by-model
- Handler: `CSceneStateGame::FUN_141736240` (src/ms2/client/ms2/scenestategame.cpp:9279; VA 0x141736240)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt32 , ReadInt16 , ReadInt32 , ReadUInt8 , ReadInt32 , ReadInt16 
- Opaque/helper calls: FUN_1401c0d90, FUN_140298ea0, FUN_140938cd0, FUN_1412751f0, FUN_141811980, FUN_141812290, FUN_141abf6e0, FUN_141ac1580
- Evidence: game:FUN_141736240; user; shift 2
- Aliases: —

