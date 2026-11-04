# Send Quest opcode family

## Quest

- Direction: client->server send
- KMS2 value: 0x29
- GMS2 value: 0x29
- Opcode status: confirmed
- Handler: `CQuestCompleteCinematicComponent::vfunc_2` (src/ms2/client/ms2/cinematiccomponent.cpp:635; VA 0x14107f000)
- Layout status: partial
- Ordered fields: Encode1 4, Encode4 nQuestId, Encode4 nChoice, Encode1 7, Encode4 , Encode2 0
- Opaque/helper calls: CCinematicComponent::vfunc_2, FUN_140710590, FUN_14074b950, FUN_14074bc40, FUN_140764020, Unk_AkoCutscene::GetInstance
- Evidence: CQuest,CQuestAcceptCinematicComponent,CQuestCompleteCinematicComponent,CQuestManager,CQuestProgressCinematicComponent,FU; send KMS 0x29 -> GMS 0x29 Quest (shift +0); senders CQuest/CQuestManager
- Aliases: —

