# Send News opcode family

## NewsNotification

- Direction: client->server send
- KMS2 value: 0x63
- GMS2 value: 0x64
- Opcode status: confirmed
- Handler: `CWebBrowserService::SendNewsNotification` (src/ms2/client/ms2/webbrowserservice.cpp:359; VA 0x141b78b40)
- Layout status: partial
- Ordered fields: WriteUInt8 0, WriteUInt8 , WriteInt32 nUnk
- Opaque/helper calls: FUN_140710590
- Evidence: CWebBrowserService; send KMS 0x63 -> GMS 0x64 NewsNotification (shift +1); senders CWebBrowserService
- Aliases: —

