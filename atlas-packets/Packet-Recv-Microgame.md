# Recv Microgame opcode family

## Microgame

- Direction: server->client receive
- KMS2 value: 0x114
- GMS2 value: 0x116
- Opcode status: confirmed
- Handler: `FUN_140b73cc0` (src/ms2/client/ms2/microgamemanagercli.cpp:122; VA 0x140b73cc0)
- Layout status: partial
- Ordered fields: ReadInt16 
- Opaque/helper calls: FUN_140b73d60, FUN_140b751b0
- Evidence: net:FUN_140b73cc0; user; shift 2; microgamemanagercli
- Aliases: RockPaperScissors

