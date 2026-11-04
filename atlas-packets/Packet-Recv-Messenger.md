# Recv Messenger opcode family

## MessengerBrowser

- Direction: server->client receive
- KMS2 value: 0x1e
- GMS2 value: 0x1e
- Opcode status: by-model
- Handler: unmapped
- Layout status: none
- Ordered fields: —
- Opaque/helper calls: —
- Evidence: no dispatcher case; user; shift +0
- Aliases: UserChatItemLink

## MessengerBrowserStamp

- Direction: server->client receive
- KMS2 value: 0x12c
- GMS2 value: 0x12e
- Opcode status: by-model
- Handler: `CSceneStateGame::OnMessengerBrowserStamp` (src/ms2/client/ms2/scenestategame.cpp:6848; VA 0x14173f0c0)
- Layout status: partial
- Ordered fields: ReadInt32 , ReadInt16 
- Opaque/helper calls: FUN_140a3ab70, FUN_141a26560, FUN_141a265d0, FUN_141a26600
- Evidence: game:FUN_14173f0c0; user; shift 2
- Aliases: —

