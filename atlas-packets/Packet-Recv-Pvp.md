# Recv Pvp opcode family

## Pvp

- Direction: server->client receive
- KMS2 value: 0xb6
- GMS2 value: 0xb8
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnPvp` (src/ms2/client/ms2/scenestategame.cpp:4992; VA 0x141732350)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt32  [branch/loop context], ReadUInt8  [branch/loop context], ReadInt32  [branch/loop context], ReadInt32  [branch/loop context], ReadInt32  [branch/loop context]
- Opaque/helper calls: FUN_1401c0d90, FUN_140967420, FUN_140d73aa0, FUN_140d73c60, FUN_140d73d20, FUN_1412751b0, FUN_141276180, FUN_1412cb240, FUN_14133a210, FUN_141340d70, FUN_1417398d0, FUN_14174a530, FUN_141a02460, FUN_141a02480, FUN_141a024a0, FUN_141adc940, WorldService::GetInstance
- Evidence: game:FUN_141732350; user; shift 2; UIIndividualPvPDialog, s_rank_duel_*
- Aliases: PVP

