# Send Microgame opcode family

## Microgame

- Direction: client->server send
- KMS2 value: 0xa8
- GMS2 value: 0xa9
- Opcode status: confirmed
- Handler: `FUN_140b751b0` (src/ms2/client/ms2/microgamemanagercli.cpp:398; VA 0x140b751b0)
- Layout status: partial
- Ordered fields: Encode2 0x14, Encode4 nValue, Encode8 nTargetId, Encode1 0, Encode2 0x14, Encode4 nValue, Encode8 nTargetId, Encode1 0, Encode2 0x14, Encode4 nValue, Encode8 nTargetId, Encode1 0, Encode2 0x14, Encode4 nValue, Encode8 nTargetId, Encode1 0, Encode2 0x14, Encode4 nValue, Encode8 nTargetId, Encode1 0, Encode2 0x14, Encode4 nValue, Encode8 nTargetId, Encode1 0, Encode2 0x10, Encode4 nValue, Encode8 nTargetId
- Opaque/helper calls: CUserMail::FUN_1408e57f0, FUN_14025a620, FUN_140710590, FUN_140961900, FUN_140ae51b0, FUN_140b19130, FUN_140b768a0, FUN_140b769d0, FUN_140b7f3b0, FUN_140b894c0, FUN_140b89510, FUN_140b89880, FUN_140b8b0b0, FUN_140d73c60, FUN_140d73d20, FUN_140d73f20, FUN_14123c580, FUN_1412751f0, FUN_1412752d0, FUN_14151f200, FUN_14151f820, FUN_141656a80, FUN_14166cc80, FUN_14166ccb0, FUN_141924630, FUN_141a02460, FUN_141a024a0, WorldService::GetInstance
- Evidence: FUN_140b73d60,FUN_140b751b0,FUN_140bac700,FUN_140bacda0,UIBannerEventListenerCoupleDance,UIBannerEventListenerRpsGame,UI; send KMS 0xa8 -> GMS 0xa9 Microgame (shift +1); senders UICoupleDanceEventDialog
- Aliases: RockPaperScissors

