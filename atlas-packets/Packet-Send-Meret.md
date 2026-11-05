# Send Meret opcode family

## MeretMarket

- Direction: client->server send
- KMS2 value: 0x39
- GMS2 value: 0x3a
- Opcode status: confirmed
- Handler: `UIMeratMarketDialog::SendRandomSaleRequest` (src/ms2/client/ms2/uimeratmarketdialog.cpp:2801; VA 0x1412f9990)
- Layout status: partial
- Ordered fields: WriteUInt8 0x6f, WriteInt32 , WriteUInt8 , WriteUInt8 , WriteInt32 nCount, WriteInt64 nRemain, WriteInt64 , WriteUInt8 0x73, WriteInt32 , WriteInt32 , WriteInt32 0xd67, WriteUInt8 0x73, WriteInt32 , WriteInt32 , WriteInt32 0xd71, WriteUInt8 0x76, WriteInt32 , WriteInt32 
- Opaque/helper calls: FUN_140710590
- Evidence: CMeratMarketMan,CUserCommandCli,FUN_140ebded0,UIMeratMarketDialog; send KMS 0x39 -> GMS 0x3a MeretMarket (shift +1); senders CMeratMarketMan
- Aliases: —

