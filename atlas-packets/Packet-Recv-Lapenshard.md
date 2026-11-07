# Recv Lapenshard opcode family

## Lapenshard

- Direction: server->client receive
- KMS2 value: 0x11b
- GMS2 value: 0x11d
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnLapenshard` (src/ms2/client/ms2/scenestategame.cpp:8742; VA 0x14173d2e0)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt32 , ReadInt32 , ReadInt32 
- Opaque/helper calls: FUN_14152fa20, FUN_1419f37f0, WorldService::GetInstance
- Evidence: game:FUN_14173d2e0; user; shift 2; Unk_LapenEquipped
- Aliases: ItemLapenshard

