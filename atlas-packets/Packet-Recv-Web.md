# Recv Web opcode family

## WebOpen

- Direction: server->client receive
- KMS2 value: 0x9b
- GMS2 value: 0x9d
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnWebOpen` (src/ms2/client/ms2/scenestategame.cpp:3749; VA 0x141733140)
- Layout status: partial
- Ordered fields: ReadUInt8 
- Opaque/helper calls: FUN_14015eb90, FUN_140166410, FUN_140c43790, FUN_140e2e030, FUN_14135ec00, FUN_141b794e0, WorldService::GetInstance
- Evidence: game:FUN_141733140; user; shift 2; Open URL in ... strings
- Aliases: —

