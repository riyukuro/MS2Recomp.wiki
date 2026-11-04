# Send Web opcode family

## WebScreenshot

- Direction: client->server send
- KMS2 value: 0xb8
- GMS2 value: 0xba
- Opcode status: confirmed
- Handler: `CImageHttpClient::SendWebScreenshot` (src/ms2/commonfiles/imagehttpclient.cpp:166; VA 0x1405118f0)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: FUN_140710590, FUN_140920cf0
- Evidence: CImageHttpClient; send KMS 0xb8 -> GMS 0xba WebScreenshot (shift +2); senders CImageHttpClient; kms2 branch has ChatSticker here (one behind: exe sender is semantic)
- Aliases: —

