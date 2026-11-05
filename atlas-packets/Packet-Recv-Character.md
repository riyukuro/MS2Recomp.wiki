# Recv Character opcode family

## CharacterList

- Direction: server->client receive
- KMS2 value: 0xc
- GMS2 value: 0xc
- Opcode status: by-model
- Handler: `CSceneStateGame::OnCharacterList` (src/ms2/client/ms2/scenestategame.cpp:6507; VA 0x141731b20)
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
- Handler: unmapped
- Layout status: none
- Ordered fields: —
- Opaque/helper calls: —
- Evidence: no dispatcher case; user; shift +1
- Aliases: CharCreate

## CharacterInfo

- Direction: server->client receive
- KMS2 value: 0x78
- GMS2 value: 0x7a
- Opcode status: by-model
- Handler: `UIPopUpMenu::SendCharacterInfo` (src/ms2/client/ms2/uipartydialog.cpp:3134; VA 0x141a84df0)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: FUN_140710590, FUN_140d73aa0, FUN_141adc690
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

