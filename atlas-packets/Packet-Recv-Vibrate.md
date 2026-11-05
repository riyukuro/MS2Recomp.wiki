# Recv Vibrate opcode family

## Vibrate

- Direction: server->client receive
- KMS2 value: 0x75
- GMS2 value: 0x77
- Opcode status: by-model
- Handler: `CSceneStateGame::FUN_14172a1c0` (src/ms2/client/ms2/scenestategame.cpp:5980; VA 0x14172a1c0)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadString  [branch/loop context], ReadInt64 , ReadInt32 , ReadInt16 , ReadUInt8 , ReadUInt8 , ReadInt32 , ReadString , ReadUInt8 , ReadString  [branch/loop context], ReadString , ReadUInt8 
- Opaque/helper calls: FUN_1417595d0, Unk_PCBaseComp_b18, WorldService::GetInstance
- Evidence: game:FUN_14172a1c0; user; shift 2
- Aliases: —

