# Recv Ugc opcode family

## Ugc

- Direction: server->client receive
- KMS2 value: 0x6b
- GMS2 value: 0x6d
- Opcode status: confirmed
- Handler: `CUgcManager::OnUgc` (src/ms2/client/ms2/ugcmanager_4.cpp:2712; VA 0x1418897f0)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadUInt8 , ReadInt32  [branch/loop context]
- Opaque/helper calls: CUgcGetCostTable::GetInstance, FUN_1410268a0, FUN_14176fcf0, FUN_14187f380, FUN_1418826a0, FUN_141883860, FUN_14188da70, FUN_14188dd70, FUN_14188e200, FUN_14188e5b0, FUN_14188e930, FUN_14188eb30, FUN_14188f450, FUN_14188fbd0
- Evidence: net:FUN_1418897f0; user; shift 2; CUgcManager
- Aliases: UGC

## UgcItemTitle

- Direction: server->client receive
- KMS2 value: 0xfd
- GMS2 value: 0xff
- Opcode status: by-model
- Handler: `CSceneStateGame::OnUgcItemTitle` (src/ms2/client/ms2/scenestategame.cpp:8523; VA 0x14173b220)
- Layout status: partial
- Ordered fields: ReadInt64 , ReadInt32 , ReadUnicodeString 
- Opaque/helper calls: FUN_140a5d680
- Evidence: game:FUN_14173b220 (CSceneStateGame::OnUgcItemTitle): int64 uid, int, wstring -> CUgcItemLook title; name from handler semantics; shift +2
- Aliases: —

