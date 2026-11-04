# Send Prestige opcode family

## Prestige

- Direction: client->server send
- KMS2 value: 0xac
- GMS2 value: 0xae
- Opcode status: confirmed
- Handler: `UIAdventureLevelDialog::FUN_140ba4960` (src/ms2/client/ms2/uiadventureleveldialog.cpp:525; VA 0x140ba4960)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: FUN_1401958d0, FUN_140202290, FUN_140710590
- Evidence: UIAdventureLevelDialog,UIAdventureLevelOldDialog; send KMS 0xac -> GMS 0xae Prestige (shift +2); senders UIAdventureLevelDialog; kms2 branch has SpectateMushtopia here (one behind: exe sender is semantic)
- Aliases: —

