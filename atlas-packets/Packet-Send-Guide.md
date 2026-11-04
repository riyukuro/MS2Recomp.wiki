# Send Guide opcode family

## GuideObjectSync

- Direction: client->server send
- KMS2 value: 0x35
- GMS2 value: 0x35
- Opcode status: confirmed
- Handler: `StatePcGuideObjectController::vfunc_0` (src/ms2/client/ms2/state.cpp:510; VA 0x1417b7a00)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: FUN_140710590, FUN_1408356c0, FUN_1417b7720
- Evidence: StatePcGuideObjectController; send KMS 0x35 -> GMS 0x35 GuideObjectSync (shift +0); senders StatePcGuideObjectController
- Aliases: —

## GuideRecord

- Direction: client->server send
- KMS2 value: 0x57
- GMS2 value: 0x58
- Opcode status: confirmed
- Handler: `CGuideManager::SendStates` (src/ms2/client/ms2/guideentity_1b.cpp:215; VA 0x14138b170)
- Layout status: partial
- Ordered fields: Encode4 nCount
- Opaque/helper calls: FUN_140710590
- Evidence: CGuideManager; send KMS 0x57 -> GMS 0x58 GuideRecord (shift +1); senders CGuideManager
- Aliases: —

