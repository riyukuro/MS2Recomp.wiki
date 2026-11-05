# Send Patch opcode family

## Patch

- Direction: client->server send
- KMS2 value: 0x2
- GMS2 value: 0x2
- Opcode status: by-model
- Handler: `CNetworkService::SendPatchFileList` (src/ms2/client/ms2/networkservice.cpp:539; VA 0x141538d50)
- Layout status: partial
- Ordered fields: WriteUInt8 0, WriteInt64 , WriteString 
- Opaque/helper calls: FUN_14038bb30, FUN_14038bf20, FUN_140710590
- Evidence: CNetworkService,COnlinePatchManagerCli; shift +0
- Aliases: —

