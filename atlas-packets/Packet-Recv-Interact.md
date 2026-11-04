# Recv Interact opcode family

## InteractNpc

- Direction: server->client receive
- KMS2 value: 0x59
- GMS2 value: 0x5a
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnInteractNpc` (src/ms2/client/ms2/scenestategame.cpp:3640; VA 0x141719990)
- Layout status: partial
- Ordered fields: ReadInt32 , ReadUInt8 
- Opaque/helper calls: FUN_14174a560, WorldService::GetInstance
- Evidence: game:FUN_141719990; user; shift 1; layout 2
- Aliases: InteractNPC

## InteractObject

- Direction: server->client receive
- KMS2 value: 0x63
- GMS2 value: 0x65
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnInteractObject` (src/ms2/client/ms2/scenestategame.cpp:6224; VA 0x14172d0f0)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadString  [branch/loop context], ReadUInt8 , ReadUInt8  [branch/loop context], ReadString , ReadUInt8 , ReadString  [branch/loop context], ReadUInt8 , ReadUInt8 , ReadInt32 , ReadFloat , ReadBool , ReadInt64 , ReadUnicodeString , ReadString  [branch/loop context], ReadString  [branch/loop context], ReadUInt8 , ReadUInt8 , ReadInt32  [branch/loop context], ReadString , ReadUInt8 , ReadUInt8 , ReadInt32  [branch/loop context], ReadInt32  [branch/loop context], ReadUInt8 , ReadUInt8  [branch/loop context], ReadInt16  [branch/loop context], ReadInt32 , ReadInt32 , ReadUnicodeString , ReadInt32  [branch/loop context], ReadInt32 
- Opaque/helper calls: CInteractObjectData::Get, EntityIDFactory::GetNextID, FUN_1409670c0, FUN_1409a2360, FUN_140c9b540, FUN_140de0cb0, FUN_1411a4a00, FUN_1411cf2d0, FUN_1412751b0, FUN_141275260, FUN_141276180, FUN_14165f1f0, FUN_1417486f0, FUN_14174a4a0, FUN_14174a4d0, FUN_141811980, NiTransform::NiTransform, Unk_AkoMessage, WorldService::GetInstance
- Evidence: game:FUN_14172d0f0; user; shift 2; MS2InteractActor/MS2InteractMesh
- Aliases: —

