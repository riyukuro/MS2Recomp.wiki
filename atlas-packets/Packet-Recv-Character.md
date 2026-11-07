# Recv Character opcode family

## CharacterList

- Direction: server->client receive
- KMS2 value: 0xc
- GMS2 value: 0xc
- Opcode status: by-model
- Handler: `CSceneStateGame::OnCharacterList` (src/ms2/client/ms2/scenestategame.cpp:6508; VA 0x141731b20)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt32  [branch/loop context]
- Opaque/helper calls: FUN_140714f90, FUN_140d73bc0, FUN_1417e25a0
- Evidence: game:FUN_141731b20; user; shift +0
- Aliases: CharList

## CharacterCreate

- Direction: server->client receive
- KMS2 value: 0x46
- GMS2 value: 0x47
- Opcode status: by-model
- Handler: `UICharacterCreateDialog::vfunc_79` (src/ms2/client/ms2/uicameraeditdialog.cpp:1437; VA 0x1418e2f90)
- Layout status: partial
- Ordered fields: ReadUInt8  [branch/loop context]
- Opaque/helper calls: FUN_14070fe80, FUN_1418e3980, UIDialog::vfunc_79
- Evidence: no dispatcher case; user; shift +1
- Aliases: CharCreate

## CharacterInfo

- Direction: server->client receive
- KMS2 value: 0x78
- GMS2 value: 0x7a
- Opcode status: by-model
- Handler: `UIPCInfoDialog::vfunc_79` (src/ms2/client/ms2/uipcinfodialog.cpp:505; VA 0x14132d630)
- Layout status: partial
- Ordered fields: ReadInt64 , ReadUInt8 
- Opaque/helper calls: FUN_14070fe80, FUN_140d73bc0, FUN_14132c330, FUN_1422dc430, UIDialog::vfunc_79
- Evidence: no dispatcher case; user; shift +2
- Aliases: CharInfo

## CharacterAbility

- Direction: server->client receive
- KMS2 value: 0xdf
- GMS2 value: 0xe1
- Opcode status: confirmed
- Handler: `CCharacterAbilityManager::OnCharacterAbility` (src/ms2/client/ms2/uicharacterabilitydialog.cpp:206; VA 0x140f29ad0)
- Layout status: partial
- Ordered fields: ReadUInt8 
- Opaque/helper calls: FUN_140f29b70, FUN_140f29cc0, FUN_140f29de0
- Evidence: net:FUN_140f29ad0; user; shift 2; CCharacterAbilityManager
- Aliases: CharAbility

