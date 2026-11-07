# Recv Rank opcode family

## Rank

- Direction: server->client receive
- KMS2 value: 0x8d
- GMS2 value: 0x8f
- Opcode status: confirmed
- Handler: `CRankViewer::OnPacket` (src/ms2/commonfiles/rankugcmarketbuy.cpp:258; VA 0x140769780)
- Layout status: full
- Ordered fields: ReadUInt8 
- Opaque/helper calls: —
- Evidence: net:FUN_140769780; user; shift 2; CRankViewer
- Aliases: —

