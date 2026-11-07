# Recv Item opcode family

## ItemPutOnOrOff

- Direction: server->client receive
- KMS2 value: 0x20
- GMS2 value: 0x20
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnItemPutOnOrOff` (src/ms2/client/ms2/scenestategame.cpp:2575; VA 0x141712fb0)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt64  [branch/loop context], ReadInt64  [branch/loop context], ReadInt32  [branch/loop context], ReadInt64 , ReadUInt8 , ReadUInt8 
- Opaque/helper calls: FUN_140222f60, FUN_140a621c0, FUN_140a62920, FUN_140a6a840, FUN_1416561a0, WorldService::GetInstance
- Evidence: game:FUN_141712fb0; user; shift 0; modes 3/3
- Aliases: —

## ItemInventory

- Direction: server->client receive
- KMS2 value: 0x21
- GMS2 value: 0x21
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnItemInventory` (src/ms2/client/ms2/scenestategame.cpp:2806; VA 0x141713fb0)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt32  [branch/loop context], ReadInt32  [branch/loop context], ReadInt64 , ReadInt16 , ReadInt32 , ReadInt64  [branch/loop context], ReadInt32 , ReadUnicodeString , ReadInt16  [branch/loop context], ReadInt32 , ReadInt64 , ReadInt16 , ReadInt32 , ReadInt64  [branch/loop context], ReadInt64  [branch/loop context], ReadInt32 , ReadInt64 , ReadInt16 , ReadUInt8  [branch/loop context], ReadInt32 , ReadInt64  [branch/loop context], ReadInt32  [branch/loop context], ReadInt32  [branch/loop context], ReadInt16 , ReadInt32  [branch/loop context], ReadInt16 
- Opaque/helper calls: FUN_140166410, FUN_140523c40, FUN_140524eb0, FUN_1405268d0, FUN_140526b70, FUN_140526b90, FUN_140527840, FUN_140529500, FUN_140a5ca60, FUN_140a5cb80, FUN_140a5d120, FUN_140a5d390, FUN_140a5d680, FUN_140a60280, FUN_140a6a840, FUN_140d73aa0, FUN_140d73bc0, FUN_140d86260, FUN_141275260, FUN_141276180, FUN_141527eb0, FUN_141715860, FUN_141999de0, FUN_141add1f0, Unk_SSGFormatMsg, WorldService::GetInstance
- Evidence: game:FUN_141713fb0; user; shift 0; s_item_err_*, item decode
- Aliases: —

## ItemPutOn

- Direction: server->client receive
- KMS2 value: 0x25
- GMS2 value: 0x25
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnItemPutOn` (src/ms2/client/ms2/scenestategame.cpp:3080; VA 0x141716680)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: CUserMail::FUN_1408e57f0, FUN_140166410, FUN_140222f60, FUN_140523c40, FUN_140524eb0, FUN_140526c10, FUN_14052a130, FUN_1407a8100, FUN_140a6a840, FUN_1412751f0, FUN_14151f890, FUN_1419f8120, FUN_1419f8470, WorldService::GetInstance
- Evidence: game:FUN_141716680; user; shift 0; s_msg_item_auto_*
- Aliases: —

## ItemPutOff

- Direction: server->client receive
- KMS2 value: 0x26
- GMS2 value: 0x26
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnItemPutOff` (src/ms2/client/ms2/scenestategame.cpp:3144; VA 0x141716b60)
- Layout status: partial
- Ordered fields: ReadInt32 , ReadInt64 
- Opaque/helper calls: CUserMail::FUN_1408e57f0, FUN_140a6a840, FUN_141655b80, WorldService::GetInstance
- Evidence: game:FUN_141716b60; user; shift 0; layout 2
- Aliases: —

## ItemSkinPutOn

- Direction: server->client receive
- KMS2 value: 0x27
- GMS2 value: 0x27
- Opcode status: by-model
- Handler: `CSceneStateGame::FUN_141716d10` (src/ms2/client/ms2/scenestategame.cpp:3167; VA 0x141716d10)
- Layout status: partial
- Ordered fields: ReadInt32 , ReadInt32 , ReadInt64 , ReadInt32 , ReadInt32 
- Opaque/helper calls: FUN_140523c40, FUN_140524eb0, FUN_140526b70, FUN_140a6a840, FUN_1416561c0, WorldService::GetInstance
- Evidence: game:FUN_141716d10; user; shift 0; item decode
- Aliases: —

