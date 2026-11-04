# Recv Microgame opcode family

## Microgame

- Direction: server->client receive
- KMS2 value: 0x114
- GMS2 value: 0x116
- Opcode status: confirmed
- Handler: `FUN_140b73d60` (src/ms2/client/ms2/microgamemanagercli.cpp:135; VA 0x140b73d60)
- Layout status: partial
- Ordered fields: ReadInt64  [branch/loop context], ReadInt64  [branch/loop context], ReadInt64  [branch/loop context], ReadInt64  [branch/loop context], ReadInt64  [branch/loop context], ReadInt64  [branch/loop context], ReadUInt8 , ReadUInt8  [branch/loop context], ReadUInt8 , ReadUInt8 , ReadInt32 , ReadInt32 , ReadInt16 
- Opaque/helper calls: CUserMail::FUN_1408e57f0, FUN_14025a620, FUN_140710590, FUN_140938cd0, FUN_140ae51b0, FUN_140b768a0, FUN_140b76940, FUN_140b76a70, FUN_140b7f3b0, FUN_140b872c0, FUN_140b87310, FUN_140b887d0, FUN_140d73c60, FUN_140d73d20, FUN_140d73f20, FUN_14123c580, FUN_1412751f0, FUN_141275260, FUN_14151f200, FUN_14151f820, FUN_141656a80, FUN_14166cc80, FUN_14166ccb0, FUN_141a02460, FUN_141a024a0, FUN_141abf6e0, WorldService::GetInstance
- Evidence: net:FUN_140b73cc0; user; shift 2; microgamemanagercli
- Aliases: RockPaperScissors

