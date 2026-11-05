# Send Furnishing opcode family

## FurnishingStorage

- Direction: client->server send
- KMS2 value: 0x53
- GMS2 value: 0x54
- Opcode status: by-model
- Handler: `CNetworkService::SendRetrieveFurnishingItem` (src/ms2/client/ms2/networkservice.cpp:491; VA 0x141538600)
- Layout status: partial
- Ordered fields: WriteUInt8 4
- Opaque/helper calls: FUN_140527840, FUN_140528a90, FUN_140710590, FUN_140a612b0, FUN_141276180, FUN_141813300
- Evidence: CNetworkService; shift +1
- Aliases: RequestMarketInventory

