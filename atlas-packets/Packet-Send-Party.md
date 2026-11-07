# Send Party opcode family

## Party

- Direction: client->server send
- KMS2 value: 0x2c
- GMS2 value: 0x2c
- Opcode status: confirmed
- Handler: `CQuestManager::FUN_1416cf980` (src/ms2/client/ms2/questmanager_2.cpp:1486; VA 0x1416cf980)
- Layout status: partial
- Ordered fields: WriteUInt8 0x22, WriteUInt8 0x20, WriteInt32 1, WriteInt32 , WriteBool false
- Opaque/helper calls: FUN_140710590, FUN_140764020, Unk_ClubBuffTypeOf, WorldService::GetInstance
- Evidence: CPartyManager,CQuestManager,PartyVoteCli,StateRecall,UIDungeonControlCenter,UIDungeonRoomInfo,UIDungeonSearchPage,UIMess; send KMS 0x2c -> GMS 0x2c Party (shift +0); senders CPartyManager
- Aliases: —

## PartySearch

- Direction: client->server send
- KMS2 value: 0x6e
- GMS2 value: 0x6f
- Opcode status: confirmed
- Handler: `CPartyManager::SendMatchPartyMode0` (src/ms2/client/ms2/partymanager.cpp:1592; VA 0x141631180)
- Layout status: partial
- Ordered fields: Encode1 0
- Opaque/helper calls: FUN_140694280, FUN_140710590
- Evidence: CPartyManager; send KMS 0x6e -> GMS 0x6f MatchParty (shift +1); senders CPartyManager (match)
- Aliases: MatchParty

