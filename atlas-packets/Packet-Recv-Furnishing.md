# Recv Furnishing opcode family

## FurnishingStorage

- Direction: server->client receive
- KMS2 value: 0x23
- GMS2 value: 0x23
- Opcode status: by-model
- Handler: `CSceneStateGame::FUN_141715bd0` (src/ms2/client/ms2/scenestategame.cpp:2736; VA 0x141715bd0)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt32  [branch/loop context], ReadInt32  [branch/loop context], ReadInt64 , ReadUInt8 , ReadInt32 , ReadInt64  [branch/loop context], ReadInt64  [branch/loop context], ReadInt32 , ReadInt64  [branch/loop context], ReadInt32 
- Opaque/helper calls: FUN_140523c40, FUN_140524eb0, FUN_140526b70, FUN_1408fbf90, FUN_140a6a840, FUN_141527eb0, WorldService::GetInstance
- Evidence: game:FUN_141715bd0; user; shift 0; item decode
- Aliases: WarehouseInventory

## FurnishingInventory

- Direction: server->client receive
- KMS2 value: 0x24
- GMS2 value: 0x24
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnFurnishingInventory` (src/ms2/client/ms2/scenestategame.cpp:9373; VA 0x141716200)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt32  [branch/loop context], ReadInt64 , ReadInt64 , ReadBool , ReadInt64  [branch/loop context], ReadInt64  [branch/loop context], ReadInt32 
- Opaque/helper calls: FUN_140dfc280, FUN_140dfc4f0, FUN_140dfc520, FUN_140dfc6e0, FUN_140dfc8f0
- Evidence: game:FUN_141716200; user; shift 0; CUgcItem (furnishing = ugc items)
- Aliases: —