## ItemSkinPutOff

- Direction: server->client receive
- KMS2 value: 0x28
- GMS2 value: 0x28
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnItemSkinPutOff` (src/ms2/client/ms2/scenestategame.cpp:3196; VA 0x141717000)
- Layout status: partial
- Ordered fields: ReadInt32 , ReadInt64 
- Opaque/helper calls: FUN_140a6a840, FUN_141655b80, FUN_1416561c0, WorldService::GetInstance
- Evidence: game:FUN_141717000; user; shift 0; layout 2
- Aliases: —

## ItemDrop

- Direction: server->client receive
- KMS2 value: 0x29
- GMS2 value: 0x29
- Opcode status: by-model
- Handler: `CSceneStateGame::FUN_141717560` (src/ms2/client/ms2/scenestategame.cpp:3263; VA 0x141717560)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: —
- Evidence: game:FUN_141717560; user; shift 0
- Aliases: —

## ItemUpdate

- Direction: server->client receive
- KMS2 value: 0x2a
- GMS2 value: 0x2a
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnItemUpdate` (src/ms2/client/ms2/scenestategame.cpp:3214; VA 0x141717140)
- Layout status: partial
- Ordered fields: ReadInt32 , ReadInt64 
- Opaque/helper calls: FUN_140524eb0, FUN_140a6a840, FUN_1411dd1c0, WorldService::GetInstance
- Evidence: game:FUN_141717140; user; shift 0; CEquipItem
- Aliases: ItemExtraData

## ItemMerge

- Direction: server->client receive
- KMS2 value: 0x74
- GMS2 value: 0x76
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnItemFusion` (src/ms2/client/ms2/scenestategame.cpp:5906; VA 0x141729ce0)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt64  [branch/loop context], ReadInt32  [branch/loop context], ReadInt32 , ReadInt32 , ReadInt16  [branch/loop context], ReadInt64  [branch/loop context]
- Opaque/helper calls: FUN_140524eb0, FUN_140a5d680, FUN_140e4cda0, FUN_14123a9b0, FUN_1416561a0, FUN_1419be700, FUN_1419d0ef0, FUN_1419d11b0, FUN_1419d12f0, FUN_1419d1490, FUN_1419d1ad0, FUN_1419d1d20, WorldService::GetInstance
- Evidence: game:FUN_141729ce0; user; shift 2; UIItemMergeOptionDialog/UIItemMergeRevertDialog
- Aliases: ItemFusion

## ItemDismantle

- Direction: server->client receive
- KMS2 value: 0x96
- GMS2 value: 0x98
- Opcode status: by-model
- Handler: `CSceneStateGame::FUN_141731ac0` (src/ms2/client/ms2/scenestategame.cpp:3715; VA 0x141731ac0)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: FUN_1409c4b20
- Evidence: game:FUN_141731ac0; user; shift 2
- Aliases: ItemBreak

## ItemEnchant

- Direction: server->client receive
- KMS2 value: 0x97
- GMS2 value: 0x99
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnItemEnchant` (src/ms2/client/ms2/scenestategame.cpp:6100; VA 0x141732b20)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt64  [branch/loop context], ReadInt64  [branch/loop context], ReadInt64  [branch/loop context], ReadInt16  [branch/loop context]
- Opaque/helper calls: FUN_140524eb0, FUN_1405278a0, FUN_14058d5c0, FUN_140d73ff0, FUN_141275260, FUN_1413b1bc0, FUN_141924630, FUN_141999e00, FUN_1419be700, FUN_1419c1f20, FUN_1419c2e30, FUN_1419c3390, FUN_1419c37f0, FUN_1419c3950, FUN_1419c3b90, FUN_1419c41b0, Unk_AkoMessage
- Evidence: game:FUN_141732b20; user; shift 2; UIItemEnchantDialog, s_itemenchant_*
- Aliases: —

## ItemUse

- Direction: server->client receive
- KMS2 value: 0xab
- GMS2 value: 0xad
- Opcode status: by-model
- Handler: `CSceneStateGame::FUN_141739910` (src/ms2/client/ms2/scenestategame.cpp:8602; VA 0x141739910)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt32  [branch/loop context]
- Opaque/helper calls: FUN_14042cad0, FUN_14053f870, FUN_140938b90, FUN_140d73aa0, FUN_140d73bc0, FUN_140ea5f80, FUN_14173c2d0, FUN_141811980, FUN_141924680
- Evidence: game:FUN_141739910; user; shift +2
- Aliases: CouponUse

