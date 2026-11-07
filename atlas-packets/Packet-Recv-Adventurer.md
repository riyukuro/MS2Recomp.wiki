# Recv Adventurer opcode family

## AdventurerBar

- Direction: server->client receive
- KMS2 value: 0x32
- GMS2 value: 0x33
- Opcode status: by-model
- Handler: `CSceneStateGame::OnAdventurerBar` (src/ms2/client/ms2/scenestategame.cpp:4082; VA 0x14171a6c0)
- Layout status: partial
- Ordered fields: ReadInt32 
- Opaque/helper calls: FUN_140938b90, FUN_141939620
- Evidence: game:FUN_14171a6c0; user; shift 1
- Aliases: —

