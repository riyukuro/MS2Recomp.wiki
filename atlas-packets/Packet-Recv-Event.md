# Recv Event opcode family

## EventReward

- Direction: server->client receive
- KMS2 value: 0xf7
- GMS2 value: 0xf9
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnEventReward` (src/ms2/client/ms2/scenestategame.cpp:9031; VA 0x141735dd0)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt32  [branch/loop context], ReadInt32 , ReadInt16 , ReadInt32  [branch/loop context], ReadInt16 , ReadInt32  [branch/loop context], ReadInt32 , ReadInt16 
- Opaque/helper calls: FUN_140938b90, FUN_140938cd0, FUN_140c17200, FUN_140c6bac0, FUN_140e96c50, FUN_140ed7ea0, FUN_140ee4570, FUN_141938ae0, FUN_141abf6e0
- Evidence: game:FUN_141735dd0; user; shift 2; UIGalleryEventDialog/UIStampEventDialog
- Aliases: —

