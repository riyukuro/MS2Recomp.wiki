# Recv Field opcode family

## FieldAddUser

- Direction: server->client receive
- KMS2 value: 0x17
- GMS2 value: 0x17
- Opcode status: by-model
- Handler: `CSceneStateGame::OnAddUser` (src/ms2/client/ms2/scenestategame.cpp:11096; VA 0x14170fda0)
- Layout status: partial
- Ordered fields: ReadInt32 , ReadUInt8 , ReadUInt8 , ReadUInt8 , ReadInt32 , ReadInt32 , ReadInt32 , ReadBool , ReadUInt8 , ReadInt32 , ReadUInt8 , ReadInt32 , ReadInt64 , ReadInt32 , ReadInt32 , ReadUInt8 , ReadInt32 , ReadInt64 , ReadUInt8 , ReadInt32 , ReadBool , ReadInt64 , ReadInt64 , ReadUInt8 , ReadInt32 , ReadInt64 , ReadUInt8 , ReadInt32 , ReadUInt8 , ReadInt32 , ReadInt64 , ReadInt32 , ReadUInt8 , ReadInt16 
- Opaque/helper calls: FUN_14016a5c0, FUN_140523c40, FUN_140524eb0, FUN_140526c10, FUN_14052a130, FUN_140535320, FUN_14077deb0, FUN_1408eeb60, FUN_1408f19e0, FUN_1408f1b60, FUN_140931510, FUN_140967420, FUN_1409f7ca0, FUN_140a46860, FUN_140a66c00, FUN_140d86260, FUN_1410c35c0, FUN_14123bb80, FUN_14123c5a0, FUN_141425610, FUN_14152ed60, FUN_14161e580, FUN_141653d10, FUN_1416546d0, FUN_1416561a0, FUN_1416561c0, FUN_141656a50, FUN_141656aa0, FUN_141658e40, FUN_141658e80, FUN_141658ed0, FUN_1416591e0, FUN_14165f090, FUN_14165f460, FUN_14165ffc0, FUN_141660000, FUN_141660fc0, FUN_141661330, FUN_141661b20, FUN_141661ba0, FUN_141661c00, FUN_141661d40, FUN_141662640, FUN_141662690, FUN_141662710, FUN_141662850, FUN_141662890, FUN_141662d60, FUN_141662e30, FUN_141663060, FUN_1416630a0, FUN_141663150, FUN_1416634a0, FUN_141663550, FUN_141663a00, FUN_141663a70, FUN_141663a90, FUN_141663b10, FUN_14166ce70, FUN_141670a00, FUN_1416749a0, FUN_141676320, FUN_141676670, FUN_141676700, FUN_141676980, FUN_141678300, FUN_141678340, FUN_141699a20, FUN_141748180, FUN_14174a340, FUN_141b6dea0, FUN_141bbb1e0, FUN_141bcfbd0, FUN_141bd0cc0, WorldService::GetInstance, efd::MemHint
- Evidence: game:OnAddUser; user; shift +0
- Aliases: FieldAddPlayer

## FieldRemoveUser

- Direction: server->client receive
- KMS2 value: 0x18
- GMS2 value: 0x18
- Opcode status: by-model
- Handler: `CSceneStateGame::OnFieldRemoveUser` (src/ms2/client/ms2/scenestategame.cpp:2387; VA 0x141711dc0)
- Layout status: partial
- Ordered fields: ReadInt32 
- Opaque/helper calls: FUN_1409f7c90, FUN_141663500, FUN_141bbbcf0, FUN_141bd0cc0, WorldService::GetInstance
- Evidence: game:FUN_141711dc0; user; shift 0
- Aliases: FieldRemovePlayer

## FieldEntrance

- Direction: server->client receive
- KMS2 value: 0x19
- GMS2 value: 0x19
- Opcode status: by-model
- Handler: `CSceneStateGame::OnFieldEntrance` (src/ms2/client/ms2/scenestategame.cpp:2366; VA 0x14170fc70)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadUInt8  [branch/loop context], ReadInt32 
- Opaque/helper calls: FUN_140931510, FUN_1412751f0, FUN_1412b9870
- Evidence: game:FUN_14170fc70; user; shift 0
- Aliases: DungeonList

