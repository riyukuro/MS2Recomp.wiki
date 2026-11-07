# Recv Shadow opcode family

## ShadowBuff

- Direction: server->client receive
- KMS2 value: 0xe0
- GMS2 value: 0xe2
- Opcode status: by-model
- Handler: unmapped
- Layout status: none
- Ordered fields: —
- Opaque/helper calls: —
- Evidence: no dispatcher case; user; shift +2
- Aliases: —

## ShadowExpedition

- Direction: server->client receive
- KMS2 value: 0xe1
- GMS2 value: 0xe3
- Opcode status: by-model
- Handler: `FieldGameScoreBoardCli::FUN_140f9c300` (src/ms2/client/ms2/uishadowexpeditionbossbar.cpp:89; VA 0x140f9c300)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: FUN_140f9c3a0, FUN_140f9c520, FUN_140f9c5b0
- Evidence: no dispatcher case; user; shift +2
- Aliases: —

