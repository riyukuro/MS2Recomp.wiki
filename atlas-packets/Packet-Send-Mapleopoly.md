# Send Mapleopoly opcode family

## Mapleopoly

- Direction: client->server send
- KMS2 value: 0x8d
- GMS2 value: 0x8e
- Opcode status: confirmed
- Handler: `UIBlueMarbleGameDialog::vfunc_28` (src/ms2/client/ms2/uibluemarblegamedialog.cpp:270; VA 0x140f22350)
- Layout status: partial
- Ordered fields: WriteUInt8 1, WriteUInt8 5, WriteInt32 nDice1, WriteInt32 nDice2
- Opaque/helper calls: FUN_140710590, FUN_1407181a0, FUN_140f23940, FUN_140f23b90, FUN_140f23ca0, FUN_140f23da0, FUN_140f24140, UIDialog::vfunc_28
- Evidence: UIBlueMarbleGameDialog; send KMS 0x8d -> GMS 0x8e DiceGame (shift +1); senders UIBlueMarbleGameDialog
- Aliases: DiceGame

