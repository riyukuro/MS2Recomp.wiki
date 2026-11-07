# Recv Attribute opcode family

## AttributePoint

- Direction: server->client receive
- KMS2 value: 0x45
- GMS2 value: 0x46
- Opcode status: by-model
- Handler: `CSceneStateGame::OnAttributePoint` (src/ms2/client/ms2/scenestategame.cpp:4270; VA 0x14172f480)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: FUN_140c25130, WorldService::GetInstance
- Evidence: game:FUN_14172f480; user; shift 1
- Aliases: StatPoint

