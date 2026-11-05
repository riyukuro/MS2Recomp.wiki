# Recv Reactor opcode family

## Reactor

- Direction: server->client receive
- KMS2 value: 0x115
- GMS2 value: 0x117
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnReactor` (src/ms2/client/ms2/scenestategame.cpp:6697; VA 0x14173c870)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt32  [branch/loop context], ReadInt32  [branch/loop context], ReadInt32 , ReadInt32 , ReadInt16 , ReadInt32  [branch/loop context]
- Opaque/helper calls: FUN_140938cd0, FUN_140b79490, FUN_140b79a10, FUN_141abf6e0, FUN_141bbb1e0, FUN_141bbbcf0, FUN_141bd0cc0, WorldService::GetInstance, efd::MemHint
- Evidence: game:FUN_14173c870; user; shift 2; CReactor
- Aliases: —

