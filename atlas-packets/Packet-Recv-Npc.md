# Recv Npc opcode family

## NpcMonologue

- Direction: server->client receive
- KMS2 value: 0x4a
- GMS2 value: 0x4b
- Opcode status: by-model
- Handler: unmapped
- Layout status: none
- Ordered fields: —
- Opaque/helper calls: —
- Evidence: no dispatcher case; user; shift +1
- Aliases: —

## NpcTalk

- Direction: server->client receive
- KMS2 value: 0x4b
- GMS2 value: 0x4c
- Opcode status: by-model
- Handler: `CSceneStateGame::FUN_141719a30` (src/ms2/client/ms2/scenestategame.cpp:3652; VA 0x141719a30)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: Unk_AkoCutscene::GetInstance
- Evidence: game:FUN_141719a30; user; shift 1
- Aliases: —

## NpcControl

- Direction: server->client receive
- KMS2 value: 0x58
- GMS2 value: 0x59
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnNpcControl` (src/ms2/client/ms2/scenestategame.cpp:3621; VA 0x141719840)
- Layout status: partial
- Ordered fields: ReadInt16 , ReadInt16 , ReadInt32 
- Opaque/helper calls: CByteBuffer::ReadInt32, FUN_140204eb0, FUN_140518490, FUN_140715230, FUN_1410918e0, WorldService::GetInstance
- Evidence: game:FUN_141719840; user; +1: ushort count + per-npc ushort-sized buffer
- Aliases: —

## NpcRide

- Direction: server->client receive
- KMS2 value: 0xe7
- GMS2 value: 0xe9
- Opcode status: by-model
- Handler: `CSceneStateGame::OnNpcRide` (src/ms2/client/ms2/scenestategame.cpp:4877; VA 0x141738ad0)
- Layout status: partial
- Ordered fields: ReadInt32 
- Opaque/helper calls: FUN_141092c50, WorldService::GetInstance
- Evidence: game:FUN_141738ad0; user; user only (GMS 0xe9 unnamed in Maple2); exe: int npcId -> npc packet handler
- Aliases: —

## NpcNotice

- Direction: server->client receive
- KMS2 value: 0xe8
- GMS2 value: 0xea
- Opcode status: by-model
- Handler: `CSceneStateGame::FUN_141738430` (src/ms2/client/ms2/scenestategame.cpp:9151; VA 0x141738430)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadUnicodeString , ReadInt32 , ReadInt32  [branch/loop context], ReadInt32  [branch/loop context], ReadUInt8  [branch/loop context], ReadInt32 , ReadString , ReadString , ReadString , ReadString , ReadUnicodeString 
- Opaque/helper calls: FUN_140e879a0, FUN_141094f90, FUN_1410951d0, FUN_1412751b0, FUN_141275360, FUN_141747b40, WorldService::GetInstance
- Evidence: game:FUN_141738430; user; shift 2
- Aliases: —

