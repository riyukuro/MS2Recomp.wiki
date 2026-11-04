# Send Revival opcode family

## Revival

- Direction: client->server send
- KMS2 value: 0x1f
- GMS2 value: 0x1f
- Opcode status: confirmed
- Handler: `UIRevivalDialog::SendRevivalMode1` (src/ms2/client/ms2/uirevivaldialog.cpp:230; VA 0x141abaa30)
- Layout status: partial
- Ordered fields: WriteUInt8 1, WriteUInt8 nCoupon
- Opaque/helper calls: FUN_140710590, FUN_141275260, FUN_141abc9d0, WorldService::GetInstance
- Evidence: StateSummonRevive,UIRevivalDialog; send KMS 0x1f -> GMS 0x1f Revival (shift +0); senders UIRevivalDialog/StateSummonRevive
- Aliases: —

