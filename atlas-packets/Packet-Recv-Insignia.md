# Recv Insignia opcode family

## Insignia

- Direction: server->client receive
- KMS2 value: 0xb1
- GMS2 value: 0xb3
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnNametag` (src/ms2/client/ms2/scenestategame.cpp:7312; VA 0x141733e40)
- Layout status: partial
- Ordered fields: ReadInt32 , ReadInt16 , ReadUInt8 
- Opaque/helper calls: FUN_140938c30, FUN_1409613d0, FUN_141661dc0, FUN_141a5a560, FUN_141a60f00, WorldService::GetInstance
- Evidence: game:FUN_141733e40; user; shift 2; layout 3
- Aliases: NameTagSymbol,Nametag

