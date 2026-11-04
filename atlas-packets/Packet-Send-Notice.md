# Send Notice opcode family

## NoticeDialog

- Direction: client->server send
- KMS2 value: 0x7a
- GMS2 value: 0x7b
- Opcode status: confirmed
- Handler: `UILoginNotice::SendNoticeDialog` (src/ms2/client/ms2/uiloginnotice.cpp:64; VA 0x140ea64e0)
- Layout status: partial
- Ordered fields: Encode1 1
- Opaque/helper calls: FUN_140710590
- Evidence: UILoginNotice; send KMS 0x7a -> GMS 0x7b NoticeDialog (shift +1); senders UILoginNotice
- Aliases: —

