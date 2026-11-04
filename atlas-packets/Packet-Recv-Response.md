# Recv Response opcode family

## ResponseTimeSync

- Direction: server->client receive
- KMS2 value: 0x11
- GMS2 value: 0x11
- Opcode status: by-model
- Handler: `CNetworkService::OnTimeSyncResponse` (src/ms2/client/ms2/networkservice.cpp:758; VA 0x14153a380)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt32  [branch/loop context], ReadInt64 , ReadInt32 , ReadUInt8 , ReadInt32 , ReadInt32  [branch/loop context], ReadInt64 , ReadInt32 , ReadUInt8 , ReadInt64  [branch/loop context], ReadInt64  [branch/loop context]
- Opaque/helper calls: CMsTime::SetTimeZone, FUN_141357640, FUN_141473530
- Evidence: net:FUN_14153a380; user; shift +0
- Aliases: —

## ResponseCube

- Direction: server->client receive
- KMS2 value: 0x69
- GMS2 value: 0x6b
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnResponseCube` (src/ms2/client/ms2/scenestategame.cpp:9885; VA unknown)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt32  [branch/loop context], ReadInt32 , ReadInt32  [branch/loop context], ReadUInt8  [branch/loop context], ReadInt32  [branch/loop context], ReadInt32 , ReadUnicodeString , ReadInt64 , ReadInt64 , ReadUInt8  [branch/loop context], ReadInt32  [branch/loop context], ReadInt32 , ReadUInt8 , ReadInt16  [branch/loop context], ReadUInt8 , ReadInt32 , ReadInt32 , ReadUInt8  [branch/loop context], ReadInt32  [branch/loop context], ReadInt32 , ReadInt32 , ReadInt32 , ReadInt32 , ReadInt64 , ReadUInt8 , ReadFloat , ReadInt32 , ReadUInt8 , ReadUnicodeString  [branch/loop context], ReadUInt8 , ReadInt32  [branch/loop context], ReadInt32 , ReadUInt8  [branch/loop context], ReadInt32  [branch/loop context], ReadInt32 , ReadInt32 , ReadUInt8 , ReadInt32  [branch/loop context], ReadInt32 , ReadUInt8  [branch/loop context], ReadInt32  [branch/loop context], ReadInt32 , ReadInt32 , ReadFloat , ReadInt32  [branch/loop context], ReadInt32 , ReadUInt8  [branch/loop context], ReadInt32  [branch/loop context], ReadInt32 , ReadInt32 , ReadInt64 , ReadUInt8 , ReadFloat , ReadInt32 , ReadInt32  [branch/loop context], ReadInt32 , ReadUInt8  [branch/loop context], ReadInt32  [branch/loop context], ReadInt32 , ReadInt32 , ReadInt32 , ReadInt32  [branch/loop context], ReadUInt8  [branch/loop context], ReadInt32  [branch/loop context], ReadInt32  [branch/loop context], ReadInt32  [branch/loop context], ReadInt32 , ReadInt32 , ReadUInt8  [branch/loop context], ReadInt64  [branch/loop context], ReadInt32 , ReadInt32 , ReadUnicodeString , ReadInt32  [branch/loop context], ReadUInt8  [branch/loop context], ReadUnicodeString  [branch/loop context], ReadInt32  [branch/loop context], ReadUInt8  [branch/loop context], ReadInt32  [branch/loop context], ReadInt32 , ReadUInt8 , ReadInt64 , ReadUInt8  [branch/loop context], ReadUInt8  [branch/loop context], ReadInt64  [branch/loop context], ReadInt64 , ReadInt32  [branch/loop context], ReadInt32 , ReadInt32  [branch/loop context], ReadInt32  [branch/loop context], ReadUInt8  [branch/loop context], ReadUInt8  [branch/loop context], ReadUInt8  [branch/loop context], ReadUInt8  [branch/loop context], ReadUInt8  [branch/loop context], ReadUInt8  [branch/loop context], ReadUInt8  [branch/loop context], ReadUInt8  [branch/loop context], ReadUInt8  [branch/loop context], ReadUInt8  [branch/loop context], ReadUInt8 , ReadInt64  [branch/loop context], ReadInt64 , ReadInt64 , ReadInt64 , ReadInt32 , ReadInt32 , ReadInt64  [branch/loop context], ReadInt64 , ReadInt64 , ReadInt64 , ReadInt64  [branch/loop context], ReadInt64 , ReadUInt8  [branch/loop context], ReadUInt8 , ReadUInt8  [branch/loop context], ReadUInt8 , ReadUInt8  [branch/loop context], ReadUInt8  [branch/loop context], ReadUInt8  [branch/loop context], ReadInt64  [branch/loop context], ReadInt32 , ReadInt64 , ReadUInt8  [branch/loop context], ReadInt64  [branch/loop context], ReadInt32 , ReadInt64 , ReadInt64  [branch/loop context], ReadUInt8  [branch/loop context], ReadUInt8  [branch/loop context], ReadUInt8  [branch/loop context], ReadUInt8  [branch/loop context], ReadUInt8  [branch/loop context], ReadUInt8  [branch/loop context], ReadInt16  [branch/loop context], ReadInt32 , ReadInt32 , ReadInt32 , ReadUInt8  [branch/loop context], ReadInt64  [branch/loop context], ReadUInt8  [branch/loop context], ReadInt64  [branch/loop context], ReadUInt8  [branch/loop context], ReadInt64  [branch/loop context], ReadInt64 , ReadInt32  [branch/loop context], ReadInt64 , ReadUInt8  [branch/loop context], ReadUInt8  [branch/loop context], ReadInt64  [branch/loop context]
- Opaque/helper calls: COutPacket::WriteUInt8, COutPacket::WriteUnicodeString, Constants::GetInstance, FUN_1401cd040, FUN_140710590, FUN_14085f730, FUN_1408a0400, FUN_1408b40d0, FUN_1408b4220, FUN_140938b90, FUN_140a46860, FUN_140bbea00, FUN_140c2b5c0, FUN_140c2bf40, FUN_140c2bf70, FUN_140d73c60, FUN_140d73e40, FUN_140eb2460, FUN_140eb4be0, FUN_140ee8190, FUN_140ee83f0, FUN_140eec0b0, FUN_140ef4a50, FUN_140ef4af0, FUN_140faa2d0, FUN_140fae0d0, FUN_1410aa590, FUN_1410c3180, FUN_1410c32b0, FUN_1410c3410, FUN_1410c3450, FUN_1410c3470, FUN_1410c34b0, FUN_1410c3670, FUN_1410c3e40, FUN_1410c3f10, FUN_1410c4240, FUN_1410c44b0, FUN_1410c4850, FUN_1410c4b50, FUN_1410c4d80, FUN_1410c4e20, FUN_1410c7a50, FUN_1410caf20, FUN_1410d4450, FUN_1410d4710, FUN_1410d54f0, FUN_1410d5700, FUN_1410d5750, FUN_1410d57a0, FUN_1410d5830, FUN_1410d5ae0, FUN_1410d5b00, FUN_1410d6590, FUN_14123c580, FUN_1412751f0, FUN_141275260, FUN_141276180, FUN_1412c5c30, FUN_1412c5f00, FUN_1412c6070, FUN_1412c6220, FUN_1412c66c0, FUN_1412c6b50, FUN_14151f6e0, FUN_141523c50, FUN_141524880, FUN_14152a2d0, FUN_141530700, FUN_141659690, FUN_14165f1f0, FUN_14188ff10, FUN_141938190, FUN_1419391c0, FUN_141a02460, FUN_141a02480, FUN_141a024a0, Unk_AkoHouseSvc::GetInstance, Unk_BmNewTag, WorldService::GetInstance
- Evidence: game:FUN_141723670; user; shift 2; modes 54/54
- Aliases: —

## ResponseRide

- Direction: server->client receive
- KMS2 value: 0x79
- GMS2 value: 0x7b
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnResponseRide` (src/ms2/client/ms2/scenestategame.cpp:12039; VA 0x14172a8f0)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt32  [branch/loop context], ReadInt32  [branch/loop context], ReadInt32  [branch/loop context], ReadInt32  [branch/loop context], ReadInt64 , ReadInt32  [branch/loop context], ReadInt32 , ReadUInt8 , ReadInt32  [branch/loop context], ReadInt32 , ReadInt32  [branch/loop context], ReadInt32  [branch/loop context], ReadUInt8 
- Opaque/helper calls: FUN_14077deb0, FUN_14077e5b0, FUN_1407844b0, FUN_1407849c0, FUN_14123c580, FUN_14152e060, FUN_1416642c0, FUN_141676370, FUN_141676670, FUN_141676700, FUN_141676730, WorldService::GetInstance
- Evidence: game:FUN_14172a8f0; user; shift 2; modes 4/6; rideonaction
- Aliases: —

## ResponsePet

- Direction: server->client receive
- KMS2 value: 0xcc
- GMS2 value: 0xce
- Opcode status: confirmed
- Handler: `CPetManager::OnResponsePet` (src/ms2/client/ms2/petmanager.cpp:724; VA 0x140c895e0)
- Layout status: partial
- Ordered fields: ReadUInt8 
- Opaque/helper calls: FUN_140c8a4b0, FUN_140c8a640, FUN_140c8a7a0, FUN_140c8ab80, FUN_140c8ac50, FUN_140c8afa0
- Evidence: net:FUN_140c895e0; user; shift 2; modes 19/19; CPetManager
- Aliases: —

