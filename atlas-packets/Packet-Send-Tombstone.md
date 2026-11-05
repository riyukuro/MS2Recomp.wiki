# Send Tombstone opcode family

## Tombstone

- Direction: client->server send
- KMS2 value: 0x2a
- GMS2 value: 0x2a
- Opcode status: by-model
- Handler: `WorldService::FUN_141bc3560` (src/ms2/client/ms2/worldservice_1.cpp:9170; VA 0x141bc3560)
- Layout status: partial
- Ordered fields: WriteInt32 nHitter
- Opaque/helper calls: CBaseCollision::Intersect, FUN_1401cd040, FUN_1401d3200, FUN_1401fddd0, FUN_1401fe0d0, FUN_140527840, FUN_140710590, FUN_1408b72a0, FUN_140addea0, FUN_140addf10, FUN_140ade030, FUN_140adf310, FUN_140ded420, FUN_1410b8be0, FUN_1411a5580, FUN_1411cba60, FUN_1411cd550, FUN_14123c580, FUN_14165ca50, FUN_1417591b0, FUN_1417f5940, FUN_141bd0cc0, FUN_141bf7c50, FUN_141bfebb0, FUN_141bfebd0, FUN_141bfed20, FUN_141bff1b0, FUN_141bff1f0, FUN_141bfff50
- Evidence: WorldService; shift +0
- Aliases: —

