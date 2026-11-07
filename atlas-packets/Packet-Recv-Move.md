# Recv Move opcode family

## MoveResult

- Direction: server->client receive
- KMS2 value: 0xd
- GMS2 value: 0xd
- Opcode status: by-model
- Handler: `CNetworkService::FUN_14153b440` (src/ms2/client/ms2/networkservice.cpp:897; VA 0x14153b440)
- Layout status: partial
- Ordered fields: ReadUInt8 
- Opaque/helper calls: FUN_140d73aa0, FUN_140d86260, FUN_1417e25a0
- Evidence: net:FUN_14153b440; user; shift +0
- Aliases: —

## MoveEventField

- Direction: server->client receive
- KMS2 value: 0x85
- GMS2 value: 0x87
- Opcode status: by-model
- Handler: `UIWorldMapDialog::vfunc_79` (src/ms2/client/ms2/uiworldmapdialog.cpp:400; VA 0x141b54d50)
- Layout status: partial
- Ordered fields: ReadUInt8  [branch/loop context], ReadUInt8  [branch/loop context]
- Opaque/helper calls: FUN_14070fe80, FUN_140d73bc0, UIDialog::vfunc_79
- Evidence: no dispatcher case; user; shift +2
- Aliases: MoveEventfield

