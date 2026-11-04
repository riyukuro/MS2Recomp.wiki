# Send Ride opcode family

## RideSync

- Direction: client->server send
- KMS2 value: 0x41
- GMS2 value: 0x42
- Opcode status: confirmed
- Handler: `StateRideeController::vfunc_0` (src/ms2/client/ms2/state.cpp:537; VA 0x1417b7b70)
- Layout status: partial
- Ordered fields: WriteUInt8 DAT_143ab2856
- Opaque/helper calls: FUN_140710590, FUN_1408356c0, FUN_141472bc0, FUN_1417b7720, WorldService::GetInstance
- Evidence: StateRideeController; send KMS 0x41 -> GMS 0x42 RideSync (shift +1); senders StateRideeController
- Aliases: —

## RideConsumeEp

- Direction: client->server send
- KMS2 value: 0x5b
- GMS2 value: 0x5c
- Opcode status: by-model
- Handler: unmapped
- Layout status: none
- Ordered fields: —
- Opaque/helper calls: —
- Evidence: no sender found; shift +1
- Aliases: MountConsumeStamina

