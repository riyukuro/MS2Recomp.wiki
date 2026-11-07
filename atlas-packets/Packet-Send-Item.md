# Send Item opcode family

## ItemEquip

- Direction: client->server send
- KMS2 value: 0x16
- GMS2 value: 0x16
- Opcode status: confirmed
- Handler: `EquipSlot::vfunc_18` (src/ms2/client/ms2/equipslot.cpp:151; VA 0x14120c320)
- Layout status: partial
- Ordered fields: WriteUInt8 2
- Opaque/helper calls: FUN_1401fb9a0, FUN_140710590, FUN_140a50b50, FUN_140a5d680, FUN_14120d2e0, FUN_14120d560, FUN_141421230
- Evidence: EquipSlot,Unk_Inventory; send KMS 0x16 -> GMS 0x16 ItemEquip (shift +0); senders EquipSlot
- Aliases: —

## ItemMerge

- Direction: client->server send
- KMS2 value: 0x3f
- GMS2 value: 0x40
- Opcode status: confirmed
- Handler: `UIItemMergeOptionDialog::RequestPreview` (src/ms2/client/ms2/uiitemmergeoptiondialog.cpp:980; VA 0x1419d21e0)
- Layout status: partial
- Ordered fields: WriteUInt8 2, WriteInt64 m_nItemUid, WriteInt64 m_nMaterialUid
- Opaque/helper calls: FUN_140710590
- Evidence: UIItemMergeOptionDialog,UIItemMergeRevertDialog; send KMS 0x3f -> GMS 0x40 ItemFusion (shift +1); senders UIItemMergeOptionDialog
- Aliases: ItemFusion

## ItemDismantle

- Direction: client->server send
- KMS2 value: 0x5a
- GMS2 value: 0x5b
- Opcode status: confirmed
- Handler: `CItemBreakManager::SendItemDismantleMode1` (src/ms2/commonfiles/itembreakmanager.cpp:444; VA 0x140533210)
- Layout status: partial
- Ordered fields: Encode1 1, Encode4 arg, Encode4 count
- Opaque/helper calls: FUN_14020ae50, FUN_140710590
- Evidence: CItemBreakManager; send KMS 0x5a -> GMS 0x5b ItemDismantle (shift +1); senders CItemBreakManager
- Aliases: RequestItemBreak

## ItemSocketSystem

- Direction: client->server send
- KMS2 value: 0x88
- GMS2 value: 0x89
- Opcode status: confirmed
- Handler: `SendItemSocketSystem` (src/ms2/commonfiles/itemsocketsystemutil.cpp:1196; VA 0x14062abb0)
- Layout status: partial
- Ordered fields: Encode1 8
- Opaque/helper calls: FUN_140628840, FUN_140710590, FUN_141425750, FUN_141a02e50, FUN_141a02f10
- Evidence: FUN_14062abb0,ItemSocketSystemPageGemStoneManage,ItemSocketSystemPageGemStoneUpgrade,ItemSocketSystemPageGemstoneSwap,It; send KMS 0x88 -> GMS 0x89 ItemSocketSystem (shift +1); senders ItemSocketSystemPage*
- Aliases: —

## ItemSocketScroll

- Direction: client->server send
- KMS2 value: 0x8b
- GMS2 value: 0x8c
- Opcode status: confirmed
- Handler: `UIItemSocketScrollDialog::SendItemSocketScroll` (src/ms2/client/ms2/uiitemsocketscrolldialog.cpp:519; VA 0x140f670e0)
- Layout status: partial
- Ordered fields: WriteUInt8 1
- Opaque/helper calls: FUN_14062a040, FUN_140710590
- Evidence: UIItemSocketScrollDialog; send KMS 0x8b -> GMS 0x8c ItemSocketScroll (shift +1); senders UIItemSocketScrollDialog
- Aliases: —

## ItemRepack

