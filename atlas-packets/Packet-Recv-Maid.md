# Recv Maid opcode family

## MaidCraftItem

- Direction: server->client receive
- KMS2 value: 0xa9
- GMS2 value: 0xab
- Opcode status: by-model
- Handler: `CManufactureManager::OnPacket` (src/ms2/client/ms2/manufacturemanager.cpp:173; VA 0x140d500b0)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt32 , ReadInt64  [branch/loop context], ReadInt32  [branch/loop context], ReadInt32  [branch/loop context], ReadInt32  [branch/loop context], ReadInt32  [branch/loop context], ReadInt32  [branch/loop context], ReadInt32  [branch/loop context], ReadInt32  [branch/loop context], ReadInt32 , ReadUInt8 , ReadInt32 , ReadInt32 , ReadUInt8 , ReadUInt8 
- Opaque/helper calls: FUN_140694050, FUN_140d52020, FUN_1412dc3c0, FUN_1412e6110, FUN_1412e6850, FUN_1412e6af0, FUN_1412e6c30, FUN_141adc890
- Evidence: net:FUN_140d500b0; user; shift +2
- Aliases: Manufacturer

