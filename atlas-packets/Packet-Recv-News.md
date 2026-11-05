# Recv News opcode family

## NewsNotification

- Direction: server->client receive
- KMS2 value: 0x9f
- GMS2 value: 0xa1
- Opcode status: by-model
- Handler: `CSceneStateGame::FUN_141733440` (src/ms2/client/ms2/scenestategame.cpp:3788; VA 0x141733440)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadUInt8 , ReadInt32 
- Opaque/helper calls: FUN_140beafe0, FUN_140c43790
- Evidence: game:FUN_141733440; user; shift 2
- Aliases: —

