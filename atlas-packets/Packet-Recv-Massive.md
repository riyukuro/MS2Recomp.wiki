# Recv Massive opcode family

## MassiveEvent

- Direction: server->client receive
- KMS2 value: 0x60
- GMS2 value: 0x62
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnMassiveEvent` (src/ms2/client/ms2/scenestategame.cpp:3858; VA 0x141722f70)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: FUN_140e01890, FUN_1419f5e90
- Evidence: game:FUN_141722f70; user; edge +2: dialog 0x4e4c UIMassiveEvent
- Aliases: MassEvent

