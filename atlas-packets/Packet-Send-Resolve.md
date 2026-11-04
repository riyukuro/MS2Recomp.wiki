# Send Resolve opcode family

## ResolvePenalty

- Direction: client->server send
- KMS2 value: 0x44
- GMS2 value: 0x45
- Opcode status: confirmed
- Handler: `CPaneltyResolveCinematicComponent::vfunc_2` (src/ms2/client/ms2/cinematiccomponent.cpp:1075; VA 0x141080d00)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: CCinematicComponent::vfunc_2, FUN_140710590, FUN_141275260, FUN_141276180, FUN_141661aa0, Unk_AkoCutscene::GetInstance, WorldService::GetInstance
- Evidence: CPaneltyResolveCinematicComponent; send KMS 0x44 -> GMS 0x45 ResolvePenalty (shift +1); senders CPaneltyResolveCinematicComponent
- Aliases: —

