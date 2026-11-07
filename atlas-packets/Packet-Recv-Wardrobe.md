# Recv Wardrobe opcode family

## Wardrobe

- Direction: server->client receive
- KMS2 value: 0x123
- GMS2 value: 0x125
- Opcode status: by-model
- Handler: `UIClosetDialog::OnPacket` (src/ms2/client/ms2/uiclosetdialog.cpp:685; VA 0x140bdc020)
- Layout status: full
- Ordered fields: ReadUInt8 
- Opaque/helper calls: —
- Evidence: no dispatcher case; user; shift +2
- Aliases: —

