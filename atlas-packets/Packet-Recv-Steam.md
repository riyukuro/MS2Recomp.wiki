# Recv Steam opcode family

## SteamCashShop

- Direction: server->client receive
- KMS2 value: 0xed
- GMS2 value: 0xef
- Opcode status: by-model
- Handler: `CClientPlatformTencent::vfunc_42` (src/ms2/client/ms2/ms2clientplatformtencent.cpp:164; VA 0x140c7d0f0)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadUInt8  [branch/loop context], ReadInt64 , ReadInt64 , ReadUInt8  [branch/loop context], ReadInt64 , ReadInt64 , ReadUInt8  [branch/loop context], ReadInt64 , ReadUInt8 , ReadInt64 , ReadInt32  [branch/loop context]
- Opaque/helper calls: FUN_140166410, FUN_1409304d0, FUN_140930af0, FUN_140938cd0, FUN_1409404f0, FUN_140d86260, FUN_1412751b0, FUN_141276180, FUN_141b0ce20
- Evidence: net:FUN_140d86260; user; shift +2
- Aliases: —

