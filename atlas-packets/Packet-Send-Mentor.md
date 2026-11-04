# Send Mentor opcode family

## Mentor

- Direction: client->server send
- KMS2 value: 0xa1
- GMS2 value: 0xa2
- Opcode status: confirmed
- Handler: `UIGameMenuDialog::FUN_14193c930` (src/ms2/client/ms2/uigamemenudialog.cpp:2051; VA 0x14193c930)
- Layout status: partial
- Ordered fields: WriteUInt8 9
- Opaque/helper calls: FUN_14025e7b0, FUN_140710590, FUN_140b71580, FUN_1412751f0, FUN_141adc890, WorldService::GetInstance
- Evidence: ASMentoringRewardPage,UIGameMenuDialog,UIInviteMentoringDialog,UIMentoringMenteeRegisterPage,UIMentoringMentorRegisterPa; send KMS 0xa1 -> GMS 0xa2 Mentor (shift +1); senders UIInviteMentoringDialog
- Aliases: —

