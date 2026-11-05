# Send Fitting opcode family

## FittingDoll

- Direction: client->server send
- KMS2 value: 0x42
- GMS2 value: 0x43
- Opcode status: confirmed
- Handler: `CNetworkService::SendFittingDoll` (src/ms2/client/ms2/networkservice.cpp:520; VA 0x141538a90)
- Layout status: partial
- Ordered fields: WriteUInt8 9, WriteInt64 first, WriteInt64 second
- Opaque/helper calls: FUN_140710590
- Evidence: CNetworkService,FittingDollSlot,InvenSlot,MyPC,UIFittingDollDialog; send KMS 0x42 -> GMS 0x43 FittingDoll (shift +1); senders UIFittingDollDialog
- Aliases: —

