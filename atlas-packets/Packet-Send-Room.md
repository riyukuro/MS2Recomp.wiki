# Send Room opcode family

## RoomDungeon

- Direction: client->server send
- KMS2 value: 0x2b
- GMS2 value: 0x2b
- Opcode status: confirmed
- Handler: `UIDungeonRoomInfo::RequestEntry` (src/ms2/client/ms2/uidungeonroomdialog.cpp:1702; VA 0x1412b6250)
- Layout status: partial
- Ordered fields: Encode1 2, WriteBool bParty, WriteBool bUseTicket
- Opaque/helper calls: COutPacket::WriteBool, FUN_140710590, FUN_1412b9850, WorldService::GetInstance
- Evidence: CPartyManager,PortalAction,UIDungeonControlCenter,UIDungeonRoomInfo,UIDungeonSearchDialog,UIDungeonSearchUnitedReward; send KMS 0x2b -> GMS 0x2b RoomDungeon (shift +0); senders UIDungeonRoomInfo/CPartyManager
- Aliases: —

