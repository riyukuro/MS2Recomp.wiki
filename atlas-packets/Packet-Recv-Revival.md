# Recv Revival opcode family

## RevivalConfirm

- Direction: server->client receive
- KMS2 value: 0x33
- GMS2 value: 0x34
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnRevivalConfirm` (src/ms2/client/ms2/scenestategame.cpp:7354; VA 0x14171a730)
- Layout status: partial
- Ordered fields: ReadInt32 , ReadInt32 , ReadInt32 
- Opaque/helper calls: FUN_1401d31f0, FUN_1409331e0, FUN_1409613d0, FUN_1411a4a00, FUN_14123c580, FUN_1416619d0, FUN_141661a60, FUN_141661aa0, WorldService::GetInstance
- Evidence: game:FUN_14171a730; user; shift 1; layout 3
- Aliases: —

## Revival

- Direction: server->client receive
- KMS2 value: 0x34
- GMS2 value: 0x35
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnRevival` (src/ms2/client/ms2/scenestategame.cpp:7385; VA 0x14171a900)
- Layout status: partial
- Ordered fields: ReadInt32 , ReadUInt8 
- Opaque/helper calls: ChromaSDK::GetChromaManager, FUN_1409331e0, FUN_141661370, FUN_141661ba0, FUN_14166ce50, WorldService::GetInstance
- Evidence: game:FUN_14171a900; user; shift 1; layout 2
- Aliases: —

## RevivalCount

- Direction: server->client receive
- KMS2 value: 0x35
- GMS2 value: 0x36
- Opcode status: by-model
- Handler: `CSceneStateGame::OnRevivalCount` (src/ms2/client/ms2/scenestategame.cpp:4091; VA 0x14171aa90)
- Layout status: partial
- Ordered fields: ReadInt32 
- Opaque/helper calls: FUN_14152a2f0, WorldService::GetInstance
- Evidence: game:FUN_14171aa90; user; shift 1
- Aliases: —

