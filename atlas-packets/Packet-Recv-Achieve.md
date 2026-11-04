# Recv Achieve opcode family

## Achieve

- Direction: server->client receive
- KMS2 value: 0x5e
- GMS2 value: 0x5f
- Opcode status: confirmed
- Handler: `UIAchieveDialog::vfunc_28` (src/ms2/client/ms2/uiachievedialog.cpp:226; VA 0x1418a7640)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: CAchieveData::ParseRewardType, FUN_14025a680, FUN_1406c7600, FUN_140710590, FUN_140d2cca0, FUN_141275260, FUN_141276180, FUN_1418a8ff0, FUN_1418a9800, FUN_1418aa9b0, FUN_1418acd10, FUN_1422b8f40, UIDialog::vfunc_28, WorldService::GetInstance
- Evidence: net:FUN_140936a50; user; shift 1; CAchieveManager
- Aliases: Trophy

