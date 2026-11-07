# Recv Auto opcode family

## AutoRevive

- Direction: server->client receive
- KMS2 value: 0xa2
- GMS2 value: 0xa4
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnAutoRevive` (src/ms2/client/ms2/scenestategame.cpp:4332; VA 0x1417337c0)
- Layout status: partial
- Ordered fields: ReadInt32 
- Opaque/helper calls: FUN_141284d70, FUN_141adc940
- Evidence: game:FUN_1417337c0; user; shift 2; UIAutoReviveCountDownDialog
- Aliases: —

