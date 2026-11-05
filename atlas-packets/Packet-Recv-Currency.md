# Recv Currency opcode family

## CurrencyToken

- Direction: server->client receive
- KMS2 value: 0x3b
- GMS2 value: 0x3c
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnCurrencyToken` (src/ms2/client/ms2/scenestategame.cpp:7092; VA 0x14171bd90)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt64 , ReadInt64 , ReadInt32 , ReadInt64 
- Opaque/helper calls: FUN_1403bb010, FUN_140939a10, FUN_141361460, FUN_141811980, Unk_SSGFormatMsg
- Evidence: game:FUN_14171bd90; user; shift 1; modes 9/9
- Aliases: MesoToken

