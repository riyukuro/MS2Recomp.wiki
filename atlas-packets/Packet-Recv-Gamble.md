# Recv Gamble opcode family

## Gamble

- Direction: server->client receive
- KMS2 value: 0x9c
- GMS2 value: 0x9e
- Opcode status: by-model
- Handler: `UITalkManager::FUN_141b1eb90` (src/ms2/client/ms2/uitalkcinematic.cpp:1121; VA 0x141b1eb90)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: CManufactureManager::GetManufactureDialog, CUserMaidManager::GetMaidDialog, FUN_1401fcd50, FUN_140710590, FUN_1407181d0, FUN_140c55b50, FUN_141081ff0, FUN_141296ab0, FUN_1412d9640, FUN_1412e3480, FUN_1413b1bc0, FUN_141847330, FUN_141924630, FUN_141924680, FUN_1419dc510, FUN_141b1f920, FUN_141b1fa20, FUN_141b212f0, FUN_141b21ae0, FUN_141b22040
- Evidence: no dispatcher case; user; shift +2
- Aliases: —

