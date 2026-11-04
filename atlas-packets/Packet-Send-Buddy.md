# Send Buddy opcode family

## Buddy

- Direction: client->server send
- KMS2 value: 0x30
- GMS2 value: 0x30
- Opcode status: confirmed
- Handler: `CBuddyManager::SendBuddyMode20` (src/ms2/client/ms2/buddymanager.cpp:243; VA 0x140ae55a0)
- Layout status: partial
- Ordered fields: Encode1 20, Encode4 reject
- Opaque/helper calls: FUN_140710590
- Evidence: CBuddyManager; send KMS 0x30 -> GMS 0x30 Buddy (shift +0); senders CBuddyManager
- Aliases: —

## BuddyEmote

- Direction: client->server send
- KMS2 value: 0xa3
- GMS2 value: 0xa4
- Opcode status: confirmed
- Handler: `CNetworkService::FUN_14153e280` (src/ms2/client/ms2/networkservice.cpp:1098; VA 0x14153e280)
- Layout status: partial
- Ordered fields: WriteUInt8 2, WriteInt64 targetId, WriteUInt8 3, WriteUInt8 2, WriteInt64 targetId, WriteUInt8 2, WriteUInt8 2, WriteInt64 targetId, WriteUInt8 1, WriteUInt8 2, WriteInt64 targetId, WriteUInt8 5, WriteUInt8 2, WriteInt64 targetId, WriteUInt8 5, WriteUInt8 2, WriteInt64 targetId, WriteUInt8 5, WriteUInt8 1, WriteInt64 targetId
- Opaque/helper calls: CUserMail::FUN_1408e57f0, FUN_14025a620, FUN_140710590, FUN_140ae51b0, FUN_140b76940, FUN_140b83ec0, FUN_140b84010, FUN_140d73c60, FUN_140d73d20, FUN_14123c580, FUN_1412751f0, FUN_141275260, FUN_141656a80, FUN_14166cc40, FUN_14166cc80, FUN_14166ccb0, FUN_141a02460, FUN_141a02480, FUN_141a024a0, WorldService::GetInstance
- Evidence: CNetworkService,RequestCoupleEmotion,StateCoupleEmotion,StateSkill,UIMessageBox; send KMS 0xa3 -> GMS 0xa4 BuddyEmote (shift +1); senders StateCoupleEmotion
- Aliases: —

## BuddyBadge

- Direction: client->server send
- KMS2 value: 0xa4
- GMS2 value: 0xa5
- Opcode status: confirmed
- Handler: `CoupleEffectSystem::FUN_140b0ead0` (src/ms2/unnamed/unit_140b0e5f0_coupleeffectsystem.cpp:138; VA 0x140b0ead0)
- Layout status: partial
- Ordered fields: WriteUInt8 2, WriteInt64 nValue
- Opaque/helper calls: COutPacket::WriteInt64, COutPacket::WriteUInt8, FUN_140710590, FUN_1409613d0, FUN_140b0ecd0
- Evidence: CoupleEffectSystem; send KMS 0xa4 -> GMS 0xa5 BuddyBadge (shift +1); senders CoupleEffectSystem
- Aliases: —

