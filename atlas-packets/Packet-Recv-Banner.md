# Recv Banner opcode family

## BannerList

- Direction: server->client receive
- KMS2 value: 0xb3
- GMS2 value: 0xb5
- Opcode status: confirmed
- Handler: `CAdBannerManagerCli::OnBannerList` (src/ms2/client/ms2/adbannermanagercli.cpp:31; VA 0x14096b3a0)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: FUN_14016e060
- Evidence: net:FUN_14096b3a0; user; shift 2; CAdBannerManagerCli
- Aliases: —

