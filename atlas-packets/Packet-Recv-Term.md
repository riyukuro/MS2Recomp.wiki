# Recv Term opcode family

## TermTag

- Direction: server->client receive
- KMS2 value: 0x137
- GMS2 value: 0x139
- Opcode status: confirmed
- Handler: `TermTagManagerCli::OnPacket` (src/ms2/unnamed/unit_140ad5f00_termtagmanagercli.cpp:16; VA 0x140ad5f00)
- Layout status: full
- Ordered fields: ReadUInt8 
- Opaque/helper calls: —
- Evidence: game:FUN_140ad5f00; handler modes 0/1/2 load/start/end term tags
- Aliases: —

