# Recv Login opcode family

## LoginResult

- Direction: server->client receive
- KMS2 value: 0xa
- GMS2 value: 0xa
- Opcode status: confirmed
- Handler: `CNetworkService::OnLoginResult` (src/ms2/client/ms2/networkservice.cpp:993; VA 0x14153c670)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: CMsTime::SetTimeZone, CUserMail::FUN_1408e57f0, FUN_140166410, FUN_140534fc0, FUN_1407a4740, FUN_140cc1fb0, FUN_140d73aa0, FUN_140d73bc0, FUN_140d73c60, FUN_140d73d20, FUN_140d73e40, FUN_140d73f20, FUN_140d86260, FUN_141a024a0, FUN_141acf470
- Evidence: net:FUN_14153c670; user; shift 0; layout 10
- Aliases: —

## LoginToGame

- Direction: server->client receive
- KMS2 value: 0xe
- GMS2 value: 0xe
- Opcode status: by-model
- Handler: `CNetworkService::FUN_14153b570` (src/ms2/client/ms2/networkservice.cpp:910; VA 0x14153b570)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: FUN_14028bd10, FUN_1407a4c60, FUN_140d73aa0, FUN_140d73c60, FUN_140d73d20, FUN_140d86260, MyPC::FUN_1415308d0, WorldService::GetInstance
- Evidence: net:FUN_14153b570; user; shift +0
- Aliases: —