## ItemBox

- Direction: server->client receive
- KMS2 value: 0xac
- GMS2 value: 0xae
- Opcode status: by-model
- Handler: `CSceneStateGame::OnItemBox` (src/ms2/client/ms2/scenestategame.cpp:8406; VA 0x141739e40)
- Layout status: partial
- Ordered fields: ReadInt32 , ReadInt32 , ReadInt16 
- Opaque/helper calls: FUN_14053f870, FUN_140c3fa80
- Evidence: game:FUN_141739e40; user; shift +2
- Aliases: ItemUse

## ItemDropNotice

- Direction: server->client receive
- KMS2 value: 0xba
- GMS2 value: 0xbc
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnItemDropNotice` (src/ms2/client/ms2/scenestategame.cpp:8022; VA 0x1417343f0)
- Layout status: partial
- Ordered fields: ReadUnicodeString , ReadInt32 , ReadInt32 , ReadInt64 
- Opaque/helper calls: FUN_140d2e2b0, FUN_1412751b0
- Evidence: game:FUN_1417343f0; user; shift 2; layout 4
- Aliases: DropItemGetMessage

## ItemLock

- Direction: server->client receive
- KMS2 value: 0xdb
- GMS2 value: 0xdd
- Opcode status: by-model
- Handler: `CSceneStateGame::FUN_141731af0` (src/ms2/client/ms2/scenestategame.cpp:3722; VA 0x141731af0)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: FUN_140535310
- Evidence: game:FUN_141731af0; user; shift 2
- Aliases: —

## ItemSocketSystem

- Direction: server->client receive
- KMS2 value: 0xde
- GMS2 value: 0xe0
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnItemSocketSystem` (src/ms2/client/ms2/scenestategame.cpp:4821; VA 0x14173f550)
- Layout status: partial
- Ordered fields: ReadUInt8 
- Opaque/helper calls: FUN_140628a00, FUN_140628be0, FUN_141425750
- Evidence: game:FUN_14173f550; user; shift 2; itemsocketsystemutil
- Aliases: —

## ItemSocketScroll

- Direction: server->client receive
- KMS2 value: 0xe3
- GMS2 value: 0xe5
- Opcode status: by-model
- Handler: `UIItemSocketScrollDialog::FUN_140f64a20` (src/ms2/client/ms2/uiitemsocketscrolldialog.cpp:195; VA 0x140f64a20)
- Layout status: partial
- Ordered fields: ReadUInt8 
- Opaque/helper calls: FUN_140f67170, FUN_140f67650, FUN_141924630
- Evidence: no dispatcher case; user; shift +2
- Aliases: —

## ItemRepackage

- Direction: server->client receive
- KMS2 value: 0xe4
- GMS2 value: 0xe6
- Opcode status: by-model
- Handler: `UIItemRePackingScrollDialog::FUN_140f62020` (src/ms2/client/ms2/uiitemrepackingscrolldialog.cpp:338; VA 0x140f62020)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt64 
- Opaque/helper calls: FUN_140a5d680, FUN_140f62200, FUN_140f625e0, FUN_1412761e0, FUN_141924630
- Evidence: no dispatcher case; user; shift +2
- Aliases: ItemSocketExpansionScroll

## ItemScript

- Direction: server->client receive
- KMS2 value: 0xf5
- GMS2 value: 0xf7
- Opcode status: by-model
- Handler: `CSceneStateGame::OnItemScript` (src/ms2/client/ms2/scenestategame.cpp:6828; VA 0x14173e510)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt32 
- Opaque/helper calls: FUN_140938cd0, FUN_141ac1d10
- Evidence: game:FUN_14173e510; user; shift 2
- Aliases: Fireworks

## ItemExchange

- Direction: server->client receive
- KMS2 value: 0x102
- GMS2 value: 0x104
- Opcode status: by-model
- Handler: `UIItemExchangeScrollDialog::vfunc_79` (src/ms2/client/ms2/uiitemexchangescrolldialog.cpp:206; VA 0x140f51360)
- Layout status: partial
- Ordered fields: ReadUInt8  [branch/loop context], ReadInt16  [branch/loop context]
- Opaque/helper calls: FUN_14070fe80, FUN_140f52ca0, FUN_140f53300, FUN_140f55670, UIDialog::vfunc_79
- Evidence: no dispatcher case; user; shift +2
- Aliases: BuddyEmote

