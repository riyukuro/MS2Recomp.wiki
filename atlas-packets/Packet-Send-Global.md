# Send Global opcode family

## GlobalPortal

- Direction: client->server send
- KMS2 value: 0x72
- GMS2 value: 0x73
- Opcode status: confirmed
- Handler: `UIGlobalPortalDialog::SendGlobalPortal` (src/ms2/client/ms2/uiglobalportaldialog.cpp:233; VA 0x1412c31a0)
- Layout status: partial
- Ordered fields: WriteUInt8 2, WriteInt32 m_nEventId, WriteInt32 nButton
- Opaque/helper calls: FUN_140710590, FUN_140bd09c0
- Evidence: UIGlobalPortalDialog; send KMS 0x72 -> GMS 0x73 GlobalPortal (shift +1); senders UIGlobalPortalDialog
- Aliases: —

## GlobalFactor

- Direction: client->server send
- KMS2 value: 0x82
- GMS2 value: 0x83
- Opcode status: by-model
- Handler: `CSceneStateGame::OnServerEnter` (src/ms2/client/ms2/scenestategame.cpp:2075; VA 0x14170dd60)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: COutPacket::WriteInt64, FUN_140166410, FUN_1401c0d90, FUN_140710590, FUN_140714f90, FUN_1407ce240, FUN_14092f420, FUN_14092f640, FUN_1409304d0, FUN_140930af0, FUN_1412751b0, FUN_14136f520, FUN_141ad2ea0, FUN_141ad93b0
- Evidence: CSceneStateGame; shift +1
- Aliases: —

