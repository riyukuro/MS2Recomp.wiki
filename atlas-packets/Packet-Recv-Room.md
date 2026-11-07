# Recv Room opcode family

## RoomDungeon

- Direction: server->client receive
- KMS2 value: 0x1a
- GMS2 value: 0x1a
- Opcode status: by-model
- Handler: `CSceneStateGame::OnRoomDungeon` (src/ms2/client/ms2/scenestategame.cpp:4531; VA 0x141737360)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: FUN_140931510
- Evidence: game:FUN_141737360; user; shift 0
- Aliases: DungeonRoom

## RoomTimer

- Direction: server->client receive
- KMS2 value: 0x50
- GMS2 value: 0x51
- Opcode status: by-model
- Handler: `FUN_140ee0d10` (virtual / not in recovered source)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: —
- Evidence: game:FUN_140ee0d10; user; shift +1
- Aliases: Room

## RoomStageDungeon

- Direction: server->client receive
- KMS2 value: 0xff
- GMS2 value: 0x101
- Opcode status: by-model
- Handler: `CNetworkService::FUN_14153e180` (src/ms2/client/ms2/networkservice.cpp:1082; VA 0x14153e180)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt32  [branch/loop context], ReadUInt8 , ReadBool 
- Opaque/helper calls: FUN_140931510
- Evidence: net:FUN_14153e180; user; shift 2
- Aliases: —

