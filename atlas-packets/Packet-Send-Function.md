# Send Function opcode family

## FunctionCube

- Direction: client->server send
- KMS2 value: 0x2e
- GMS2 value: 0x2e
- Opcode status: confirmed
- Handler: `CFunctionCubeObject::vfunc_8` (src/ms2/client/ms2/functioncubeobject.cpp:608; VA 0x1412265d0)
- Layout status: partial
- Ordered fields: WriteUInt8 5, WriteInt32 1
- Opaque/helper calls: FUN_1401fc610, FUN_140710590, FUN_140966fc0
- Evidence: CFunctionCubeObject,CFunctionCubeService,MyPC,StateHomemade,StateNurturing,StateUseFurniture,UIHomePasswordDialog,UIObje; send KMS 0x2e -> GMS 0x2e FunctionCube (shift +0); senders CFunctionCubeObject/StateHomemade
- Aliases: —

