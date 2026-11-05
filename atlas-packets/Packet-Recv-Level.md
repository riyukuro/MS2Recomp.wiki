# Recv Level opcode family

## LevelUp

- Direction: server->client receive
- KMS2 value: 0x38
- GMS2 value: 0x39
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnLevelUp` (src/ms2/client/ms2/scenestategame.cpp:9509; VA 0x14171aec0)
- Layout status: partial
- Ordered fields: ReadInt32 , ReadInt16 
- Opaque/helper calls: Constants::GetInstance, FUN_1401d31f0, FUN_140938b90, FUN_140938cd0, FUN_140939a10, FUN_1409613d0, FUN_140a66990, FUN_140ea5f80, FUN_1411a4a00, FUN_14123c580, FUN_1412751b0, FUN_1416546d0, FUN_1416764a0, FUN_141932080, FUN_141999f60, FUN_141ac0210, FUN_141adc940, FUN_141b0ce20, FUN_141b16550, WorldService::GetInstance
- Evidence: game:FUN_14171aec0; user; shift 1; s_msg_skillbook_add_skillpoint
- Aliases: —

