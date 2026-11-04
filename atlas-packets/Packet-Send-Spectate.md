# Send Spectate opcode family

## SpectateMushtopia

- Direction: client->server send
- KMS2 value: 0xab
- GMS2 value: 0xad
- Opcode status: confirmed
- Handler: `StateObserver::FUN_140ac4c90` (src/ms2/client/ms2/stateobserver.cpp:499; VA 0x140ac4c90)
- Layout status: partial
- Ordered fields: WriteUInt8 2, WriteInt64 nTarget
- Opaque/helper calls: FUN_140710590, FUN_14152e0c0, FUN_1417b84b0
- Evidence: StateObserver; edge +2: StateObserver (spectate); kms2 branch has Survival here (one behind: exe sender is semantic)
- Aliases: —

