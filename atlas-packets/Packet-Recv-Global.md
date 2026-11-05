# Recv Global opcode family

## GlobalPortal

- Direction: server->client receive
- KMS2 value: 0xc1
- GMS2 value: 0xc3
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnGlobalPortal` (src/ms2/client/ms2/scenestategame.cpp:4368; VA 0x141734b20)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: FUN_1412c3020
- Evidence: game:FUN_141734b20; user; shift 2; modes 4/4; UIGlobalPortalDialog
- Aliases: —

## GlobalFactor

- Direction: server->client receive
- KMS2 value: 0xd6
- GMS2 value: 0xd8
- Opcode status: by-model
- Handler: `CSceneStateGame::OnGlobalFactor` (src/ms2/client/ms2/scenestategame.cpp:4850; VA 0x1417380c0)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: FUN_1404c18c0, FUN_14074ee30
- Evidence: game:FUN_1417380c0; user; shift 2
- Aliases: —

