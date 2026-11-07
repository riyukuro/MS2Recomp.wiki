# Recv Attendance opcode family

## Attendance

- Direction: server->client receive
- KMS2 value: 0xa4
- GMS2 value: 0xa6
- Opcode status: by-model
- Handler: `UIAttendGiftDialog::OnAttendancePacket` (src/ms2/client/ms2/uiattendgiftdialog.cpp:345; VA 0x14102ebb0)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: FUN_14102ec60, FUN_14102ec90, FUN_14102ecc0, FUN_14102ed90
- Evidence: no dispatcher case; user; shift +2
- Aliases: DailyWonder

