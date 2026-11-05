# Send Group opcode family

## GroupChat

- Direction: client->server send
- KMS2 value: 0x4c
- GMS2 value: 0x4d
- Opcode status: confirmed
- Handler: `CGroupChatManager::Invite` (src/ms2/client/ms2/groupchatmanager.cpp:504; VA 0x14137eb00)
- Layout status: partial
- Ordered fields: WriteUInt8 2, WriteUnicodeString name, WriteInt32 oid
- Opaque/helper calls: FUN_140710590, FUN_140d73c60, FUN_140d73d20, FUN_14137bad0, FUN_14151f820
- Evidence: CGroupChatManager; send KMS 0x4c -> GMS 0x4d GroupChat (shift +1); senders CGroupChatManager
- Aliases: —

