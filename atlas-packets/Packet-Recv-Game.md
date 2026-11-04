# Recv Game opcode family

## GameToLogin

- Direction: server->client receive
- KMS2 value: 0xf
- GMS2 value: 0xf
- Opcode status: by-model
- Handler: `CNetworkService::FUN_14153bc00` (src/ms2/client/ms2/networkservice.cpp:930; VA 0x14153bc00)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt32  [branch/loop context], ReadInt16 , ReadInt32 , ReadInt32 
- Opaque/helper calls: FUN_14028bd10, FUN_140d73aa0, FUN_140d86260, MyPC::FUN_1415308d0, WorldService::GetInstance
- Evidence: net:FUN_14153bc00; user; shift +0
- Aliases: —

## GameToGame

- Direction: server->client receive
- KMS2 value: 0x10
- GMS2 value: 0x10
- Opcode status: by-model
- Handler: `CNetworkService::FUN_14153be30` (src/ms2/client/ms2/networkservice.cpp:944; VA 0x14153be30)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt32  [branch/loop context], ReadInt32 , ReadInt32 , ReadInt16 , ReadInt32 , ReadUInt8 
- Opaque/helper calls: FUN_14028bd10, FUN_140d73aa0, FUN_1417e25a0, MyPC::FUN_1415308d0, WorldService::GetInstance
- Evidence: net:FUN_14153be30; user; shift +0
- Aliases: —

## GameEvent

- Direction: server->client receive
- KMS2 value: 0xb2
- GMS2 value: 0xb4
- Opcode status: confirmed
- Handler: `GameEventManagerCli::Dispatch` (src/ms2/client/ms2/gameeventmanagercli.cpp:77; VA 0x140ceab50)
- Layout status: full
- Ordered fields: ReadUInt8 
- Opaque/helper calls: —
- Evidence: game:FUN_140ceab50; user; shift 2; modes 4/4; GameEventManagerCli
- Aliases: —

## GameEventUserValue

- Direction: server->client receive
- KMS2 value: 0xcb
- GMS2 value: 0xcd
- Opcode status: by-model
- Handler: `CSceneStateGame::FUN_141735410` (src/ms2/client/ms2/scenestategame.cpp:3908; VA 0x141735410)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: FUN_140930fe0
- Evidence: game:FUN_141735410; user; shift 2
- Aliases: —

