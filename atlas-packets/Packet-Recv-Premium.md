# Recv Premium opcode family

## PremiumClub

- Direction: server->client receive
- KMS2 value: 0xeb
- GMS2 value: 0xed
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnPremiumClub` (src/ms2/client/ms2/scenestategame.cpp:8425; VA 0x141739f90)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt32  [branch/loop context], ReadInt64 
- Opaque/helper calls: FUN_140fb87d0, FUN_141662d60, FUN_141999f60, FUN_1419f37f0, FUN_141a60f00, WorldService::GetInstance
- Evidence: game:FUN_141739f90; user; shift 2; UIVIPDialog
- Aliases: —

