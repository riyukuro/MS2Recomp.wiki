# Recv Pc opcode family

## PcBangBonus

- Direction: server->client receive
- KMS2 value: 0xa5
- GMS2 value: 0xa7
- Opcode status: by-model
- Handler: `UIPcBangDialog::OnPacket` (src/ms2/client/ms2/uipcbangdialog.cpp:269; VA 0x141323f40)
- Layout status: full
- Ordered fields: ReadUInt8 
- Opaque/helper calls: —
- Evidence: no dispatcher case; user; shift +2
- Aliases: PCCafeBonus

