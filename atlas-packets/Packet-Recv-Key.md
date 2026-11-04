# Recv Key opcode family

## KeyTable

- Direction: server->client receive
- KMS2 value: 0x6f
- GMS2 value: 0x71
- Opcode status: confirmed
- Handler: `CKeyTable::OnKeyTable` (src/ms2/client/ms2/keytable.cpp:284; VA 0x141428bb0)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadUInt8  [branch/loop context], ReadInt32  [branch/loop context], ReadInt32 , ReadInt32 , ReadInt64 , ReadInt32 , ReadUInt8 , ReadInt16 , ReadInt16 , ReadInt32 , ReadInt32 , ReadInt32 , ReadInt32 , ReadInt64 , ReadInt16 , ReadInt16 , ReadInt32 , ReadInt32 , ReadInt32 , ReadInt32 , ReadInt64 
- Opaque/helper calls: FUN_140166410, FUN_1414297e0, FUN_141429e60, FUN_141431ae0, FUN_141431c80, FUN_1414321f0, FUN_141432360, FUN_1414323f0
- Evidence: net:FUN_141428bb0; user; shift 2; CKeyTable, DefaultKey.xml
- Aliases: —

