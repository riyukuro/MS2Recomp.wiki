# Recv Birthday opcode family

## BirthdayCard

- Direction: server->client receive
- KMS2 value: 0x111
- GMS2 value: 0x113
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnBirthdayCard` (src/ms2/client/ms2/scenestategame.cpp:6681; VA 0x14173c7a0)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt32  [branch/loop context], ReadInt64 
- Opaque/helper calls: FUN_141660000, WorldService::GetInstance
- Evidence: game:FUN_14173c7a0; user; +2: mode 1 int id + long value
- Aliases: Birthday

