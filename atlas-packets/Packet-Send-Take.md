# Send Take opcode family

## TakeBoat

- Direction: client->server send
- KMS2 value: 0x45
- GMS2 value: 0x46
- Opcode status: confirmed
- Handler: `CTakeBoatCinematicComponent::vfunc_2` (src/ms2/client/ms2/cinematiccomponent.cpp:1155; VA 0x1410812c0)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: CCinematicComponent::vfunc_2, CUserMail::FUN_1408e57f0, FUN_140710590, Unk_AkoCutscene::GetInstance, WorldService::GetInstance
- Evidence: CTakeBoatCinematicComponent; send KMS 0x45 -> GMS 0x46 TakeBoat (shift +1); senders CTakeBoatCinematicComponent
- Aliases: —

