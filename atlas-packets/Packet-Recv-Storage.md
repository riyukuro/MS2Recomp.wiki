# Recv Storage opcode family

## StorageInventory

- Direction: server->client receive
- KMS2 value: 0x22
- GMS2 value: 0x22
- Opcode status: confirmed
- Handler: `CStore::Dispatch` (src/ms2/client/ms2/store.cpp:651; VA 0x140de3480)
- Layout status: full
- Ordered fields: ReadUInt8 
- Opaque/helper calls: —
- Evidence: game:FUN_140de3480; user; shift 0; CStore
- Aliases: —

