# Recv Stat opcode family

## Stat

- Direction: server->client receive
- KMS2 value: 0x2e
- GMS2 value: 0x2f
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnStat` (src/ms2/client/ms2/scenestategame.cpp:9433; VA 0x1417176b0)
- Layout status: partial
- Ordered fields: ReadInt32 , ReadUInt8 
- Opaque/helper calls: FUN_140d86260, FUN_141276180, FUN_141670a00, FUN_141670a30, FUN_141b0ce20, FUN_141b0e050, FUN_141bd1200, WorldService::GetInstance
- Evidence: game:FUN_1417176b0; user; edge +1: 35 stat types x3 (HP/SP/EP)
- Aliases: —

