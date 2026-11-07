# Recv Append opcode family

## AppendMessageCommon

- Direction: server->client receive
- KMS2 value: 0x8e
- GMS2 value: 0x90
- Opcode status: by-model
- Handler: unmapped
- Layout status: none
- Ordered fields: —
- Opaque/helper calls: —
- Evidence: no dispatcher case; user; shift +2
- Aliases: —

## AppendMessageString

- Direction: server->client receive
- KMS2 value: 0x8f
- GMS2 value: 0x91
- Opcode status: by-model
- Handler: unmapped
- Layout status: none
- Ordered fields: —
- Opaque/helper calls: —
- Evidence: no dispatcher case; user; shift +2
- Aliases: —

## AppendMessageKillBoss

- Direction: server->client receive
- KMS2 value: 0x90
- GMS2 value: 0x92
- Opcode status: by-model
- Handler: `UIMessengerBrowser::FUN_141a22ee0` (src/ms2/client/ms2/uimessenger.cpp:2984; VA 0x141a22ee0)
- Layout status: partial
- Ordered fields: ReadUnicodeString , ReadInt32 
- Opaque/helper calls: FUN_1401aa6a0, FUN_141a247c0
- Evidence: no dispatcher case; user; shift +2
- Aliases: —

## AppendClientLog

- Direction: server->client receive
- KMS2 value: 0x91
- GMS2 value: 0x93
- Opcode status: by-model
- Handler: `CSceneStateGame::OnAppendClientLog` (src/ms2/client/ms2/scenestategame.cpp:6817; VA 0x14173def0)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt32 , ReadUnicodeString 
- Opaque/helper calls: Unk_AdditionalLog
- Evidence: game:FUN_14173def0; user; shift 2
- Aliases: —

## AppendMessageAssistBonus

- Direction: server->client receive
- KMS2 value: 0x92
- GMS2 value: 0x94
- Opcode status: by-model
- Handler: `UIMessengerBrowser::FUN_141a22fc0` (src/ms2/client/ms2/uimessenger.cpp:2994; VA 0x141a22fc0)
- Layout status: partial
- Ordered fields: ReadInt32 
- Opaque/helper calls: FUN_1401aa6a0, FUN_141a247c0
- Evidence: no dispatcher case; user; shift +2
- Aliases: —

