# Send Dungeon opcode family

## DungeonReward

- Direction: client->server send
- KMS2 value: 0x9d
- GMS2 value: 0x9e
- Opcode status: confirmed
- Handler: `UIDungeonRewardDialog::SendDungeonReward` (src/ms2/client/ms2/uidungeonrewarddialog.cpp:548; VA 0x140e25ff0)
- Layout status: partial
- Ordered fields: Encode1 6
- Opaque/helper calls: FUN_140710590
- Evidence: UIDungeonRewardDialog,UIPartyDialog; send KMS 0x9d -> GMS 0x9e DungeonReward (shift +1); senders UIDungeonRewardDialog
- Aliases: —

