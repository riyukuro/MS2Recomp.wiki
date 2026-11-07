# Send Home opcode family

## HomeAction

- Direction: client->server send
- KMS2 value: 0x90
- GMS2 value: 0x91
- Opcode status: by-model
- Handler: `FUN_140dffeb0` (src/ms2/unnamed/unit_140dfef30_ugcoxevent.cpp:382; VA 0x140dffeb0)
- Layout status: partial
- Ordered fields: WriteUInt8 10, WriteUInt8 0x10, WriteUInt8 10, WriteUInt8 0xb, WriteUInt8 1, WriteUInt8 10, WriteUInt8 0xb, WriteUInt8 0, WriteUInt8 10, WriteUInt8 0x11, WriteUInt8 10, WriteUInt8 0x12
- Opaque/helper calls: FUN_140710590, FUN_1408d1f60, FUN_1408d21c0, FUN_140ad4b90
- Evidence: CUGCBallObject,FUN_140dfee10,FUN_140dfeeb0,FUN_140dff210,FUN_140dff2b0,FUN_140dff580,FUN_140dffad0,FUN_140dffdf0,FUN_140; shift +1
- Aliases: HomeGame

## HomeBlock

- Direction: client->server send
- KMS2 value: 0xc1
- GMS2 value: 0xc3
- Opcode status: confirmed
- Handler: `HomeBlockManager::FUN_140a46f00` (src/ms2/client/ms2/homeblockmanager.cpp:93; VA 0x140a46f00)
- Layout status: partial
- Ordered fields: WriteUInt8 2, WriteInt64 id, WriteUnicodeString text
- Opaque/helper calls: FUN_140710590
- Evidence: HomeBlockManager FUN_140a46e50/46f00/47060/47c80 send mode 2/3/5 + player id (home block list commands); KMS-only; shift +2
- Aliases: —

