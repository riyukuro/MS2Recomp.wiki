# Recv Sync opcode family

## SyncNumber

- Direction: server->client receive
- KMS2 value: 0x14
- GMS2 value: 0x14
- Opcode status: by-model
- Handler: `CNetworkService::FUN_14153a820` (src/ms2/client/ms2/networkservice.cpp:799; VA 0x14153a820)
- Layout status: partial
- Ordered fields: ReadUInt8 
- Opaque/helper calls: FUN_141523be0, WorldService::GetInstance
- Evidence: net:FUN_14153a820; user; shift +0
- Aliases: —

## SyncPetTamingPoint

- Direction: server->client receive
- KMS2 value: 0x5c
- GMS2 value: 0x5d
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnSyncPetTamingPoint` (src/ms2/client/ms2/scenestategame.cpp:4067; VA 0x14171a5f0)
- Layout status: partial
- Ordered fields: ReadInt32 , ReadInt32 , ReadInt32 
- Opaque/helper calls: FUN_140b107f0, FUN_140b10a10, WorldService::GetInstance
- Evidence: game:FUN_14171a5f0; user; +1: CPet id, int, int (taming point)
- Aliases: —

## SyncWorld

- Direction: server->client receive
- KMS2 value: 0x10f
- GMS2 value: 0x111
- Opcode status: confirmed
- Handler: `WorldService::SendSyncWorld` (src/ms2/client/ms2/worldservice_1.cpp:760; VA 0x141bca110)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: FUN_14070f820, FUN_140710590
- Evidence: multi:FUN_14174fcc0; int64 server time at login/character select; 7 x 8 B
- Aliases: —

## SyncValue

- Direction: server->client receive
- KMS2 value: 0x120
- GMS2 value: 0x122
- Opcode status: by-model
- Handler: `CSceneStateGame::FUN_14173ddf0` (src/ms2/client/ms2/scenestategame.cpp:5171; VA 0x14173ddf0)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: —
- Evidence: game:FUN_14173ddf0; user; shift +2
- Aliases: —

