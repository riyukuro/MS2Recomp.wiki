# Recv Relocate opcode family

## RelocateWorld

- Direction: server->client receive
- KMS2 value: 0x72
- GMS2 value: 0x74
- Opcode status: by-model
- Handler: `CNetworkService::FUN_14153c0c0` (src/ms2/client/ms2/networkservice.cpp:957; VA 0x14153c0c0)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt32  [branch/loop context], ReadInt32 , ReadUnicodeString , ReadInt32  [branch/loop context], ReadInt16 , ReadInt32 
- Opaque/helper calls: FUN_140d73aa0, FUN_1415401b0, FUN_1417e25a0, WorldService::GetInstance
- Evidence: net:FUN_14153c0c0; user; shift 2
- Aliases: —

