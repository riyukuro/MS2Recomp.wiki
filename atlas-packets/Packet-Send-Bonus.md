# Send Bonus opcode family

## BonusGame

- Direction: client->server send
- KMS2 value: 0x43
- GMS2 value: 0x44
- Opcode status: confirmed
- Handler: `UITalkManager::FUN_141b1eb90` (src/ms2/client/ms2/uitalkcinematic.cpp:1126; VA 0x141b1eb90)
- Layout status: partial
- Ordered fields: WriteUInt8 0, WriteUInt8 0
- Opaque/helper calls: CManufactureManager::GetManufactureDialog, CUserMaidManager::GetMaidDialog, FUN_1401fcd50, FUN_140710590, FUN_1407181d0, FUN_140c55b50, FUN_141081ff0, FUN_141296ab0, FUN_1412d9640, FUN_1412e3480, FUN_1413b1bc0, FUN_141847330, FUN_141924630, FUN_141924680, FUN_1419dc510, FUN_141b1f920, FUN_141b1fa20, FUN_141b212f0, FUN_141b21ae0, FUN_141b22040
- Evidence: CRouletteCinematicComponent,UIRouletteDialog,UITalkManager; send KMS 0x43 -> GMS 0x44 BonusGame (shift +1); senders UIRouletteDialog/CRouletteCinematicComponent
- Aliases: RouletteGame

