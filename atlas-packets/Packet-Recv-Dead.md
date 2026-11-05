# Recv Dead opcode family

## DeadUser

- Direction: server->client receive
- KMS2 value: 0xa6
- GMS2 value: 0xa8
- Opcode status: by-model
- Handler: `CSceneStateGame::OnDeadUser` (src/ms2/client/ms2/scenestategame.cpp:6531; VA 0x141736880)
- Layout status: partial
- Ordered fields: ReadInt32 , ReadUInt8 
- Opaque/helper calls: FUN_14028d780, FUN_141661ba0, WorldService::GetInstance
- Evidence: game:FUN_141736880; user; shift 2
- Aliases: Dead

