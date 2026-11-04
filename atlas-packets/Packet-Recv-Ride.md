# Recv Ride opcode family

## RideSync

- Direction: server->client receive
- KMS2 value: 0x7a
- GMS2 value: 0x7c
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnRideSync` (src/ms2/client/ms2/scenestategame.cpp:2479; VA 0x141712710)
- Layout status: partial
- Ordered fields: ReadInt32 
- Opaque/helper calls: FUN_1416764a0, FUN_1417127b0, WorldService::GetInstance
- Evidence: game:FUN_141712710; user; shift 2; layout 2
- Aliases: —

