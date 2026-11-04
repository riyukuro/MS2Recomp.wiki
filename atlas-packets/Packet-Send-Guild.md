# Send Guild opcode family

## Guild

- Direction: client->server send
- KMS2 value: 0x4b
- GMS2 value: 0x4c
- Opcode status: confirmed
- Handler: `CGuildManager::FUN_1413bbc10` (src/ms2/client/ms2/guildmanager.cpp:1107; VA 0x1413bbc10)
- Layout status: partial
- Ordered fields: WriteUInt8 0x47, WriteUnicodeString title, WriteUnicodeString body
- Opaque/helper calls: CommonString::GetInstance, FUN_140710590, FUN_1412751f0, FUN_141275260, FUN_1413c7c20
- Evidence: CGuildManager; send KMS 0x4b -> GMS 0x4c Guild (shift +1); senders CGuildManager
- Aliases: —