## FieldAddItem

- Direction: server->client receive
- KMS2 value: 0x2b
- GMS2 value: 0x2b
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnFieldAddItem` (src/ms2/client/ms2/scenestategame.cpp:9575; VA 0x141711e70)
- Layout status: partial
- Ordered fields: ReadInt32 , ReadInt32 , ReadInt32 , ReadInt64 , ReadInt32 , ReadUInt8 , ReadInt32 , ReadInt16 , ReadBool , ReadBool 
- Opaque/helper calls: FUN_14053f8c0, FUN_140b12380, FUN_14118d1c0, FUN_14118fe60, FUN_14118fe80, FUN_141bbb1e0, WorldService::GetInstance
- Evidence: game:FUN_141711e70; user; shift 0; position fff + item decode
- Aliases: —

## FieldRemoveItem

- Direction: server->client receive
- KMS2 value: 0x2c
- GMS2 value: 0x2c
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnFieldRemoveItem` (src/ms2/client/ms2/scenestategame.cpp:2402; VA 0x141712340)
- Layout status: partial
- Ordered fields: ReadInt32 
- Opaque/helper calls: FUN_1411900d0, FUN_141bbbcf0, WorldService::GetInstance
- Evidence: game:FUN_141712340; user; edge 0: drop removal (object id)
- Aliases: —

## FieldPickupItem

- Direction: server->client receive
- KMS2 value: 0x2d
- GMS2 value: 0x2d
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnFieldPickupItem` (src/ms2/client/ms2/scenestategame.cpp:2420; VA 0x141712420)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt32 , ReadInt32  [branch/loop context], ReadInt64  [branch/loop context], ReadInt32  [branch/loop context], ReadInt32  [branch/loop context]
- Opaque/helper calls: FUN_14118ff10, FUN_141190b70, FUN_141192840, FUN_14174a5a0, FUN_141931bd0, WorldService::GetInstance
- Evidence: game:FUN_141712420; user; edge 0: bPicked, objId, owner, meso/EP pickup
- Aliases: —

## FieldPortal

- Direction: server->client receive
- KMS2 value: 0x48
- GMS2 value: 0x49
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnFieldPortal` (src/ms2/client/ms2/scenestategame.cpp:7226; VA 0x14171ee80)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt32 , ReadUInt8 , ReadUInt8 , ReadInt32 , ReadInt32 , ReadInt32 , ReadUInt8 , ReadInt64 , ReadUInt8 , ReadInt32 , ReadInt16 , ReadInt32 , ReadBool , ReadUnicodeString , ReadUnicodeString , ReadUnicodeString , ReadUInt8  [branch/loop context], ReadUInt8 , ReadUInt8 , ReadInt16 
- Opaque/helper calls: WorldService::GetInstance
- Evidence: game:FUN_14171ee80; user; shift 1; layout 2
- Aliases: —

## FieldAddNpc

- Direction: server->client receive
- KMS2 value: 0x55
- GMS2 value: 0x56
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnFieldAddNpc` (src/ms2/client/ms2/scenestategame.cpp:3533; VA 0x141718cf0)
- Layout status: partial
- Ordered fields: ReadInt32 , ReadInt32 , ReadString  [branch/loop context], ReadUInt8 , ReadInt64 , ReadUInt8 , ReadInt32 , ReadInt32 , ReadInt32 , ReadInt32 , ReadInt16 , ReadInt32 , ReadInt64  [branch/loop context], ReadUInt8 
- Opaque/helper calls: FUN_1406cd330, FUN_140939a10, FUN_141092ff0, FUN_141094790, FUN_141095190, FUN_141095240, FUN_141095290, FUN_1410952b0, FUN_141210540, FUN_14123c5a0, FUN_1416749a0, FUN_14174a4f0, FUN_14174a560, FUN_14174a580, FUN_141bbb1e0, WorldService::GetInstance, efd::MemHint
- Evidence: game:FUN_141718cf0; user; shift 1; CNpcData/CNpc
- Aliases: FieldAddNPC

## FieldRemoveNpc

- Direction: server->client receive
- KMS2 value: 0x56
- GMS2 value: 0x57
- Opcode status: confirmed
- Handler: `CSceneStateGame::FUN_1417195f0` (src/ms2/client/ms2/scenestategame.cpp:3587; VA 0x1417195f0)
- Layout status: partial
- Ordered fields: ReadInt32 
- Opaque/helper calls: FUN_140939a10, FUN_1410932c0, FUN_141bbbcf0, FUN_141bd1320, WorldService::GetInstance
- Evidence: game:FUN_1417195f0; user; +1: NotifyRemoveNpc
- Aliases: FieldRemoveNPC

## FieldDeadNpc

- Direction: server->client receive
- KMS2 value: 0x57
- GMS2 value: 0x58
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnFieldDeadNpc` (src/ms2/client/ms2/scenestategame.cpp:3604; VA 0x1417197c0)
- Layout status: partial
- Ordered fields: ReadInt32 
- Opaque/helper calls: WorldService::GetInstance
- Evidence: game:FUN_1417197c0; user; +1: npc dead vfunc
- Aliases: FieldDeadNPC

