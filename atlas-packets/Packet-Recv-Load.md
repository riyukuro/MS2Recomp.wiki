# Recv Load opcode family

## LoadCubes

- Direction: server->client receive
- KMS2 value: 0x6a
- GMS2 value: 0x6c
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnLoadCubes` (src/ms2/client/ms2/scenestategame.cpp:10855; VA 0x141728110)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadUInt8  [branch/loop context], ReadInt32 , ReadInt32 , ReadInt64 , ReadInt32 , ReadInt32 , ReadUInt8 , ReadFloat , ReadInt32 , ReadUInt8 , ReadUnicodeString  [branch/loop context], ReadUInt8 , ReadInt32  [branch/loop context], ReadInt32 , ReadUInt8 , ReadInt32  [branch/loop context], ReadInt32 , ReadInt32 , ReadUnicodeString , ReadInt64 , ReadInt32  [branch/loop context], ReadInt32 , ReadInt32 , ReadUInt8 , ReadInt64 
- Opaque/helper calls: FUN_1401cd040, FUN_1406aeee0, FUN_1408a0400, FUN_1408a0fa0, FUN_1408a10e0, FUN_1408a15b0, FUN_1410b7da0, FUN_1410bbc00, FUN_1410c3f50, FUN_1410c4850, FUN_1410c7a50, FUN_1410d3360
- Evidence: game:FUN_141728110; user; shift 2; modes 4/4
- Aliases: Cubes

## LoadUgcMap

- Direction: server->client receive
- KMS2 value: 0x7d
- GMS2 value: 0x7f
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnLoadUgcMap` (src/ms2/client/ms2/scenestategame.cpp:2171; VA unknown)
- Layout status: partial
- Ordered fields: ReadInt32 , ReadInt32 , ReadUInt8 , ReadInt64  [branch/loop context], ReadUnicodeString , ReadUnicodeString , ReadUInt8 , ReadInt32 , ReadInt32 , ReadInt32 , ReadInt32 , ReadUInt8 , ReadUInt8 , ReadUInt8 , ReadUInt8 , ReadUInt8 , ReadUInt8  [branch/loop context], ReadUInt8  [branch/loop context], ReadInt32 , ReadInt64 , ReadUInt8 , ReadInt32 , ReadInt64 
- Opaque/helper calls: COutPacket::WriteInt32, FUN_1401cd040, FUN_1406aeee0, FUN_140710590, FUN_1410c3020, FUN_1410c3120, FUN_1410c3160, FUN_1410c31a0, FUN_1410c3220, FUN_1410c32b0, FUN_1410c3310, FUN_1410c3410, FUN_1410c3450, FUN_1410c3490, FUN_1410c34d0, FUN_1410c3530, FUN_1410c3630, FUN_1410c3670, FUN_1410c3e40, FUN_1410c3f10, FUN_1410d43c0, FUN_1410d4680, WorldService::GetInstance
- Evidence: game:FUN_14170e800; user; shift 2; layout 3
- Aliases: LoadUGCMap

