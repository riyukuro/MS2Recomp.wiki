# Recv Exp opcode family

## ExpUp

- Direction: server->client receive
- KMS2 value: 0x37
- GMS2 value: 0x38
- Opcode status: by-model
- Handler: `CSceneStateGame::FUN_14171ab00` (src/ms2/client/ms2/scenestategame.cpp:4128; VA 0x14171ab00)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt64  [branch/loop context], ReadInt16 , ReadInt64 , ReadInt64 , ReadInt32 , ReadBool , ReadInt64  [branch/loop context]
- Opaque/helper calls: FUN_140a05490, FUN_141094df0, FUN_1413606c0, FUN_1419129d0, FUN_141912a80, FUN_141932080, FUN_141b0ce20, WorldService::GetInstance
- Evidence: game:FUN_14171ab00; user; shift 1
- Aliases: —

