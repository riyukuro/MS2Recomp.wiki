# Recv Mail opcode family

## Mail

- Direction: server->client receive
- KMS2 value: 0x54
- GMS2 value: 0x55
- Opcode status: by-model
- Handler: `CSceneStateGame::FUN_141721cd0` (src/ms2/client/ms2/scenestategame.cpp:11509; VA 0x141721cd0)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt32  [branch/loop context], ReadInt64  [branch/loop context], ReadInt64 , ReadInt64  [branch/loop context], ReadInt64  [branch/loop context], ReadUInt8 , ReadUInt8 , ReadInt64 , ReadInt64  [branch/loop context], ReadInt64 , ReadInt64  [branch/loop context], ReadInt64 , ReadInt64  [branch/loop context], ReadUInt8  [branch/loop context], ReadUInt8 
- Opaque/helper calls: CInstrumentDataTable::GetCategoryIconById, FUN_140201b00, FUN_140201db0, FUN_140525680, FUN_140526010, FUN_140690d60, FUN_140690df0, FUN_140690e80, FUN_140690f10, FUN_1406913e0, FUN_140692420, FUN_140718170, FUN_1408e3030, FUN_1408e3500, FUN_1408e3540, FUN_1408e3b70, FUN_1408e4890, FUN_140938b90, FUN_140d73bc0, FUN_1412751b0, FUN_1412751f0, FUN_141275260, FUN_141276180, FUN_14183e9c0, FUN_141924630, FUN_141937e40, FUN_1419e5000, FUN_1419ecb80, FUN_141adc940, FUN_141b52210, Unk_SSGFormatMsg, WorldService::GetInstance
- Evidence: game:FUN_141721cd0; user; shift 1
- Aliases: —

