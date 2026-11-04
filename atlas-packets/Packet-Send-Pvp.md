# Send Pvp opcode family

## Pvp

- Direction: client->server send
- KMS2 value: 0x61
- GMS2 value: 0x62
- Opcode status: confirmed
- Handler: `UIGuildDialog::vfunc_28` (src/ms2/client/ms2/uiguilddialog.cpp:652; VA 0x1419634e0)
- Layout status: partial
- Ordered fields: WriteUInt8 1, WriteUInt8 1
- Opaque/helper calls: CBlockManager::GetInstance, CFeatureManager::GetInstance, CGameOption::GetInstance, CGameRule::GetInstance, CGuildManager::GetInstance, CGuildXmlData::GetInstance, CInputKeyHandler::GetInstance, CReservedWordTable::GetInstance, CStringTable::GetInstance, CUIService::GetInstance, CUgcManager::GetInstance, FUN_1401d3200, FUN_14025e7b0, FUN_14028d780, FUN_1404c70f0, FUN_1404cb3e0, FUN_1404d4e40, FUN_1404d4e80, FUN_140710590, FUN_140763e10, FUN_1409404f0, FUN_1409e7dc0, FUN_140a2ff20, FUN_140c30140, FUN_140d73aa0, FUN_140d73c60, FUN_140d73d20, FUN_140d73f20, FUN_140e2dfc0, FUN_1412751f0, FUN_141275260, FUN_1412b90d0, FUN_14151f200, FUN_141924630, FUN_141924680, FUN_1419681b0, FUN_141969040, FUN_141974ed0, FUN_141979f30, FUN_14197d8b0, FUN_141a01800, FUN_141a022a0, FUN_1422b8f40, UIDialog::vfunc_28, WorldService::GetInstance
- Evidence: CGuildManager,CPVPManager,CPvpRankDuelComponent,UIGuildDialog,UIIndividualPvPDialog,UIPvPGuildTeamResultDialog,UIPvPRank; send KMS 0x61 -> GMS 0x62 PVP (shift +1); senders CPVPManager/UIIndividualPvPDialog
- Aliases: PVP

