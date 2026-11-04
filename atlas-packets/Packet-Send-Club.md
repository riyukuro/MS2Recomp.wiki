# Send Club opcode family

## Club

- Direction: client->server send
- KMS2 value: 0x95
- GMS2 value: 0x96
- Opcode status: confirmed
- Handler: `CClubCli::FUN_140b146e0` (src/ms2/client/ms2/clubcli.cpp:507; VA 0x140b146e0)
- Layout status: partial
- Ordered fields: WriteUInt8 0xd, WriteInt32 nBuffId, WriteInt32 nBuffLevel
- Opaque/helper calls: FUN_14020f0c0, FUN_140710590, FUN_140b18ef0, FUN_140b1a4e0, FUN_1412751f0
- Evidence: CClubCli,CClubClientManager; send KMS 0x95 -> GMS 0x96 Club (shift +1); senders CClubCli/CClubClientManager
- Aliases: —

