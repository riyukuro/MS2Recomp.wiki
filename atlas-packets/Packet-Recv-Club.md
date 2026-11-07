# Recv Club opcode family

## Club

- Direction: server->client receive
- KMS2 value: 0xf6
- GMS2 value: 0xf8
- Opcode status: confirmed
- Handler: `CClubClientManager::OnClub` (src/ms2/client/ms2/clubcli.cpp:792; VA 0x140b158c0)
- Layout status: partial
- Ordered fields: ReadUInt8 
- Opaque/helper calls: FUN_140166410, FUN_140b16650, FUN_140b166d0, FUN_140b16a70, FUN_140b16b20, FUN_140b16bc0, FUN_140b16d20, FUN_140b17150, FUN_140b17210, FUN_140b173f0, FUN_140b17530, FUN_140b17600, FUN_140b176e0, FUN_140b17780, FUN_140b17a60, FUN_140b17b00, FUN_140b17ba0, FUN_140b17c40, FUN_140b17ce0, FUN_140b17e20, FUN_140b17ec0, FUN_140b17f60, FUN_140b18140, FUN_140b181e0, FUN_140b18260
- Evidence: net:FUN_140b158c0; user; shift 2; modes 28/28; CClubClientManager
- Aliases: —

