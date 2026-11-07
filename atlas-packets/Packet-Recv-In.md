# Recv In opcode family

## InGameRank

- Direction: server->client receive
- KMS2 value: 0xee
- GMS2 value: 0xf0
- Opcode status: confirmed
- Handler: `CGameRankingCli::OnPacket` (src/ms2/client/ms2/gamerankingcli.cpp:350; VA 0x140b2ab70)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt32  [branch/loop context], ReadInt32 
- Opaque/helper calls: CFeatureManager::GetInstance
- Evidence: net:FUN_140b2ab70; user; shift 2; CGameRankingCli
- Aliases: —

