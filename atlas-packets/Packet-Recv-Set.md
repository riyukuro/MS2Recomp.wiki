# Recv Set opcode family

## SetCraftMode

- Direction: server->client receive
- KMS2 value: 0x68
- GMS2 value: 0x6a
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnSetCraftMode` (src/ms2/client/ms2/scenestategame.cpp:7825; VA 0x141723410)
- Layout status: partial
- Ordered fields: ReadInt32 , ReadUInt8 , ReadInt32 
- Opaque/helper calls: FUN_1409613d0, WorldService::GetInstance
- Evidence: game:FUN_141723410; user; shift 2; layout 2
- Aliases: SetBuildMode

## SetPcBang

- Direction: server->client receive
- KMS2 value: 0xb5
- GMS2 value: 0xb7
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnSetPcbang` (src/ms2/client/ms2/scenestategame.cpp:7950; VA 0x141733f50)
- Layout status: partial
- Ordered fields: ReadInt32 , ReadUInt8 
- Opaque/helper calls: FUN_140939a10, FUN_1409613d0, FUN_141658ed0, FUN_141999f60, WorldService::GetInstance
- Evidence: game:FUN_141733f50; user; shift 2; layout 2
- Aliases: SetPCCafe,SetPcbang

