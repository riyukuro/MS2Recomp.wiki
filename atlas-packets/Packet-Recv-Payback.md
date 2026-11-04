# Recv Payback opcode family

## Payback

- Direction: server->client receive
- KMS2 value: 0x12d
- GMS2 value: 0x12f
- Opcode status: confirmed
- Handler: `PaybackManagerClient::OnPaybackPacket` (src/ms2/client/ms2/paybackmanagerclient.cpp:95; VA 0x140a8afb0)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt32 
- Opaque/helper calls: FUN_140166410, FUN_1407a9710, FUN_1409c1740, FUN_140a8c5f0, FUN_140e6f820, std::sort
- Evidence: net:FUN_140a8afb0; PaybackManagerClient; 0/1 status and product-list branches
- Aliases: —

