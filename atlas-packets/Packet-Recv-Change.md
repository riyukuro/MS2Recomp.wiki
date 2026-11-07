# Recv Change opcode family

## ChangeAttributes

- Direction: server->client receive
- KMS2 value: 0xc8
- GMS2 value: 0xca
- Opcode status: by-model
- Handler: unmapped
- Layout status: none
- Ordered fields: —
- Opaque/helper calls: —
- Evidence: no dispatcher case; user; shift +2
- Aliases: —

## ChangeAttributesScroll

- Direction: server->client receive
- KMS2 value: 0xc9
- GMS2 value: 0xcb
- Opcode status: by-model
- Handler: `UIItemRemakeScrollDialog::FUN_140f59230` (src/ms2/client/ms2/uiitemremakescrolldialog.cpp:357; VA 0x140f59230)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt64 
- Opaque/helper calls: FUN_140a5d680, FUN_140f5ab10, FUN_1412761e0, FUN_141924630
- Evidence: no dispatcher case; user; shift +2
- Aliases: —

## ChangeBackground

- Direction: server->client receive
- KMS2 value: 0xfe
- GMS2 value: 0x100
- Opcode status: by-model
- Handler: `CSceneStateGame::OnChangeBackground` (src/ms2/client/ms2/scenestategame.cpp:6674; VA 0x14173b380)
- Layout status: full
- Ordered fields: ReadString 
- Opaque/helper calls: —
- Evidence: game:FUN_14173b380; user; shift 2
- Aliases: —

