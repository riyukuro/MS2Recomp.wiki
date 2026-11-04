# Recv Maid opcode family

## MaidCraftItem

- Direction: server->client receive
- KMS2 value: 0xa9
- GMS2 value: 0xab
- Opcode status: by-model
- Handler: `CManufactureManager::SendRequest4` (src/ms2/client/ms2/manufacturemanager.cpp:299; VA 0x140d509b0)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: FUN_1401c0d90, FUN_1401cd040, FUN_14053cbc0, FUN_14053f870, FUN_1406855c0, FUN_140710590, FUN_140a5f180, FUN_140a5f780, FUN_1410d2fb0, WorldService::GetInstance
- Evidence: net:FUN_140d500b0; user; shift +2
- Aliases: Manufacturer

