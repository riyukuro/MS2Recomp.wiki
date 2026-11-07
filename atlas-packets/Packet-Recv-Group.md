# Recv Group opcode family

## GroupChat

- Direction: server->client receive
- KMS2 value: 0x8b
- GMS2 value: 0x8d
- Opcode status: confirmed
- Handler: `CGroupChatManager::OnGroupChat` (src/ms2/client/ms2/groupchatmanager.cpp:577; VA 0x14137f2f0)
- Layout status: partial
- Ordered fields: ReadUInt8 
- Opaque/helper calls: FUN_14137f590, FUN_14137f640, FUN_14137f790, FUN_14137f9d0, FUN_14137fc20, FUN_14137fe40, FUN_14137ffc0, FUN_141380140, FUN_141380320, FUN_141380560, FUN_141380900
- Evidence: net:FUN_14137f2f0; user; shift 2; modes 13/13; CGroupChatManager
- Aliases: —

