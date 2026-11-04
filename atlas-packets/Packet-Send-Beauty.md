# Send Beauty opcode family

## Beauty

- Direction: client->server send
- KMS2 value: 0x23
- GMS2 value: 0x23
- Opcode status: confirmed
- Handler: `UIBeautyShopDialog::FUN_1418c9f20` (src/ms2/client/ms2/uibeautyshopdialog.cpp:1823; VA 0x1418c9f20)
- Layout status: partial
- Ordered fields: WriteUInt8 7, WriteInt32 nEvent, WriteUInt8 , WriteInt64 m_2a0
- Opaque/helper calls: FUN_1401c0d90, FUN_140710590, FUN_140f01070, FUN_1412761e0, FUN_14134a1d0, FUN_14134a2e0, FUN_141655e10, FUN_1418c7400, FUN_1418c74e0, FUN_1418cbc00, FUN_1418ccb40, WorldService::GetInstance
- Evidence: CSceneStateGame,Customize,FUN_140f01250,FUN_140f012d0,UIBeautyListDialog,UIBeautyShopDialog,UIBeautyShopStyleDialog,UIGa; send KMS 0x23 -> GMS 0x23 Beauty (shift +0); senders UIBeauty*/Customize::Equipment
- Aliases: —

