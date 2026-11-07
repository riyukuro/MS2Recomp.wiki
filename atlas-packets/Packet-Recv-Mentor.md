# Recv Mentor opcode family

## Mentor

- Direction: server->client receive
- KMS2 value: 0x10a
- GMS2 value: 0x10c
- Opcode status: confirmed
- Handler: `CMentoringManager::OnPacket` (src/ms2/client/ms2/mentoringmanager.cpp:255; VA 0x140b719e0)
- Layout status: full
- Ordered fields: ReadUInt8 
- Opaque/helper calls: —
- Evidence: net:FUN_140b719e0; user; shift 2; CMentoringManager
- Aliases: —

