# Recv My opcode family

## MyInfo

- Direction: server->client receive
- KMS2 value: 0xae
- GMS2 value: 0xb0
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnMyInfo` (src/ms2/client/ms2/scenestategame.cpp:4201; VA 0x14171b380)
- Layout status: partial
- Ordered fields: ReadInt32 , ReadUnicodeString , ReadInt32  [branch/loop context], ReadUnicodeString 
- Opaque/helper calls: FUN_140938c30, FUN_1409613d0, FUN_140d73aa0, FUN_141661330, WorldService::GetInstance
- Evidence: game:FUN_14171b380; user; shift 2; layout 4
- Aliases: —

