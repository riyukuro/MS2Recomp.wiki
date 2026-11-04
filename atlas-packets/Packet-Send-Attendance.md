# Send Attendance opcode family

## Attendance

- Direction: client->server send
- KMS2 value: 0x66
- GMS2 value: 0x67
- Opcode status: by-model
- Handler: `UIAttendGiftDialog::OnAttendanceMsgBox` (src/ms2/client/ms2/uiattendgiftdialog.cpp:480; VA 0x14102d4e0)
- Layout status: partial
- Ordered fields: Encode1 4, Encode8 id
- Opaque/helper calls: FUN_140710590, FUN_141a02f10
- Evidence: CUserCommandCli,UIAttendGiftDialog,UICashAttendDialog,UIDTAttendPopup,WorldService; shift +1
- Aliases: DailyWonder

