# Recv Hide opcode family

## HideVibrate

- Direction: server->client receive
- KMS2 value: 0x76
- GMS2 value: 0x78
- Opcode status: by-model
- Handler: `CSceneStateGame::OnHideVibrate` (src/ms2/client/ms2/scenestategame.cpp:6024; VA 0x14172a7b0)
- Layout status: partial
- Ordered fields: ReadString 
- Opaque/helper calls: WorldService::GetInstance
- Evidence: game:FUN_14172a7b0; user; shift 2
- Aliases: —

## HideAndSeek

- Direction: server->client receive
- KMS2 value: 0x12b
- GMS2 value: 0x12d
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnHideAndSeek` (src/ms2/client/ms2/scenestategame.cpp:5216; VA 0x14173e5b0)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt32  [branch/loop context], ReadUInt8  [branch/loop context], ReadUInt8 , ReadInt32  [branch/loop context], ReadInt16 , ReadInt32 , ReadInt32 , ReadInt32 , ReadInt32  [branch/loop context], ReadInt32  [branch/loop context], ReadInt32 , ReadInt32 , ReadInt32  [branch/loop context], ReadInt32 , ReadInt32  [branch/loop context], ReadInt32 , ReadInt32  [branch/loop context], ReadInt32 , ReadBool , ReadBool , ReadInt32  [branch/loop context], ReadInt32 , ReadInt32 , ReadInt32 , ReadInt32 
- Opaque/helper calls: FUN_14050a320, FUN_140931900, FUN_1409613d0, FUN_140c1eac0, FUN_140ef5320, FUN_140ef5370, FUN_140ef53f0, FUN_140fc0b60, FUN_141523bc0, FUN_141add0b0, WorldService::GetInstance
- Evidence: game:FUN_14173e5b0; user; shift 2; UIHideAndSeekResultDialog
- Aliases: —

