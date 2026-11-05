# Send Lapenshard opcode family

## Lapenshard

- Direction: client->server send
- KMS2 value: 0xad
- GMS2 value: 0xaf
- Opcode status: confirmed
- Handler: `UILapenshardUpgradeTab::vfunc_6` (src/ms2/guess/uilapenshardsystemdialog.cpp:1711; VA 0x140c68500)
- Layout status: partial
- Ordered fields: WriteUInt8 6, WriteInt32 m_n_c0
- Opaque/helper calls: FUN_14025e7c0, FUN_1405276c0, FUN_140710590, FUN_140c62520, FUN_140c68a50, WorldService::GetInstance
- Evidence: LapenshardSlot,UILapenshardEquipTab,UILapenshardUpgradeTab; send KMS 0xad -> GMS 0xaf Lapenshard (shift +2); senders UILapenshard*; kms2 branch has Prestige here (one behind: exe sender is semantic)
- Aliases: ItemLapenshard

