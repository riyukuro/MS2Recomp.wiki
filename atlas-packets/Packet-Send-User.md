# Send User opcode family

## UserChat

- Direction: client->server send
- KMS2 value: 0x11
- GMS2 value: 0x11
- Opcode status: by-model
- Handler: `UIDebugPacketDialog::OnPacketCount` (src/ms2/client/ms2/uidebugpacketdialog.cpp:251; VA 0x141291240)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: FUN_1401fa700, FUN_140710590
- Evidence: FUN_141276f80,UIDebugPacketDialog,UIMeratMarketDialog; shift +0
- Aliases: —

## UserSync

- Direction: client->server send
- KMS2 value: 0x12
- GMS2 value: 0x12
- Opcode status: by-model
- Handler: `StateLocalController::vfunc_0` (src/ms2/client/ms2/state.cpp:483; VA 0x1417b7860)
- Layout status: partial
- Ordered fields: WriteUInt8 DAT_143ab2856
- Opaque/helper calls: FUN_140710590, FUN_1408356c0, FUN_141472bc0, FUN_1417b7720
- Evidence: StateLocalController; shift +0
- Aliases: —

