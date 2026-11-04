# Recv Quest opcode family

## Quest

- Direction: server->client receive
- KMS2 value: 0x52
- GMS2 value: 0x53
- Opcode status: confirmed
- Handler: `CQuestManager::OnQuest` (src/ms2/client/ms2/questmanager_2.cpp:928; VA 0x1416cbd90)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt32  [branch/loop context], ReadInt32  [branch/loop context], ReadInt32 , ReadInt32  [branch/loop context], ReadInt32 , ReadInt32 , ReadInt32 , ReadInt64 , ReadInt64 , ReadUInt8 , ReadInt32 , ReadInt32 , ReadInt32  [branch/loop context], ReadInt32 , ReadInt32 , ReadInt32 , ReadInt32 , ReadInt32  [branch/loop context], ReadInt64 , ReadUInt8 , ReadInt32  [branch/loop context], ReadInt32  [branch/loop context], ReadInt32 , ReadInt64 , ReadInt32  [branch/loop context], ReadInt32 , ReadInt32  [branch/loop context], ReadInt32  [branch/loop context], ReadInt32 , ReadInt32  [branch/loop context], ReadUInt8 , ReadInt64  [branch/loop context], ReadInt32  [branch/loop context], ReadInt32  [branch/loop context], ReadInt32 , ReadInt32 , ReadUInt8 , ReadInt32 , ReadInt32 , ReadUInt8 , ReadInt32 , ReadInt32 , ReadInt16  [branch/loop context]
- Opaque/helper calls: FUN_14016a730, FUN_1401d31f0, FUN_14074b030, FUN_1409331e0, FUN_140938cd0, FUN_140bfc4b0, FUN_140bfc580, FUN_140e879a0, FUN_1411a49c0, FUN_14169d2f0, FUN_1416ce140, FUN_1416cef90, FUN_1416cfc60, FUN_1416d37c0, FUN_1416d38a0, FUN_141abf6e0, FUN_141b5be10, Unk_AkoCutscene::GetInstance, WorldService::GetInstance
- Evidence: net:FUN_1416cbd90; user; shift 1; CQuestManager, s_quest_alliance_*
- Aliases: —

