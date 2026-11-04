# Send Play opcode family

## PlayInstrument

- Direction: client->server send
- KMS2 value: 0x74
- GMS2 value: 0x75
- Opcode status: confirmed
- Handler: `CInstrumentManager::NoteOn` (src/ms2/client/ms2/instrumentmanager.cpp:596; VA 0x140d073b0)
- Layout status: partial
- Ordered fields: Encode1 0, Encode1 1, Encode4 msg.m_msg
- Opaque/helper calls: FUN_140528980, FUN_140710590, FUN_140a5d680, FUN_14123c580, FUN_141276180, WorldService::GetInstance
- Evidence: CInstrumentManager,UIMusicConcertDialog; send KMS 0x74 -> GMS 0x75 PlayInstrument (shift +1); senders CInstrumentManager
- Aliases: —

## PlayArcade

- Direction: client->server send
- KMS2 value: 0x84
- GMS2 value: 0x85
- Opcode status: confirmed
- Handler: `UIArcadeMainDialog::FUN_140ef7b00` (src/ms2/client/ms2/uiarcademaindialog.cpp:547; VA 0x140ef7b00)
- Layout status: partial
- Ordered fields: Encode1 10, Encode4 nArcadeId
- Opaque/helper calls: FUN_1407105c0, FUN_140e37aa0, FUN_141275260, WorldService::GetInstance
- Evidence: UIArcadeMainDialog,UIMicroGameCoupleDance; send KMS 0x84 -> GMS 0x85 PlayArcade (shift +1); senders UIArcadeMainDialog
- Aliases: —

