# Recv Cash opcode family

## Cash

- Direction: server->client receive
- KMS2 value: 0xad
- GMS2 value: 0xaf
- Opcode status: confirmed
- Handler: `CCashMarketMan::OnCash` (src/ms2/client/ms2/cashinventorybag.cpp:304; VA 0x140b06020)
- Layout status: partial
- Ordered fields: ReadUInt8 
- Opaque/helper calls: FUN_140b06bd0, FUN_140b06d70, FUN_140b07120, FUN_140b072d0, FUN_140b07490, FUN_140b07cb0, FUN_140b084f0, FUN_140b08760, FUN_140b08ab0, FUN_140b08ee0, FUN_140b08f50
- Evidence: net:FUN_140b06020; user; shift 2; CCashMarketMan
- Aliases: —

