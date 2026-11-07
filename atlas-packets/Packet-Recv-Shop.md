# Recv Shop opcode family

## Shop

- Direction: server->client receive
- KMS2 value: 0x51
- GMS2 value: 0x52
- Opcode status: by-model
- Handler: `UIShopDialog::OnShopPacket` (src/ms2/client/ms2/uishopdialog.cpp:1524; VA 0x141af8710)
- Layout status: full
- Ordered fields: ReadUInt8 
- Opaque/helper calls: —
- Evidence: no dispatcher case; user; shift +1
- Aliases: —

