# Recv Play opcode family

## PlayNpcSound

- Direction: server->client receive
- KMS2 value: 0x95
- GMS2 value: 0x97
- Opcode status: by-model
- Handler: `CSceneStateGame::OnPlayNpcSound` (src/ms2/client/ms2/scenestategame.cpp:7308; VA 0x141731350)
- Layout status: partial
- Ordered fields: ReadInt32 
- Opaque/helper calls: FUN_1411a4f40, WorldService::GetInstance
- Evidence: game:FUN_141731350; user; shift 2
- Aliases: PlayNPCSound

## PlaySystemSound

- Direction: server->client receive
- KMS2 value: 0xc3
- GMS2 value: 0xc5
- Opcode status: by-model
- Handler: `CSceneStateGame::OnPlaySystemSound` (src/ms2/client/ms2/scenestategame.cpp:4395; VA 0x141734bc0)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: FUN_141276180
- Evidence: game:FUN_141734bc0; user; shift 2
- Aliases: —

## PlayInstrument

- Direction: server->client receive
- KMS2 value: 0xc7
- GMS2 value: 0xc9
- Opcode status: by-model
- Handler: `CSceneStateGame::FUN_1417353b0` (src/ms2/client/ms2/scenestategame.cpp:3857; VA 0x1417353b0)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: FUN_140c8dac0
- Evidence: game:FUN_1417353b0; user; shift 2
- Aliases: —

## PlayArcade

- Direction: server->client receive
- KMS2 value: 0xd8
- GMS2 value: 0xda
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnPlayArcade` (src/ms2/client/ms2/scenestategame.cpp:8214; VA 0x141734e00)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt32  [branch/loop context], ReadInt32  [branch/loop context], ReadUInt8  [branch/loop context], ReadBool  [branch/loop context]
- Opaque/helper calls: FUN_140931900, FUN_140ba7fe0, FUN_140ef51e0, FUN_140ef7d30, FUN_140f34ab0, FUN_140f34cb0, FUN_140f35660, FUN_140f356a0, FUN_140f48dc0, FUN_140f9d8a0, FUN_141924680, FUN_1419929f0, FUN_141add0b0, FUN_141add1b0, WorldService::GetInstance
- Evidence: game:FUN_141734e00; user; shift 2; UIArcadeMainDialog
- Aliases: —

