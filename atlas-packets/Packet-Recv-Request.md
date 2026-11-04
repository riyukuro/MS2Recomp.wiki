# Recv Request opcode family

## RequestVersion

- Direction: server->client receive
- KMS2 value: 0x1
- GMS2 value: 0x1
- Opcode status: by-model
- Handler: `CNetworkService::FUN_14153ad10` (src/ms2/client/ms2/networkservice.cpp:837; VA 0x14153ad10)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: FUN_140166410, FUN_1401f8f10, FUN_1406516b0, FUN_140710590, FUN_1407a4420, FUN_140d73bc0, FUN_140d86260, FUN_141541bc0, FUN_141543190
- Evidence: net:FUN_14153ad10; user; shift +0
- Aliases: —

## RequestKey

- Direction: server->client receive
- KMS2 value: 0x4
- GMS2 value: 0x4
- Opcode status: by-model
- Handler: `CNetworkService::FUN_14153b010` (src/ms2/client/ms2/networkservice.cpp:861; VA 0x14153b010)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: FUN_1401f9d20, FUN_14067c080, FUN_140710590, FUN_140e800e0, FUN_1412672d0
- Evidence: net:FUN_14153b010; user; shift +0
- Aliases: —

## RequestLogin

- Direction: server->client receive
- KMS2 value: 0x9
- GMS2 value: 0x9
- Opcode status: by-model
- Handler: `CSceneStateGame::OnRequestLogin` (src/ms2/client/ms2/scenestategame.cpp:2061; VA 0x14170dc90)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: FUN_1401f9d20, FUN_14067c080, FUN_140710590
- Evidence: game:FUN_14170dc90; user; shift +0
- Aliases: —

## RequestHeartbeat

- Direction: server->client receive
- KMS2 value: 0x12
- GMS2 value: 0x12
- Opcode status: by-model
- Handler: `CNetworkService::OnHeartbeatRequest` (src/ms2/client/ms2/networkservice.cpp:751; VA 0x14153a2e0)
- Layout status: partial
- Ordered fields: ReadInt32 
- Opaque/helper calls: FUN_1401fa640, FUN_140710590
- Evidence: net:FUN_14153a2e0; user; shift +0
- Aliases: RequestHeartBeat

## RequestClientTickSync

- Direction: server->client receive
- KMS2 value: 0x13
- GMS2 value: 0x13
- Opcode status: by-model
- Handler: `CNetworkService::FUN_14153a780` (src/ms2/client/ms2/networkservice.cpp:794; VA 0x14153a780)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: FUN_1401fa580, FUN_140710590, FUN_1407a4dc0
- Evidence: net:FUN_14153a780; user; shift +0
- Aliases: —

## RequestFieldEnter

- Direction: server->client receive
- KMS2 value: 0x16
- GMS2 value: 0x16
- Opcode status: by-model
- Handler: `CSceneStateGame::FUN_14170f930` (src/ms2/client/ms2/scenestategame.cpp:2342; VA 0x14170f930)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt32  [branch/loop context], ReadUInt8 , ReadUInt8 , ReadInt32 , ReadInt32 , ReadInt32 
- Opaque/helper calls: CUserMail::FUN_1408e57f0, FUN_140930ba0, FUN_1409331e0, FUN_140d73aa0, FUN_141adc400, Unk_AkoCutscene::GetInstance, WorldService::GetInstance
- Evidence: game:FUN_14170f930; user; shift 0
- Aliases: —

## RequestSystemInfo

- Direction: server->client receive
- KMS2 value: 0x125
- GMS2 value: 0x127
- Opcode status: by-model
- Handler: `CNetworkService::OnSystemInfoRequest` (src/ms2/client/ms2/networkservice.cpp:1221; VA 0x14153fa20)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: FUN_140710590
- Evidence: net:FUN_14153fa20; user; shift 2
- Aliases: UnknownLogin