## FieldAddPet

- Direction: server->client receive
- KMS2 value: 0x5a
- GMS2 value: 0x5b
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnFieldAddPet` (src/ms2/client/ms2/scenestategame.cpp:9681; VA 0x141719a60)
- Layout status: partial
- Ordered fields: ReadInt32 , ReadInt32 , ReadInt32 , ReadFloat , ReadInt32 , ReadInt64 , ReadUInt8 , ReadInt16 , ReadInt16 , ReadInt32 , ReadUnicodeString 
- Opaque/helper calls: FUN_14028d470, FUN_140535320, FUN_140b10210, FUN_140b10320, FUN_140b10c80, FUN_140b10f90, FUN_141094790, FUN_1411a5110, FUN_14123c5a0, FUN_14166cb00, FUN_14174a4f0, FUN_14174a560, FUN_14174a580, FUN_141bbb1e0, FUN_141bd0cc0, NiMatrix3::NiMatrix3, NiTransform::NiTransform, WorldService::GetInstance, efd::MemHint
- Evidence: game:FUN_141719a60; user; shift 1; layout 11; CPet
- Aliases: —

## FieldRemovePet

- Direction: server->client receive
- KMS2 value: 0x5b
- GMS2 value: 0x5c
- Opcode status: confirmed
- Handler: `CSceneStateGame::FUN_14171a2e0` (src/ms2/client/ms2/scenestategame.cpp:9613; VA 0x14171a2e0)
- Layout status: partial
- Ordered fields: ReadInt32 
- Opaque/helper calls: FUN_140b10320, FUN_1410932c0, FUN_1411a5110, FUN_141bbbcf0, FUN_141bd13a0, NiMatrix3::NiMatrix3, NiTransform::NiTransform, WorldService::GetInstance
- Evidence: game:FUN_14171a2e0; user; +1: CPet removal
- Aliases: —

## FieldMaid

- Direction: server->client receive
- KMS2 value: 0x9d
- GMS2 value: 0x9f
- Opcode status: by-model
- Handler: `CSceneStateGame::FUN_141732ac0` (src/ms2/client/ms2/scenestategame.cpp:3729; VA 0x141732ac0)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: —
- Evidence: game:FUN_141732ac0; user; shift 2
- Aliases: —

## FieldProperty

- Direction: server->client receive
- KMS2 value: 0xca
- GMS2 value: 0xcc
- Opcode status: by-model
- Handler: `CSceneStateGame::FUN_1417353e0` (src/ms2/client/ms2/scenestategame.cpp:3895; VA 0x1417353e0)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: WorldService::GetInstance
- Evidence: game:FUN_1417353e0; user; shift 2
- Aliases: —

## FieldWar

- Direction: server->client receive
- KMS2 value: 0x11f
- GMS2 value: 0x121
- Opcode status: confirmed
- Handler: `CSceneStateGame::FUN_14173dfd0` (src/ms2/client/ms2/scenestategame.cpp:9101; VA 0x14173dfd0)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt32  [branch/loop context], ReadInt64 
- Opaque/helper calls: FUN_1401d31f0, FUN_140e879a0, FUN_141811980
- Evidence: game:FUN_14173dfd0; builds the field-war SidePopupTalk (s_fieldwar_sidepopup_script, FieldWarDataTable); shift +2
- Aliases: —

