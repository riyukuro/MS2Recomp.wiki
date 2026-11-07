# Recv Notice opcode family

## Notice

- Direction: server->client receive
- KMS2 value: 0x71
- GMS2 value: 0x73
- Opcode status: by-model
- Handler: `CSceneStateGame::FUN_141728c20` (src/ms2/client/ms2/scenestategame.cpp:9215; VA 0x141728c20)
- Layout status: partial
- Ordered fields: ReadInt32  [branch/loop context]
- Opaque/helper calls: FUN_140714f90, FUN_14083d340, FUN_140a87690, FUN_140d73aa0, FUN_140d86260, FUN_1412751b0, FUN_1412751f0, FUN_1412753b0, FUN_141275400, FUN_141276180, FUN_1417e25a0, Unk_AdditionalLog
- Evidence: game:FUN_141728c20; user; shift 2
- Aliases: —

## NoticeDialog

- Direction: server->client receive
- KMS2 value: 0xcf
- GMS2 value: 0xd1
- Opcode status: confirmed
- Handler: `UINoticeDialog::OnNoticeDialog` (src/ms2/client/ms2/uinoticedialog.cpp:224; VA 0x141009680)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: FUN_141009980, FUN_141924630
- Evidence: game:FUN_141009680; user; shift 2; UINoticeDialog
- Aliases: —

