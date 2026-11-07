# Recv Debug opcode family

## DebugMode

- Direction: server->client receive
- KMS2 value: 0x87
- GMS2 value: 0x89
- Opcode status: by-model
- Handler: `UIDebugGuideDialog::OnPacket` (src/ms2/client/ms2/uidebugguidedialog.cpp:296; VA 0x141287c80)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadUnicodeString  [branch/loop context], ReadInt32 , ReadUnicodeString , ReadUnicodeString 
- Opaque/helper calls: FUN_1412751b0
- Evidence: no dispatcher case; user; shift +2
- Aliases: —

## DebugState

- Direction: server->client receive
- KMS2 value: 0xd9
- GMS2 value: 0xdb
- Opcode status: by-model
- Handler: `CMyCharacter::OnTitlesPacket` (src/ms2/client/ms2/notifydebugstate.cpp:153; VA 0x140d9f200)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: FUN_140939a10
- Evidence: no dispatcher case; user; shift +2
- Aliases: —

