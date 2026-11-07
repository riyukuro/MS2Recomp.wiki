# Recv Achieve opcode family

## Achieve

- Direction: server->client receive
- KMS2 value: 0x5e
- GMS2 value: 0x5f
- Opcode status: confirmed
- Handler: `CAchieveManager::OnPacket` (src/ms2/client/ms2/achievemanager.cpp:499; VA 0x140936a50)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt32  [branch/loop context], ReadInt32 , ReadInt32 , ReadInt32  [branch/loop context]
- Opaque/helper calls: FUN_140931900, FUN_140938b90, FUN_140938c30, FUN_141937ea0, FUN_1419f0bb0, FUN_141a5a560
- Evidence: net:FUN_140936a50; user; shift 1; CAchieveManager
- Aliases: Trophy

