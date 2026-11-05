# Recv Group opcode family

## GroupChat

- Direction: server->client receive
- KMS2 value: 0x8b
- GMS2 value: 0x8d
- Opcode status: confirmed
- Handler: `CGroupChatManager::Create` (src/ms2/client/ms2/groupchatmanager.cpp:485; VA 0x14137e8a0)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: FUN_140710590, FUN_140d73d20
- Evidence: net:FUN_14137f2f0; user; shift 2; modes 13/13; CGroupChatManager
- Aliases: —

