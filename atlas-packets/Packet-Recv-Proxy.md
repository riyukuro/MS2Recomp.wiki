# Recv Proxy opcode family

## ProxyGameObj

- Direction: server->client receive
- KMS2 value: 0x7e
- GMS2 value: 0x80
- Opcode status: by-model
- Handler: `CSceneStateGame::FUN_14172f500` (src/ms2/client/ms2/scenestategame.cpp:11348; VA 0x14172f500)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt32 , ReadInt64 , ReadInt64 , ReadUnicodeString , ReadUnicodeString , ReadUInt8 , ReadInt16 , ReadInt16 , ReadInt32 , ReadInt32 , ReadInt32 , ReadInt32 , ReadUnicodeString , ReadInt32 , ReadInt16 , ReadInt32  [branch/loop context], ReadInt32  [branch/loop context], ReadUInt8  [branch/loop context], ReadUInt8  [branch/loop context], ReadInt16  [branch/loop context], ReadInt16  [branch/loop context], ReadInt32 , ReadUnicodeString  [branch/loop context], ReadInt32  [branch/loop context], ReadInt16  [branch/loop context], ReadInt32 , ReadInt32 , ReadUInt8 , ReadInt32 , ReadInt32  [branch/loop context], ReadInt32  [branch/loop context], ReadUInt8  [branch/loop context], ReadInt32 , ReadInt32 , ReadInt32 , ReadUInt8 , ReadInt32  [branch/loop context], ReadInt32  [branch/loop context], ReadUInt8  [branch/loop context]
- Opaque/helper calls: FUN_140267e70, FUN_1406d6e90, FUN_140c607b0, FUN_1416c2990, WorldService::GetInstance
- Evidence: game:FUN_14172f500; user; shift 2
- Aliases: FieldObject

