# Recv Buff opcode family

## Buff

- Direction: server->client receive
- KMS2 value: 0x47
- GMS2 value: 0x48
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnBuff` (src/ms2/client/ms2/scenestategame.cpp:7590; VA 0x141720480)
- Layout status: partial
- Ordered fields: ReadUInt8 
- Opaque/helper calls: FUN_140938c30, FUN_140939a10, FUN_14096be10, FUN_14096c3c0, FUN_14096d2a0, FUN_14123c580, FUN_1416749a0, FUN_141a5a560, WorldService::GetInstance
- Evidence: game:FUN_141720480; user; shift 1; layout 2
- Aliases: —

