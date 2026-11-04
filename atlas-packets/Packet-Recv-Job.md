# Recv Job opcode family

## Job

- Direction: server->client receive
- KMS2 value: 0x49
- GMS2 value: 0x4a
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnJob` (src/ms2/client/ms2/scenestategame.cpp:7455; VA 0x14171f8a0)
- Layout status: partial
- Ordered fields: ReadInt32 , ReadUInt8 , ReadUInt8  [branch/loop context], ReadInt32  [branch/loop context]
- Opaque/helper calls: ChromaSDK::GetChromaManager, FUN_140166410, FUN_1401d31f0, FUN_140938b90, FUN_140938cd0, FUN_140939a10, FUN_1409613d0, FUN_1409eb120, FUN_1409eee00, FUN_140d73aa0, FUN_140ec8220, FUN_1411a4a00, FUN_14123c580, FUN_1412751f0, FUN_1416546d0, FUN_141654790, FUN_141937e00, FUN_141ac0210, FUN_141b0ce20, WorldService::GetInstance
- Evidence: game:FUN_14171f8a0; user; shift 1; layout 2
- Aliases: —

