# Send Fishing opcode family

## Fishing

- Direction: client->server send
- KMS2 value: 0x73
- GMS2 value: 0x74
- Opcode status: confirmed
- Handler: `CFishingManager::OnCastingFinished` (src/ms2/client/ms2/fishingmanager.cpp:730; VA 0x140cdab60)
- Layout status: partial
- Ordered fields: Encode1 8, Encode1 nResult
- Opaque/helper calls: FUN_140710590, FUN_140f44490, FUN_1411a6060
- Evidence: CFishingManager; send KMS 0x73 -> GMS 0x74 Fishing (shift +1); senders CFishingManager
- Aliases: —

