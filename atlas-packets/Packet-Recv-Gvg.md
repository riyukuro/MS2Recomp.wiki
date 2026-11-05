# Recv Gvg opcode family

## Gvg

- Direction: server->client receive
- KMS2 value: 0x6d
- GMS2 value: 0x6f
- Opcode status: confirmed
- Handler: `CNetworkService::OnGvg` (src/ms2/client/ms2/networkservice.cpp:811; VA 0x14153a8f0)
- Layout status: partial
- Ordered fields: ReadInt32 , ReadInt32 , ReadBool  [branch/loop context], ReadInt16  [branch/loop context], ReadInt32 , ReadInt32 
- Opaque/helper calls: FUN_140208500, FUN_14025e7b0, FUN_1406aeee0, FUN_140931510, FUN_140aadf90, FUN_140e800e0, FUN_1412672a0, Unk_AdditionalLog
- Evidence: net:FUN_14153a8f0; user; shift 2; GVGroupType
- Aliases: ContentShutdown

