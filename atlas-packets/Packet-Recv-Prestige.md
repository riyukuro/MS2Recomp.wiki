# Recv Prestige opcode family

## Prestige

- Direction: server->client receive
- KMS2 value: 0x11c
- GMS2 value: 0x11e
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnPrestige` (src/ms2/client/ms2/scenestategame.cpp:8821; VA 0x14173d4d0)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: FUN_140166410, FUN_1401d31f0, FUN_1407a8b20, FUN_1407a90e0, FUN_140938b90, FUN_140938cd0, FUN_1409613d0, FUN_140ba31c0, FUN_140ba3200, FUN_140ba5a70, FUN_140ba6cf0, FUN_1411a49c0, FUN_14123c580, FUN_1413610f0, FUN_1416764a0, FUN_141938ae0, FUN_141b0ce20, FUN_141b16580, WorldService::GetInstance, std::make_pair
- Evidence: game:FUN_14173d4d0; user; shift 2; UIAdventureLevelDialog (prestige)
- Aliases: AdventureLevel

