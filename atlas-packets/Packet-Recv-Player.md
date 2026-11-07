# Recv Player opcode family

## PlayerKillNotice

- Direction: server->client receive
- KMS2 value: 0xa3
- GMS2 value: 0xa5
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnPlayerKillNotice` (src/ms2/client/ms2/scenestategame.cpp:4344; VA 0x141733850)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadUnicodeString  [branch/loop context], ReadUnicodeString 
- Opaque/helper calls: FUN_140939a10, FUN_141024e60, FUN_1412751f0, FUN_141276180, FUN_141342880, FUN_141adc940
- Evidence: game:FUN_141733850; user; shift 2; UIPvPKillLogDialog
- Aliases: —

## PlayerHost

- Direction: server->client receive
- KMS2 value: 0x105
- GMS2 value: 0x107
- Opcode status: by-model
- Handler: `CSceneStateGame::FUN_14173b5a0` (src/ms2/client/ms2/scenestategame.cpp:5086; VA 0x14173b5a0)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt32  [branch/loop context], ReadInt32 , ReadInt32 , ReadInt32 , ReadInt32 , ReadUnicodeString , ReadBool  [branch/loop context], ReadInt32  [branch/loop context], ReadInt32 , ReadInt32 , ReadUnicodeString , ReadUnicodeString , ReadUnicodeString  [branch/loop context], ReadInt32 , ReadInt32  [branch/loop context], ReadInt32 , ReadInt32  [branch/loop context], ReadInt32 
- Opaque/helper calls: FUN_14028dfa0, FUN_140d2ef00, FUN_1412751b0, FUN_141811980
- Evidence: game:FUN_14173b5a0; user; shift 2
- Aliases: AdBalloon

