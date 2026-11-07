# Recv Tombstone opcode family

## Tombstone

- Direction: server->client receive
- KMS2 value: 0x5d
- GMS2 value: 0x5e
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnTombstone` (src/ms2/client/ms2/scenestategame.cpp:9643; VA 0x1417215a0)
- Layout status: partial
- Ordered fields: ReadInt32 , ReadUInt8 , ReadUInt8 , ReadInt32 , ReadBool 
- Opaque/helper calls: FUN_140b10320, FUN_1411a5110, FUN_14165d300, FUN_141676a10, NiMatrix3::NiMatrix3, NiTransform::NiTransform, WorldService::GetInstance
- Evidence: game:FUN_1417215a0; user; +1: tombstone
- Aliases: —

