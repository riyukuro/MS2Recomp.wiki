# Recv Server opcode family

## ServerList

- Direction: server->client receive
- KMS2 value: 0xb
- GMS2 value: 0xb
- Opcode status: by-model
- Handler: `CSceneStateLogin::OnPacket` (src/ms2/client/ms2/scenestatelogin.cpp:109; VA 0x14174c200)
- Layout status: partial
- Ordered fields: ReadString  [branch/loop context], ReadUInt8 
- Opaque/helper calls: CSceneStateBase::OnPacket, FUN_14070fe80, FUN_140d73aa0, FUN_140d74390, FUN_140d86260, FUN_1417e25a0
- Evidence: login:inline; user; shift +0
- Aliases: —

## ServerEnter

- Direction: server->client receive
- KMS2 value: 0x15
- GMS2 value: 0x15
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnServerEnter` (src/ms2/client/ms2/scenestategame.cpp:2068; VA 0x14170dd60)
- Layout status: partial
- Ordered fields: ReadInt32 , ReadInt64 , ReadInt16 , ReadInt64 , ReadInt64 , ReadInt64 , ReadInt64 , ReadInt64 , ReadInt64 , ReadInt64 , ReadInt64 , ReadInt64 , ReadInt64 , ReadInt64 , ReadInt64 , ReadInt64 , ReadInt64 , ReadInt64 , ReadInt64 , ReadInt64 , ReadUInt8 , ReadInt16 , ReadInt32 , ReadInt16 , ReadInt32 , ReadInt64 , ReadUnicodeString 
- Opaque/helper calls: COutPacket::WriteInt64, FUN_140166410, FUN_1401c0d90, FUN_140710590, FUN_140714f90, FUN_1407ce240, FUN_14092f420, FUN_14092f640, FUN_1409304d0, FUN_140930af0, FUN_1412751b0, FUN_14136f520, FUN_141ad2ea0, FUN_141ad93b0
- Evidence: game:FUN_14170dd60; user; shift 0; layout 3; client_arch, channel dialog
- Aliases: —

