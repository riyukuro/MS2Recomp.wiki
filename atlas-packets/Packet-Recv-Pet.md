# Recv Pet opcode family

## PetInventory

- Direction: server->client receive
- KMS2 value: 0xce
- GMS2 value: 0xd0
- Opcode status: by-model
- Handler: `CSceneStateGame::FUN_1417132b0` (src/ms2/client/ms2/scenestategame.cpp:2623; VA 0x1417132b0)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt16  [branch/loop context], ReadInt32 , ReadInt64 , ReadInt16 , ReadInt32 , ReadInt32  [branch/loop context], ReadInt64 , ReadInt16 , ReadInt32 , ReadInt64  [branch/loop context], ReadInt64 , ReadInt16 , ReadInt64  [branch/loop context], ReadInt32 
- Opaque/helper calls: FUN_140523c40, FUN_140524eb0, FUN_1405268d0, FUN_140526b70, FUN_140528c40, FUN_140535320, FUN_140a5d680, FUN_140a6a840, FUN_141527eb0, WorldService::GetInstance
- Evidence: game:FUN_1417132b0; user; shift 2; CItem decode
- Aliases: —

## PetSkinBadge

- Direction: server->client receive
- KMS2 value: 0x108
- GMS2 value: 0x10a
- Opcode status: by-model
- Handler: unmapped
- Layout status: none
- Ordered fields: —
- Opaque/helper calls: —
- Evidence: no dispatcher case; user; shift +2
- Aliases: PetSkin