- Direction: client->server send
- KMS2 value: 0x8c
- GMS2 value: 0x8d
- Opcode status: confirmed
- Handler: `UIItemRePackingScrollDialog::vfunc_28` (src/ms2/client/ms2/uiitemrepackingscrolldialog.cpp:258; VA 0x140f61b60)
- Layout status: partial
- Ordered fields: WriteUInt8 1, WriteInt64 m_nOwner, WriteInt64 nTarget
- Opaque/helper calls: FUN_140527840, FUN_140710590, FUN_140718370, FUN_140a5d680, FUN_140a5f180, FUN_140f62710, UIDialog::vfunc_28
- Evidence: UIItemRePackingScrollDialog; send KMS 0x8c -> GMS 0x8d ItemRepack (shift +1); senders UIItemRePackingScrollDialog
- Aliases: ItemRepackage

## ItemCompare

- Direction: client->server send
- KMS2 value: 0x8f
- GMS2 value: 0x90
- Opcode status: confirmed
- Handler: `UIItemCreateDialog::FUN_1419b53d0` (src/ms2/client/ms2/uiitemcreatedialog.cpp:482; VA 0x1419b53d0)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: FUN_14053f870, FUN_140710590
- Evidence: UIItemCreateDialog::FUN_1419b53d0 (OnCompareItem callback) COutPacket(0x8f) CCCompareItemPacket; twin of 0x9a OnRepeatItem; shift +1
- Aliases: —

## ItemRepeat

- Direction: client->server send
- KMS2 value: 0x9a
- GMS2 value: 0x9b
- Opcode status: by-model
- Handler: `UIItemCreateDialog::FUN_1419b54a0` (src/ms2/client/ms2/uiitemcreatedialog.cpp:496; VA 0x1419b54a0)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: FUN_14053f870, FUN_140710590
- Evidence: UIItemCreateDialog; shift +1
- Aliases: —

## ItemExchangeScroll

- Direction: client->server send
- KMS2 value: 0x9b
- GMS2 value: 0x9c
- Opcode status: confirmed
- Handler: `ItemExchangeSlot::vfunc_18` (src/ms2/client/ms2/itemexchangeslot.cpp:87; VA 0x140b6c9e0)
- Layout status: partial
- Ordered fields: WriteUInt8 0, WriteInt64 m_nTarget
- Opaque/helper calls: FUN_140710590, FUN_140a50b50, FUN_140a5d680
- Evidence: ItemExchangeSlot,UIItemExchangeScrollDialog; send KMS 0x9b -> GMS 0x9c ItemExchangeScroll (shift +1); senders UIItemExchangeScrollDialog
- Aliases: ItemExchange

## ItemBillboard

- Direction: client->server send
- KMS2 value: 0x9e
- GMS2 value: 0x9f
- Opcode status: confirmed
- Handler: `UIItemBillBoardDialog::SendItemBillboard` (src/ms2/client/ms2/uiitembillboarddialog.cpp:571; VA 0x140c33fd0)
- Layout status: partial
- Ordered fields: WriteUInt8 8, WriteInt64 m_info.owner
- Opaque/helper calls: FUN_140710590
- Evidence: UIItemBillBoardDialog,UIMessenger; send KMS 0x9e -> GMS 0x9f ItemBillboard (shift +1); senders UIItemBillBoardDialog
- Aliases: PlayerHost

## ItemExtractionScroll

- Direction: client->server send
- KMS2 value: 0xa0
- GMS2 value: 0xa1
- Opcode status: confirmed
- Handler: `UIItemExtractionScrollDialog::SendItemExtractionScroll` (src/ms2/client/ms2/uiitemextractionscrolldialog.cpp:278; VA 0x140e4a4b0)
- Layout status: partial
- Ordered fields: WriteInt64 m_nScrollUid, WriteInt64 m_nTargetUid
- Opaque/helper calls: FUN_140710590
- Evidence: UIItemExtractionScrollDialog; send KMS 0xa0 -> GMS 0xa1 ItemExtractionScroll (shift +1); senders UIItemExtractionScrollDialog
- Aliases: ItemExtraction

