# Send Nexon opcode family

## NexonArena

- Direction: client->server send
- KMS2 value: 0x96
- GMS2 value: 0x97
- Opcode status: by-model
- Handler: `FUN_140c7e3d0` (src/ms2/client/ms2/ms2clientplatformtencent.cpp:369; VA 0x140c7e3d0)
- Layout status: partial
- Ordered fields: WriteUInt8 nKind, WriteBool bOn
- Opaque/helper calls: FUN_1407105c0
- Evidence: sender FUN_140c7e3d0 (Tencent platform push-notice setting: byte kind + bool on) sends 0x96; role does not clearly fit NexonArena, name kept by model; shift +1
- Aliases: MeretPurchase

