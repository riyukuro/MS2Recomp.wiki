# Recv Party opcode family

## Party

- Direction: server->client receive
- KMS2 value: 0x53
- GMS2 value: 0x54
- Opcode status: confirmed
- Handler: `CPartyManager::OnParty` (src/ms2/client/ms2/partymanager.cpp:447; VA 0x14162a4b0)
- Layout status: partial
- Ordered fields: ReadUInt8 
- Opaque/helper calls: FUN_14162d220, FUN_14162dfc0, FUN_14162e100, FUN_14162e310, FUN_14162e3d0, FUN_14162e730, FUN_14162ee10, FUN_14162ee70
- Evidence: net:FUN_14162a4b0; user; shift 1; CPartyManager; modes 29/32
- Aliases: —

## PartySearch

- Direction: server->client receive
- KMS2 value: 0xbb
- GMS2 value: 0xbd
- Opcode status: confirmed
- Handler: `CPartyManager::OnMatchParty` (src/ms2/client/ms2/partymanager.cpp:1579; VA 0x1416310d0)
- Layout status: full
- Ordered fields: ReadUInt8 
- Opaque/helper calls: —
- Evidence: net:FUN_1416310d0; user; shift 2; modes 4/4; CPartyManager
- Aliases: MatchParty

