# Send Badge opcode family

## BadgeEquip

- Direction: client->server send
- KMS2 value: 0x47
- GMS2 value: 0x48
- Opcode status: confirmed
- Handler: `FUN_141271960` (src/ms2/client/ms2/gemslot_2.cpp:441; VA 0x141271960)
- Layout status: partial
- Ordered fields: WriteUInt8 0
- Opaque/helper calls: FUN_1401fd190, FUN_140527840, FUN_140527930, FUN_140710590, FUN_140d73bc0, FUN_140d73c60, FUN_140d73d20, FUN_1411a5110, FUN_141a01600, FUN_141a01ee0, WorldService::GetInstance
- Evidence: FUN_141271960,FUN_141271f90,UIGemSettingDialog; send KMS 0x47 -> GMS 0x48 BadgeEquip (shift +1); senders UIGemSettingDialog
- Aliases: RequestGemEquipment

