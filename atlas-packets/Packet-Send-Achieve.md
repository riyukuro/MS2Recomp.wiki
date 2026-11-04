# Send Achieve opcode family

## Achieve

- Direction: client->server send
- KMS2 value: 0x46
- GMS2 value: 0x47
- Opcode status: confirmed
- Handler: `UIAchieveDialog::vfunc_28` (src/ms2/client/ms2/uiachievedialog.cpp:226; VA 0x1418a7640)
- Layout status: partial
- Ordered fields: WriteUInt8 3, WriteInt32 nId, WriteUInt8 5, WriteInt32 nId, WriteUInt8 0, WriteUInt8 5, WriteInt32 nId, WriteUInt8 1, WriteUInt8 5, WriteInt32 nId, WriteUInt8 2, WriteUInt8 5, WriteInt32 nId, WriteUInt8 3, WriteUInt8 4, WriteUInt8 bBookmark
- Opaque/helper calls: CAchieveData::ParseRewardType, FUN_14025a680, FUN_1406c7600, FUN_140710590, FUN_140d2cca0, FUN_141275260, FUN_141276180, FUN_1418a8ff0, FUN_1418a9800, FUN_1418aa9b0, FUN_1418acd10, FUN_1422b8f40, UIDialog::vfunc_28, WorldService::GetInstance
- Evidence: UIAchieveDialog; send KMS 0x46 -> GMS 0x47 Achieve (shift +1); senders UIAchieveDialog
- Aliases: Trophy

