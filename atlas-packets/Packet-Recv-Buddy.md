# Recv Buddy opcode family

## Buddy

- Direction: server->client receive
- KMS2 value: 0x61
- GMS2 value: 0x63
- Opcode status: by-model
- Handler: `CSceneStateGame::OnBuddy` (src/ms2/client/ms2/scenestategame.cpp:3699; VA 0x141721c50)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: FUN_140ae2e90
- Evidence: game:FUN_141721c50; user; shift +2
- Aliases: —

## BuddyEmote

- Direction: server->client receive
- KMS2 value: 0x10d
- GMS2 value: 0x10f
- Opcode status: confirmed
- Handler: `CNetworkService::FUN_14153e280` (src/ms2/client/ms2/networkservice.cpp:1096; VA 0x14153e280)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt32  [branch/loop context], ReadInt64 , ReadUnicodeString , ReadInt64  [branch/loop context], ReadUInt8  [branch/loop context], ReadInt32  [branch/loop context], ReadInt64 , ReadInt32  [branch/loop context], ReadInt64 , ReadInt32  [branch/loop context], ReadInt64 , ReadInt64 , ReadInt32 , ReadInt32  [branch/loop context], ReadInt64 
- Opaque/helper calls: CUserMail::FUN_1408e57f0, FUN_14025a620, FUN_140710590, FUN_140ae51b0, FUN_140b76940, FUN_140b83ec0, FUN_140b84010, FUN_140d73c60, FUN_140d73d20, FUN_14123c580, FUN_1412751f0, FUN_141275260, FUN_141656a80, FUN_14166cc40, FUN_14166cc80, FUN_14166ccb0, FUN_141a02460, FUN_141a02480, FUN_141a024a0, WorldService::GetInstance
- Evidence: net:FUN_14153e280; user; +2: modes 0..6, couple emotion / buddy manager
- Aliases: —

## BuddyBadge

- Direction: server->client receive
- KMS2 value: 0x10e
- GMS2 value: 0x110
- Opcode status: confirmed
- Handler: `CNetworkService::FUN_14153f6c0` (src/ms2/client/ms2/networkservice.cpp:1187; VA 0x14153f6c0)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt64 , ReadInt64  [branch/loop context], ReadUnicodeString 
- Opaque/helper calls: FUN_14165f460, FUN_141663620, FUN_141663680, WorldService::GetInstance
- Evidence: net:FUN_14153f6c0; user; +2: byte kind + long charId (BuddyBadge layout)
- Aliases: —

