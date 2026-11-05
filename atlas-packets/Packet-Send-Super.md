# Send Super opcode family

## SuperWorldChat

- Direction: client->server send
- KMS2 value: 0xa7
- GMS2 value: 0xa8
- Opcode status: confirmed
- Handler: `UISelectSuperWorldChatDialog::FUN_140e8c790` (src/ms2/client/ms2/uisidepopuptalk_2.cpp:140; VA 0x140e8c790)
- Layout status: partial
- Ordered fields: Encode1 0, Encode4 nItemId, Encode1 1
- Opaque/helper calls: FUN_140710590, FUN_1422cfa30
- Evidence: CUserCommandCli,SuperWorldChat,UISelectSuperWorldChatDialog; send KMS 0xa7 -> GMS 0xa8 SuperWorldChat (shift +1); senders UISelectSuperWorldChatDialog
- Aliases: —

