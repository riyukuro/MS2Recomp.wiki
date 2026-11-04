# Send Recall opcode family

## RecallUser

- Direction: client->server send
- KMS2 value: 0x5d
- GMS2 value: 0x5e
- Opcode status: by-model
- Handler: `CNetworkService::SendRecallUserReply` (src/ms2/client/ms2/networkservice.cpp:524; VA 0x141538b10)
- Layout status: partial
- Ordered fields: WriteUInt8 4, WriteInt32 value, WriteUInt8 flag
- Opaque/helper calls: FUN_140710590
- Evidence: CNetworkService; shift +1
- Aliases: —

## RecallScroll

- Direction: client->server send
- KMS2 value: 0x6f
- GMS2 value: 0x70
- Opcode status: by-model
- Handler: `UIMessageBox::HandleRecallscrollconfirmButton` (src/ms2/client/ms2/uimessagebox.cpp:1641; VA 0x1419fcf60)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: COutPacket::WriteUnicodeString, FUN_140710590, FUN_141a02e50, FUN_141a02e90
- Evidence: UIMessageBox; shift +1
- Aliases: —

