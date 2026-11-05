# Recv System opcode family

## SystemShop

- Direction: server->client receive
- KMS2 value: 0xa1
- GMS2 value: 0xa3
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnSystemShop` (src/ms2/client/ms2/scenestategame.cpp:7926; VA 0x141733660)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadBool 
- Opaque/helper calls: FUN_140d73aa0
- Evidence: game:FUN_141733660; user; shift 2; s_shop_no_star_point_event
- Aliases: —

