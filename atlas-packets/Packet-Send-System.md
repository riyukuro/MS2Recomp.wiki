# Send System opcode family

## SystemShop

- Direction: client->server send
- KMS2 value: 0x65
- GMS2 value: 0x66
- Opcode status: by-model
- Handler: `UIItemGachaBoxDialog::OnOpenCoinShop` (src/ms2/client/ms2/uiitemgachaboxdialog.cpp:424; VA 0x140c41f20)
- Layout status: partial
- Ordered fields: Encode1 10, Encode1 1, Encode4 
- Opaque/helper calls: FUN_14052d230, FUN_14053f870, FUN_140710590
- Evidence: CNetworkService,InvenSlot,UIItemGachaBoxDialog,UIMeratMarketDialog; shift +1
- Aliases: —

## SystemInfo

- Direction: client->server send
- KMS2 value: 0xb5
- GMS2 value: 0xb7
- Opcode status: by-model
- Handler: `CNetworkService::OnSystemInfoRequest` (src/ms2/client/ms2/networkservice.cpp:1221; VA 0x14153fa20)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: FUN_140710590
- Evidence: CNetworkService; shift +2; kms2 branch has Wardrobe here (one behind: exe sender is semantic)
- Aliases: —

