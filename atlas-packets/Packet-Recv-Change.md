# Recv Change opcode family

## ChangeAttributes

- Direction: server->client receive
- KMS2 value: 0xc8
- GMS2 value: 0xca
- Opcode status: by-model
- Handler: `PetRemakeOptionBoard::vfunc_7` (src/ms2/client/ms2/tabcontentspetremakeoption.cpp:501; VA 0x140b92740)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: FUN_14028dfa0, FUN_140527300, FUN_140617ef0, FUN_140710590, FUN_1407cbb20, FUN_140b96960, FUN_1422bb870, FUN_1422cdfb0
- Evidence: no dispatcher case; user; shift +2
- Aliases: —

## ChangeAttributesScroll

- Direction: server->client receive
- KMS2 value: 0xc9
- GMS2 value: 0xcb
- Opcode status: by-model
- Handler: `UIItemRemakeScrollDialog::FUN_140f59ad0` (src/ms2/client/ms2/uiitemremakescrolldialog.cpp:433; VA 0x140f59ad0)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: FUN_140298ea0, FUN_140527930, FUN_140616dd0, FUN_140616f10, FUN_140619290, FUN_140619760, FUN_140710590, FUN_140a5d680, FUN_140a5f7b0, FUN_140d73c60, FUN_140d73d20, FUN_140f5d380, FUN_140f5f310, FUN_1412751f0, FUN_1412752d0, FUN_1412761e0, FUN_141a01600, FUN_141a01ee0, WorldService::GetInstance
- Evidence: no dispatcher case; user; shift +2
- Aliases: —

## ChangeBackground

- Direction: server->client receive
- KMS2 value: 0xfe
- GMS2 value: 0x100
- Opcode status: by-model
- Handler: `CSceneStateGame::OnChangeBackground` (src/ms2/client/ms2/scenestategame.cpp:6681; VA 0x14173b380)
- Layout status: full
- Ordered fields: ReadString 
- Opaque/helper calls: —
- Evidence: game:FUN_14173b380; user; shift 2
- Aliases: —

