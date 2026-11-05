# Send World opcode family

## WorldChampion

- Direction: client->server send
- KMS2 value: 0xaf
- GMS2 value: 0xb1
- Opcode status: confirmed
- Handler: `UIWorldChampionRewardDialog::SendWorldChampionMode8` (src/ms2/client/ms2/uiworldchampionrewarddialog.cpp:277; VA 0x140feb5b0)
- Layout status: partial
- Ordered fields: Encode1 8
- Opaque/helper calls: FUN_140710590, FUN_141924630
- Evidence: UIWorldChampionRewardDialog; send KMS 0xaf -> GMS 0xb1 WorldChampion (shift +2); senders UIWorldChampionRewardDialog; kms2 branch has Ugd here (one behind: exe sender is semantic)
- Aliases: —

