# Recv Time opcode family

## TimeScale

- Direction: server->client receive
- KMS2 value: 0xf3
- GMS2 value: 0xf5
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnTimeScale` (src/ms2/client/ms2/scenestategame.cpp:8463; VA 0x14173a5e0)
- Layout status: partial
- Ordered fields: ReadBool , ReadFloat , ReadFloat , ReadFloat , ReadUInt8 
- Opaque/helper calls: WorldService::GetInstance
- Evidence: game:FUN_14173a5e0; user; shift 2; layout 5
- Aliases: —

