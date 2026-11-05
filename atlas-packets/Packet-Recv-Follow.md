# Recv Follow opcode family

## FollowNpc

- Direction: server->client receive
- KMS2 value: 0x70
- GMS2 value: 0x72
- Opcode status: by-model
- Handler: `CSceneStateGame::OnFollowNpc` (src/ms2/client/ms2/scenestategame.cpp:5861; VA 0x141723330)
- Layout status: partial
- Ordered fields: ReadInt32 
- Opaque/helper calls: WorldService::GetInstance
- Evidence: game:FUN_141723330; user; shift 2
- Aliases: FollowNPC

