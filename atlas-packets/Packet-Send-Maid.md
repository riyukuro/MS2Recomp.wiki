# Send Maid opcode family

## Maid

- Direction: client->server send
- KMS2 value: 0x62
- GMS2 value: 0x63
- Opcode status: confirmed
- Handler: `CUserMaidManager::SendRequest10` (src/ms2/client/ms2/maidmanager.cpp:255; VA 0x14127ef40)
- Layout status: partial
- Ordered fields: WriteUInt8 10, WriteInt64 nId, WriteUInt8 cFlag, WriteInt64 nValue
- Opaque/helper calls: FUN_14025e7c0, FUN_140710590
- Evidence: CUserMaidManager,UIMaidDialog; send KMS 0x62 -> GMS 0x63 Maid (shift +1); senders CUserMaidManager
- Aliases: —

## MaidCraftItem

- Direction: client->server send
- KMS2 value: 0x68
- GMS2 value: 0x69
- Opcode status: confirmed
- Handler: `CManufactureManager::SendRequest4` (src/ms2/client/ms2/manufacturemanager.cpp:299; VA 0x140d509b0)
- Layout status: partial
- Ordered fields: WriteUInt8 4, WriteInt32 nRecipeId, WriteInt64 nId
- Opaque/helper calls: FUN_1401c0d90, FUN_1401cd040, FUN_14053cbc0, FUN_14053f870, FUN_1406855c0, FUN_140710590, FUN_140a5f180, FUN_140a5f780, FUN_1410d2fb0, WorldService::GetInstance
- Evidence: CManufactureManager; send KMS 0x68 -> GMS 0x69 MaidCraftItem (shift +1); senders CManufactureManager
- Aliases: RequestManufacturer

