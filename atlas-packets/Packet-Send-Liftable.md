# Send Liftable opcode family

## Liftable

- Direction: client->server send
- KMS2 value: 0x3c
- GMS2 value: 0x3d
- Opcode status: confirmed
- Handler: `LiftCubeAction::vfunc_2` (src/ms2/client/ms2/actionkeyobject.cpp:1309; VA 0x140957550)
- Layout status: partial
- Ordered fields: Encode1 1
- Opaque/helper calls: COutPacket::WriteString, FUN_140710590, FUN_141447d50, FUN_141523c00, FUN_1416764a0, WorldService::GetInstance
- Evidence: LiftCubeAction; send KMS 0x3c -> GMS 0x3d Liftable (shift +1); senders LiftCubeAction
- Aliases: —

