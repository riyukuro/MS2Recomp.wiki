# Send Npc opcode family

## NpcTalk

- Direction: client->server send
- KMS2 value: 0x22
- GMS2 value: 0x22
- Opcode status: confirmed
- Handler: `UIAllianceQuestDialog::vfunc_28` (src/ms2/unnamed/unit_140bf60f0_uialliancequestdialog.cpp:283; VA 0x140bf6520)
- Layout status: partial
- Ordered fields: WriteUInt8 8, WriteInt32 nQuest, WriteInt16 2, WriteUInt8 8, WriteInt32 nQuest, WriteInt16 0, WriteUInt8 9
- Opaque/helper calls: FUN_140710590, FUN_140764020, FUN_140bf8900, FUN_140bf8ab0, FUN_140bf8c30, FUN_141924630, FUN_141924680, UIDialog::vfunc_28
- Evidence: CCustomSelectableDistractorCinematicComponent,CQuestAcceptCinematicComponent,CQuestCompleteCinematicComponent,UIAlliance; send KMS 0x22 -> GMS 0x22 NpcTalk (shift +0); senders quest/npc cinematic components
- Aliases: —

