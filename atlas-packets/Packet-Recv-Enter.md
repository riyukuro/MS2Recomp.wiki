# Recv Enter opcode family

## EnterUgcMap

- Direction: server->client receive
- KMS2 value: 0xaa
- GMS2 value: 0xac
- Opcode status: by-model
- Handler: `CSceneStateGame::FUN_1417373d0` (src/ms2/client/ms2/scenestategame.cpp:4581; VA 0x1417373d0)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt32  [branch/loop context], ReadInt32 , ReadInt32 , ReadInt64 , ReadInt32 , ReadUInt8 , ReadInt32 , ReadInt32 , ReadInt32 , ReadInt64 
- Opaque/helper calls: FUN_140d73aa0, FUN_140d73bc0, FUN_140d73c60, FUN_140d73e40, FUN_14151f890, FUN_1418b6ab0, FUN_1419f82b0, WorldService::GetInstance
- Evidence: game:FUN_1417373d0; user; shift +2
- Aliases: EnterUGCMap

