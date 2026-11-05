# Unnamed/recovery units (src/ms2/unnamed) (0-9 - U)

[Class Atlas](Class-Atlas) · [Class Atlas - unnamed](Class-Atlas---unnamed) · 199 classes.

The vftable tables are the exe RTTI slot tables, one per subobject offset. `In source` is yes when the target VA is an explicit source slot address or the symbol names a virtual declared by the source class. Source virtual declarations are kept on their own table; inherited slots are not repeated.

## _cef_string_utf16_t

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/lib_cef_residue_cx13.cpp:12` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned short*` | `str` |  |
| - | `std::size_t` | `length` |  |

## AdPushEntityBase

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142e4b0b8` · source `src/ms2/unnamed/unit_140e3efd0.h:29` · status full

RTTI `AdPushEntityBase` · TD `0x143a7a028` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nId` |  |
| +0x1c | `bool` | `m_bTick` |  |
| +0x20 | `int` | `m_nKind` |  |

### Vftable `0x142e4b0b8` · subobject +0x0 · 12 slots

COL `0x143277b48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e453f0` | `AdPushEntityBase::~AdPushEntityBase` | - |
| 1 | `0x140e45ed0` | `AdPushEntityBase::vfunc_1` | - |
| 2 | `0x140e454f0` | `AdPushEntityBase::vfunc_2` | - |
| 3 | `0x140e46880` | `AdPushEntityBase::vfunc_3` | - |
| 4 | `0x140e469a0` | `AdPushEntityBase::vfunc_4` | - |
| 5 | `0x140e45b10` | `AdPushEntityBase::vfunc_5` | - |
| 6 | `0x140e45830` | `AdPushEntityBase::vfunc_6` | - |
| 7 | `0x140e459f0` | `AdPushEntityBase::vfunc_7` | - |
| 8 | `0x140e457b0` | `AdPushEntityBase::vfunc_8` | - |
| 9 | `0x140e46cc0` | `AdPushEntityBase::vfunc_9` | - |
| 10 | `0x140e459e0` | `AdPushEntityBase::vfunc_10` | - |
| 11 | `0x140e45fb0` | `AdPushEntityBase::vfunc_11` | - |

Vftable symbol(s): `??_7AdPushEntityBase@@6B@`

## AdPushEntityLimitedBundle

**class** · size 0xa0 (pin) · bases `AdPushEntityBase` (source) · vftable `0x142e4b120` · source `src/ms2/unnamed/unit_140e3efd0.h:80` · status partial

RTTI `AdPushEntityLimitedBundle` · TD `0x143a7a050` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

> // entity classes AdPushEntityBase / AdPushEntityLimitedBundle. Names from the exe's RTTI; member names are inferred from

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `AdPushEntityBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `MS2Ptr<`<br>`UIAdPushLimitedDialog>` | `m_dlg` | the floating (maximized)<br>dialog |
| +0x38 | `MS2Ptr<ASMovieClip>` | `m_badge` | the badge movie clip in<br>the push dialog |
| +0x48 | `bool` | `m_bMinimized` |  |
| +0x4c | `int` | `m_n4c` |  |
| +0x50 | `int` | `m_n50` |  |
| +0x58 | `MS2Ptr<`<br>`Unk_AdMarketItem>` | `m_item` |  |
| +0x68 | `bool` | `m_bShowRemain` |  |
| +0x70 | `__int64` | `m_endTime` |  |
| +0x78 | `__int64` | `m_n78` |  |
| +0x80 | `__int64` | `m_saleEndTime` |  |
| +0x88 | `MS2Ptr<ASTextField>` | `m_remain` | "m_remainTime" |
| +0x98 | `NiPoint2` | `m_max` | where the maximized dialog<br>opens |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | - | `virtual bool vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2(bool bRemove)` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4(Unk_AdXmlNode*`<br>`pRoot, Unk_AdXmlNode* pNode)` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5(Unk_AdXmlNode*`<br>`pNode)` |
| 6 | own | `vfunc_6` | - | `virtual CStringA vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual bool vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8(Scaleform::GFx::`<br>`Value* pValue, ASData* pData)` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual bool vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual bool vfunc_11()` |

### Vftable `0x142e4b120` · subobject +0x0 · 12 slots

COL `0x143277bc8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e45430` | `AdPushEntityLimitedBundle::`<br>`~AdPushEntityLimitedBundle` | - |
| 1 | `0x140e42d40` | `AdPushEntityLimitedBundle::vfunc_1` | yes |
| 2 | `0x140e43340` | `AdPushEntityLimitedBundle::vfunc_2` | yes |
| 3 | `0x140e43430` | `AdPushEntityLimitedBundle::vfunc_3` | yes |
| 4 | `0x140e43590` | `AdPushEntityLimitedBundle::vfunc_4` | yes |
| 5 | `0x140e437f0` | `AdPushEntityLimitedBundle::vfunc_5` | yes |
| 6 | `0x140e43930` | `AdPushEntityLimitedBundle::vfunc_6` | yes |
| 7 | `0x140e439a0` | `AdPushEntityLimitedBundle::vfunc_7` | yes |
| 8 | `0x140e43a00` | `AdPushEntityLimitedBundle::vfunc_8` | yes |
| 9 | `0x140e43ad0` | `AdPushEntityLimitedBundle::vfunc_9` | yes |
| 10 | `0x140e43b30` | `AdPushEntityLimitedBundle::vfunc_10` | yes |
| 11 | `0x140e43bc0` | `AdPushEntityLimitedBundle::vfunc_11` | yes |

Vftable symbol(s): `??_7AdPushEntityLimitedBundle@@6B@`

## AssetLoaderThreadFunctorBases

**struct** · size unknown · bases `efd::ThreadFunctor`, `efd::AssetFactoryManager` (source) · vftable unknown · source `src/ms2/unnamed/lib_efdqos_tail.cpp:46` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `volatile bool` | `m_shutdown` |  |

## AssetLoaderThreadFunctorLayout

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/lib_efdqos_tail.cpp:31` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void**` | `vftable` | ThreadFunctor |
| - | `char` | `pad08[0x08]` |  |
| - | `void**` | `managerVftable` | AssetFactoryManager |
| - | `char` | `pad18[0xd0 - 0x18]` |  |
| - | `volatile bool` | `m_shutdown` |  |

## AtlComModuleCtor

**struct** · size unknown · bases `ATL::_ATL_COM_MODULE` (source) · vftable unknown · source `src/ms2/unnamed/lib_di_atl_cx13.cpp:50` · status partial

flags: unit-local-view, size-unknown

## AtlComModuleDtor

**struct** · size unknown · bases `ATL::_ATL_COM_MODULE` (source) · vftable unknown · source `src/ms2/unnamed/lib_yd_atl.cpp:13` · status partial

flags: unit-local-view, size-unknown

## AtlWinModuleCtor

**struct** · size unknown · bases `ATL::_ATL_WIN_MODULE` (source) · vftable unknown · source `src/ms2/unnamed/lib_di_atl_cx13.cpp:69` · status partial

flags: unit-local-view, size-unknown

## AtlWinModuleDtor

**struct** · size unknown · bases `ATL::_ATL_WIN_MODULE` (source) · vftable unknown · source `src/ms2/unnamed/lib_yd_atl.cpp:22` · status partial

flags: unit-local-view, size-unknown

## BaseOption

**class** · size 0x20 (pin) · bases `CPtred` (source) · vftable `0x142d15a18` · source `src/ms2/unnamed/unit_140266860_sharedptredrecords.cpp:39` · status full

RTTI `BaseOption` · TD `0x143a553f0` · 1 RTTI vftables, 1 slots · flags: unit-local-view, rtti-vftables

> // RTTI BaseOption, 0x20 bytes: one value (an int; the float view is value / 1000).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nValue` |  |
| +0x1c | `int` | `m_nIndex` |  |

### Vftable `0x142d15a18` · subobject +0x0 · 1 slots

COL `0x143229048` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14027fa30` | `Unk_ScalarDeletingDtor` | - |

Vftable symbol(s): `??_7BaseOption@@6B@`

*Other unit-local views:* `src/ms2/commonfiles/itemenchantinfo.h:51`

## CAdditionalEvent

**struct** · size 0x48 (pin) · bases `CPtred` (source) · vftable `0x142d159f8` · source `src/ms2/unnamed/unit_140267670_additionaleffectcontext.cpp:26` · status partial

RTTI `CAdditionalEvent` · TD `0x143a55370` · 1 RTTI vftables, 1 slots · flags: unit-local-view, offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_AEList` | `events` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CAdditionalEvent` | - | `virtual ~CAdditionalEvent()` |

### Vftable `0x142d159f8` · subobject +0x0 · 1 slots

COL `0x143228ec8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14027fab0` | `Unk_ScalarDeletingDtor` | - |

Vftable symbol(s): `??_7CAdditionalEvent@@6B@`

*Other unit-local views:* `src/ms2/commonfiles/commonstruct_2.cpp:683`, `src/ms2/placeholder/commonstructptred.h:74`

## CCItemSocketSystemPacket::ForceFillIngredient

**class** · size 0x20 (pin) · namespace `CCItemSocketSystemPacket` · vftable `0x142d6a050` · source `src/ms2/unnamed/unit_140c4ffa0_itemsocketsystempagesockettransfer.cpp:117` · status full

RTTI `ForceFillIngredient` · TD `0x143a722e0` · 1 RTTI vftables, 1 slots · flags: unit-local-view, rtti-vftables

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `int` | `m_nType` |  |
| +0x0c | `int` | `m_nB` |  |
| +0x10 | `__int64` | `m_nUid` |  |
| +0x18 | `int` | `m_n18` |  |

### Vftable `0x142e09410` · subobject +0x0 · 1 slots

COL `0x143268508` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c54a40` | `ForceFillIngredient::`<br>`CCItemSocketSystemPacket::`<br>`~CCItemSocketSystemPacket` | - |

Vftable symbol(s): `??_7ForceFillIngredient@CCItemRemakeOptionPacket@@6B@`, `??_7ForceFillIngredient@CCItemSocketSystemPacket@@6B@`, `??_7ForceFillIngredient@CCItemExchangeScrollPacket@@6B@`

*Other unit-local views:* `src/ms2/commonfiles/itemsocketsystemutil.cpp:846`, `src/ms2/unnamed/unit_140f6c680_itemsocketsystempagesbase.cpp:310`, `src/ms2/unnamed/unit_140f7d060_itemsocketsystempagesocketunlock.cpp:179`

## CCItemSocketSystemPacket::GemStoneInEquip

**class** · size unknown · namespace `CCItemSocketSystemPacket` · vftable `0x142e84cf0` · source `src/ms2/unnamed/unit_140f6c680_itemsocketsystempagesbase.cpp:339` · status partial

RTTI `GemStoneInEquip` · TD `0x143a7f2b0` · 1 RTTI vftables, 1 slots · flags: unit-local-view, size-unknown, rtti-vftables

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `unsigned __int64` | `m_nUid` | the equipment uid |
| +0x10 | `int` | `m_nSlot` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual bool vfunc_0()` |

### Vftable `0x142e84cf0` · subobject +0x0 · 1 slots

COL `0x143281850` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f7bd70` | `CCItemSocketSystemPacket::GemStoneInEquip::`<br>`vfunc_0` | yes |

Vftable symbol(s): `??_7GemStoneInEquip@CCItemSocketSystemPacket@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_140f7d060_itemsocketsystempagesocketunlock.cpp:159`

## CCItemSocketSystemPacket::GemStoneUpgrade

**class** · size unknown · bases `GemStoneInEquip` (source) · namespace `CCItemSocketSystemPacket` · vftable `0x142e84d00` · source `src/ms2/unnamed/unit_140f6c680_itemsocketsystempagesbase.cpp:346` · status partial

RTTI `GemStoneUpgrade` · TD `0x143a7f358` · 1 RTTI vftables, 1 slots · flags: unit-local-view, size-unknown, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CCItemSocketSystemPacket::`<br>`GemStoneInEquip` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_nGemUid` |  |

### Vftable `0x142e84d00` · subobject +0x0 · 1 slots

COL `0x143281878` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f7bd70` | `CCItemSocketSystemPacket::GemStoneInEquip::`<br>`vfunc_0` | yes |

Vftable symbol(s): `??_7GemStoneUpgrade@CCItemSocketSystemPacket@@6B@`

## CCItemSocketSystemPacket::GemStoneUpgradeResult

**class** · size unknown · bases `GemStoneInEquip` (source) · namespace `CCItemSocketSystemPacket` · vftable `0x142e84d10` · source `src/ms2/unnamed/unit_140f6c680_itemsocketsystempagesbase.cpp:351` · status partial

RTTI `GemStoneUpgradeResult` · TD `0x143a7f3a0` · 1 RTTI vftables, 1 slots · flags: unit-local-view, size-unknown, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CCItemSocketSystemPacket::`<br>`GemStoneInEquip` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `MS2Ptr<TSocketGemStoneInfo>` | `m_spInfo` |  |
| +0x28 | `__int64` | `m_nGemUid` |  |
| +0x30 | `int` | `m_nGrade` |  |
| +0x34 | `bool` | `m_bSuccess` |  |

### Vftable `0x142e84d10` · subobject +0x0 · 1 slots

COL `0x1432818f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f7bd70` | `CCItemSocketSystemPacket::GemStoneInEquip::`<br>`vfunc_0` | yes |

Vftable symbol(s): `??_7GemStoneUpgradeResult@CCItemSocketSystemPacket@@6B@`

## CCItemSocketSystemPacket::SelectItem

**class** · size 0x20 (scan) · bases `GemStoneInEquip` (source) · namespace `CCItemSocketSystemPacket` · vftable `0x142e84d20` · source `src/ms2/unnamed/unit_140f6c680_itemsocketsystempagesbase.cpp:359` · status partial

RTTI `SelectItem` · TD `0x143a7f3e8` · 1 RTTI vftables, 2 slots · flags: unit-local-view, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CCItemSocketSystemPacket::`<br>`GemStoneInEquip` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_nGemUid` |  |

### Vftable `0x142e84d20` · subobject +0x0 · 2 slots

COL `0x143281978` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f7bd70` | `CCItemSocketSystemPacket::GemStoneInEquip::`<br>`vfunc_0` | yes |
| 1 | `0x140f7b850` | `SelectItem::CCItemSocketSystemPacket::`<br>`~CCItemSocketSystemPacket` | - |

Vftable symbol(s): `??_7SelectItem@CCItemSocketSystemPacket@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_140f7d060_itemsocketsystempagesocketunlock.cpp:166`

## CCItemSocketSystemPacket::SelectItemResult

**class** · size 0x28 (scan) · bases `GemStoneInEquip` (source) · namespace `CCItemSocketSystemPacket` · vftable `0x142e84d38` · source `src/ms2/unnamed/unit_140f6c680_itemsocketsystempagesbase.cpp:365` · status partial

RTTI `SelectItemResult` · TD `0x143a7f270` · 1 RTTI vftables, 2 slots · flags: unit-local-view, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CCItemSocketSystemPacket::`<br>`GemStoneInEquip` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_nGemUid` |  |
| +0x20 | `float` | `m_fProb` |  |

### Vftable `0x142e84d38` · subobject +0x0 · 2 slots

COL `0x143281648` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f7bd70` | `CCItemSocketSystemPacket::GemStoneInEquip::`<br>`vfunc_0` | yes |
| 1 | `0x140f7b890` | `SelectItemResult::CCItemSocketSystemPacket::`<br>`~CCItemSocketSystemPacket` | - |

Vftable symbol(s): `??_7SelectItemResult@CCItemSocketSystemPacket@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_140f7d060_itemsocketsystempagesocketunlock.cpp:172`

## cef_string_t

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/lib_cef_tail.cpp:450` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `const unsigned short*` | `str` |  |
| - | `size_t` | `length` |  |

## CefString16

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/lib_cef_tail.cpp:454` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `const void* const*` | `vt` |  |
| - | `cef_string_t*` | `str` |  |
| - | `bool` | `owner` |  |

## CefStringBase

**class** · size unknown · vftable unknown · source `src/ms2/unnamed/lib_cef_residue_cx13.cpp:29` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `struct_type*` | `string_` |  |
| - | `bool` | `owner_` |  |

## CefStringTransferCx13

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/lib_cef_residue_cx13.cpp:62` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `std::uint8_t` | `head[0x20]` |  |
| - | `CefStringUTF16` | `first` |  |
| - | `CefStringUTF16` | `second` |  |

## CefStrmObj

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/lib_cef_tail.cpp:223` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `void* volatile` | `vptr` |  |
| +0x08 | `void* volatile` | `vbptr` | (vbtable; [1] = virtual base offset) |
| +0x10 | `volatile int` | `state` |  |
| - | `char` | `pad_14[0xc]` |  |
| +0x20 | `void*` | `iosVptr` |  |

## CefV8ExceptionCToCpp

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/lib_cef_tail.cpp:499` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `pad[8]` |  |

## CefV8ExceptionStruct

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/lib_cef_tail.cpp:498` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `size_t` | `size` |  |
| - | `void*` | `base[3]` |  |

## CefVBase

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/lib_cef_tail.cpp:231` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `pad_0` |  |
| - | `int` | `adj` | +4 |
| - | `void*` | `vptr` | +8 |

## CEnchantOption

**class** · size 0x68 (pin) · bases `CPtred` (source) · vftable `0x142f5fb18` · source `src/ms2/unnamed/unit_14058d5c0_enchantoption.cpp:12` · status full

RTTI `name` · TD `0x143a94d30` · 1 RTTI vftables, 1 slots · flags: unit-local-view, rtti-vftables

> // Recovered from MapleStory2.exe KMS2_DEV x64 (2022-04-13). CEnchantOption (RTTI name, 0x68 bytes: CPtred, a value at

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_n18` |  |
| +0x20 | `Unk_EnchantMap` | `m_options` | option id -> option |

### Vftable `0x142f5fb18` · subobject +0x0 · 1 slots

COL `0x1432b2fc8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417475f0` | `CEnchantOption::~CEnchantOption` | - |

Vftable symbol(s): `??_7CEnchantOption@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:6066`, `src/ms2/client/ms2/uiitemenchantdialog.cpp:247`

## CFieldBannerData

**class** · size 0x70 (pin) · bases `CPtred`, `CValidData<CFieldBannerData>` (source) · vftable `0x142ced0d0` (base subobject) · source `src/ms2/unnamed/unit_1401b6d10.h:46` · status partial

RTTI `CFieldBannerData` · TD `0x143a54110` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CFieldBannerData>` | 24 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` |  |
| +0x20 | `unsigned` | `m_nId` | "id" |
| +0x24 | `unsigned` | `m_nField` | "field" |
| +0x28 | `int` | `m_nAd` | "ad" |
| +0x2c | `int` | `m_nSize` | "size" (default 0x80) |
| +0x30 | `bool` | `m_bAdmin` | "admin" |
| +0x38 | `CStringA` | `m_strDefault` | "default" |
| +0x40 | `CStringA` | `m_strWebOpenURL` | "webOpenURL" |
| +0x48 | `bool` | `m_bManage` | "isManage" |
| +0x49 | `bool` | `m_bVisible` | "isVisible" (default<br>true) |
| +0x50 | `ATL::CAtlArray<`<br>`__int64>` | `m_hourly` | 24 entries (the "price"<br>list) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CFieldBannerData` | `0x1401b6e00` | `virtual`<br>`~CFieldBannerData()` |

### Vftable `0x142ced0d0` · subobject +0x0 · 1 slots

COL `0x1432262c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401b8180` | `CFieldBannerData::~CFieldBannerData` | yes |

### Vftable `0x142ced0e0` · subobject +0x18 · 1 slots

COL `0x1432263c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401b80b0` | `CFieldBannerData::~CFieldBannerData` | yes |

Vftable symbol(s): `??_7CFieldBannerData@@6BCPtred@@@`, `??_7CFieldBannerData@@6B?$CValidData@VCFieldBannerData@@@@@`

## CHiddenStringA

**class** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_140841c70_hiddenstringcomdatinternals.cpp:25` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `std::string` | `m_text` |  |

## CHiddenStringW

**class** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_140841c70_hiddenstringcomdatinternals.cpp:33` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `std::wstring` | `m_text` |  |

## ChromaSDK::ChromaEffectBase

**class** · size 0x30 (pin) · namespace `ChromaSDK` · vftable `0x142dce890` · source `src/ms2/unnamed/unit_140a93d00.h:20` · status full

RTTI `ChromaEffectBase` · TD `0x143a6ba10` · 1 RTTI vftables, 6 slots · 6 recovered slots · flags: rtti-vftables

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `std::vector<RZEFFECTID>` | `m_effects` |  |
| +0x20 | `size_t` | `m_nFrame` |  |
| +0x28 | `DWORD` | `m_dwNextTick` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ChromaEffectBase` | `0x140a93d50` | `virtual`<br>`~ChromaEffectBase()` |
| 1 | own | `GetInterval` | `0x140a94360` | `virtual DWORD`<br>`GetInterval()` |
| 2 | own | `OnEnter` | `0x140a93e00` | `virtual void OnEnter(`<br>`int nPrevState)` |
| 3 | own | `Clear` | `0x140a93e20` | `virtual void Clear()` |
| 4 | own | `Create` | - | `virtual void Create() =`<br>`0` |
| 5 | own | `Play` | `0x140a93ee0` | `virtual void Play()` |

### Vftable `0x142dce890` · subobject +0x0 · 6 slots

COL `0x14325b868` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a94310` | `ChromaEffectBase::ChromaSDK::~ChromaSDK` | - |
| 1 | `0x140a94360` | `ChromaSDK::ChromaEffectBase::GetInterval` | yes |
| 2 | `0x140a93e00` | `ChromaSDK::ChromaEffectBase::OnEnter` | yes |
| 3 | `0x140a93e20` | `ChromaSDK::ChromaEffectBase::Clear` | yes |
| 4 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 5 | `0x140a93ee0` | `ChromaSDK::ChromaEffectBase::Play` | yes |

Vftable symbol(s): `??_7ChromaEffectBase@ChromaSDK@@6B@`

## ChromaSDK::ChromaEffectCharacter

**class** · size 0x38 (pin) · bases `ChromaEffectBase` (source) · namespace `ChromaSDK` · vftable `0x142dce8f0` · source `src/ms2/unnamed/unit_140a93d00.h:39` · status partial

RTTI `ChromaEffectCharacter` · TD `0x143a6ba48` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ChromaSDK::`<br>`ChromaEffectBase` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `COLORREF` | `m_color` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ChromaEffectCharacter` | `0x140a948a0` | `virtual`<br>`~ChromaEffectCharacter(`<br>`)` |
| 1 | own | `GetInterval` | `0x140a95420` | `virtual DWORD`<br>`GetInterval()` |
| 2 | own | `Create` | `0x140a948d0` | `virtual void Create(`<br>`)` |
| 3 | own | `Play` | `0x140a94b30` | `virtual void Play()` |

### Vftable `0x142dce8f0` · subobject +0x0 · 6 slots

COL `0x14325b8e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a953e0` | `ChromaEffectCharacter::ChromaSDK::`<br>`~ChromaSDK` | - |
| 1 | `0x140a95420` | `ChromaSDK::ChromaEffectCharacter::`<br>`GetInterval` | yes |
| 2 | `0x140a93e00` | `ChromaSDK::ChromaEffectBase::OnEnter` | yes |
| 3 | `0x140a93e20` | `ChromaSDK::ChromaEffectBase::Clear` | yes |
| 4 | `0x140a948d0` | `ChromaSDK::ChromaEffectCharacter::Create` | yes |
| 5 | `0x140a94b30` | `ChromaSDK::ChromaEffectCharacter::Play` | yes |

Vftable symbol(s): `??_7ChromaEffectCharacter@ChromaSDK@@6B@`

## ChromaSDK::ChromaEffectCinematic

**class** · size 0x30 (pin) · bases `ChromaEffectBase` (source) · namespace `ChromaSDK` · vftable `0x142dce928` · source `src/ms2/unnamed/unit_140a93d00.h:54` · status partial

RTTI `ChromaEffectCinematic` · TD `0x143a6ba80` · 1 RTTI vftables, 6 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ChromaSDK::`<br>`ChromaEffectBase` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ChromaEffectCinematic` | `0x140a95870` | `virtual`<br>`~ChromaEffectCinematic(`<br>`)` |
| 1 | own | `GetInterval` | `0x140a95a40` | `virtual DWORD`<br>`GetInterval()` |
| 2 | own | `Create` | `0x140a958a0` | `virtual void Create(`<br>`)` |

### Vftable `0x142dce928` · subobject +0x0 · 6 slots

COL `0x14325b960` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a95a00` | `ChromaEffectCinematic::ChromaSDK::`<br>`~ChromaSDK` | - |
| 1 | `0x140a95a40` | `ChromaSDK::ChromaEffectCinematic::`<br>`GetInterval` | yes |
| 2 | `0x140a93e00` | `ChromaSDK::ChromaEffectBase::OnEnter` | yes |
| 3 | `0x140a93e20` | `ChromaSDK::ChromaEffectBase::Clear` | yes |
| 4 | `0x140a958a0` | `ChromaSDK::ChromaEffectCinematic::Create` | yes |
| 5 | `0x140a93ee0` | `ChromaSDK::ChromaEffectBase::Play` | yes |

Vftable symbol(s): `??_7ChromaEffectCinematic@ChromaSDK@@6B@`

## ChromaSDK::ChromaEffectDClear

**class** · size 0x38 (pin) · bases `ChromaEffectBase` (source) · namespace `ChromaSDK` · vftable `0x142dce960` · source `src/ms2/unnamed/unit_140a93d00.h:65` · status partial

RTTI `ChromaEffectDClear` · TD `0x143a6bab8` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ChromaSDK::`<br>`ChromaEffectBase` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_nCenter` | row << 8 \| column |
| +0x34 | `int` | `m_nRepeat` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ChromaEffectDClear` | `0x140a95ab0` | `virtual`<br>`~ChromaEffectDClear()` |
| 1 | own | `OnEnter` | `0x140a95ae0` | `virtual void OnEnter(`<br>`int nPrevState)` |
| 2 | own | `Create` | `0x140a95b20` | `virtual void Create()` |
| 3 | own | `Play` | `0x140a95da0` | `virtual void Play()` |

### Vftable `0x142dce960` · subobject +0x0 · 6 slots

COL `0x14325b9e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a95e30` | `ChromaEffectDClear::ChromaSDK::~ChromaSDK` | - |
| 1 | `0x140a94360` | `ChromaSDK::ChromaEffectBase::GetInterval` | yes |
| 2 | `0x140a95ae0` | `ChromaSDK::ChromaEffectDClear::OnEnter` | yes |
| 3 | `0x140a93e20` | `ChromaSDK::ChromaEffectBase::Clear` | yes |
| 4 | `0x140a95b20` | `ChromaSDK::ChromaEffectDClear::Create` | yes |
| 5 | `0x140a95da0` | `ChromaSDK::ChromaEffectDClear::Play` | yes |

Vftable symbol(s): `??_7ChromaEffectDClear@ChromaSDK@@6B@`

## ChromaSDK::ChromaEffectDeath

**class** · size 0x40 (pin) · bases `ChromaEffectBase` (source) · namespace `ChromaSDK` · vftable `0x142dce998` · source `src/ms2/unnamed/unit_140a93d00.h:80` · status partial

RTTI `ChromaEffectDeath` · TD `0x143a6baf0` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ChromaSDK::`<br>`ChromaEffectBase` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_nCenter` | row << 8 \| column |
| +0x34 | `int` | `m_n34` |  |
| +0x38 | `short` | `m_n38` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ChromaEffectDeath` | `0x140a95ed0` | `virtual`<br>`~ChromaEffectDeath()` |
| 1 | own | `OnEnter` | `0x140a95f00` | `virtual void OnEnter(`<br>`int nPrevState)` |
| 2 | own | `Create` | `0x140a95f40` | `virtual void Create()` |
| 3 | own | `Play` | `0x140a96210` | `virtual void Play()` |

### Vftable `0x142dce998` · subobject +0x0 · 6 slots

COL `0x14325ba60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a962b0` | `ChromaEffectDeath::ChromaSDK::~ChromaSDK` | - |
| 1 | `0x140a94360` | `ChromaSDK::ChromaEffectBase::GetInterval` | yes |
| 2 | `0x140a95f00` | `ChromaSDK::ChromaEffectDeath::OnEnter` | yes |
| 3 | `0x140a93e20` | `ChromaSDK::ChromaEffectBase::Clear` | yes |
| 4 | `0x140a95f40` | `ChromaSDK::ChromaEffectDeath::Create` | yes |
| 5 | `0x140a96210` | `ChromaSDK::ChromaEffectDeath::Play` | yes |

Vftable symbol(s): `??_7ChromaEffectDeath@ChromaSDK@@6B@`

## ChromaSDK::ChromaEffectLoading

**class** · size 0x38 (pin) · bases `ChromaEffectBase` (source) · namespace `ChromaSDK` · vftable `0x142dce9d0` · source `src/ms2/unnamed/unit_140a93d00.h:96` · status partial

RTTI `ChromaEffectLoading` · TD `0x143a6bb28` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ChromaSDK::`<br>`ChromaEffectBase` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_nPattern` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ChromaEffectLoading` | `0x140a96330` | `virtual`<br>`~ChromaEffectLoading(`<br>`)` |
| 1 | own | `GetInterval` | `0x140a96710` | `virtual DWORD`<br>`GetInterval()` |
| 2 | own | `Create` | `0x140a96360` | `virtual void Create(`<br>`)` |
| 3 | own | `Play` | `0x140a96680` | `virtual void Play()` |

### Vftable `0x142dce9d0` · subobject +0x0 · 6 slots

COL `0x14325bae0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a96980` | `ChromaEffectLoading::ChromaSDK::~ChromaSDK` | - |
| 1 | `0x140a96710` | `ChromaSDK::ChromaEffectLoading::GetInterval` | yes |
| 2 | `0x140a93e00` | `ChromaSDK::ChromaEffectBase::OnEnter` | yes |
| 3 | `0x140a93e20` | `ChromaSDK::ChromaEffectBase::Clear` | yes |
| 4 | `0x140a96360` | `ChromaSDK::ChromaEffectLoading::Create` | yes |
| 5 | `0x140a96680` | `ChromaSDK::ChromaEffectLoading::Play` | yes |

Vftable symbol(s): `??_7ChromaEffectLoading@ChromaSDK@@6B@`

## ChromaSDK::ChromaEffectLogo

**class** · size 0x30 (pin) · bases `ChromaEffectBase` (source) · namespace `ChromaSDK` · vftable `0x142dcea08` · source `src/ms2/unnamed/unit_140a93d00.h:111` · status partial

RTTI `ChromaEffectLogo` · TD `0x143a6bb60` · 1 RTTI vftables, 6 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ChromaSDK::`<br>`ChromaEffectBase` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ChromaEffectLogo` | `0x140a96a20` | `virtual`<br>`~ChromaEffectLogo()` |
| 1 | own | `GetInterval` | `0x140a96cd0` | `virtual DWORD`<br>`GetInterval()` |
| 2 | own | `Create` | `0x140a96a50` | `virtual void Create()` |
| 3 | own | `Play` | `0x140a96c30` | `virtual void Play()` |

### Vftable `0x142dcea08` · subobject +0x0 · 6 slots

COL `0x14325bb60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a96c90` | `ChromaEffectLogo::ChromaSDK::~ChromaSDK` | - |
| 1 | `0x140a96cd0` | `ChromaSDK::ChromaEffectLogo::GetInterval` | yes |
| 2 | `0x140a93e00` | `ChromaSDK::ChromaEffectBase::OnEnter` | yes |
| 3 | `0x140a93e20` | `ChromaSDK::ChromaEffectBase::Clear` | yes |
| 4 | `0x140a96a50` | `ChromaSDK::ChromaEffectLogo::Create` | yes |
| 5 | `0x140a96c30` | `ChromaSDK::ChromaEffectLogo::Play` | yes |

Vftable symbol(s): `??_7ChromaEffectLogo@ChromaSDK@@6B@`

## ChromaSDK::ChromaEffectPlaying

**class** · size 0x1e0 (pin) · bases `ChromaEffectBase` (source) · namespace `ChromaSDK` · vftable `0x142dced60` · source `src/ms2/unnamed/unit_140a93d00.h:123` · status partial

RTTI `ChromaEffectPlaying` · TD `0x143a6bc00` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ChromaSDK::`<br>`ChromaEffectBase` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `COLORREF` | `m_keyColor` |  |
| +0x34 | `COLORREF` | `m_blinkColor` |  |
| +0x38 | `COLORREF` | `m_backColor` |  |
| +0x3c | `bool` | `m_bFlash` |  |
| +0x40 | `unsigned` | `m_nHp` |  |
| +0x44 | `unsigned` | `m_nMaxHp` |  |
| +0x48 | `unsigned` | `m_nSp` |  |
| +0x4c | `unsigned` | `m_nMaxSp` |  |
| +0x50 | `bool` | `m_bPressed[KEY_COUNT]` |  |
| +0xe4 | `Cooldown` | `m_cooldowns[COOLDOWN_COUNT]` |  |
| +0x1ac | `RZEFFECTID` | `m_effectId` |  |
| +0x1c0 | `std::set<unsigned>` | `m_set1c0` | unused (0x20-byte<br>nodes, allocate<br>0x140a99d50) |
| +0x1d0 | `std::map<unsigned,`<br>`unsigned __int64>` | `m_map1d0` | unused (0x30-byte<br>nodes, allocate<br>0x140a99d20) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ChromaEffectPlaying` | `0x140a96de0` | `virtual`<br>`~ChromaEffectPlaying(`<br>`)` |
| 1 | own | `GetInterval` | `0x140a985e0` | `virtual DWORD`<br>`GetInterval()` |
| 2 | own | `Create` | `0x140a97300` | `virtual void Create(`<br>`)` |
| 3 | own | `Play` | `0x140a979f0` | `virtual void Play()` |

### Vftable `0x142dced60` · subobject +0x0 · 6 slots

COL `0x14325bbe0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a985a0` | `ChromaEffectPlaying::ChromaSDK::~ChromaSDK` | - |
| 1 | `0x140a985e0` | `ChromaSDK::ChromaEffectPlaying::GetInterval` | yes |
| 2 | `0x140a93e00` | `ChromaSDK::ChromaEffectBase::OnEnter` | yes |
| 3 | `0x140a93e20` | `ChromaSDK::ChromaEffectBase::Clear` | yes |
| 4 | `0x140a97300` | `ChromaSDK::ChromaEffectPlaying::Create` | yes |
| 5 | `0x140a979f0` | `ChromaSDK::ChromaEffectPlaying::Play` | yes |

Vftable symbol(s): `??_7ChromaEffectPlaying@ChromaSDK@@6B@`

*Nested types:* `Cooldown`

## ChromaSDK::ChromaEffectResurrection

**class** · size 0x38 (pin) · bases `ChromaEffectBase` (source) · namespace `ChromaSDK` · vftable `0x142dcee70` · source `src/ms2/unnamed/unit_140a93d00.h:175` · status partial

RTTI `ChromaEffectResurrection` · TD `0x143a6bc38` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ChromaSDK::`<br>`ChromaEffectBase` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_nCenter` | row << 8 \| column |
| +0x34 | `short` | `m_n34` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ChromaEffectResurrection` | `0x140a9a510` | `virtual`<br>`~ChromaEffectResurrection(`<br>`)` |
| 1 | own | `OnEnter` | `0x140a9a540` | `virtual void OnEnter(`<br>`int nPrevState)` |
| 2 | own | `Create` | `0x140a9a580` | `virtual void Create(`<br>`)` |
| 3 | own | `Play` | `0x140a9a800` | `virtual void Play()` |

### Vftable `0x142dcee70` · subobject +0x0 · 6 slots

COL `0x14325bc60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a9a890` | `ChromaEffectResurrection::ChromaSDK::`<br>`~ChromaSDK` | - |
| 1 | `0x140a94360` | `ChromaSDK::ChromaEffectBase::GetInterval` | yes |
| 2 | `0x140a9a540` | `ChromaSDK::ChromaEffectResurrection::`<br>`OnEnter` | yes |
| 3 | `0x140a93e20` | `ChromaSDK::ChromaEffectBase::Clear` | yes |
| 4 | `0x140a9a580` | `ChromaSDK::ChromaEffectResurrection::Create` | yes |
| 5 | `0x140a9a800` | `ChromaSDK::ChromaEffectResurrection::Play` | yes |

Vftable symbol(s): `??_7ChromaEffectResurrection@ChromaSDK@@6B@`

## ChromaSDK::ChromaEffectRipple

**class** · size 0x40 (pin) · bases `ChromaEffectBase` (source) · namespace `ChromaSDK` · vftable `0x142dceea8` · source `src/ms2/unnamed/unit_140a93d00.h:190` · status partial

RTTI `ChromaEffectRipple` · TD `0x143a6bc78` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ChromaSDK::`<br>`ChromaEffectBase` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_nReturnState` |  |
| +0x34 | `unsigned short` | `m_nFieldType` |  |
| +0x38 | `int` | `m_nRepeat` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ChromaEffectRipple` | `0x140a9a940` | `virtual`<br>`~ChromaEffectRipple()` |
| 1 | own | `OnEnter` | `0x140a9a970` | `virtual void OnEnter(`<br>`int nPrevState)` |
| 2 | own | `Create` | `0x140a9a9c0` | `virtual void Create()` |
| 3 | own | `Play` | `0x140a9ad10` | `virtual void Play()` |

### Vftable `0x142dceea8` · subobject +0x0 · 6 slots

COL `0x14325bce0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a9ada0` | `ChromaEffectRipple::ChromaSDK::~ChromaSDK` | - |
| 1 | `0x140a94360` | `ChromaSDK::ChromaEffectBase::GetInterval` | yes |
| 2 | `0x140a9a970` | `ChromaSDK::ChromaEffectRipple::OnEnter` | yes |
| 3 | `0x140a93e20` | `ChromaSDK::ChromaEffectBase::Clear` | yes |
| 4 | `0x140a9a9c0` | `ChromaSDK::ChromaEffectRipple::Create` | yes |
| 5 | `0x140a9ad10` | `ChromaSDK::ChromaEffectRipple::Play` | yes |

Vftable symbol(s): `??_7ChromaEffectRipple@ChromaSDK@@6B@`

## ChromaSDK::ChromaEffectSurviveWinner

**class** · size 0x30 (pin) · bases `ChromaEffectBase` (source) · namespace `ChromaSDK` · vftable `0x142dceee0` · source `src/ms2/unnamed/unit_140a93d00.h:208` · status partial

RTTI `ChromaEffectSurviveWinner` · TD `0x143a6bcb0` · 1 RTTI vftables, 6 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ChromaSDK::`<br>`ChromaEffectBase` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ChromaEffectSurviveWinner` | `0x140a9ae20` | `virtual`<br>`~ChromaEffectSurviveWinner(`<br>`)` |
| 1 | own | `GetInterval` | `0x140a9b080` | `virtual DWORD`<br>`GetInterval()` |
| 2 | own | `OnEnter` | `0x140a9ae50` | `virtual void OnEnter(`<br>`int nPrevState)` |
| 3 | own | `Create` | `0x140a9ae90` | `virtual void Create(`<br>`)` |
| 4 | own | `Play` | `0x140a9af40` | `virtual void Play()` |

### Vftable `0x142dceee0` · subobject +0x0 · 6 slots

COL `0x14325bd60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a9b040` | `ChromaEffectSurviveWinner::ChromaSDK::`<br>`~ChromaSDK` | - |
| 1 | `0x140a9b080` | `ChromaSDK::ChromaEffectSurviveWinner::`<br>`GetInterval` | yes |
| 2 | `0x140a9ae50` | `ChromaSDK::ChromaEffectSurviveWinner::`<br>`OnEnter` | yes |
| 3 | `0x140a93e20` | `ChromaSDK::ChromaEffectBase::Clear` | yes |
| 4 | `0x140a9ae90` | `ChromaSDK::ChromaEffectSurviveWinner::`<br>`Create` | yes |
| 5 | `0x140a9af40` | `ChromaSDK::ChromaEffectSurviveWinner::Play` | yes |

Vftable symbol(s): `??_7ChromaEffectSurviveWinner@ChromaSDK@@6B@`

## ChromaSDK::ChromaEffectTalking

**class** · size 0x30 (pin) · bases `ChromaEffectBase` (source) · namespace `ChromaSDK` · vftable `0x142dcef18` · source `src/ms2/unnamed/unit_140a93d00.h:221` · status partial

RTTI `ChromaEffectTalking` · TD `0x143a6bcf0` · 1 RTTI vftables, 6 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ChromaSDK::`<br>`ChromaEffectBase` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ChromaEffectTalking` | `0x140a9b0d0` | `virtual`<br>`~ChromaEffectTalking(`<br>`)` |
| 1 | own | `GetInterval` | `0x140a9b410` | `virtual DWORD`<br>`GetInterval()` |
| 2 | own | `Create` | `0x140a9b100` | `virtual void Create(`<br>`)` |

### Vftable `0x142dcef18` · subobject +0x0 · 6 slots

COL `0x14325bde0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a9b3d0` | `ChromaEffectTalking::ChromaSDK::~ChromaSDK` | - |
| 1 | `0x140a9b410` | `ChromaSDK::ChromaEffectTalking::GetInterval` | yes |
| 2 | `0x140a93e00` | `ChromaSDK::ChromaEffectBase::OnEnter` | yes |
| 3 | `0x140a93e20` | `ChromaSDK::ChromaEffectBase::Clear` | yes |
| 4 | `0x140a9b100` | `ChromaSDK::ChromaEffectTalking::Create` | yes |
| 5 | `0x140a93ee0` | `ChromaSDK::ChromaEffectBase::Play` | yes |

Vftable symbol(s): `??_7ChromaEffectTalking@ChromaSDK@@6B@`

## ChromaSDK::ChromaLinkEffect

**class** · size 0x1c (pin) · namespace `ChromaSDK` · vftable unknown · source `src/ms2/unnamed/unit_140a93d00.h:232` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `RZEFFECTID` | `m_effectId` |  |
| +0x10 | `unsigned` | `m_nFlags` |  |
| +0x14 | `DWORD` | `m_dwNextTick` |  |
| +0x18 | `unsigned` | `m_nFrame` |  |

## ChromaSDK::ChromaManagerDummy

**class** · size 0x8 (pin) · bases `IChromaManager` (source) · namespace `ChromaSDK` · vftable `0x142dcfb50` · source `src/ms2/unnamed/unit_140a93d00.h:372` · status partial

RTTI `ChromaManagerDummy` · TD `0x143a6bd70` · 1 RTTI vftables, 29 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ChromaSDK::`<br>`IChromaManager` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ChromaManagerDummy` | `0x140aaa710` | `virtual`<br>`~ChromaManagerDummy()` |
| 1 | own | `Initialize` | `0x140aaa740` | `virtual bool`<br>`Initialize()` |

### Vftable `0x142dcfb50` · subobject +0x0 · 29 slots

COL `0x14325c000` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140aaa8c0` | `ChromaManagerDummy::ChromaSDK::~ChromaSDK` | - |
| 1 | `0x140aaa740` | `ChromaSDK::ChromaManagerDummy::Initialize` | yes |
| 2 | `0x140aaa8b0` | `ChromaSDK::ChromaManagerDummy::Finalize` | - |
| 3 | `0x140aaaac0` | `ChromaSDK::ChromaManagerDummy::`<br>`GetKeyboardKey` | - |
| 4 | `0x140aaaa80` | `ChromaSDK::ChromaManagerDummy::`<br>`DeleteReservedEffects` | - |
| 5 | `0x140aaab10` | `ChromaSDK::ChromaManagerDummy::`<br>`ReserveDeleteEffect` | - |
| 6 | `0x140aaa900` | `ChromaSDK::ChromaManagerDummy::OnKeyName` | - |
| 7 | `0x140aaa910` | `ChromaSDK::ChromaManagerDummy::OnKeySkill` | - |
| 8 | `0x140aaaa30` | `ChromaSDK::ChromaManagerDummy::ResetKeys` | - |
| 9 | `0x140aaab00` | `ChromaSDK::ChromaManagerDummy::RefreshKeys` | - |
| 10 | `0x140aaa920` | `ChromaSDK::ChromaManagerDummy::SetState` | - |
| 11 | `0x140aaaab0` | `ChromaSDK::ChromaManagerDummy::GetState` | - |
| 12 | `0x140aaaae0` | `ChromaSDK::ChromaManagerDummy::Pause` | - |
| 13 | `0x140aaab30` | `ChromaSDK::ChromaManagerDummy::Resume` | - |
| 14 | `0x140aaaaf0` | `ChromaSDK::ChromaManagerDummy::SetColorMode` | - |
| 15 | `0x140aaaad0` | `ChromaSDK::ChromaManagerDummy::GetColor` | - |
| 16 | `0x140aaaa50` | `ChromaSDK::ChromaManagerDummy::SetCooldown` | - |
| 17 | `0x140aaaa40` | `ChromaSDK::ChromaManagerDummy::`<br>`ResetCooldown` | - |
| 18 | `0x140aaa950` | `ChromaSDK::ChromaManagerDummy::CreateEffect` | - |
| 19 | `0x140aaa930` | `ChromaSDK::ChromaManagerDummy::`<br>`CreateChromaLinkEffect` | - |
| 20 | `0x140aaa970` | `ChromaSDK::ChromaManagerDummy::`<br>`CreateHeadsetEffect` | - |
| 21 | `0x140aaa990` | `ChromaSDK::ChromaManagerDummy::`<br>`CreateKeyboardEffect` | - |
| 22 | `0x140aaa9b0` | `ChromaSDK::ChromaManagerDummy::`<br>`CreateKeypadEffect` | - |
| 23 | `0x140aaa9d0` | `ChromaSDK::ChromaManagerDummy::`<br>`CreateMouseEffect` | - |
| 24 | `0x140aaa9f0` | `ChromaSDK::ChromaManagerDummy::`<br>`CreateMousepadEffect` | - |
| 25 | `0x140aaaa20` | `ChromaSDK::ChromaManagerDummy::SetEffect` | - |
| 26 | `0x140aaaa10` | `ChromaSDK::ChromaManagerDummy::DeleteEffect` | - |
| 27 | `0x140aaab20` | `ChromaSDK::ChromaManagerDummy::PlayEffect` | - |
| 28 | `0x140aaaa70` | `ChromaSDK::ChromaManagerDummy::RemoveEffect` | - |

Vftable symbol(s): `??_7ChromaManagerDummy@ChromaSDK@@6B@`

## ChromaSDK::ChromaManagerImpl

**class** · size 0x3a8 (pin) · bases `UIStatusEventListener`, `IChromaManager` (source) · namespace `ChromaSDK` · vftable `0x142dcf918` (base subobject) · source `src/ms2/unnamed/unit_140a93d00.h:255` · status partial

RTTI `ChromaManagerImpl` · TD `0x143a6bbc8` · 2 RTTI vftables, 61 slots · flags: vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIStatusEventListener` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `ChromaSDK::`<br>`IChromaManager` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `bool` | `m_bInitialized` |  |
| +0x18 | `HMODULE` | `m_hModule` |  |
| +0x20 | `int` | `m_nState` |  |
| +0x24 | `int` | `m_nPrevState` |  |
| +0x28 | `INIT` | `m_Init` |  |
| +0x30 | `UNINIT` | `m_UnInit` |  |
| +0x38 | `CREATEEFFECT` | `m_CreateEffect` |  |
| +0x40 | `CREATEDEVICEEFFECT` | `m_CreateChromaLinkEffect` |  |
| +0x48 | `CREATEDEVICEEFFECT` | `m_CreateHeadsetEffect` |  |
| +0x50 | `CREATEDEVICEEFFECT` | `m_CreateKeyboardEffect` |  |
| +0x58 | `CREATEDEVICEEFFECT` | `m_CreateKeypadEffect` |  |
| +0x60 | `CREATEDEVICEEFFECT` | `m_CreateMouseEffect` |  |
| +0x68 | `CREATEDEVICEEFFECT` | `m_CreateMousepadEffect` |  |
| +0x70 | `SETEFFECT` | `m_SetEffect` |  |
| +0x78 | `DELETEEFFECT` | `m_DeleteEffect` |  |
| +0x80 | `QUERYDEVICE` | `m_QueryDevice` |  |
| +0x88 | `uintptr_t` | `m_hThread` |  |
| +0x90 | `ChromaEffectBase*` | `m_effects[STATE_COUNT]` |  |
| +0xf0 | `ChromaLinkEffect` | `m_linkEffect` |  |
| +0x110 | `std::vector<`<br>`RZEFFECTID>` | `m_reservedDeletes` |  |
| +0x128 | `int` | `m_keySkills[KEY_SKILL_COUNT]` |  |
| +0x370 | `std::map<int,`<br>`Keyboard::RZKEY>` | `m_keyboardKeys` | DirectInput key -> key |
| +0x380 | `std::map<`<br>`EChromaSDKMouseLED,`<br>`Mouse::RZLED2>` | `m_mouseLeds` |  |
| +0x390 | `bool` | `m_bPaused` |  |
| +0x391 | `bool` | `m_bKeyLock` |  |
| +0x398 | `ChromaColorTable*` | `m_pColorTable` |  |
| +0x3a0 | `int` | `m_nColorMode` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ChromaManagerImpl` | `0x140a9b9f0` | `virtual`<br>`~ChromaManagerImpl()` |
| 1 | own | `vfunc_oa0_3` | `0x140a9bc10` | `virtual void`<br>`vfunc_oa0_3(int nHp,`<br>`int nMaxHp)` |
| 2 | own | `vfunc_oa0_4` | `0x140a9bc70` | `virtual void`<br>`vfunc_oa0_4(int nSp,`<br>`int nMaxSp)` |
| 3 | own | `vfunc_oa0_9` | `0x140a9bcd0` | `virtual void`<br>`vfunc_oa0_9(unsigned`<br>`short nFieldType)` |
| 4 | own | `Initialize` | `0x140a9c8d0` | `virtual bool`<br>`Initialize()` |
| 5 | own | `Finalize` | `0x140a9cee0` | `virtual void Finalize(`<br>`)` |
| 6 | own | `GetKeyboardKey` | `0x140a9bf30` | `virtual int`<br>`GetKeyboardKey(int`<br>`nKey)` |
| 7 | own | `DeleteReservedEffects` | `0x140a9bfb0` | `virtual void`<br>`DeleteReservedEffects(`<br>`)` |
| 8 | own | `ReserveDeleteEffect` | `0x140a9c070` | `virtual void`<br>`ReserveDeleteEffect(`<br>`RZEFFECTID effectId)` |
| 9 | own | `OnKeyName` | `0x140a9c140` | `virtual void`<br>`OnKeyName(const`<br>`CStringW& strName)` |
| 10 | own | `OnKeySkill` | `0x140a9c0b0` | `virtual void`<br>`OnKeySkill(int`<br>`nSkill, bool bKeep)` |
| 11 | own | `ResetKeys` | `0x140a9c1a0` | `virtual void`<br>`ResetKeys(bool`<br>`bForce)` |
| 12 | own | `RefreshKeys` | `0x140a9c210` | `virtual void`<br>`RefreshKeys()` |
| 13 | own | `SetState` | `0x140a9ba90` | `virtual void SetState(`<br>`int nState)` |
| 14 | own | `Pause` | `0x140a9bde0` | `virtual void Pause()` |
| 15 | own | `Resume` | `0x140a9be00` | `virtual void Resume(`<br>`)` |
| 16 | own | `SetColorMode` | `0x140a9c260` | `virtual void`<br>`SetColorMode(int`<br>`nMode)` |
| 17 | own | `GetColor` | `0x140a9c380` | `virtual COLORREF`<br>`GetColor(int nIndex)` |
| 18 | own | `SetCooldown` | `0x140a9bd20` | `virtual void`<br>`SetCooldown(int`<br>`nSlot, int a2, __int64`<br>`a3, float fTime)` |
| 19 | own | `ResetCooldown` | `0x140a9bd90` | `virtual void`<br>`ResetCooldown(int`<br>`nSlot)` |
| 20 | own | `CreateEffect` | `0x140a9c430` | `virtual RZRESULT`<br>`CreateEffect(`<br>`RZDEVICEID DeviceId,`<br>`ChromaSDK::`<br>`EFFECT_TYPE Effect,`<br>`PRZPARAM pParam,`<br>`RZEFFECTID* pEffectId)` |
| 21 | own | `CreateChromaLinkEffect` | `0x140a9c4a0` | `virtual RZRESULT`<br>`CreateChromaLinkEffect(`<br>`int Effect, PRZPARAM`<br>`pParam, RZEFFECTID*`<br>`pEffectId)` |
| 22 | own | `CreateHeadsetEffect` | `0x140a9c4f0` | `virtual RZRESULT`<br>`CreateHeadsetEffect(`<br>`int Effect, PRZPARAM`<br>`pParam, RZEFFECTID*`<br>`pEffectId)` |
| 23 | own | `CreateKeyboardEffect` | `0x140a9c540` | `virtual RZRESULT`<br>`CreateKeyboardEffect(`<br>`int Effect, PRZPARAM`<br>`pParam, RZEFFECTID*`<br>`pEffectId)` |
| 24 | own | `CreateKeypadEffect` | `0x140a9c590` | `virtual RZRESULT`<br>`CreateKeypadEffect(`<br>`int Effect, PRZPARAM`<br>`pParam, RZEFFECTID*`<br>`pEffectId)` |
| 25 | own | `CreateMouseEffect` | `0x140a9c5e0` | `virtual RZRESULT`<br>`CreateMouseEffect(`<br>`int Effect, PRZPARAM`<br>`pParam, RZEFFECTID*`<br>`pEffectId)` |
| 26 | own | `CreateMousepadEffect` | `0x140a9c630` | `virtual RZRESULT`<br>`CreateMousepadEffect(`<br>`int Effect, PRZPARAM`<br>`pParam, RZEFFECTID*`<br>`pEffectId)` |
| 27 | own | `SetEffect` | `0x140a9c680` | `virtual RZRESULT`<br>`SetEffect(RZEFFECTID`<br>`EffectId)` |
| 28 | own | `DeleteEffect` | `0x140a9c6e0` | `virtual RZRESULT`<br>`DeleteEffect(`<br>`RZEFFECTID EffectId)` |
| 29 | own | `PlayEffect` | `0x140a9e9e0` | `virtual RZRESULT`<br>`PlayEffect(RZEFFECTID`<br>`EffectId)` |
| 30 | own | `RemoveEffect` | `0x140a9ea40` | `virtual RZRESULT`<br>`RemoveEffect(`<br>`RZEFFECTID EffectId)` |

### Vftable `0x142dcf918` · subobject +0x0 · 32 slots

COL `0x14325be60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140aa6c40` | `ChromaManagerImpl::ChromaSDK::~ChromaSDK` | - |
| 1 | `0x141b0cc40` | `UIStatusEventListener::vfunc_oa0_1` | yes |
| 2 | `0x140aa6d70` | `UIStatusEventListener::vfunc_oa0_2` | yes |
| 3 | `0x140a9bc10` | `ChromaSDK::ChromaManagerImpl::vfunc_oa0_3` | yes |
| 4 | `0x140a9bc70` | `ChromaSDK::ChromaManagerImpl::vfunc_oa0_4` | yes |
| 5 | `0x140aa6d80` | `UIStatusEventListener::vfunc_oa0_5` | yes |
| 6 | `0x140aa6d90` | `UIStatusEventListener::vfunc_oa0_6` | yes |
| 7 | `0x140aa6de0` | `UIStatusEventListener::vfunc_oa0_7` | yes |
| 8 | `0x140aa6e60` | `UIStatusEventListener::vfunc_oa0_8` | yes |
| 9 | `0x140a9bcd0` | `ChromaSDK::ChromaManagerImpl::vfunc_oa0_9` | yes |
| 10 | `0x140aa6da0` | `UIStatusEventListener::vfunc_oa0_10` | yes |
| 11 | `0x140aa6e50` | `UIStatusEventListener::vfunc_oa0_11` | yes |
| 12 | `0x140aa6ed0` | `UIStatusEventListener::vfunc_oa0_12` | yes |
| 13 | `0x140aa6ee0` | `UIStatusEventListener::vfunc_oa0_13` | yes |
| 14 | `0x140aa6e30` | `UIStatusEventListener::vfunc_oa0_14` | yes |
| 15 | `0x140aa6e40` | `UIStatusEventListener::vfunc_oa0_15` | yes |
| 16 | `0x140aa6dd0` | `UIStatusEventListener::vfunc_oa0_16` | yes |
| 17 | `0x140aa6e10` | `UIStatusEventListener::vfunc_oa0_17` | yes |
| 18 | `0x140aa6e20` | `UIStatusEventListener::vfunc_oa0_18` | yes |
| 19 | `0x140aa6dc0` | `UIStatusEventListener::vfunc_oa0_19` | yes |
| 20 | `0x140aa6e80` | `UIStatusEventListener::vfunc_oa0_20` | yes |
| 21 | `0x140aa6eb0` | `UIStatusEventListener::vfunc_oa0_21` | yes |
| 22 | `0x140aa6f20` | `UIStatusEventListener::vfunc_oa0_22` | yes |
| 23 | `0x140aa6f10` | `UIStatusEventListener::vfunc_oa0_23` | yes |
| 24 | `0x140aa6f30` | `UIStatusEventListener::vfunc_oa0_24` | yes |
| 25 | `0x140aa6f00` | `UIStatusEventListener::vfunc_oa0_25` | yes |
| 26 | `0x140aa6ef0` | `UIStatusEventListener::vfunc_oa0_26` | yes |
| 27 | `0x140aa6e90` | `UIStatusEventListener::vfunc_oa0_27` | yes |
| 28 | `0x140aa6ea0` | `UIStatusEventListener::vfunc_oa0_28` | yes |
| 29 | `0x140aa6ec0` | `UIStatusEventListener::vfunc_oa0_29` | yes |
| 30 | `0x140aa6d50` | `UIStatusEventListener::vfunc_oa0_30` | yes |
| 31 | `0x140aa6d60` | `UIStatusEventListener::vfunc_oa0_31` | yes |

### Vftable `0x142dcfa20` · subobject +0x8 · 29 slots

COL `0x14325bfb0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140aa6bec` | `ChromaManagerImpl::ChromaSDK::~ChromaSDK` | - |
| 1 | `0x140a9c8d0` | `ChromaSDK::ChromaManagerImpl::Initialize` | yes |
| 2 | `0x140a9cee0` | `ChromaSDK::ChromaManagerImpl::Finalize` | yes |
| 3 | `0x140a9bf30` | `ChromaSDK::ChromaManagerImpl::`<br>`GetKeyboardKey` | yes |
| 4 | `0x140a9bfb0` | `ChromaSDK::ChromaManagerImpl::`<br>`DeleteReservedEffects` | yes |
| 5 | `0x140a9c070` | `ChromaSDK::ChromaManagerImpl::`<br>`ReserveDeleteEffect` | yes |
| 6 | `0x140a9c140` | `ChromaSDK::ChromaManagerImpl::OnKeyName` | yes |
| 7 | `0x140a9c0b0` | `ChromaSDK::ChromaManagerImpl::OnKeySkill` | yes |
| 8 | `0x140a9c1a0` | `ChromaSDK::ChromaManagerImpl::ResetKeys` | yes |
| 9 | `0x140a9c210` | `ChromaSDK::ChromaManagerImpl::RefreshKeys` | yes |
| 10 | `0x140a9ba90` | `ChromaSDK::ChromaManagerImpl::SetState` | yes |
| 11 | `0x140aa6d20` | `ChromaSDK::ChromaManagerImpl::GetState` | - |
| 12 | `0x140a9bde0` | `ChromaSDK::ChromaManagerImpl::Pause` | yes |
| 13 | `0x140a9be00` | `ChromaSDK::ChromaManagerImpl::Resume` | yes |
| 14 | `0x140a9c260` | `ChromaSDK::ChromaManagerImpl::SetColorMode` | yes |
| 15 | `0x140a9c380` | `ChromaSDK::ChromaManagerImpl::GetColor` | yes |
| 16 | `0x140a9bd20` | `ChromaSDK::ChromaManagerImpl::SetCooldown` | yes |
| 17 | `0x140a9bd90` | `ChromaSDK::ChromaManagerImpl::ResetCooldown` | yes |
| 18 | `0x140a9c430` | `ChromaSDK::ChromaManagerImpl::CreateEffect` | yes |
| 19 | `0x140a9c4a0` | `ChromaSDK::ChromaManagerImpl::`<br>`CreateChromaLinkEffect` | yes |
| 20 | `0x140a9c4f0` | `ChromaSDK::ChromaManagerImpl::`<br>`CreateHeadsetEffect` | yes |
| 21 | `0x140a9c540` | `ChromaSDK::ChromaManagerImpl::`<br>`CreateKeyboardEffect` | yes |
| 22 | `0x140a9c590` | `ChromaSDK::ChromaManagerImpl::`<br>`CreateKeypadEffect` | yes |
| 23 | `0x140a9c5e0` | `ChromaSDK::ChromaManagerImpl::`<br>`CreateMouseEffect` | yes |
| 24 | `0x140a9c630` | `ChromaSDK::ChromaManagerImpl::`<br>`CreateMousepadEffect` | yes |
| 25 | `0x140a9c680` | `ChromaSDK::ChromaManagerImpl::SetEffect` | yes |
| 26 | `0x140a9c6e0` | `ChromaSDK::ChromaManagerImpl::DeleteEffect` | yes |
| 27 | `0x140a9e9e0` | `ChromaSDK::ChromaManagerImpl::PlayEffect` | yes |
| 28 | `0x140a9ea40` | `ChromaSDK::ChromaManagerImpl::RemoveEffect` | yes |

Vftable symbol(s): `??_7ChromaManagerImpl@ChromaSDK@@6BUIStatusEventListener@@@`, `??_7ChromaManagerImpl@ChromaSDK@@6BIChromaManager@1@@`

## CItemLockManager

**class** · size 0x50 (pin) · bases `TSingleton<CItemLockManager>` (source) · vftable `0x142d69720` · source `src/ms2/unnamed/unit_1406125d0.h:74` · status partial

RTTI `CItemLockManager` · TD `0x143a5fb78` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // CItemLockManager (RTTI .?AVCItemLockManager@@, 0x50 bytes, TSingleton<CItemLockManager> base) and its helper types.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CItemLockManager>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `ATL::CAtlArray<unsigned`<br>`__int64>` | `m_locked` | item uids in the lock slots<br>(0x12 slots) |
| +0x28 | `ATL::CAtlArray<unsigned`<br>`__int64>` | `m_pending` | uids already sent for<br>unlocking |
| +0x48 | `int` | `m_mode` |  |
| - | `int` | `m_pad_4c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CItemLockManager` | - | `virtual ~CItemLockManager()` |

### Vftable `0x142d69720` · subobject +0x0 · 1 slots

COL `0x14323fdc0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140614a10` | `CItemLockManager::~CItemLockManager` | yes |

Vftable symbol(s): `??_7CItemLockManager@@6B@`

## CMeshUpdateGate

**class** · size 0x18 (pin) · vftable unknown · source `src/ms2/unnamed/unit_14176f2a0.h:9` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `float` | `m_fLast` | time of the last pass |
| +0x04 | `float` | `m_fInterval` |  |
| +0x08 | `float` | `m_fDuration` |  |
| +0x0c | `bool` | `m_bActive` |  |
| +0x0d | `bool` | `m_bPending` |  |
| +0x10 | `NiMeshUpdateProcess*` | `m_pProcess` |  |

## CMouseController

**class** · size 0x88 (scan) · bases `TSingleton<CMouseController>` (source) · vftable `0x142dd4748` · source `src/ms2/unnamed/unit_140ad1860.h:24` · status partial

RTTI `name` · TD `0x143a6c4c0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // CMouseController (RTTI name): the singleton that turns mouse input in the 3D world into "click to move / click an NPC,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CMouseController>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `int` | `m_nMode` | 0 off, 1 idle, 2<br>moving, 3 button held |
| +0x0c | `Vector3` | `m_vMove` |  |
| +0x18 | `Vector3` | `m_vDown` | clicked point |
| +0x24 | `Vector3` | `m_vDir` |  |
| +0x30 | `float` | `m_fLastDist` |  |
| +0x34 | `float` | `m_fAccumDist` |  |
| +0x38 | `Unk_IntervalTimer` | `m_tmMove` |  |
| +0x40 | `Unk_IntervalTimer` | `m_tmHold` |  |
| +0x48 | `Unk_IntervalTimer` | `m_tmPick` |  |
| +0x50 | `MS2Ptr<CMouseInteract>` | `m_spCurrent` |  |
| +0x60 | `ATL::CAtlArray<`<br>`MS2Ptr<CMouseInteract>`<br>`>` | `m_arrInteract` |  |
| +0x80 | `int` | `m_nIgnoreRelease` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMouseController` | `0x140ad1d20` | `virtual`<br>`~CMouseController()` |

### Vftable `0x142dd4748` · subobject +0x0 · 1 slots

COL `0x14325d260` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ad4810` | `CMouseController::~CMouseController` | yes |

Vftable symbol(s): `??_7CMouseController@@6B@`

## CNMCRChatRoom

**class** · size 0x4f0 (pin) · vftable `0x142f43708` · source `src/ms2/unnamed/unit_1415cd8a0.h:9` · status partial

RTTI `CNMCRChatRoom` · TD `0x143a91838` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `unsigned` | `m_uSerialKey` |  |
| +0x10 | `CNMChatRoomInfoEx` | `m_roomInfo` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMCRChatRoom` | `0x1415cd8f0` | `virtual ~CNMCRChatRoom()` |

### Vftable `0x142f43708` · subobject +0x0 · 1 slots

COL `0x1432abd48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f4e10` | `NMScalarDelete_1415f4e10` | - |

Vftable symbol(s): `??_7CNMCRChatRoom@@6B@`

## CNMSerializable

**class** · size 0x10 (pin) · vftable `0x142f3bd18` · source `src/ms2/unnamed/unit_1415eb200.h:10` · status full

RTTI `CNMSerializable` · TD `0x143a8df68` · 1 RTTI vftables, 8 slots · 8 recovered slots · flags: rtti-vftables

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `unsigned short` | `m_wSignature` | signature ("vU" = 0x7576) |
| +0x0a | `unsigned char` | `m_bKind` |  |
| +0x0b | `unsigned char` | `m_bFormat` |  |
| +0x0c | `unsigned char` | `m_bFlag` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()` |

### Vftable `0x142f3bd18` · subobject +0x0 · 8 slots

COL `0x1432a1d38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f8c10` | `NMScalarDelete_1415f8c10` | - |
| 1 | `0x14156c950` | `CNMSerializable::Encode` | - |
| 2 | `0x14156c910` | `CNMSerializable::EncodeFramed` | - |
| 3 | `0x14156c930` | `CNMSerializable::EncodeDispatch` | - |
| 4 | `0x14156c9b0` | `CNMSerializable::Decode` | - |
| 5 | `0x14156c970` | `CNMSerializable::DecodeFramed` | - |
| 6 | `0x14156c990` | `CNMSerializable::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |

Vftable symbol(s): `??_7CNMSerializable@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415eef30.cpp:13`, `src/ms2/placeholder/nmfunc.h:20`

## CNMSingleton

**class** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_1415e2390.cpp:152` · status partial

flags: unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMSingleton` | - | `virtual ~CNMSingleton()` |

*Other unit-local views:* `src/ms2/unnamed/unit_1415eb4d0.cpp:34`, `src/ms2/unnamed/unit_1415ef130.cpp:14`

## CNMVirtualUserInfo

**class** · size 0x490 (pin) · bases `CNMSerializable` (source) · vftable `0x142f3c010` · source `src/ms2/unnamed/unit_1415eb200.h:34` · status full

RTTI `CNMVirtualUserInfo` · TD `0x143a8e1a8` · 1 RTTI vftables, 8 slots · 8 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `char` | `m_18[0x40]` |  |
| +0x58 | `char` | `m_58[0x40]` |  |
| +0x98 | `char` | `m_98[0x3e8]` |  |
| +0x480 | `int` | `m_480` |  |
| +0x484 | `int` | `m_484` |  |
| +0x488 | `int` | `m_488` |  |
| +0x48c | `int` | `m_48c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()` |

### Vftable `0x142f3c010` · subobject +0x0 · 8 slots

COL `0x1432a23d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f9110` | `CNMVirtualUserInfo::vfunc_0` | yes |
| 1 | `0x14156f0f0` | `CNMVirtualUserInfo::Encode` | - |
| 2 | `0x14156f030` | `CNMVirtualUserInfo::EncodeFramed` | - |
| 3 | `0x14156f090` | `CNMVirtualUserInfo::EncodeDispatch` | - |
| 4 | `0x14156f2d0` | `CNMVirtualUserInfo::Decode` | - |
| 5 | `0x14156f1e0` | `CNMVirtualUserInfo::DecodeFramed` | - |
| 6 | `0x14156f270` | `CNMVirtualUserInfo::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |

Vftable symbol(s): `??_7CNMVirtualUserInfo@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415eef30.cpp:37`, `src/ms2/placeholder/nmfunc.h:832`

*Nested types:* `NMKey64`

## CNMWSAssocSerialKeyEvent

**class** · size 0x30 (scan) · bases `CNMEvent` (source) · vftable `0x142f43098` · source `src/ms2/unnamed/unit_1415eef30.cpp:43` · status partial

TD `0x143a91468` · 1 RTTI vftables, 12 slots · flags: unit-local-view, no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMEvent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMWSAssocSerialKeyEvent` | - | `virtual`<br>`~CNMWSAssocSerialKeyEvent(`<br>`)` |

### Vftable `0x142f43098` · subobject +0x0 · 12 slots

COL `0x1432ab290` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f9150` | `NMScalarDelete_1415f9150` | - |
| 1 | `0x1415bf070` | `FUN_1415bf070` | - |
| 2 | `0x1415befb0` | `FUN_1415befb0` | - |
| 3 | `0x1415bf010` | `FUN_1415bf010` | - |
| 4 | `0x1415bf1d0` | `FUN_1415bf1d0` | - |
| 5 | `0x1415bf0e0` | `FUN_1415bf0e0` | - |
| 6 | `0x1415bf170` | `FUN_1415bf170` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fb230` | `CNMWSAssocSerialKeyEvent::vfunc_8` | - |
| 9 | `0x1415fb5c0` | `CNMWSAssocSerialKeyEvent::vfunc_9` | - |
| 10 | `0x1415fb310` | `CNMEvent::vfunc_10` | - |
| 11 | `0x1415fb960` | `CNMEvent::vfunc_11` | yes |

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:977`

## CNMWSWhiteBoardAckReceivedEvent

**class** · size 0x30 (scan) · bases `CNMEvent` (source) · vftable `0x142f43010` · source `src/ms2/unnamed/unit_1415eef30.cpp:61` · status partial

TD `0x143a91430` · 1 RTTI vftables, 12 slots · flags: unit-local-view, no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMEvent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMWSWhiteBoardAckReceivedEvent` | - | `virtual`<br>`~CNMWSWhiteBoardAckReceivedEvent(`<br>`)` |

### Vftable `0x142f43010` · subobject +0x0 · 12 slots

COL `0x1432ab208` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f9250` | `NMScalarDelete_1415f9250` | - |
| 1 | `0x1415bed10` | `FUN_1415bed10` | - |
| 2 | `0x1415bec50` | `FUN_1415bec50` | - |
| 3 | `0x1415becb0` | `FUN_1415becb0` | - |
| 4 | `0x1415bee70` | `FUN_1415bee70` | - |
| 5 | `0x1415bed80` | `FUN_1415bed80` | - |
| 6 | `0x1415bee10` | `FUN_1415bee10` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fb260` | `CNMWSWhiteBoardAckReceivedEvent::vfunc_8` | - |
| 9 | `0x1415fb5d0` | `CNMWSWhiteBoardAckReceivedEvent::vfunc_9` | - |
| 10 | `0x1415fb310` | `CNMEvent::vfunc_10` | - |
| 11 | `0x1415fb960` | `CNMEvent::vfunc_11` | yes |

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:989`

## CNMWSWhiteBoardMsgReceivedEvent

**class** · size 0x8030 (scan) · bases `CNMEvent` (source) · vftable `0x142f42f88` · source `src/ms2/unnamed/unit_1415eef30.cpp:67` · status partial

TD `0x143a913f8` · 1 RTTI vftables, 12 slots · flags: unit-local-view, no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMEvent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMWSWhiteBoardMsgReceivedEvent` | - | `virtual`<br>`~CNMWSWhiteBoardMsgReceivedEvent(`<br>`)` |

### Vftable `0x142f42f88` · subobject +0x0 · 12 slots

COL `0x1432ab180` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f9290` | `NMScalarDelete_1415f9290` | - |
| 1 | `0x1415be980` | `FUN_1415be980` | - |
| 2 | `0x1415be8c0` | `FUN_1415be8c0` | - |
| 3 | `0x1415be920` | `FUN_1415be920` | - |
| 4 | `0x1415beaf0` | `FUN_1415beaf0` | - |
| 5 | `0x1415bea00` | `FUN_1415bea00` | - |
| 6 | `0x1415bea90` | `FUN_1415bea90` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fb270` | `CNMWSWhiteBoardMsgReceivedEvent::vfunc_8` | - |
| 9 | `0x1415fb5e0` | `CNMWSWhiteBoardMsgReceivedEvent::vfunc_9` | - |
| 10 | `0x1415fb310` | `CNMEvent::vfunc_10` | - |
| 11 | `0x1415fb960` | `CNMEvent::vfunc_11` | yes |

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:993`

## CObjectShadow

**class** · size 0x58 (pin) · bases `CMesh` (source) · vftable `0x142f44040` · source `src/ms2/unnamed/unit_14160fb10.cpp:77` · status partial

RTTI `CObjectShadow` · TD `0x143a91958` · 1 RTTI vftables, 2 slots · flags: unit-local-view, offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CMesh` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `bool` | `m_bEnabled` |  |
| - | `bool` | `m_bFlag31` |  |
| - | `bool` | `m_bFlag32` |  |
| +0x33 | `bool` | `m_bDirty` |  |
| +0x34 | `bool` | `m_bShown` |  |
| +0x35 | `bool` | `m_bVisible` |  |
| +0x38 | `float` | `m_fZOffset` |  |
| +0x40 | `Unk_ShadowOwner*` | `m_pOwner` |  |
| +0x48 | `efd::SmartPointer<NiNode>` | `m_node` |  |
| +0x50 | `int` | `m_lodHi` |  |
| +0x54 | `int` | `m_lodLo` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CObjectShadow` | - | `virtual ~CObjectShadow()` |

### Vftable `0x142f44040` · subobject +0x0 · 2 slots

COL `0x1432ac0b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416112d0` | `CObjectShadow::~CObjectShadow` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |

Vftable symbol(s): `??_7CObjectShadow@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/dropitem.cpp:63`, `src/ms2/client/ms2/gameobject.cpp:153`, `src/ms2/client/ms2/mypc.cpp:420`, `src/ms2/client/ms2/pc.cpp:433`, `src/ms2/client/ms2/pcbase.cpp:318`, `src/ms2/client/ms2/ridee.cpp:251`, `src/ms2/unnamed/unit_14108e1e0_npcactorandvibrate.cpp:153`

## CoupleEffectSystem

**class** · size 0xa0 (pin) · bases `CPtred` (source) · vftable `0x142dd93e8` · source `src/ms2/unnamed/unit_140b0e5f0.h:23` · status partial

RTTI `name` · TD `0x143a6ccf0` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // CoupleEffectSystem (RTTI name): per-player helper of the couple-gem feature. It watches the distance between its owner

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_bInRange` | (effect running within range) |
| +0x1c | `int` | `m_bActive` |  |
| +0x20 | `int` | `m_bRequested` |  |
| - | `int` | `m_pad_24` |  |
| +0x28 | `Timer` | `m_timer` |  |
| +0x60 | `unsigned` | `m_nEffectId` | handle of the spawned effect |
| +0x64 | `Unk_IntervalTimer` | `m_tick` |  |
| +0x6c | `Unk_CoupleVec` | `m_posEffect` |  |
| +0x78 | `PCBase*` | `m_pOwner` |  |
| +0x80 | `int` | `m_bLinked` |  |
| +0x84 | `int` | `m_nCoupleType` |  |
| +0x88 | `__int64` | `m_nPartnerId` |  |
| +0x90 | `CStringW` | `m_strName` |  |
| +0x98 | `int` | `m_nGemId` |  |
| - | `int` | `m_pad_9c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CoupleEffectSystem` | `0x140b0e730` | `virtual`<br>`~CoupleEffectSystem()` |

### Vftable `0x142dd93e8` · subobject +0x0 · 1 slots

COL `0x14325e8b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b0f440` | `CoupleEffectSystem::~CoupleEffectSystem` | yes |

Vftable symbol(s): `??_7CoupleEffectSystem@@6B@`

## COutSendNoticePacket

**class** · size unknown · bases `COutPacket` (source) · vftable `0x142d8c520` · source `src/ms2/unnamed/unit_1407a4f20_packetserializers.cpp:719` · status partial

RTTI `COutSendNoticePacket` · TD `0x143a63918` · 1 RTTI vftables, 17 slots · flags: unit-local-view, size-unknown, no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `COutPacket` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `COutputStream` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d8c520` · subobject +0x0 · 17 slots

COL `0x14324a160` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140710710` | `COutPacket::WriteBool` | - |
| 1 | `0x14020ac70` | `COutPacket::Encode1` | - |
| 2 | `0x14020ad10` | `COutPacket::Encode2` | - |
| 3 | `0x14020adb0` | `COutPacket::Encode4` | - |
| 4 | `0x14020ae50` | `COutPacket::Encode8` | - |
| 5 | `0x14020b450` | `COutPacket::WriteFloat` | - |
| 6 | `0x14020afc0` | `COutPacket::WriteUnicodeStringA` | - |
| 7 | `0x14020b090` | `COutPacket::WriteString` | - |
| 8 | `0x14020b1e0` | `COutPacket::WriteUnicodeString` | - |
| 9 | `0x14020aef0` | `COutPacket::WriteBytes` | - |
| 10 | `0x14020b2c0` | `COutPacket::WriteVector3` | - |
| 11 | `0x14020b2f0` | `COutPacket::WriteVector3Short` | - |
| 12 | `0x14020b510` | `COutPacket::WriteShortX10` | - |
| 13 | `0x14020b4d0` | `COutPacket::WriteShortX100` | - |
| 14 | `0x14020b550` | `COutPacket::WriteShortScaled` | - |
| 15 | `0x14020b5a0` | `COutPacket::WriteShortDiv10` | - |
| 16 | `0x14020b5e0` | `COutPacket::WriteShortDivScaled` | - |

Vftable symbol(s): `??_7COutSendNoticePacket@@6B@`

## cPhysXTriangleMeshWrapper

**class** · size 0x40 (pin) · bases `iFaceVertexMesh` (source) · vftable `0x142f498e8` · source `src/ms2/unnamed/unit_14164c5a0.cpp:118` · status partial

RTTI `cPhysXTriangleMeshWrapper` · TD `0x143a92818` · 1 RTTI vftables, 8 slots · flags: unit-local-view, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `iFaceVertexMesh` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `std::vector<long>` | `verts` |  |
| +0x20 | `std::vector<long>` | `tris` |  |
| +0x38 | `bool` | `flag` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | - | `virtual unsigned __int64 vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual unsigned __int64 vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual int vfunc_3(int tri, int k)` |
| 4 | own | `vfunc_4` | - | `virtual int vfunc_4(int tri)` |
| 5 | own | `vfunc_5` | - | `virtual int vfunc_5(int tri)` |
| 6 | own | `vfunc_6` | - | `virtual float vfunc_6(int tri)` |
| 7 | own | `vfunc_7` | - | `virtual int vfunc_7(int, int what)` |

### Vftable `0x142f498e8` · subobject +0x0 · 8 slots

COL `0x1432ae118` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14164cc30` | `cPhysXTriangleMeshWrapper::`<br>`~cPhysXTriangleMeshWrapper` | - |
| 1 | `0x14164ca30` | `cPhysXTriangleMeshWrapper::vfunc_1` | yes |
| 2 | `0x14164ca60` | `cPhysXTriangleMeshWrapper::vfunc_2` | yes |
| 3 | `0x14164ca90` | `cPhysXTriangleMeshWrapper::vfunc_3` | yes |
| 4 | `0x14164cad0` | `cPhysXTriangleMeshWrapper::vfunc_4` | yes |
| 5 | `0x14164cb10` | `cPhysXTriangleMeshWrapper::vfunc_5` | yes |
| 6 | `0x14164cb50` | `cPhysXTriangleMeshWrapper::vfunc_6` | yes |
| 7 | `0x14164cb90` | `cPhysXTriangleMeshWrapper::vfunc_7` | yes |

Vftable symbol(s): `??_7cPhysXTriangleMeshWrapper@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/pathengine/pathengineglue.h:32`

## Cpp8

**struct** · size 0x8 (comment) · vftable unknown · source `src/ms2/unnamed/lib_cryptopp_tail.cpp:66` · status full

flags: unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_p` |  |

## CppAbstractGroupParams

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/lib_cryptopp_code.cpp:274` · status partial

flags: unit-local-view, size-unknown

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `v0` | - | `virtual void v0()` |
| 1 | own | `v1` | - | `virtual void v1()` |
| 2 | own | `v2` | - | `virtual void v2()` |
| 3 | own | `v3` | - | `virtual void v3()` |
| 4 | own | `v4` | - | `virtual void v4()` |
| 5 | own | `v5` | - | `virtual void v5()` |
| 6 | own | `v6` | - | `virtual void v6()` |
| 7 | own | `v7` | - | `virtual void v7()` |
| 8 | own | `v8` | - | `virtual void v8()` |
| 9 | own | `GetMaxExponent` | - | `virtual CppInteger*`<br>`GetMaxExponent(CppInteger* out)`<br>`const` |

## CppAssignHelper

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/lib_cryptopp_code.cpp:191` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pObject` |  |
| - | `const CppNameValuePairs*` | `m_source` |  |
| - | `bool` | `m_done` |  |

## CppCryptoException

**struct** · size unknown · bases `CppStdException` (source) · vftable unknown · source `src/ms2/unnamed/lib_cryptopp_code.cpp:141` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_errorType` |  |
| - | `std::string` | `m_what` |  |

## CppCryptoExceptionA

**struct** · size unknown · bases `CppCryptoException` (source) · vftable unknown · source `src/ms2/unnamed/lib_cryptopp_code.cpp:164` · status partial

flags: unit-local-view, size-unknown

## CppCryptoExceptionB

**struct** · size unknown · bases `CppCryptoException` (source) · vftable unknown · source `src/ms2/unnamed/lib_cryptopp_code.cpp:168` · status partial

flags: unit-local-view, size-unknown

## CppCryptoProvider

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/lib_cryptopp_tail.cpp:255` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `HCRYPTPROV` | `m_hProvider` |  |

## CppDLPrivateKey

**struct** · size unknown · bases `CppKeyObj`, `CppKeyGroupPart` (source) · vftable unknown · source `src/ms2/unnamed/lib_cryptopp_code.cpp:294` · status partial

flags: unit-local-view, size-unknown

## CppFourWords

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/lib_cryptopp_tail.cpp:85` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `v0` |  |
| - | `void*` | `v1` |  |
| - | `CppSecBlock` | `a` |  |
| - | `void*` | `v5` |  |
| - | `void*` | `v6` |  |
| - | `CppSecBlock` | `b` |  |
| - | `void*` | `v9` |  |

## CppInteger

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/lib_cryptopp_code.cpp:255` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `vptr` |  |
| - | `char` | `alloc[8]` |  |
| - | `size_t` | `m_size` |  |
| - | `unsigned long long*` | `m_ptr` |  |
| - | `int` | `sign` |  |

## CppIntParam

**struct** · size unknown · bases `CppParamBase` (source) · vftable unknown · source `src/ms2/unnamed/lib_cryptopp_code.cpp:57` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_value` |  |

## CppKeyGroupPart

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/lib_cryptopp_code.cpp:288` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `pad[0x60]` |  |
| - | `void*` | `groupObject` |  |
| - | `CppGroupParams` | `group` |  |

## CppKeyObj

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/lib_cryptopp_code.cpp:280` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `pad[8]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetAbstractGroupParameters` | - | `virtual`<br>`CppAbstractGroupParams*`<br>`GetAbstractGroupParameters(`<br>`)` |
| 1 | own | `v1` | - | `virtual void v1()` |
| 2 | own | `v2` | - | `virtual void v2()` |
| 3 | own | `SetPrivateExponent` | - | `virtual void`<br>`SetPrivateExponent(`<br>`const CppInteger* x)` |

## CppNameValuePairs

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/lib_cryptopp_code.cpp:186` · status partial

flags: unit-local-view, size-unknown

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `v0` | - | `virtual void v0()` |
| 1 | own | `GetVoidValue` | - | `virtual bool GetVoidValue(const`<br>`char* name, const std::type_info&`<br>`valueType, void* pValue) const` |

## CppOneBlock

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/lib_cryptopp_tail.cpp:83` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CppSecBlock` | `a` |  |

## CppParamBase

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/lib_cryptopp_code.cpp:56` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `vptr` |  |
| - | `char` | `pad[0x18]` |  |

## CppSecBlock

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/lib_cryptopp_tail.cpp:70` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_alloc` |  |
| - | `size_t` | `m_size` |  |
| - | `unsigned long long*` | `m_ptr` |  |

## CppSimplePtr

**class** · size unknown · vftable unknown · source `src/ms2/unnamed/lib_cryptopp_tail.cpp:54` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `T*` | `m_p` |  |

## CppStdException

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/lib_cryptopp_code.cpp:133` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `vptr` |  |
| - | `void*` | `m_whatPtr` |  |
| - | `void*` | `m_doFree` |  |

## CppStdString

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/lib_cryptopp_tail.cpp:19` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `size_t` | `size` |  |
| - | `size_t` | `res` |  |

## CppTwoBlocks

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/lib_cryptopp_tail.cpp:84` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `vptr` |  |
| - | `CppSecBlock` | `a` |  |
| - | `CppSecBlock` | `b` |  |

## CppVirt

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/lib_cryptopp_tail.cpp:68` · status partial

flags: unit-local-view, size-unknown

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CppVirt` | - | `virtual ~CppVirt()` |

## CPremiumProductLimitInfo

**class** · size 0x80 (pin) · bases `CPtred` (source) · vftable `0x142d15ad0` · source `src/ms2/unnamed/unit_1402698d0_premiumpurchaseinfo.cpp:16` · status partial

RTTI `CPremiumProductLimitInfo` · TD `0x143a55580` · 1 RTTI vftables, 1 slots · flags: unit-local-view, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CLockCriticalSection` | `m_lock` |  |
| +0x48 | `int` | `m_nProductId` |  |
| +0x4c | `int` | `m_nTotal` |  |
| +0x50 | `ATL::CAtlList<MS2Ptr<CUserLimitHistory>`<br>`>` | `m_list` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CPremiumProductLimitInfo` | `0x140269970` | `virtual`<br>`~CPremiumProductLimitInfo(`<br>`)` |

### Vftable `0x142d15ad0` · subobject +0x0 · 1 slots

COL `0x1432294c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14027fdb0` | `Unk_ScalarDeletingDtor` | - |

Vftable symbol(s): `??_7CPremiumProductLimitInfo@@6B@`

*Other unit-local views:* `src/ms2/commonfiles/commonstruct_3.cpp:106`

## CPVPCameraMode

**class** · size 0x130 (pin) · bases `CTargetCameraMode` (source) · vftable `0x142f54ff0` · source `src/ms2/unnamed/unit_1416c4de0.h:10` · status partial

RTTI `CPVPCameraMode` · TD `0x143a94370` · 1 RTTI vftables, 40 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CTargetCameraMode` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `CCameraMode` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x108 | `int` | `m_108` | opponent object id |
| +0x110 | `Unk_CameraTargetEntity*` | `m_110` | opponent (null without one) |
| +0x118 | `float` | `m_118` | interpolation delay (ctor 0.02) |
| +0x11c | `float` | `m_11c` | distance offset (ctor 500) |
| +0x120 | `float` | `m_120` | detach distance (ctor 800) |
| +0x124 | `float` | `m_124` | zoom out (ctor 2000) |
| +0x128 | `float` | `m_128` | view offset z (ctor 200) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CPVPCameraMode` | `0x1416c4ee0` | `virtual ~CPVPCameraMode(`<br>`)` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6(int`<br>`n)` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8(`<br>`double fTime)` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24(`<br>`Unk_CameraTargetEntity*`<br>`p, int n)` |
| 27 | own | `vfunc_27` | - | `virtual float vfunc_27()` |
| 31 | own | `vfunc_31` | - | `virtual BOOL vfunc_31()` |
| 39 | own | `vfunc_39` | - | `virtual void vfunc_39(`<br>`double fTime)` |

### Vftable `0x142f54ff0` · subobject +0x0 · 40 slots

COL `0x1432b1758` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416c6090` | `CPVPCameraMode::~CPVPCameraMode` | yes |
| 1 | `0x1416c60d0` | `CPVPCameraMode::vfunc_1` | - |
| 2 | `0x1416c60e0` | `CPVPCameraMode::vfunc_2` | - |
| 3 | `0x14183bcd0` | `CTargetCameraMode::vfunc_3` | yes |
| 4 | `0x14183bd60` | `CTargetCameraMode::vfunc_4` | yes |
| 5 | `0x140afd630` | `CCameraMode::vfunc_5` | yes |
| 6 | `0x1416c4f10` | `CPVPCameraMode::vfunc_6` | yes |
| 7 | `0x14183a510` | `CTargetCameraMode::vfunc_7` | yes |
| 8 | `0x1416c5230` | `CPVPCameraMode::vfunc_8` | yes |
| 9 | `0x14183b270` | `CTargetCameraMode::vfunc_9` | yes |
| 10 | `0x14183b570` | `CTargetCameraMode::vfunc_10` | yes |
| 11 | `0x14183ba70` | `CTargetCameraMode::vfunc_11` | yes |
| 12 | `0x14183bae0` | `CTargetCameraMode::vfunc_12` | yes |
| 13 | `0x140afd830` | `CCameraMode::vfunc_13` | yes |
| 14 | `0x140afd870` | `CCameraMode::vfunc_14` | yes |
| 15 | `0x140afd8a0` | `CCameraMode::vfunc_15` | yes |
| 16 | `0x14183bb70` | `CTargetCameraMode::vfunc_16` | yes |
| 17 | `0x140afd8f0` | `CCameraMode::vfunc_17` | yes |
| 18 | `0x140afd910` | `CCameraMode::vfunc_18` | yes |
| 19 | `0x140afd950` | `CCameraMode::vfunc_19` | yes |
| 20 | `0x140afd970` | `CCameraMode::vfunc_20` | yes |
| 21 | `0x14183bdf0` | `CTargetCameraMode::vfunc_21` | yes |
| 22 | `0x14183b5c0` | `CTargetCameraMode::vfunc_22` | yes |
| 23 | `0x14183b5e0` | `CTargetCameraMode::vfunc_23` | yes |
| 24 | `0x1416c5a80` | `CPVPCameraMode::vfunc_24` | yes |
| 25 | `0x14183b600` | `CTargetCameraMode::vfunc_25` | yes |
| 26 | `0x14183b9f0` | `CTargetCameraMode::vfunc_26` | yes |
| 27 | `0x1416c5ae0` | `CPVPCameraMode::vfunc_27` | yes |
| 28 | `0x140afda60` | `CCameraMode::vfunc_28` | yes |
| 29 | `0x14183cca0` | `CTargetCameraMode::vfunc_29` | yes |
| 30 | `0x140947930` | `CCameraMode::vfunc_30` | - |
| 31 | `0x1416c5b20` | `CPVPCameraMode::vfunc_31` | yes |
| 32 | `0x140afe320` | `CCameraMode::vfunc_32` | yes |
| 33 | `0x14183be70` | `CTargetCameraMode::vfunc_33` | yes |
| 34 | `0x1409478d0` | `CCameraMode::vfunc_34` | - |
| 35 | `0x140a38d30` | `CTargetCameraMode::vfunc_35` | - |
| 36 | `0x140afe410` | `CCameraMode::vfunc_36` | yes |
| 37 | `0x14183cd00` | `CTargetCameraMode::vfunc_37` | yes |
| 38 | `0x14183cec0` | `CTargetCameraMode::vfunc_38` | yes |
| 39 | `0x1416c5540` | `CPVPCameraMode::vfunc_39` | yes |

Vftable symbol(s): `??_7CPVPCameraMode@@6B@`

## CResultObj

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_1414a1c30.cpp:410` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p` |  |

## CryptoPP::DL_GroupParameters_IntegerBased

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source `src/ms2/unnamed/lib_cryptopp_code.cpp:64` · status partial

TD `0x143aa1d00` · flags: unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `AssignFrom` | - | `virtual void AssignFrom(const`<br>`NameValuePairs& source)` |

## CryptoPP::PolynomialMod2

**struct** · size unknown · namespace `CryptoPP` · vftable unknown · source `src/ms2/unnamed/lib_cryptopp_code.cpp:384` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `vptr` |  |
| - | `size_t` | `m_size` | 64-bit words |
| - | `unsigned long long*` | `m_ptr` |  |

## CryptoPPOutputProxyCx13

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/lib_cryptopp_filters_cx13.cpp:34` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `vtable0` |  |
| - | `void*` | `vtable1` |  |
| - | `std::uint64_t` | `refCount` |  |
| - | `void*` | `owner` |  |
| - | `bool` | `passSignal` |  |
| - | `char` | `padding[7]` |  |

## CStreamCryptor

**class** · size 0x8 (pin) · vftable `0x142f435f8` · source `src/ms2/unnamed/unit_1415eb400.h:10` · status full

RTTI `CStreamCryptor` · TD `0x143a916d8` · 1 RTTI vftables, 7 slots · 7 recovered slots · flags: no-fields, rtti-vftables

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CStreamCryptor` | `0x1415f9310` | `virtual ~CStreamCryptor(`<br>`)` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1() =`<br>`0` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2() =`<br>`0` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3() =`<br>`0` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4() =`<br>`0` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5() =`<br>`0` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6() =`<br>`0` |

### Vftable `0x142f435f8` · subobject +0x0 · 7 slots

COL `0x1432ab958` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f9310` | `NMScalarDelete_1415f9310` | yes |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 4 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 5 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 6 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

Vftable symbol(s): `??_7CStreamCryptor@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415ef060.cpp:8`

## CStreamCryptor_v0

**class** · size 0x8 (pin) · bases `CStreamCryptor` (source) · vftable `0x142f43638` · source `src/ms2/unnamed/unit_1415eb400.h:25` · status partial

RTTI `CStreamCryptor_v0` · TD `0x143a91700` · 1 RTTI vftables, 7 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CStreamCryptor` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CStreamCryptor_v0` | `0x1415f9350` | `virtual`<br>`~CStreamCryptor_v0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |

### Vftable `0x142f43638` · subobject +0x0 · 7 slots

COL `0x1432ab9d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f9350` | `NMScalarDelete_1415f9350` | yes |
| 1 | `0x1415ca430` | `CStreamCryptor_v0::vfunc_1` | yes |
| 2 | `0x1415ca450` | `CStreamCryptor_v0::vfunc_2` | yes |
| 3 | `0x1415fb6e0` | `CStreamCryptor_v0::vfunc_3` | yes |
| 4 | `0x1415fb610` | `CStreamCryptor_v0::vfunc_4` | yes |
| 5 | `0x1415fa100` | `CStreamCryptor_v0::vfunc_5` | yes |
| 6 | `0x1415fa0d0` | `CStreamCryptor_v0::vfunc_6` | yes |

Vftable symbol(s): `??_7CStreamCryptor_v0@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415c44c0.cpp:19`, `src/ms2/unnamed/unit_1415ef060.cpp:14`, `src/ms2/unnamed/unit_1415f9410.cpp:1174`

## CStreamCryptor_v1

**class** · size 0x8 (pin) · bases `CStreamCryptor` (source) · vftable `0x142f43678` · source `src/ms2/unnamed/unit_1415eb400.h:40` · status partial

RTTI `CStreamCryptor_v1` · TD `0x143a91728` · 1 RTTI vftables, 7 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CStreamCryptor` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CStreamCryptor_v1` | `0x1415f9390` | `virtual`<br>`~CStreamCryptor_v1()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |

### Vftable `0x142f43678` · subobject +0x0 · 7 slots

COL `0x1432aba50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f9390` | `NMScalarDelete_1415f9390` | yes |
| 1 | `0x1415ca4f0` | `CStreamCryptor_v1::vfunc_1` | yes |
| 2 | `0x1415ca770` | `CStreamCryptor_v1::vfunc_2` | yes |
| 3 | `0x1415fb6f0` | `CStreamCryptor_v1::vfunc_3` | yes |
| 4 | `0x1415fb620` | `CStreamCryptor_v1::vfunc_4` | yes |
| 5 | `0x1415fa110` | `CStreamCryptor_v1::vfunc_5` | yes |
| 6 | `0x1415fa0e0` | `CStreamCryptor_v1::vfunc_6` | yes |

Vftable symbol(s): `??_7CStreamCryptor_v1@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415c44c0.cpp:25`, `src/ms2/unnamed/unit_1415ef060.cpp:20`, `src/ms2/unnamed/unit_1415f9410.cpp:1180`

## Cx13GetValueTemp

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/lib_cryptopp_fipstest_cx13.cpp:36` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `std::uint64_t w0, w1, w2, w3, w4,` | `w5` |  |

## ElapsedTimeUpdate

**class** · size 0x10 (scan) · bases `NiVisualTracker::GraphCallbackObject` (source) · vftable `0x142f200a0` · source `src/ms2/unnamed/unit_1414bc310.h:7` · status partial

RTTI `ElapsedTimeUpdate` · TD `0x143a8c3e8` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiVisualTracker::`<br>`GraphCallbackObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `float` | `m_fElapsed` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `TakeSample` | `0x1414bc3a0` | `virtual float TakeSample(float`<br>`fTime)` |

### Vftable `0x142f200a0` · subobject +0x0 · 3 slots

COL `0x14329dfe8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414bc560` | `ElapsedTimeUpdate::~ElapsedTimeUpdate` | - |
| 1 | `0x1414bc680` | `NiVisualTracker::GraphCallbackObject::`<br>`TakeSample` | - |
| 2 | `0x1414bc3a0` | `ElapsedTimeUpdate::TakeSample` | yes |

Vftable symbol(s): `??_7ElapsedTimeUpdate@@6B@`

## Entry

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_1415c44c0.cpp:1564` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `item` |  |
| - | `unsigned char` | `enabled` |  |

## ExpatNormalEncoding

**struct** · size 0x90 (comment) · vftable unknown · source `src/ms2/unnamed/lib_small_tail.cpp:17` · status full

flags: unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `enc[0x90]` |  |
| - | `unsigned char` | `type[256]` |  |
| - | `char` | `pad190[0x30]` |  |

## FrameEventUpdate

**class** · size 0x8 (scan) · bases `NiVisualTracker::GraphCallbackObject` (source) · vftable `0x142f200c0` · source `src/ms2/unnamed/unit_1414bc310.h:18` · status partial

RTTI `FrameEventUpdate` · TD `0x143a8c410` · 1 RTTI vftables, 3 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiVisualTracker::`<br>`GraphCallbackObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `TakeSample` | `0x1414bc430` | `virtual float TakeSample(float`<br>`fTime)` |

### Vftable `0x142f200c0` · subobject +0x0 · 3 slots

COL `0x14329e070` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414bc5c0` | `FrameEventUpdate::~FrameEventUpdate` | - |
| 1 | `0x1414bc680` | `NiVisualTracker::GraphCallbackObject::`<br>`TakeSample` | - |
| 2 | `0x1414bc430` | `FrameEventUpdate::TakeSample` | yes |

Vftable symbol(s): `??_7FrameEventUpdate@@6B@`

## GFxMovieHeadUpDisplay

**class** · size 0x90 (scan) · bases `GFxMovieEventHandler` (source) · vftable `0x143117c70` · source `src/ms2/unnamed/unit_14013acc0_gfxuilibraryinitializers.cpp:46` · status partial

RTTI `GFxMovieHeadUpDisplay` · TD `0x143aa0748` · 1 RTTI vftables, 40 slots · flags: unit-local-view, offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GFxMovieEventHandler` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `GFxMovie` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const NiRTTI` | `ms_RTTI` |  |

### Vftable `0x143117c70` · subobject +0x0 · 40 slots

COL `0x1432d14d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422f3920` | `GFxMovieHeadUpDisplay::`<br>`~GFxMovieHeadUpDisplay` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x1422f3980` | `GFxMovieHeadUpDisplay::vfunc_2` | - |
| 3 | `0x1422bd350` | `GFxMovie::vfunc_3` | yes |
| 4 | `0x1422f3120` | `GFxMovieHeadUpDisplay::vfunc_4` | - |
| 5 | `0x1422bd390` | `GFxMovie::vfunc_5` | yes |
| 6 | `0x1422bd3f0` | `GFxMovie::vfunc_6` | yes |
| 7 | `0x1422bd880` | `GFxMovie::vfunc_7` | yes |
| 8 | `0x1422bda00` | `GFxMovie::vfunc_8` | yes |
| 9 | `0x1422bdb90` | `GFxMovie::vfunc_9` | yes |
| 10 | `0x1422bdc50` | `GFxMovie::vfunc_10` | yes |
| 11 | `0x1422d9f50` | `GFxMovieEventHandler::vfunc_11` | yes |
| 12 | `0x1422bddd0` | `GFxMovie::vfunc_12` | yes |
| 13 | `0x1422bdde0` | `GFxMovie::vfunc_13` | yes |
| 14 | `0x1422f37a0` | `GFxMovieHeadUpDisplay::vfunc_14` | - |
| 15 | `0x1422d9c30` | `GFxMovieEventHandler::vfunc_15` | yes |
| 16 | `0x1422d9db0` | `GFxMovieEventHandler::vfunc_16` | yes |
| 17 | `0x1422d9e60` | `GFxMovieEventHandler::vfunc_17` | yes |
| 18 | `0x1422d9ef0` | `GFxMovieEventHandler::vfunc_18` | yes |
| 19 | `0x1422d9f90` | `GFxMovieEventHandler::vfunc_19` | yes |
| 20 | `0x1422d9fb0` | `GFxMovieEventHandler::vfunc_20` | yes |
| 21 | `0x1422d9fd0` | `GFxMovieEventHandler::vfunc_21` | yes |
| 22 | `0x1422da020` | `GFxMovieEventHandler::vfunc_22` | yes |
| 23 | `0x1422da060` | `GFxMovieEventHandler::vfunc_23` | yes |
| 24 | `0x1422da0a0` | `GFxMovieEventHandler::vfunc_24` | yes |
| 25 | `0x1422da150` | `GFxMovieEventHandler::vfunc_25` | yes |
| 26 | `0x1422da1e0` | `GFxMovieEventHandler::vfunc_26` | yes |
| 27 | `0x1422da2e0` | `GFxMovieEventHandler::vfunc_27` | yes |
| 28 | `0x1422da300` | `GFxMovieEventHandler::vfunc_28` | yes |
| 29 | `0x1422da340` | `GFxMovieEventHandler::vfunc_29` | yes |
| 30 | `0x1422da360` | `GFxMovieEventHandler::vfunc_30` | yes |
| 31 | `0x1422da420` | `GFxMovieEventHandler::vfunc_31` | yes |
| 32 | `0x1422da4e0` | `GFxMovieEventHandler::vfunc_32` | yes |
| 33 | `0x1422da5a0` | `GFxMovieEventHandler::vfunc_33` | yes |
| 34 | `0x1422da660` | `GFxMovieEventHandler::vfunc_34` | yes |
| 35 | `0x1422da720` | `GFxMovieEventHandler::vfunc_35` | yes |
| 36 | `0x1422da7e0` | `GFxMovieEventHandler::vfunc_36` | yes |
| 37 | `0x1422da8a0` | `GFxMovieEventHandler::vfunc_37` | yes |
| 38 | `0x1422da960` | `GFxMovieEventHandler::vfunc_38` | yes |
| 39 | `0x1422daa40` | `GFxMovieEventHandler::vfunc_39` | yes |

Vftable symbol(s): `??_7GFxMovieHeadUpDisplay@@6B@`

## GFxMovieMain

**class** · size 0x98 (scan) · bases `GFxMovieEventHandler` (source) · vftable `0x143117380` · source `src/ms2/unnamed/unit_14013acc0_gfxuilibraryinitializers.cpp:31` · status partial

RTTI `is` · TD `0x143a9fa10` · 1 RTTI vftables, 40 slots · flags: unit-local-view, offsets-incomplete, rtti-vftables

> // The movies GFxUIService creates (vftables in the GFx UI library); only their RTTI is recovered here.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GFxMovieEventHandler` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `GFxMovie` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const NiRTTI` | `ms_RTTI` |  |

### Vftable `0x143117380` · subobject +0x0 · 40 slots

COL `0x1432d1120` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422f0890` | `GFxMovieMain::~GFxMovieMain` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x1422f08f0` | `GFxMovieMain::vfunc_2` | - |
| 3 | `0x1422bd350` | `GFxMovie::vfunc_3` | yes |
| 4 | `0x1422ef3c0` | `GFxMovieMain::vfunc_4` | - |
| 5 | `0x1422effa0` | `GFxMovieMain::vfunc_5` | - |
| 6 | `0x1422ef2d0` | `GFxMovieMain::vfunc_6` | - |
| 7 | `0x1422bd880` | `GFxMovie::vfunc_7` | yes |
| 8 | `0x1422f0040` | `GFxMovieMain::vfunc_8` | - |
| 9 | `0x1422bdb90` | `GFxMovie::vfunc_9` | yes |
| 10 | `0x1422bdc50` | `GFxMovie::vfunc_10` | yes |
| 11 | `0x1422d9f50` | `GFxMovieEventHandler::vfunc_11` | yes |
| 12 | `0x1422bddd0` | `GFxMovie::vfunc_12` | yes |
| 13 | `0x1422bdde0` | `GFxMovie::vfunc_13` | yes |
| 14 | `0x1422d9040` | `GFxMovieEventHandler::vfunc_14` | yes |
| 15 | `0x1422d9c30` | `GFxMovieEventHandler::vfunc_15` | yes |
| 16 | `0x1422d9db0` | `GFxMovieEventHandler::vfunc_16` | yes |
| 17 | `0x1422f0070` | `GFxMovieMain::vfunc_17` | - |
| 18 | `0x1422d9ef0` | `GFxMovieEventHandler::vfunc_18` | yes |
| 19 | `0x1422d9f90` | `GFxMovieEventHandler::vfunc_19` | yes |
| 20 | `0x1422d9fb0` | `GFxMovieEventHandler::vfunc_20` | yes |
| 21 | `0x1422d9fd0` | `GFxMovieEventHandler::vfunc_21` | yes |
| 22 | `0x1422da020` | `GFxMovieEventHandler::vfunc_22` | yes |
| 23 | `0x1422da060` | `GFxMovieEventHandler::vfunc_23` | yes |
| 24 | `0x1422da0a0` | `GFxMovieEventHandler::vfunc_24` | yes |
| 25 | `0x1422da150` | `GFxMovieEventHandler::vfunc_25` | yes |
| 26 | `0x1422f00b0` | `GFxMovieMain::vfunc_26` | - |
| 27 | `0x1422da2e0` | `GFxMovieEventHandler::vfunc_27` | yes |
| 28 | `0x1422da300` | `GFxMovieEventHandler::vfunc_28` | yes |
| 29 | `0x1422da340` | `GFxMovieEventHandler::vfunc_29` | yes |
| 30 | `0x1422f0120` | `GFxMovieMain::vfunc_30` | - |
| 31 | `0x1422f01b0` | `GFxMovieMain::vfunc_31` | - |
| 32 | `0x1422f0220` | `GFxMovieMain::vfunc_32` | - |
| 33 | `0x1422f0290` | `GFxMovieMain::vfunc_33` | - |
| 34 | `0x1422f0300` | `GFxMovieMain::vfunc_34` | - |
| 35 | `0x1422f0370` | `GFxMovieMain::vfunc_35` | - |
| 36 | `0x1422f03e0` | `GFxMovieMain::vfunc_36` | - |
| 37 | `0x1422da8a0` | `GFxMovieEventHandler::vfunc_37` | yes |
| 38 | `0x1422da960` | `GFxMovieEventHandler::vfunc_38` | yes |
| 39 | `0x1422daa40` | `GFxMovieEventHandler::vfunc_39` | yes |

Vftable symbol(s): `??_7GFxMovieMain@@6B@`

## GFxMovieMouseCursor

**class** · size 0xa0 (scan) · bases `GFxMovieEventHandler` (source) · vftable `0x143117a50` · source `src/ms2/unnamed/unit_14013acc0_gfxuilibraryinitializers.cpp:41` · status partial

RTTI `GFxMovieMouseCursor` · TD `0x143aa0718` · 1 RTTI vftables, 40 slots · flags: unit-local-view, offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GFxMovieEventHandler` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `GFxMovie` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const NiRTTI` | `ms_RTTI` |  |

### Vftable `0x143117a50` · subobject +0x0 · 40 slots

COL `0x1432d1440` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422f3040` | `GFxMovieMouseCursor::~GFxMovieMouseCursor` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x1422f30a0` | `GFxMovieMouseCursor::vfunc_2` | - |
| 3 | `0x1422f2730` | `GFxMovieMouseCursor::vfunc_3` | - |
| 4 | `0x1422f2a50` | `GFxMovieMouseCursor::vfunc_4` | - |
| 5 | `0x1422f2e40` | `GFxMovieMouseCursor::vfunc_5` | - |
| 6 | `0x1422bd3f0` | `GFxMovie::vfunc_6` | yes |
| 7 | `0x1422bd880` | `GFxMovie::vfunc_7` | yes |
| 8 | `0x1422bda00` | `GFxMovie::vfunc_8` | yes |
| 9 | `0x1422bdb90` | `GFxMovie::vfunc_9` | yes |
| 10 | `0x1422bdc50` | `GFxMovie::vfunc_10` | yes |
| 11 | `0x1422f26e0` | `GFxMovieMouseCursor::vfunc_11` | - |
| 12 | `0x1422bddd0` | `GFxMovie::vfunc_12` | yes |
| 13 | `0x1422bdde0` | `GFxMovie::vfunc_13` | yes |
| 14 | `0x1422f2bd0` | `GFxMovieMouseCursor::vfunc_14` | - |
| 15 | `0x1422d9c30` | `GFxMovieEventHandler::vfunc_15` | yes |
| 16 | `0x1422d9db0` | `GFxMovieEventHandler::vfunc_16` | yes |
| 17 | `0x1422d9e60` | `GFxMovieEventHandler::vfunc_17` | yes |
| 18 | `0x1422d9ef0` | `GFxMovieEventHandler::vfunc_18` | yes |
| 19 | `0x1422f2e90` | `GFxMovieMouseCursor::vfunc_19` | - |
| 20 | `0x1422f2ee0` | `GFxMovieMouseCursor::vfunc_20` | - |
| 21 | `0x1422d9fd0` | `GFxMovieEventHandler::vfunc_21` | yes |
| 22 | `0x1422da020` | `GFxMovieEventHandler::vfunc_22` | yes |
| 23 | `0x1422da060` | `GFxMovieEventHandler::vfunc_23` | yes |
| 24 | `0x1422da0a0` | `GFxMovieEventHandler::vfunc_24` | yes |
| 25 | `0x1422da150` | `GFxMovieEventHandler::vfunc_25` | yes |
| 26 | `0x1422da1e0` | `GFxMovieEventHandler::vfunc_26` | yes |
| 27 | `0x1422da2e0` | `GFxMovieEventHandler::vfunc_27` | yes |
| 28 | `0x1422da300` | `GFxMovieEventHandler::vfunc_28` | yes |
| 29 | `0x1422da340` | `GFxMovieEventHandler::vfunc_29` | yes |
| 30 | `0x1422da360` | `GFxMovieEventHandler::vfunc_30` | yes |
| 31 | `0x1422da420` | `GFxMovieEventHandler::vfunc_31` | yes |
| 32 | `0x1422da4e0` | `GFxMovieEventHandler::vfunc_32` | yes |
| 33 | `0x1422da5a0` | `GFxMovieEventHandler::vfunc_33` | yes |
| 34 | `0x1422da660` | `GFxMovieEventHandler::vfunc_34` | yes |
| 35 | `0x1422da720` | `GFxMovieEventHandler::vfunc_35` | yes |
| 36 | `0x1422da7e0` | `GFxMovieEventHandler::vfunc_36` | yes |
| 37 | `0x1422da8a0` | `GFxMovieEventHandler::vfunc_37` | yes |
| 38 | `0x1422da960` | `GFxMovieEventHandler::vfunc_38` | yes |
| 39 | `0x1422daa40` | `GFxMovieEventHandler::vfunc_39` | yes |

Vftable symbol(s): `??_7GFxMovieMouseCursor@@6B@`

## GFxMoviePostDisplay

**class** · size 0x90 (scan) · bases `GFxMovieEventHandler` (source) · vftable `0x143117e90` · source `src/ms2/unnamed/unit_14013acc0_gfxuilibraryinitializers.cpp:51` · status partial

RTTI `GFxMoviePostDisplay` · TD `0x143aa0778` · 1 RTTI vftables, 40 slots · flags: unit-local-view, offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GFxMovieEventHandler` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `GFxMovie` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const NiRTTI` | `ms_RTTI` |  |

### Vftable `0x143117e90` · subobject +0x0 · 40 slots

COL `0x1432d1570` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422f4200` | `GFxMoviePostDisplay::~GFxMoviePostDisplay` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x1422f4260` | `GFxMoviePostDisplay::vfunc_2` | - |
| 3 | `0x1422bd350` | `GFxMovie::vfunc_3` | yes |
| 4 | `0x1422f3a00` | `GFxMoviePostDisplay::vfunc_4` | - |
| 5 | `0x1422bd390` | `GFxMovie::vfunc_5` | yes |
| 6 | `0x1422bd3f0` | `GFxMovie::vfunc_6` | yes |
| 7 | `0x1422bd880` | `GFxMovie::vfunc_7` | yes |
| 8 | `0x1422bda00` | `GFxMovie::vfunc_8` | yes |
| 9 | `0x1422bdb90` | `GFxMovie::vfunc_9` | yes |
| 10 | `0x1422bdc50` | `GFxMovie::vfunc_10` | yes |
| 11 | `0x1422d9f50` | `GFxMovieEventHandler::vfunc_11` | yes |
| 12 | `0x1422bddd0` | `GFxMovie::vfunc_12` | yes |
| 13 | `0x1422bdde0` | `GFxMovie::vfunc_13` | yes |
| 14 | `0x1422f4080` | `GFxMoviePostDisplay::vfunc_14` | - |
| 15 | `0x1422d9c30` | `GFxMovieEventHandler::vfunc_15` | yes |
| 16 | `0x1422d9db0` | `GFxMovieEventHandler::vfunc_16` | yes |
| 17 | `0x1422d9e60` | `GFxMovieEventHandler::vfunc_17` | yes |
| 18 | `0x1422d9ef0` | `GFxMovieEventHandler::vfunc_18` | yes |
| 19 | `0x1422d9f90` | `GFxMovieEventHandler::vfunc_19` | yes |
| 20 | `0x1422d9fb0` | `GFxMovieEventHandler::vfunc_20` | yes |
| 21 | `0x1422d9fd0` | `GFxMovieEventHandler::vfunc_21` | yes |
| 22 | `0x1422da020` | `GFxMovieEventHandler::vfunc_22` | yes |
| 23 | `0x1422da060` | `GFxMovieEventHandler::vfunc_23` | yes |
| 24 | `0x1422da0a0` | `GFxMovieEventHandler::vfunc_24` | yes |
| 25 | `0x1422da150` | `GFxMovieEventHandler::vfunc_25` | yes |
| 26 | `0x1422da1e0` | `GFxMovieEventHandler::vfunc_26` | yes |
| 27 | `0x1422da2e0` | `GFxMovieEventHandler::vfunc_27` | yes |
| 28 | `0x1422da300` | `GFxMovieEventHandler::vfunc_28` | yes |
| 29 | `0x1422da340` | `GFxMovieEventHandler::vfunc_29` | yes |
| 30 | `0x1422da360` | `GFxMovieEventHandler::vfunc_30` | yes |
| 31 | `0x1422da420` | `GFxMovieEventHandler::vfunc_31` | yes |
| 32 | `0x1422da4e0` | `GFxMovieEventHandler::vfunc_32` | yes |
| 33 | `0x1422da5a0` | `GFxMovieEventHandler::vfunc_33` | yes |
| 34 | `0x1422da660` | `GFxMovieEventHandler::vfunc_34` | yes |
| 35 | `0x1422da720` | `GFxMovieEventHandler::vfunc_35` | yes |
| 36 | `0x1422da7e0` | `GFxMovieEventHandler::vfunc_36` | yes |
| 37 | `0x1422da8a0` | `GFxMovieEventHandler::vfunc_37` | yes |
| 38 | `0x1422da960` | `GFxMovieEventHandler::vfunc_38` | yes |
| 39 | `0x1422daa40` | `GFxMovieEventHandler::vfunc_39` | yes |

Vftable symbol(s): `??_7GFxMoviePostDisplay@@6B@`

## GFxMovieTooltip

**class** · size 0xd0 (scan) · bases `GFxMovieEventHandler` (source) · vftable `0x143117780` · source `src/ms2/unnamed/unit_14013acc0_gfxuilibraryinitializers.cpp:36` · status partial

RTTI `GFxMovieTooltip` · TD `0x143a9fa38` · 1 RTTI vftables, 40 slots · flags: unit-local-view, offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GFxMovieEventHandler` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `GFxMovie` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const NiRTTI` | `ms_RTTI` |  |

### Vftable `0x143117780` · subobject +0x0 · 40 slots

COL `0x1432d12a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422f2260` | `GFxMovieTooltip::~GFxMovieTooltip` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x1422f2420` | `GFxMovieTooltip::vfunc_2` | - |
| 3 | `0x1422f0a90` | `GFxMovieTooltip::vfunc_3` | - |
| 4 | `0x1422f0d00` | `GFxMovieTooltip::vfunc_4` | - |
| 5 | `0x1422bd390` | `GFxMovie::vfunc_5` | yes |
| 6 | `0x1422bd3f0` | `GFxMovie::vfunc_6` | yes |
| 7 | `0x1422bd880` | `GFxMovie::vfunc_7` | yes |
| 8 | `0x1422bda00` | `GFxMovie::vfunc_8` | yes |
| 9 | `0x1422bdb90` | `GFxMovie::vfunc_9` | yes |
| 10 | `0x1422bdc50` | `GFxMovie::vfunc_10` | yes |
| 11 | `0x1422f0a30` | `GFxMovieTooltip::vfunc_11` | - |
| 12 | `0x1422bddd0` | `GFxMovie::vfunc_12` | yes |
| 13 | `0x1422bdde0` | `GFxMovie::vfunc_13` | yes |
| 14 | `0x1422f0ea0` | `GFxMovieTooltip::vfunc_14` | - |
| 15 | `0x1422d9c30` | `GFxMovieEventHandler::vfunc_15` | yes |
| 16 | `0x1422d9db0` | `GFxMovieEventHandler::vfunc_16` | yes |
| 17 | `0x1422d9e60` | `GFxMovieEventHandler::vfunc_17` | yes |
| 18 | `0x1422d9ef0` | `GFxMovieEventHandler::vfunc_18` | yes |
| 19 | `0x1422d9f90` | `GFxMovieEventHandler::vfunc_19` | yes |
| 20 | `0x1422d9fb0` | `GFxMovieEventHandler::vfunc_20` | yes |
| 21 | `0x1422d9fd0` | `GFxMovieEventHandler::vfunc_21` | yes |
| 22 | `0x1422da020` | `GFxMovieEventHandler::vfunc_22` | yes |
| 23 | `0x1422da060` | `GFxMovieEventHandler::vfunc_23` | yes |
| 24 | `0x1422da0a0` | `GFxMovieEventHandler::vfunc_24` | yes |
| 25 | `0x1422da150` | `GFxMovieEventHandler::vfunc_25` | yes |
| 26 | `0x1422da1e0` | `GFxMovieEventHandler::vfunc_26` | yes |
| 27 | `0x1422da2e0` | `GFxMovieEventHandler::vfunc_27` | yes |
| 28 | `0x1422da300` | `GFxMovieEventHandler::vfunc_28` | yes |
| 29 | `0x1422da340` | `GFxMovieEventHandler::vfunc_29` | yes |
| 30 | `0x1422da360` | `GFxMovieEventHandler::vfunc_30` | yes |
| 31 | `0x1422da420` | `GFxMovieEventHandler::vfunc_31` | yes |
| 32 | `0x1422da4e0` | `GFxMovieEventHandler::vfunc_32` | yes |
| 33 | `0x1422da5a0` | `GFxMovieEventHandler::vfunc_33` | yes |
| 34 | `0x1422da660` | `GFxMovieEventHandler::vfunc_34` | yes |
| 35 | `0x1422da720` | `GFxMovieEventHandler::vfunc_35` | yes |
| 36 | `0x1422da7e0` | `GFxMovieEventHandler::vfunc_36` | yes |
| 37 | `0x1422da8a0` | `GFxMovieEventHandler::vfunc_37` | yes |
| 38 | `0x1422da960` | `GFxMovieEventHandler::vfunc_38` | yes |
| 39 | `0x1422daa40` | `GFxMovieEventHandler::vfunc_39` | yes |

Vftable symbol(s): `??_7GFxMovieTooltip@@6B@`

## iFaceVertexMesh

**class** · size 0x8 (scan) · vftable `0x142f49818` · source `src/ms2/unnamed/unit_14164c5a0.cpp:13` · status partial

RTTI `iFaceVertexMesh` · TD `0x143a927c0` · 1 RTTI vftables, 8 slots · flags: unit-local-view, no-fields, rtti-vftables

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~iFaceVertexMesh` | `0x14164b2a0` | `virtual ~iFaceVertexMesh(`<br>`)` |
| 1 | own | `vfunc_1` | - | `virtual unsigned __int64`<br>`vfunc_1() = 0` |
| 2 | own | `vfunc_2` | - | `virtual unsigned __int64`<br>`vfunc_2() = 0` |
| 3 | own | `vfunc_3` | - | `virtual int vfunc_3(int,`<br>`int) = 0` |
| 4 | own | `vfunc_4` | - | `virtual int vfunc_4(int)`<br>`= 0` |
| 5 | own | `vfunc_5` | - | `virtual int vfunc_5(int)`<br>`= 0` |
| 6 | own | `vfunc_6` | - | `virtual float vfunc_6(`<br>`int) = 0` |
| 7 | own | `vfunc_7` | - | `virtual int vfunc_7(int,`<br>`int) = 0` |

### Vftable `0x142f49818` · subobject +0x0 · 8 slots

COL `0x1432ae020` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14164b820` | `iFaceVertexMesh::~iFaceVertexMesh` | yes |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 4 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 5 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 6 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 7 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

Vftable symbol(s): `??_7iFaceVertexMesh@@6B@`

## JpegComponentLite

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/lib_small_tail.cpp:221` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `pad[0x58]` |  |
| - | `const float*` | `dct_table` |  |

## JpegDecompressLite

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/lib_small_tail.cpp:220` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `pad[0x188]` |  |
| - | `const unsigned char*` | `sample_range_limit` |  |

## LapenshardEquipSlotPanel

**class** · size 0x38 (pin) · bases `LapenshardSystemTabPanelBase` (source) · vftable `0x142e0b800` · source `src/ms2/unnamed/unit_140c5d230.h:94` · status partial

RTTI `LapenshardEquipSlotPanel` · TD `0x143a726a0` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `LapenshardSystemTabPanelBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `CString` | `m_strBag` | the slot bag's registry name |
| +0x30 | `UILapenshardEquipTab*` | `m_pTab` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x140c5d620` | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | `0x140c5d650` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x140c5d680` | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | `0x140c5d900` | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | `0x140c5d950` | `virtual void vfunc_5(int nEvent)` |

### Vftable `0x142e0b800` · subobject +0x0 · 9 slots

COL `0x143268e98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c5e730` | `LapenshardEquipSlotPanel::`<br>`~LapenshardEquipSlotPanel` | - |
| 1 | `0x140c5d620` | `LapenshardEquipSlotPanel::vfunc_1` | yes |
| 2 | `0x140c5d650` | `LapenshardEquipSlotPanel::vfunc_2` | yes |
| 3 | `0x140c5d680` | `LapenshardEquipSlotPanel::vfunc_3` | yes |
| 4 | `0x140c5d900` | `LapenshardEquipSlotPanel::vfunc_4` | yes |
| 5 | `0x140c5d950` | `LapenshardEquipSlotPanel::vfunc_5` | yes |
| 6 | `0x140c5ed00` | `LapenshardSystemTabPanelBase::vfunc_6` | yes |
| 7 | `0x140c5ec20` | `LapenshardSystemTabPanelBase::vfunc_7` | yes |
| 8 | `0x140c5ec70` | `LapenshardSystemTabPanelBase::vfunc_8` | yes |

Vftable symbol(s): `??_7LapenshardEquipSlotPanel@@6B@`

## LapenshardIngredientItemSlotBagPanel

**class** · size 0x58 (pin) · bases `LapenshardSystemTabPanelBase` (source) · vftable `0x142e0d318` · source `src/ms2/unnamed/unit_140c5d230.h:179` · status partial

RTTI `LapenshardIngredientItemSlotBagPanel` · TD `0x143a72a20` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `LapenshardSystemTabPanelBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `CString` | `m_strBag` |  |
| +0x30 | `UILapenshardUpgradeTab*` | `m_pTab` |  |
| +0x38 | `LapenshardItemArray` | `m_items` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x140c63ce0` | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | `0x140c63d10` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x140c63d40` | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | `0x140c64160` | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | `0x140c64200` | `virtual void vfunc_5(int nEvent)` |
| 8 | own | `vfunc_8` | `0x140c642b0` | `virtual int vfunc_8(const char*`<br>`szMethod, const Scaleform::GFx::`<br>`Value* pArgs, unsigned int nArgs)` |

### Vftable `0x142e0d318` · subobject +0x0 · 9 slots

COL `0x1432693c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c6a480` | `LapenshardIngredientItemSlotBagPanel::`<br>`~LapenshardIngredientItemSlotBagPanel` | - |
| 1 | `0x140c63ce0` | `LapenshardIngredientItemSlotBagPanel::`<br>`vfunc_1` | yes |
| 2 | `0x140c63d10` | `LapenshardIngredientItemSlotBagPanel::`<br>`vfunc_2` | yes |
| 3 | `0x140c63d40` | `LapenshardIngredientItemSlotBagPanel::`<br>`vfunc_3` | yes |
| 4 | `0x140c64160` | `LapenshardIngredientItemSlotBagPanel::`<br>`vfunc_4` | yes |
| 5 | `0x140c64200` | `LapenshardIngredientItemSlotBagPanel::`<br>`vfunc_5` | yes |
| 6 | `0x140c5ed00` | `LapenshardSystemTabPanelBase::vfunc_6` | yes |
| 7 | `0x140c5ec20` | `LapenshardSystemTabPanelBase::vfunc_7` | yes |
| 8 | `0x140c642b0` | `LapenshardIngredientItemSlotBagPanel::`<br>`vfunc_8` | yes |

Vftable symbol(s): `??_7LapenshardIngredientItemSlotBagPanel@@6B@`

## LapenshardItemSlotBagPanel

**class** · size 0x38 (pin) · bases `LapenshardSystemTabPanelBase` (source) · vftable `0x142e0b7b0` · source `src/ms2/unnamed/unit_140c5d230.h:78` · status partial

RTTI `LapenshardItemSlotBagPanel` · TD `0x143a72668` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `LapenshardSystemTabPanelBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `CString` | `m_strBag` | the item bag's registry name |
| +0x30 | `UILapenshardEquipTab*` | `m_pTab` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x140c5d290` | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | `0x140c5d2c0` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x140c5d2f0` | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | `0x140c5d530` | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | `0x140c5d580` | `virtual void vfunc_5(int nEvent)` |

### Vftable `0x142e0b7b0` · subobject +0x0 · 9 slots

COL `0x143268e10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c5e770` | `LapenshardItemSlotBagPanel::`<br>`~LapenshardItemSlotBagPanel` | - |
| 1 | `0x140c5d290` | `LapenshardItemSlotBagPanel::vfunc_1` | yes |
| 2 | `0x140c5d2c0` | `LapenshardItemSlotBagPanel::vfunc_2` | yes |
| 3 | `0x140c5d2f0` | `LapenshardItemSlotBagPanel::vfunc_3` | yes |
| 4 | `0x140c5d530` | `LapenshardItemSlotBagPanel::vfunc_4` | yes |
| 5 | `0x140c5d580` | `LapenshardItemSlotBagPanel::vfunc_5` | yes |
| 6 | `0x140c5ed00` | `LapenshardSystemTabPanelBase::vfunc_6` | yes |
| 7 | `0x140c5ec20` | `LapenshardSystemTabPanelBase::vfunc_7` | yes |
| 8 | `0x140c5ec70` | `LapenshardSystemTabPanelBase::vfunc_8` | yes |

Vftable symbol(s): `??_7LapenshardItemSlotBagPanel@@6B@`

## LapenshardSourceItemSlotBagPanel

**class** · size 0x58 (pin) · bases `LapenshardSystemTabPanelBase` (source) · vftable `0x142e0d2c8` · source `src/ms2/unnamed/unit_140c5d230.h:159` · status partial

RTTI `LapenshardSourceItemSlotBagPanel` · TD `0x143a729e8` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `LapenshardSystemTabPanelBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `CString` | `m_strBag` | the bag's registry name |
| +0x30 | `UILapenshardUpgradeTab*` | `m_pTab` |  |
| +0x38 | `LapenshardItemArray` | `m_items` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x140c63780` | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | `0x140c637b0` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x140c637e0` | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | `0x140c63a00` | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | `0x140c63a70` | `virtual void vfunc_5(int nEvent)` |
| 8 | own | `vfunc_8` | `0x140c63ad0` | `virtual int vfunc_8(const char*`<br>`szMethod, const Scaleform::GFx::`<br>`Value* pArgs, unsigned int nArgs)` |

### Vftable `0x142e0d2c8` · subobject +0x0 · 9 slots

COL `0x143269338` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c6a4c0` | `LapenshardSourceItemSlotBagPanel::`<br>`~LapenshardSourceItemSlotBagPanel` | - |
| 1 | `0x140c63780` | `LapenshardSourceItemSlotBagPanel::vfunc_1` | yes |
| 2 | `0x140c637b0` | `LapenshardSourceItemSlotBagPanel::vfunc_2` | yes |
| 3 | `0x140c637e0` | `LapenshardSourceItemSlotBagPanel::vfunc_3` | yes |
| 4 | `0x140c63a00` | `LapenshardSourceItemSlotBagPanel::vfunc_4` | yes |
| 5 | `0x140c63a70` | `LapenshardSourceItemSlotBagPanel::vfunc_5` | yes |
| 6 | `0x140c5ed00` | `LapenshardSystemTabPanelBase::vfunc_6` | yes |
| 7 | `0x140c5ec20` | `LapenshardSystemTabPanelBase::vfunc_7` | yes |
| 8 | `0x140c63ad0` | `LapenshardSourceItemSlotBagPanel::vfunc_8` | yes |

Vftable symbol(s): `??_7LapenshardSourceItemSlotBagPanel@@6B@`

## LapenshardSystemTabContents

**class** · size 0x18 (pin) · bases `CPtred` (source) · vftable `0x142e0b6f8` · source `src/ms2/unnamed/unit_140c5d230.h:114` · status full

RTTI `LapenshardSystemTabContents` · TD `0x143a725c8` · 1 RTTI vftables, 12 slots · 12 recovered slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~LapenshardSystemTabContents` | `0x140c5e5f0` | `virtual`<br>`~LapenshardSystemTabContents(`<br>`)` |
| 1 | own | `vfunc_1` | `0x140c5ec30` | `virtual void vfunc_1(`<br>`)` |
| 2 | own | `vfunc_2` | `0x140c5ed50` | `virtual void vfunc_2(`<br>`int nEvent)` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3(`<br>`MS2Ptr<ASUIComponent>`<br>`ui) = 0` |
| 4 | own | `vfunc_4` | `0x140c5ec90` | `virtual void vfunc_4(`<br>`)` |
| 5 | own | `vfunc_5` | `0x140c5ed30` | `virtual void vfunc_5(`<br>`void* a1, void* a2,`<br>`void* a3)` |
| 6 | own | `vfunc_6` | `0x140c5ec50` | `virtual int vfunc_6(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 7 | own | `vfunc_7` | `0x140c5ecb0` | `virtual void vfunc_7(`<br>`void* a1, TPtr<`<br>`Unk_UISwfEntity_25>`<br>`a2, void* a3, void* a4)` |
| 8 | own | `vfunc_8` | - | `virtual int vfunc_8(`<br>`) = 0` |
| 9 | own | `vfunc_9` | `0x140c5ece0` | `virtual void vfunc_9(`<br>`CInPacket& packet)` |
| 10 | own | `vfunc_10` | `0x140c5ecf0` | `virtual void vfunc_10(`<br>`void* a1, bool b)` |
| 11 | own | `vfunc_11` | `0x140c608f0` | `virtual class MyPC*`<br>`vfunc_11()` |

### Vftable `0x142e0b6f8` · subobject +0x0 · 12 slots

COL `0x143268c88` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c5e7b0` | `LapenshardSystemTabContents::`<br>`~LapenshardSystemTabContents` | yes |
| 1 | `0x140c5ec30` | `LapenshardSystemTabContents::vfunc_1` | yes |
| 2 | `0x140c5ed50` | `LapenshardSystemTabContents::vfunc_2` | yes |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 4 | `0x140c5ec90` | `LapenshardSystemTabContents::vfunc_4` | yes |
| 5 | `0x140c5ed30` | `LapenshardSystemTabContents::vfunc_5` | yes |
| 6 | `0x140c5ec50` | `LapenshardSystemTabContents::vfunc_6` | yes |
| 7 | `0x140c5ecb0` | `LapenshardSystemTabContents::vfunc_7` | yes |
| 8 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 9 | `0x140c5ece0` | `LapenshardSystemTabContents::vfunc_9` | yes |
| 10 | `0x140c5ecf0` | `LapenshardSystemTabContents::vfunc_10` | yes |
| 11 | `0x140c608f0` | `LapenshardSystemTabContents::vfunc_11` | yes |

Vftable symbol(s): `??_7LapenshardSystemTabContents@@6B@`

## LapenshardSystemTabPanelBase

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142e0b760` · source `src/ms2/unnamed/unit_140c5d230.h:56` · status full

RTTI `LapenshardSystemTabPanelBase` · TD `0x143a72600` · 1 RTTI vftables, 9 slots · 9 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `MS2Ptr<ASUIComponent>` | `m_ui` | the page's movie |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~LapenshardSystemTabPanelBase` | `0x140c5e620` | `virtual`<br>`~LapenshardSystemTabPanelBase(`<br>`)` |
| 1 | own | `vfunc_1` | `0x140c5ec40` | `virtual void vfunc_1(`<br>`)` |
| 2 | own | `vfunc_2` | `0x140c5eca0` | `virtual void vfunc_2(`<br>`)` |
| 3 | own | `vfunc_3` | `0x140c5e900` | `virtual void vfunc_3(`<br>`)` |
| 4 | own | `vfunc_4` | `0x140c5e8f0` | `virtual void vfunc_4(`<br>`)` |
| 5 | own | `vfunc_5` | `0x140c5ed60` | `virtual void vfunc_5(`<br>`int nEvent)` |
| 6 | own | `vfunc_6` | `0x140c5ed00` | `virtual void vfunc_6(`<br>`MS2Ptr<CItem> spA,`<br>`MS2Ptr<CItem> spB)` |
| 7 | own | `vfunc_7` | `0x140c5ec20` | `virtual void vfunc_7(`<br>`int a1)` |
| 8 | own | `vfunc_8` | `0x140c5ec70` | `virtual int vfunc_8(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |

### Vftable `0x142e0b760` · subobject +0x0 · 9 slots

COL `0x143268d08` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c5e7f0` | `LapenshardSystemTabPanelBase::`<br>`~LapenshardSystemTabPanelBase` | yes |
| 1 | `0x140c5ec40` | `LapenshardSystemTabPanelBase::vfunc_1` | yes |
| 2 | `0x140c5eca0` | `LapenshardSystemTabPanelBase::vfunc_2` | yes |
| 3 | `0x140c5e900` | `LapenshardSystemTabPanelBase::vfunc_3` | yes |
| 4 | `0x140c5e8f0` | `LapenshardSystemTabPanelBase::vfunc_4` | yes |
| 5 | `0x140c5ed60` | `LapenshardSystemTabPanelBase::vfunc_5` | yes |
| 6 | `0x140c5ed00` | `LapenshardSystemTabPanelBase::vfunc_6` | yes |
| 7 | `0x140c5ec20` | `LapenshardSystemTabPanelBase::vfunc_7` | yes |
| 8 | `0x140c5ec70` | `LapenshardSystemTabPanelBase::vfunc_8` | yes |

Vftable symbol(s): `??_7LapenshardSystemTabPanelBase@@6B@`

## LapenshardUpgradeSlotPanel

**class** · size 0xc8 (pin) · bases `LapenshardSystemTabPanelBase` (source) · vftable `0x142e0d368` · source `src/ms2/unnamed/unit_140c5d230.h:202` · status partial

RTTI `LapenshardUpgradeSlotPanel` · TD `0x143a72a60` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `LapenshardSystemTabPanelBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `CString` | `m_strSource` | "lapenshardUpgradeSourceSlot" |
| +0x30 | `CString` | `m_strResult` | "lapenshardUpgradeResultSlot" |
| +0x38 | `CString` | `m_strBind` |  |
| +0x40 | `ATL::CAtlArray<CString>` | `m_slotNames` |  |
| +0x60 | `UILapenshardUpgradeTab*` | `m_pTab` |  |
| +0x68 | `MS2Ptr<CItem>` | `m_spSource` |  |
| +0x78 | `ATL::CAtlArray<MS2Ptr<`<br>`CItem> >` | `m_items` | the ingredient items |
| +0x98 | `LapenshardKindArray` | `m_kinds` | their kinds |
| +0xb8 | `MS2Ptr<ASUIComponent>` | `m_body` | "m_body" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x140c64e50` | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | `0x140c64e80` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x140c64eb0` | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | `0x140c650d0` | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | `0x140c651a0` | `virtual void vfunc_5(int nEvent)` |

### Vftable `0x142e0d368` · subobject +0x0 · 9 slots

COL `0x143269448` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c6a500` | `LapenshardUpgradeSlotPanel::`<br>`~LapenshardUpgradeSlotPanel` | - |
| 1 | `0x140c64e50` | `LapenshardUpgradeSlotPanel::vfunc_1` | yes |
| 2 | `0x140c64e80` | `LapenshardUpgradeSlotPanel::vfunc_2` | yes |
| 3 | `0x140c64eb0` | `LapenshardUpgradeSlotPanel::vfunc_3` | yes |
| 4 | `0x140c650d0` | `LapenshardUpgradeSlotPanel::vfunc_4` | yes |
| 5 | `0x140c651a0` | `LapenshardUpgradeSlotPanel::vfunc_5` | yes |
| 6 | `0x140c5ed00` | `LapenshardSystemTabPanelBase::vfunc_6` | yes |
| 7 | `0x140c5ec20` | `LapenshardSystemTabPanelBase::vfunc_7` | yes |
| 8 | `0x140c5ec70` | `LapenshardSystemTabPanelBase::vfunc_8` | yes |

Vftable symbol(s): `??_7LapenshardUpgradeSlotPanel@@6B@`

## NiAlphaController

**class** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_141851fd0.cpp:50` · status partial

TD `0x143a68ec8` · flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const class NiRTTI` | `ms_RTTI` |  |

## NiAVObject

**class** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_141851fd0.cpp:44` · status partial

TD `0x143a68b40` · flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const class NiRTTI` | `ms_RTTI` |  |

## NiFrustum

**class** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_141448b90.cpp:33` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float m_fLeft, m_fRight, m_fTop, m_fBottom,`<br>`m_fNear,` | `m_fFar` |  |
| - | `bool` | `m_bOrtho` |  |

## NiGFxOverlayClick

**class** · size 0xd8 (scan) · bases `NiRenderClick` (source) · vftable `0x14311b658` · source `src/ms2/unnamed/unit_14013acc0_gfxuilibraryinitializers.cpp:66` · status partial

RTTI `NiGFxOverlayClick` · TD `0x143aa0c78` · 1 RTTI vftables, 8 slots · flags: unit-local-view, offsets-incomplete, rtti-vftables

> //   UniqueSwfIDCreator::ms_ClassInfo; two empty strings; NiGFxOverlayClick::ms_RTTI. The atexit thunks of the destructible

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiViewRenderClick` | 0 | -1 | 0 | 3 | 64 | - |
| 2 | `NiRenderClick` | 0 | -1 | 0 | 2 | 64 | yes |
| 3 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const NiRTTI` | `ms_RTTI` |  |

### Vftable `0x14311b658` · subobject +0x0 · 8 slots

COL `0x1432d2370` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142303570` | `NiGFxOverlayClick::~NiGFxOverlayClick` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x1423035d0` | `NiGFxOverlayClick::GetRTTI` | - |
| 3 | `0x142303500` | `NiGFxOverlayClick::GetNumObjectsDrawn` | - |
| 4 | `0x1423034d0` | `NiGFxOverlayClick::GetCullTime` | - |
| 5 | `0x1423034e0` | `NiGFxOverlayClick::GetRenderTime` | - |
| 6 | `0x141d2b600` | `NiViewRenderClick::ReleaseCaches` | - |
| 7 | `0x142303520` | `NiGFxOverlayClick::PerformRendering` | - |

Vftable symbol(s): `??_7NiGFxOverlayClick@@6B@`

## NiLODNode

**class** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_141753550.cpp:32` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const NiRTTI` | `ms_RTTI` |  |
| static | `int` | `ms_iGlobalLOD` | C3: was DAT_1439fc854 |

## NiProperty

**class** · size 0x30 (scan) · bases `NiRefObject` (source) · vftable `0x142db23a8` · source `src/ms2/unnamed/unit_141851fd0.cpp:29` · status partial

RTTI `NiProperty` · TD `0x143a68a08` · 1 RTTI vftables, 20 slots · flags: unit-local-view, no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiObjectNET` | 0 | -1 | 0 | 3 | 64 | - |
| 2 | `NiObject` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142db23a8` · subobject +0x0 · 20 slots

COL `0x143254208` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14097ffe0` | `NiProperty::~NiProperty` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x1409803c0` | `NiProperty::GetRTTI` | - |
| 3 | `0x141d16f20` | `NiObject::CreateClone` | - |
| 4 | `0x141d18d60` | `NiProperty::LoadBinary` | - |
| 5 | `0x141d18d50` | `NiProperty::LinkObject` | - |
| 6 | `0x141d18d70` | `NiProperty::RegisterStreamables` | - |
| 7 | `0x141d18d80` | `NiProperty::SaveBinary` | - |
| 8 | `0x141d18d40` | `NiProperty::IsEqual` | - |
| 9 | `0x141d18d00` | `NiProperty::GetViewerStrings` | - |
| 10 | `0x1409801d0` | `NiObject::AddViewerStrings` | - |
| 11 | `0x141d184e0` | `NiObjectNET::ProcessClone` | - |
| 12 | `0x141d183b0` | `NiObjectNET::PostLinkObject` | - |
| 13 | `0x141d17340` | `NiObject::StreamCanSkip` | - |
| 14 | `0x141d17090` | `NiObject::GetStreamableRTTIName` | - |
| 15 | `0x141d17070` | `NiObject::GetBlockAllocationSize` | - |
| 16 | `0x141d17080` | `NiObject::GetGroup` | - |
| 17 | `0x141d17330` | `NiObject::SetGroup` | - |
| 18 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 19 | `0x141d18d90` | `NiProperty::Update` | - |

Vftable symbol(s): `??_7NiProperty@@6B@`

## NiRenderObject

**class** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_141753550.cpp:39` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const NiRTTI` | `ms_RTTI` |  |

## NiShadowManager

**class** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_1414a1c30.cpp:411` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `NiShadowManager*` | `ms_pkShadowManager` |  |

## NMByteTree

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_1415fd530.cpp:771` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `NMByteTreeNode*` | `head` |  |
| - | `size_t` | `size` |  |

## NmByteTreeIter

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_14160a570.cpp:10` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `node` |  |

## NMByteTreeNode

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_1415fd530.cpp:761` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `NMByteTreeNode*` | `left` |  |
| - | `NMByteTreeNode*` | `parent` |  |
| - | `NMByteTreeNode*` | `right` |  |
| - | `unsigned char` | `color` |  |
| - | `unsigned char` | `isNil` |  |
| - | `unsigned char` | `padding[6]` |  |
| - | `unsigned char` | `value` |  |

## NodeLayout

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_1415e2390.cpp:1975` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `left` |  |
| - | `void*` | `parent` |  |
| - | `void*` | `right` |  |
| - | `unsigned char` | `color` |  |
| - | `unsigned char` | `isNil` |  |
| - | `unsigned char` | `padding[6]` |  |
| - | `unsigned char` | `value[0x10]` |  |

## NotifyDebugMode

**class** · size 0x20 (pin) · bases `NotifyObject` (source) · vftable `0x142eb4868` · source `src/ms2/unnamed/unit_14116d540_inputkeyhandler.cpp:34` · status partial

RTTI `NotifyDebugMode` · TD `0x143a82e20` · 1 RTTI vftables, 2 slots · flags: assumed-names, unit-local-view, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NotifyObject` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `bool` | `m_bOn` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~NotifyDebugMode` | `0x14116df30` | `virtual ~NotifyDebugMode(`<br>`) = default` |
| 1 | own | `GetTypeName` | `0x140db4c70` | `virtual CStringW`<br>`GetTypeName()` |

### Vftable `0x142eb4868` · subobject +0x0 · 2 slots

COL `0x1432890f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14116dfd0` | `NotifyDebugMode::~NotifyDebugMode` | yes |
| 1 | `0x140db4c70` | `NotifyDebugMode::GetTypeName` | yes |

Vftable symbol(s): `??_7NotifyDebugMode@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/notifychangebuff.h:111`

## nxa::DefaultMemoryAllocator

**class** · size 0x8 (scan) · bases `MemoryAllocator` (source) · namespace `nxa` · vftable `0x142daadd8` · source `src/ms2/unnamed/unit_14092cb30_nxa.cpp:49` · status partial

RTTI `DefaultMemoryAllocator` · TD `0x143a67c08` · 1 RTTI vftables, 3 slots · flags: unit-local-view, no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `nxa::MemoryAllocator` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142daadd8` · subobject +0x0 · 3 slots

COL `0x1432522c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14092e6f0` | `nxa::DefaultMemoryAllocator::Alloc` | - |
| 1 | `0x14092ee20` | `nxa::DefaultMemoryAllocator::Free` | - |
| 2 | `0x14092e5b0` | `DefaultMemoryAllocator::nxa::~nxa` | - |

Vftable symbol(s): `??_7DefaultMemoryAllocator@nxa@@6B@`

## nxa::MemoryAllocator

**class** · size unknown · namespace `nxa` · vftable `0x142daadc0` · source `src/ms2/unnamed/unit_14092cb30_nxa.cpp:41` · status partial

RTTI `MemoryAllocator` · TD `0x143a67bd8` · 1 RTTI vftables, 2 slots · flags: unit-local-view, size-unknown, no-fields, rtti-vftables

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `Alloc` | - | `virtual void* Alloc(size_t nSize) = 0` |
| 1 | own | `Free` | - | `virtual void Free(void* p) = 0` |

### Vftable `0x142daadc0` · subobject +0x0 · 2 slots

COL `0x143252248` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

Vftable symbol(s): `??_7MemoryAllocator@nxa@@6B@`

## NxMat34

**class** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_14164c5a0.cpp:44` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int i0, i1, i2, i3, i4, i5, i6, i7, i8,`<br>`j0, j1,` | `j2` | M (3x3), then t at j0 |

## NxTriangleMeshDesc

**class** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_14164c5a0.cpp:52` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `nVerts` |  |
| - | `int` | `nTris` |  |
| - | `unsigned` | `vStride` |  |
| - | `unsigned` | `tStride` |  |
| - | `const char*` | `verts` |  |
| - | `const char*` | `tris` |  |
| - | `unsigned` | `flags` |  |
| - | `int` | `pad` |  |
| - | `unsigned __int64 q0, q1, q2, q3,` | `q4` |  |

## NxVec3

**class** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_14164c5a0.cpp:32` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float x, y,` | `z` |  |

## PngStructLite

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/lib_small_tail.cpp:176` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `pad[0x198]` |  |
| - | `const char*` | `zlib_msg` |  |

## QOSCompareStatics

**struct** · size unknown · bases `efd::QOSCompare` (source) · vftable unknown · source `src/ms2/unnamed/lib_efdqos_tail.cpp:98` · status partial

flags: unit-local-view, size-unknown

## RemakeOptionContext

**class** · size 0x80 (pin) · bases `CPtred` (source) · vftable `0x142d15a38` · source `src/ms2/unnamed/unit_140267390_remakeoptioncontext.cpp:37` · status partial

RTTI `RemakeOptionContext` · TD `0x143a55448` · 1 RTTI vftables, 1 slots · flags: assumed-names, unit-local-view, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_value18` |  |
| +0x1c | `int` | `m_value1c` |  |
| +0x20 | `__int64` | `m_value20` |  |
| +0x28 | `MS2Ptr<CItemOption>` | `m_option28` |  |
| +0x38 | `MS2Ptr<CItemOption>` | `m_option38` |  |
| +0x48 | `int` | `m_value48` |  |
| +0x4c | `int` | `m_value4c` |  |
| +0x50 | `Unk_RemakeOptionList50` | `m_list50` |  |
| +0x68 | `std::vector<MS2Ptr<`<br>`Probability::LogContext>`<br>`>` | `m_list68` | (C3: was<br>Unk_RemakeOptionList68) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~RemakeOptionContext` | - | `virtual`<br>`~RemakeOptionContext()` |

### Vftable `0x142d15a38` · subobject +0x0 · 1 slots

COL `0x143229148` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140280170` | `Unk_ScalarDeletingDtor` | - |

Vftable symbol(s): `??_7RemakeOptionContext@@6B@`

*Other unit-local views:* `src/ms2/commonfiles/commonstruct_3.cpp:115`

## RijndaelLocalsCx13

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/lib_cryptopp_gcm_cx13.cpp:14` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `std::uint32_t` | `cachedKeys[48]` |  |
| - | `std::uint32_t` | `workspace[8]` |  |
| - | `const std::uint8_t*` | `input` |  |
| - | `const std::uint8_t*` | `inputXor` |  |
| - | `const std::uint8_t*` | `outputXor` |  |
| - | `std::uint8_t*` | `output` |  |
| - | `std::size_t` | `inputIncrement` |  |
| - | `std::size_t` | `inputXorIncrement` |  |
| - | `std::size_t` | `outputXorIncrement` |  |
| - | `std::size_t` | `outputIncrement` |  |
| - | `std::size_t` | `registerSpill` |  |
| - | `std::size_t` | `lengthAndCounterFlag` |  |
| - | `std::size_t` | `keysBegin` |  |

## SceneNodeFunctor

**class** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_1413f9810.cpp:299` · status partial

flags: assumed-names, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `NiAVObject*` | `m_pTarget` |  |

## ShadowCullingProcess

**class** · size 0xd8 (scan) · bases `NiTerrainCullingProcess` (source) · vftable `0x142f610c0` · source `src/ms2/unnamed/unit_141753550.cpp:22` · status partial

RTTI `ShadowCullingProcess` · TD `0x143a951c8` · 1 RTTI vftables, 9 slots · flags: unit-local-view, no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiTerrainCullingProcess` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `NiMeshCullingProcess` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `NiCullingProcess` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetRTTI` | - | `virtual const NiRTTI* GetRTTI() const` |
| 1 | own | `Process` | - | `virtual void Process(NiAVObject* obj)` |

### Vftable `0x142f610c0` · subobject +0x0 · 9 slots

COL `0x1432b3e20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141753aa0` | `ShadowCullingProcess::~ShadowCullingProcess` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x141753bb0` | `ShadowCullingProcess::GetRTTI` | yes |
| 3 | `0x141753590` | `ShadowCullingProcess::Process` | yes |
| 4 | `0x141e2ed50` | `NiMeshCullingProcess::Process` | - |
| 5 | `0x141e2ed60` | `NiMeshCullingProcess::Process` | - |
| 6 | `0x141e2ed40` | `NiMeshCullingProcess::PreProcess` | - |
| 7 | `0x141e2ed20` | `NiMeshCullingProcess::PostProcess` | - |
| 8 | `0x140d96620` | `NiCullingProcess::AppendVirtual` | - |

Vftable symbol(s): `??_7ShadowCullingProcess@@6B@`

## StateTreeWatering

**class** · size 0x60 (pin) · bases `State`, `ICastingEventListener` (source) · vftable `0x142dd4918` (base subobject) · source `src/ms2/unnamed/unit_140ad5280.h:31` · status partial

RTTI `StateTreeWatering` · TD `0x143a6c550` · 2 RTTI vftables, 38 slots · flags: assumed-names, vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `ICastingEventListener` | 64 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x48 | `int` | `m_n48` | casting finished |
| +0x50 | `MS2Ptr<StateTreeWateringData>` | `m_spWatering` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateTreeWatering` | `0x140ad54c0` | `virtual`<br>`~StateTreeWatering()` |
| 1 | own | `vfunc_1` | `0x140ad5de0` | `virtual int vfunc_1(`<br>`)` |
| 3 | own | `vfunc_3` | `0x140ad57b0` | `virtual void vfunc_3(`<br>`double fTime)` |
| 4 | own | `vfunc_4` | `0x140ad5510` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 5 | own | `vfunc_5` | `0x140ad5830` | `virtual void vfunc_5(`<br>`int n)` |
| 6 | own | `vfunc_6` | `0x140ad5be0` | `virtual void vfunc_6(`<br>`)` |
| 7 | own | `vfunc_7` | `0x140ad5730` | `virtual void vfunc_7(`<br>`int n)` |
| 8 | own | `vfunc_8` | `0x140ad58a0` | `virtual void vfunc_8(`<br>`double fTime)` |
| 9 | own | `vfunc_9` | `0x140ad5a80` | `virtual void vfunc_9(`<br>`double fTime)` |
| 27 | own | `vfunc_27` | `0x140ad5d40` | `virtual MS2Ptr<`<br>`StateData> vfunc_27(`<br>`)` |
| 0 | listener | `OnCastingFinished` | `0x140ad5c30` | `virtual void`<br>`OnCastingFinished()` |

### Vftable `0x142dd4918` · subobject +0x0 · 36 slots

COL `0x14325d3e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ad5cc0` | `StateTreeWatering::~StateTreeWatering` | yes |
| 1 | `0x140ad5de0` | `StateTreeWatering::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x140ad57b0` | `StateTreeWatering::vfunc_3` | yes |
| 4 | `0x140ad5510` | `StateTreeWatering::vfunc_4` | yes |
| 5 | `0x140ad5830` | `StateTreeWatering::vfunc_5` | yes |
| 6 | `0x140ad5be0` | `StateTreeWatering::vfunc_6` | yes |
| 7 | `0x140ad5730` | `StateTreeWatering::vfunc_7` | yes |
| 8 | `0x140ad58a0` | `StateTreeWatering::vfunc_8` | yes |
| 9 | `0x140ad5a80` | `StateTreeWatering::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417b8110` | `State::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x140ad5d40` | `StateTreeWatering::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

### Vftable `0x142dd4a40` · subobject +0x40 · 2 slots

COL `0x14325d468` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ad5c30` | `StateTreeWatering::OnCastingFinished` | yes |
| 1 | `0x140ac3250` | `ICastingEventListener::OnCastingCancelled` | - |

Vftable symbol(s): `??_7StateTreeWatering@@6BState@@@`, `??_7StateTreeWatering@@6BICastingEventListener@@@`

## StateTreeWateringData

**class** · size 0x20 (pin) · bases `StateData` (source) · vftable `0x142dd48f8` · source `src/ms2/unnamed/unit_140ad5280.h:16` · status partial

RTTI `StateTreeWateringData` · TD `0x143a6c520` · 1 RTTI vftables, 3 slots · flags: assumed-names, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `StateData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CString` | `m_strAnim` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateTreeWateringData` | `0x140ad52f0` | `virtual`<br>`~StateTreeWateringData(`<br>`)` |
| 1 | own | `vfunc_1` | `0x140ad5330` | `virtual void vfunc_1(`<br>`Unk_StateDataArg* p)` |
| 2 | own | `vfunc_2` | `0x140ad5380` | `virtual void vfunc_2(`<br>`Unk_StateDataArg* p)` |

### Vftable `0x142dd48f8` · subobject +0x0 · 3 slots

COL `0x14325d358` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ad5d00` | `StateTreeWateringData::~StateTreeWateringData` | yes |
| 1 | `0x140ad5330` | `StateTreeWateringData::vfunc_1` | yes |
| 2 | `0x140ad5380` | `StateTreeWateringData::vfunc_2` | yes |

Vftable symbol(s): `??_7StateTreeWateringData@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/statedata.h:415`

## swig_cast_info

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/lib_ecrlua_tail.cpp:86` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `swig_type_info*` | `type` |  |
| - | `swig_converter_func` | `converter` |  |
| - | `swig_cast_info*` | `next` |  |
| - | `swig_cast_info*` | `prev` |  |

## swig_lua_class

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/lib_ecrlua_tail.cpp:104` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `const char*` | `name` |  |

## swig_lua_userdata

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/lib_ecrlua_tail.cpp:110` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `swig_type_info*` | `type` |  |
| - | `int` | `own` |  |
| - | `void*` | `ptr` |  |

## swig_module_info

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/lib_ecrlua_tail.cpp:94` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `swig_type_info**` | `types` |  |
| - | `size_t` | `size` |  |
| - | `swig_module_info*` | `next` |  |
| - | `swig_type_info**` | `type_initial` |  |
| - | `swig_cast_info**` | `cast_initial` |  |
| - | `void*` | `clientdata` |  |

## swig_type_info

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/lib_ecrlua_tail.cpp:76` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `const char*` | `name` |  |
| - | `const char*` | `str` |  |
| - | `swig_dycast_func` | `dcast` |  |
| - | `swig_cast_info*` | `cast` |  |
| - | `void*` | `clientdata` | swig_lua_class* |
| - | `int` | `owndata` |  |

## U1020Object

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_140001020_sfhelpers.cpp:88` · status partial

flags: unit-local-view, size-unknown

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `Slot0` | - | `virtual void Slot0()` |
| 1 | own | `Destroy` | - | `virtual void Destroy()` |

## U1020PagedArray

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_140001020_sfhelpers.cpp:95` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `Reserved` |  |
| - | `UPInt` | `Size` |  |
| - | `UPInt` | `NumPages` |  |
| - | `UPInt` | `MaxPages` |  |
| - | `void**` | `Pages` |  |

## UIAdPushDialog

**class** · size 0x3f0 (pin) · bases `UIDialog`, `UIDialogEventDispatcher` (source) · vftable `0x142e4add0` · source `src/ms2/unnamed/unit_140e3efd0.h:124` · status partial

TD `0x143a76158` · 3 RTTI vftables, 90 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |
| 6 | `UIDialogEventDispatcher` | 376 | -1 | 0 | 1 | 64 | yes |
| 7 | `TSingleton<class`<br>`UIDialogEventDispatcher>` | 376 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x1a0 | `Unk_AdEntityMap` | `m_entities` | id -> entity |
| +0x1d0 | `Unk_AdEntityMap` | `m_pending` | entities waiting for the<br>saved state |
| +0x200 | `TiXmlDocument` | `m_xmlLoaded` |  |
| +0x270 | `TiXmlDocument` | `m_xmlSave` |  |
| +0x2e0 | `TiXmlDocument` | `m_xmlAccountLoaded` |  |
| +0x350 | `TiXmlDocument` | `m_xmlAccountSave` |  |
| +0x3c0 | `int` | `m_nFlags` |  |
| +0x3c4 | `int` | `m_nShowState` |  |
| +0x3c8 | `Unk_IntervalTimer` | `m_tick` |  |
| +0x3d0 | `MS2Ptr<ASDialog>` | `m_limitedBundle` |  |
| +0x3e0 | `std::set<int>` | `m_sns` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIAdPushDialog` | `0x140e3f140` | `virtual ~UIAdPushDialog(`<br>`)` |
| 1 | own | `GetTypeName` | - | `virtual CString`<br>`GetTypeName()` |
| 2 | own | `OnLoadComplete` | - | `virtual void`<br>`OnLoadComplete()` |
| 4 | own | `vfunc_4` | - | `virtual int vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual int vfunc_5()` |
| 26 | own | `vfunc_26` | - | `virtual void vfunc_26()` |
| 43 | own | `vfunc_43` | - | `virtual void vfunc_43()` |
| 44 | own | `vfunc_44` | - | `virtual void vfunc_44(int`<br>`a1, int a2, int a3, int*`<br>`pWidth, int* pHeight)` |
| 49 | own | `vfunc_49` | - | `virtual void vfunc_49(`<br>`Scaleform::GFx::Value*`<br>`pValue, ASData* pData)` |
| 65 | own | `vfunc_65` | - | `virtual int vfunc_65()` |
| 67 | own | `vfunc_67` | - | `virtual void vfunc_67()` |
| 72 | own | `vfunc_72` | - | `virtual void vfunc_72()` |
| 76 | own | `vfunc_76` | - | `virtual void vfunc_76()` |

### Vftable `0x142e4add0` · subobject +0x0 · 84 slots

COL `0x143277c50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e454b0` | `UIAdPushDialog::~UIAdPushDialog` | yes |
| 1 | `0x140e3f2f0` | `UIAdPushDialog::GetTypeName` | yes |
| 2 | `0x1422db6c0` | `UISwfEntity::vfunc_2` | - |
| 3 | `0x1422db6d0` | `UISwfEntity::vfunc_3` | - |
| 4 | `0x140e3f590` | `UIAdPushDialog::vfunc_4` | yes |
| 5 | `0x140e3f9b0` | `UIAdPushDialog::vfunc_5` | yes |
| 6 | `0x1419237a0` | `UIDialog::vfunc_6` | yes |
| 7 | `0x1422dbaf0` | `UISwfEntity::vfunc_7` | - |
| 8 | `0x141924780` | `UIDialog::vfunc_8` | yes |
| 9 | `0x1419247b0` | `UIDialog::vfunc_9` | yes |
| 10 | `0x1422dc4d0` | `UISwfEntity::vfunc_10` | - |
| 11 | `0x1422dc4e0` | `UISwfEntity::vfunc_11` | - |
| 12 | `0x1422dc4f0` | `UISwfEntity::vfunc_12` | - |
| 13 | `0x141925900` | `UIDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1422dc520` | `UISwfEntity::vfunc_15` | - |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x140e3ff00` | `UIAdPushDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x140e401b0` | `UIAdPushDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x141925a50` | `UIDialog::vfunc_28` | yes |
| 29 | `0x1422dc730` | `UISwfEntity::vfunc_29` | - |
| 30 | `0x1422dc750` | `UISwfEntity::vfunc_30` | - |
| 31 | `0x1422dc770` | `UISwfEntity::vfunc_31` | - |
| 32 | `0x141925c10` | `UIDialog::vfunc_32` | yes |
| 33 | `0x1422dc7d0` | `UISwfEntity::vfunc_33` | - |
| 34 | `0x1422dc7f0` | `UISwfEntity::vfunc_34` | - |
| 35 | `0x1422dc810` | `UISwfEntity::vfunc_35` | - |
| 36 | `0x1422dc830` | `UISwfEntity::vfunc_36` | - |
| 37 | `0x1422dc850` | `UISwfEntity::vfunc_37` | - |
| 38 | `0x1422dc870` | `UISwfEntity::vfunc_38` | - |
| 39 | `0x1422dc890` | `UISwfEntity::vfunc_39` | - |
| 40 | `0x1422dc8b0` | `UISwfEntity::vfunc_40` | - |
| 41 | `0x141925c50` | `UIDialog::vfunc_41` | yes |
| 42 | `0x141925d60` | `UIDialog::vfunc_42` | yes |
| 43 | `0x140e404c0` | `UIAdPushDialog::vfunc_43` | yes |
| 44 | `0x140e40550` | `UIAdPushDialog::vfunc_44` | yes |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x140e457c0` | `UIAdPushDialog::vfunc_48` | - |
| 49 | `0x140e40400` | `UIAdPushDialog::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |
| 52 | `0x141923530` | `UIDialog::vfunc_52` | yes |
| 53 | `0x141923c90` | `UIDialog::vfunc_53` | yes |
| 54 | `0x141923ed0` | `UIDialog::vfunc_54` | yes |
| 55 | `0x1419247d0` | `UIDialog::vfunc_55` | yes |
| 56 | `0x141924810` | `UIDialog::vfunc_56` | yes |
| 57 | `0x141924830` | `UIDialog::vfunc_57` | yes |
| 58 | `0x141924850` | `UIDialog::vfunc_58` | yes |
| 59 | `0x141924870` | `UIDialog::vfunc_59` | yes |
| 60 | `0x141924890` | `UIDialog::vfunc_60` | yes |
| 61 | `0x1419248e0` | `UIDialog::vfunc_61` | yes |
| 62 | `0x141924900` | `UIDialog::vfunc_62` | yes |
| 63 | `0x1419249d0` | `UIDialog::vfunc_63` | yes |
| 64 | `0x1419249f0` | `UIDialog::vfunc_64` | yes |
| 65 | `0x140e3f340` | `UIAdPushDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x140e40690` | `UIAdPushDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x140e3f450` | `UIAdPushDialog::vfunc_72` | yes |
| 73 | `0x141925040` | `UIDialog::vfunc_73` | yes |
| 74 | `0x141925100` | `UIDialog::vfunc_74` | yes |
| 75 | `0x141925120` | `UIDialog::vfunc_75` | yes |
| 76 | `0x140e403f0` | `UIAdPushDialog::vfunc_76` | yes |
| 77 | `0x141925690` | `UIDialog::vfunc_77` | yes |
| 78 | `0x141925720` | `UIDialog::vfunc_78` | yes |
| 79 | `0x1419259c0` | `UIDialog::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |

### Vftable `0x142e4b078` · subobject +0x18 · 1 slots

COL `0x143277da8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

### Vftable `0x142e4b088` · subobject +0x178 · 5 slots

COL `0x143277dd0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e45318` | `UIAdPushDialog::~UIAdPushDialog` | yes |
| 1 | `0x141928170` | `UIDialogEventDispatcher::vfunc_1` | yes |
| 2 | `0x141928200` | `UIDialogEventDispatcher::vfunc_2` | yes |
| 3 | `0x141928290` | `UIDialogEventDispatcher::vfunc_3` | yes |
| 4 | `0x141928320` | `UIDialogEventDispatcher::vfunc_4` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:300`

## UIAdventureLevelExpBar

**class** · size 0x78 (pin) · bases `UIHeadUpDisplay`, `UIStatusEventListener` (source) · vftable `0x142dec000` · source `src/ms2/unnamed/unit_140ba6b20.h:14` · status partial

RTTI `UIAdventureLevelExpBar` · TD `0x143a6ed88` · 3 RTTI vftables, 85 slots · flags: no-fields, rtti-vftables

> // Recovered from MapleStory2.exe KMS2_DEV x64 (2022-04-13). UIAdventureLevelExpBar (RTTI .?AVUIAdventureLevelExpBar@@,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIHeadUpDisplay` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |
| 6 | `UIStatusEventListener` | 112 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIAdventureLevelExpBar` | `0x140ba6ba0` | `virtual`<br>`~UIAdventureLevelExpBar(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140ba6c00` | `virtual CString`<br>`GetTypeName()` |
| 2 | own | `vfunc_2` | `0x140ba6c50` | `virtual void vfunc_2(`<br>`)` |
| 3 | own | `vfunc_3` | `0x140ba6c90` | `virtual void vfunc_3(`<br>`)` |
| 4 | own | `vfunc_oa0_20` | - | `virtual void`<br>`vfunc_oa0_20(int a1)` |
| 22 | own | `OnLoadComplete` | `0x140ba72b0` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | `0x140ba7660` | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 41 | own | `vfunc_41` | `0x140ba7710` | `virtual void vfunc_41(`<br>`const Scaleform::`<br>`GFx::Value& root)` |
| 43 | own | `vfunc_43` | `0x140ba7360` | `virtual void vfunc_43(`<br>`)` |
| 45 | own | `vfunc_45` | `0x140ba74a0` | `virtual void vfunc_45(`<br>`Scaleform::GFx::`<br>`Value* pRetVal, const`<br>`CString& strMethod,`<br>`ASData* pArgs)` |

### Vftable `0x142dec000` · subobject +0x0 · 52 slots

COL `0x143263890` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ba7c20` | `UIAdventureLevelExpBar::`<br>`~UIAdventureLevelExpBar` | yes |
| 1 | `0x140ba6c00` | `UIAdventureLevelExpBar::GetTypeName` | yes |
| 2 | `0x140ba6c50` | `UIAdventureLevelExpBar::vfunc_2` | yes |
| 3 | `0x140ba6c90` | `UIAdventureLevelExpBar::vfunc_3` | yes |
| 4 | `0x1422dbac0` | `UISwfEntity::vfunc_4` | - |
| 5 | `0x1422dbad0` | `UISwfEntity::vfunc_5` | - |
| 6 | `0x1422dbae0` | `UISwfEntity::vfunc_6` | - |
| 7 | `0x1422dbaf0` | `UISwfEntity::vfunc_7` | - |
| 8 | `0x1422dbc20` | `UISwfEntity::vfunc_8` | - |
| 9 | `0x1422dbcc0` | `UISwfEntity::vfunc_9` | - |
| 10 | `0x1422dc4d0` | `UISwfEntity::vfunc_10` | - |
| 11 | `0x1422dc4e0` | `UISwfEntity::vfunc_11` | - |
| 12 | `0x1422dc4f0` | `UISwfEntity::vfunc_12` | - |
| 13 | `0x1422dc500` | `UISwfEntity::vfunc_13` | - |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1422dc520` | `UISwfEntity::vfunc_15` | - |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1422dc540` | `UISwfEntity::vfunc_17` | - |
| 18 | `0x1422dc550` | `UISwfEntity::vfunc_18` | - |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x140ba72b0` | `UIAdventureLevelExpBar::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x14131ed10` | `UIObject::vfunc_26` | yes |
| 27 | `0x1422dc700` | `UISwfEntity::vfunc_27` | - |
| 28 | `0x140ba7660` | `UIAdventureLevelExpBar::vfunc_28` | yes |
| 29 | `0x1422dc730` | `UISwfEntity::vfunc_29` | - |
| 30 | `0x1422dc750` | `UISwfEntity::vfunc_30` | - |
| 31 | `0x1422dc770` | `UISwfEntity::vfunc_31` | - |
| 32 | `0x1422dc7b0` | `UISwfEntity::vfunc_32` | - |
| 33 | `0x1422dc7d0` | `UISwfEntity::vfunc_33` | - |
| 34 | `0x1422dc7f0` | `UISwfEntity::vfunc_34` | - |
| 35 | `0x1422dc810` | `UISwfEntity::vfunc_35` | - |
| 36 | `0x1422dc830` | `UISwfEntity::vfunc_36` | - |
| 37 | `0x1422dc850` | `UISwfEntity::vfunc_37` | - |
| 38 | `0x1422dc870` | `UISwfEntity::vfunc_38` | - |
| 39 | `0x1422dc890` | `UISwfEntity::vfunc_39` | - |
| 40 | `0x1422dc8b0` | `UISwfEntity::vfunc_40` | - |
| 41 | `0x140ba7710` | `UIAdventureLevelExpBar::vfunc_41` | yes |
| 42 | `0x14131ee90` | `UIObject::vfunc_42` | yes |
| 43 | `0x140ba7360` | `UIAdventureLevelExpBar::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x140ba74a0` | `UIAdventureLevelExpBar::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x140ba7c70` | `UIAdventureLevelExpBar::vfunc_48` | - |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |

### Vftable `0x142dec1a8` · subobject +0x18 · 1 slots

COL `0x143263960` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422dc790` | `UISwfEntity::OnMessage` | - |

### Vftable `0x142dec1b8` · subobject +0x70 · 32 slots

COL `0x143263988` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ba7c10` | `UIAdventureLevelExpBar::`<br>`~UIAdventureLevelExpBar` | yes |
| 1 | `0x141b0cc40` | `UIStatusEventListener::vfunc_oa0_1` | yes |
| 2 | `0x140aa6d70` | `UIStatusEventListener::vfunc_oa0_2` | yes |
| 3 | `0x140ba4fc0` | `UIStatusEventListener::vfunc_oa0_3` | - |
| 4 | `0x140ba4fe0` | `UIStatusEventListener::vfunc_oa0_4` | - |
| 5 | `0x140aa6d80` | `UIStatusEventListener::vfunc_oa0_5` | yes |
| 6 | `0x140aa6d90` | `UIStatusEventListener::vfunc_oa0_6` | yes |
| 7 | `0x140aa6de0` | `UIStatusEventListener::vfunc_oa0_7` | yes |
| 8 | `0x140aa6e60` | `UIStatusEventListener::vfunc_oa0_8` | yes |
| 9 | `0x140ba4fd0` | `UIStatusEventListener::vfunc_oa0_9` | - |
| 10 | `0x140aa6da0` | `UIStatusEventListener::vfunc_oa0_10` | yes |
| 11 | `0x140aa6e50` | `UIStatusEventListener::vfunc_oa0_11` | yes |
| 12 | `0x140aa6ed0` | `UIStatusEventListener::vfunc_oa0_12` | yes |
| 13 | `0x140aa6ee0` | `UIStatusEventListener::vfunc_oa0_13` | yes |
| 14 | `0x140aa6e30` | `UIStatusEventListener::vfunc_oa0_14` | yes |
| 15 | `0x140aa6e40` | `UIStatusEventListener::vfunc_oa0_15` | yes |
| 16 | `0x140aa6dd0` | `UIStatusEventListener::vfunc_oa0_16` | yes |
| 17 | `0x140aa6e10` | `UIStatusEventListener::vfunc_oa0_17` | yes |
| 18 | `0x140aa6e20` | `UIStatusEventListener::vfunc_oa0_18` | yes |
| 19 | `0x140aa6dc0` | `UIStatusEventListener::vfunc_oa0_19` | yes |
| 20 | `0x140ba7630` | `UIAdventureLevelExpBar::vfunc_oa0_20` | yes |
| 21 | `0x140aa6eb0` | `UIStatusEventListener::vfunc_oa0_21` | yes |
| 22 | `0x140aa6f20` | `UIStatusEventListener::vfunc_oa0_22` | yes |
| 23 | `0x140aa6f10` | `UIStatusEventListener::vfunc_oa0_23` | yes |
| 24 | `0x140aa6f30` | `UIStatusEventListener::vfunc_oa0_24` | yes |
| 25 | `0x140aa6f00` | `UIStatusEventListener::vfunc_oa0_25` | yes |
| 26 | `0x140aa6ef0` | `UIStatusEventListener::vfunc_oa0_26` | yes |
| 27 | `0x140aa6e90` | `UIStatusEventListener::vfunc_oa0_27` | yes |
| 28 | `0x140aa6ea0` | `UIStatusEventListener::vfunc_oa0_28` | yes |
| 29 | `0x140aa6ec0` | `UIStatusEventListener::vfunc_oa0_29` | yes |
| 30 | `0x140aa6d50` | `UIStatusEventListener::vfunc_oa0_30` | yes |
| 31 | `0x140aa6d60` | `UIStatusEventListener::vfunc_oa0_31` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:1984`

## UIBuffBalloon

**class** · size 0xf0 (pin) · bases `UIHudEntity` (source) · vftable `0x142ed2020` · source `src/ms2/unnamed/unit_14128e7f0.h:8` · status partial

RTTI `UIBuffBalloon` · TD `0x143a856b8` · 2 RTTI vftables, 53 slots · flags: no-fields, rtti-vftables

> // unit_14128e7f0.h - UIBuffBalloon (RTTI .?AVUIBuffBalloon@@, 0xf0 bytes like UIHudEntity: no fields of its own, the

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIHudEntity` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIBuffBalloon` | `0x14128eeb0` | `virtual ~UIBuffBalloon()` |
| 1 | own | `GetTypeName` | `0x14128eef0` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x14128ef40` | `virtual void OnLoadComplete(`<br>`)` |

### Vftable `0x142ed2020` · subobject +0x0 · 52 slots

COL `0x14328ed18` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14128f780` | `UIBuffBalloon::~UIBuffBalloon` | yes |
| 1 | `0x14128eef0` | `UIBuffBalloon::GetTypeName` | yes |
| 2 | `0x1422db6c0` | `UISwfEntity::vfunc_2` | - |
| 3 | `0x1422db6d0` | `UISwfEntity::vfunc_3` | - |
| 4 | `0x1422dbac0` | `UISwfEntity::vfunc_4` | - |
| 5 | `0x1422dbad0` | `UISwfEntity::vfunc_5` | - |
| 6 | `0x1422dbae0` | `UISwfEntity::vfunc_6` | - |
| 7 | `0x1422dbaf0` | `UISwfEntity::vfunc_7` | - |
| 8 | `0x1422dbc20` | `UISwfEntity::vfunc_8` | - |
| 9 | `0x1422dbcc0` | `UISwfEntity::vfunc_9` | - |
| 10 | `0x140f49930` | `UIHudEntity::vfunc_10` | yes |
| 11 | `0x1422dc4e0` | `UISwfEntity::vfunc_11` | - |
| 12 | `0x1422dc4f0` | `UISwfEntity::vfunc_12` | - |
| 13 | `0x1422dc500` | `UISwfEntity::vfunc_13` | - |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x140f49950` | `UIHudEntity::vfunc_15` | yes |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1422dc540` | `UISwfEntity::vfunc_17` | - |
| 18 | `0x1422dc550` | `UISwfEntity::vfunc_18` | - |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x14128ef40` | `UIBuffBalloon::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x140f49900` | `UIHudEntity::vfunc_26` | yes |
| 27 | `0x1422dc700` | `UISwfEntity::vfunc_27` | - |
| 28 | `0x1422dc710` | `UISwfEntity::vfunc_28` | - |
| 29 | `0x1422dc730` | `UISwfEntity::vfunc_29` | - |
| 30 | `0x1422dc750` | `UISwfEntity::vfunc_30` | - |
| 31 | `0x1422dc770` | `UISwfEntity::vfunc_31` | - |
| 32 | `0x1422dc7b0` | `UISwfEntity::vfunc_32` | - |
| 33 | `0x1422dc7d0` | `UISwfEntity::vfunc_33` | - |
| 34 | `0x1422dc7f0` | `UISwfEntity::vfunc_34` | - |
| 35 | `0x1422dc810` | `UISwfEntity::vfunc_35` | - |
| 36 | `0x1422dc830` | `UISwfEntity::vfunc_36` | - |
| 37 | `0x1422dc850` | `UISwfEntity::vfunc_37` | - |
| 38 | `0x1422dc870` | `UISwfEntity::vfunc_38` | - |
| 39 | `0x1422dc890` | `UISwfEntity::vfunc_39` | - |
| 40 | `0x1422dc8b0` | `UISwfEntity::vfunc_40` | - |
| 41 | `0x140f49de0` | `UIHudEntity::vfunc_41` | yes |
| 42 | `0x14131ee90` | `UIObject::vfunc_42` | yes |
| 43 | `0x1422dc950` | `UISwfEntity::vfunc_43` | - |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x14128f7c0` | `UIBuffBalloon::vfunc_48` | - |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |

### Vftable `0x142ed21c8` · subobject +0x18 · 1 slots

COL `0x14328edb8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422dc790` | `UISwfEntity::OnMessage` | - |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2004`

*Nested types:* `Entity`

## UIChangeJobDialog

**class** · size 0x1c8 (pin) · bases `UIDialog` (source) · vftable `0x142df3458` · source `src/ms2/unnamed/unit_140bd7e10.h:17` · status partial

RTTI `UIChangeJobDialog` · TD `0x143a70050` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // unit_140bd7e10.h - UIChangeJobDialog (RTTI .?AVUIChangeJobDialog@@, 0x1c8 bytes: UIDialog + the chosen job and a CAtlMap-shaped

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x178 | `int` | `m_nJobCode` | the job shown |
| +0x180 | `CChangeJobTable::DataMap` | `m_map` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIChangeJobDialog` | `0x140bd7eb0` | `virtual`<br>`~UIChangeJobDialog()` |
| 1 | own | `GetTypeName` | `0x140bd7f00` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140bd7f50` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | `0x140bd7fa0` | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::GFx::`<br>`Value* pArgs, unsigned`<br>`int nArgs)` |
| 48 | own | `vfunc_48` | `0x140bd8b70` | `virtual int vfunc_48()` |

### Vftable `0x142df3458` · subobject +0x0 · 84 slots

COL `0x1432650a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140bd8b20` | `UIChangeJobDialog::~UIChangeJobDialog` | yes |
| 1 | `0x140bd7f00` | `UIChangeJobDialog::GetTypeName` | yes |
| 2 | `0x1422db6c0` | `UISwfEntity::vfunc_2` | - |
| 3 | `0x1422db6d0` | `UISwfEntity::vfunc_3` | - |
| 4 | `0x1419237c0` | `UIDialog::vfunc_4` | yes |
| 5 | `0x141923a70` | `UIDialog::vfunc_5` | yes |
| 6 | `0x1419237a0` | `UIDialog::vfunc_6` | yes |
| 7 | `0x1422dbaf0` | `UISwfEntity::vfunc_7` | - |
| 8 | `0x141924780` | `UIDialog::vfunc_8` | yes |
| 9 | `0x1419247b0` | `UIDialog::vfunc_9` | yes |
| 10 | `0x1422dc4d0` | `UISwfEntity::vfunc_10` | - |
| 11 | `0x1422dc4e0` | `UISwfEntity::vfunc_11` | - |
| 12 | `0x1422dc4f0` | `UISwfEntity::vfunc_12` | - |
| 13 | `0x141925900` | `UIDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1422dc520` | `UISwfEntity::vfunc_15` | - |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x140bd7f50` | `UIChangeJobDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140bd7fa0` | `UIChangeJobDialog::vfunc_28` | yes |
| 29 | `0x1422dc730` | `UISwfEntity::vfunc_29` | - |
| 30 | `0x1422dc750` | `UISwfEntity::vfunc_30` | - |
| 31 | `0x1422dc770` | `UISwfEntity::vfunc_31` | - |
| 32 | `0x141925c10` | `UIDialog::vfunc_32` | yes |
| 33 | `0x1422dc7d0` | `UISwfEntity::vfunc_33` | - |
| 34 | `0x1422dc7f0` | `UISwfEntity::vfunc_34` | - |
| 35 | `0x1422dc810` | `UISwfEntity::vfunc_35` | - |
| 36 | `0x1422dc830` | `UISwfEntity::vfunc_36` | - |
| 37 | `0x1422dc850` | `UISwfEntity::vfunc_37` | - |
| 38 | `0x1422dc870` | `UISwfEntity::vfunc_38` | - |
| 39 | `0x1422dc890` | `UISwfEntity::vfunc_39` | - |
| 40 | `0x1422dc8b0` | `UISwfEntity::vfunc_40` | - |
| 41 | `0x141925c50` | `UIDialog::vfunc_41` | yes |
| 42 | `0x141925d60` | `UIDialog::vfunc_42` | yes |
| 43 | `0x1419257b0` | `UIDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x140bd8b70` | `UIChangeJobDialog::vfunc_48` | yes |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |
| 52 | `0x141923530` | `UIDialog::vfunc_52` | yes |
| 53 | `0x141923c90` | `UIDialog::vfunc_53` | yes |
| 54 | `0x141923ed0` | `UIDialog::vfunc_54` | yes |
| 55 | `0x1419247d0` | `UIDialog::vfunc_55` | yes |
| 56 | `0x141924810` | `UIDialog::vfunc_56` | yes |
| 57 | `0x141924830` | `UIDialog::vfunc_57` | yes |
| 58 | `0x141924850` | `UIDialog::vfunc_58` | yes |
| 59 | `0x141924870` | `UIDialog::vfunc_59` | yes |
| 60 | `0x141924890` | `UIDialog::vfunc_60` | yes |
| 61 | `0x1419248e0` | `UIDialog::vfunc_61` | yes |
| 62 | `0x141924900` | `UIDialog::vfunc_62` | yes |
| 63 | `0x1419249d0` | `UIDialog::vfunc_63` | yes |
| 64 | `0x1419249f0` | `UIDialog::vfunc_64` | yes |
| 65 | `0x141924a10` | `UIDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x141924d70` | `UIDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x141925030` | `UIDialog::vfunc_72` | yes |
| 73 | `0x141925040` | `UIDialog::vfunc_73` | yes |
| 74 | `0x141925100` | `UIDialog::vfunc_74` | yes |
| 75 | `0x141925120` | `UIDialog::vfunc_75` | yes |
| 76 | `0x141925670` | `UIDialog::vfunc_76` | yes |
| 77 | `0x141925690` | `UIDialog::vfunc_77` | yes |
| 78 | `0x141925720` | `UIDialog::vfunc_78` | yes |
| 79 | `0x1419259c0` | `UIDialog::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |

### Vftable `0x142df3700` · subobject +0x18 · 1 slots

COL `0x143265148` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2291`

## UIHomeSaveSlotDialog

**class** · size 0x180 (pin) · bases `UIDialog` (source) · vftable `0x142e8d0c0` · source `src/ms2/unnamed/unit_140fa9eb0.h:13` · status partial

TD `0x143a71568` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x178 | `int` | `m_saveMode` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIHomeSaveSlotDialog` | `0x140fa9f20` | `virtual`<br>`~UIHomeSaveSlotDialog(`<br>`)` |
| 1 | own | `GetTypeName` | - | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140fa9fb0` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | `0x140faa070` | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 48 | own | `vfunc_48` | `0x140fac7b0` | `virtual int vfunc_48(`<br>`)` |
| 79 | own | `vfunc_79` | `0x140faa010` | `virtual void vfunc_79(`<br>`void* p)` |

### Vftable `0x142e8d0c0` · subobject +0x0 · 84 slots

COL `0x143282e00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140fac750` | `UIHomeSaveSlotDialog::~UIHomeSaveSlotDialog` | yes |
| 1 | `0x140fa9f60` | `UIHomeSaveSlotDialog::GetTypeName` | yes |
| 2 | `0x1422db6c0` | `UISwfEntity::vfunc_2` | - |
| 3 | `0x1422db6d0` | `UISwfEntity::vfunc_3` | - |
| 4 | `0x1419237c0` | `UIDialog::vfunc_4` | yes |
| 5 | `0x141923a70` | `UIDialog::vfunc_5` | yes |
| 6 | `0x1419237a0` | `UIDialog::vfunc_6` | yes |
| 7 | `0x1422dbaf0` | `UISwfEntity::vfunc_7` | - |
| 8 | `0x141924780` | `UIDialog::vfunc_8` | yes |
| 9 | `0x1419247b0` | `UIDialog::vfunc_9` | yes |
| 10 | `0x1422dc4d0` | `UISwfEntity::vfunc_10` | - |
| 11 | `0x1422dc4e0` | `UISwfEntity::vfunc_11` | - |
| 12 | `0x1422dc4f0` | `UISwfEntity::vfunc_12` | - |
| 13 | `0x141925900` | `UIDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1422dc520` | `UISwfEntity::vfunc_15` | - |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x140fa9fb0` | `UIHomeSaveSlotDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140faa070` | `UIHomeSaveSlotDialog::vfunc_28` | yes |
| 29 | `0x1422dc730` | `UISwfEntity::vfunc_29` | - |
| 30 | `0x1422dc750` | `UISwfEntity::vfunc_30` | - |
| 31 | `0x1422dc770` | `UISwfEntity::vfunc_31` | - |
| 32 | `0x141925c10` | `UIDialog::vfunc_32` | yes |
| 33 | `0x1422dc7d0` | `UISwfEntity::vfunc_33` | - |
| 34 | `0x1422dc7f0` | `UISwfEntity::vfunc_34` | - |
| 35 | `0x1422dc810` | `UISwfEntity::vfunc_35` | - |
| 36 | `0x1422dc830` | `UISwfEntity::vfunc_36` | - |
| 37 | `0x1422dc850` | `UISwfEntity::vfunc_37` | - |
| 38 | `0x1422dc870` | `UISwfEntity::vfunc_38` | - |
| 39 | `0x1422dc890` | `UISwfEntity::vfunc_39` | - |
| 40 | `0x1422dc8b0` | `UISwfEntity::vfunc_40` | - |
| 41 | `0x141925c50` | `UIDialog::vfunc_41` | yes |
| 42 | `0x141925d60` | `UIDialog::vfunc_42` | yes |
| 43 | `0x1419257b0` | `UIDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x140fac7b0` | `UIHomeSaveSlotDialog::vfunc_48` | yes |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |
| 52 | `0x141923530` | `UIDialog::vfunc_52` | yes |
| 53 | `0x141923c90` | `UIDialog::vfunc_53` | yes |
| 54 | `0x141923ed0` | `UIDialog::vfunc_54` | yes |
| 55 | `0x1419247d0` | `UIDialog::vfunc_55` | yes |
| 56 | `0x141924810` | `UIDialog::vfunc_56` | yes |
| 57 | `0x141924830` | `UIDialog::vfunc_57` | yes |
| 58 | `0x141924850` | `UIDialog::vfunc_58` | yes |
| 59 | `0x141924870` | `UIDialog::vfunc_59` | yes |
| 60 | `0x141924890` | `UIDialog::vfunc_60` | yes |
| 61 | `0x1419248e0` | `UIDialog::vfunc_61` | yes |
| 62 | `0x141924900` | `UIDialog::vfunc_62` | yes |
| 63 | `0x1419249d0` | `UIDialog::vfunc_63` | yes |
| 64 | `0x1419249f0` | `UIDialog::vfunc_64` | yes |
| 65 | `0x141924a10` | `UIDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x141924d70` | `UIDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x141925030` | `UIDialog::vfunc_72` | yes |
| 73 | `0x141925040` | `UIDialog::vfunc_73` | yes |
| 74 | `0x141925100` | `UIDialog::vfunc_74` | yes |
| 75 | `0x141925120` | `UIDialog::vfunc_75` | yes |
| 76 | `0x141925670` | `UIDialog::vfunc_76` | yes |
| 77 | `0x141925690` | `UIDialog::vfunc_77` | yes |
| 78 | `0x141925720` | `UIDialog::vfunc_78` | yes |
| 79 | `0x140faa010` | `UIHomeSaveSlotDialog::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |

### Vftable `0x142e8d368` · subobject +0x18 · 1 slots

COL `0x143282ea0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2238`

## UIHomeSummonDialog

**class** · size 0x1a0 (pin) · bases `UIDialog` (source) · vftable `0x142ed4028` · source `src/ms2/unnamed/unit_141299650.h:17` · status partial

RTTI `UIHomeSummonDialog` · TD `0x143a84808` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // UIHomeSummonDialog (RTTI .?AVUIHomeSummonDialog@@, 0x1a0 bytes, UI id 0x4ede: the house owner types a visitor's name and

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x178 | `CString` | `m_178` | the name shown / preset |
| +0x180 | `MS2Ptr<ASButton>` | `m_180` | "m_confirmButton" |
| +0x190 | `MS2Ptr<ASTextInput>` | `m_190` | "m_textInput" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIHomeSummonDialog` | `0x141299700` | `virtual`<br>`~UIHomeSummonDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x141299780` | `virtual CString`<br>`GetTypeName()` |
| 13 | own | `vfunc_13` | `0x141299af0` | `virtual int`<br>`vfunc_13()` |
| 22 | own | `OnLoadComplete` | `0x141299880` | `virtual void`<br>`OnLoadComplete(`<br>`)` |
| 26 | own | `vfunc_26` | `0x141299ab0` | `virtual void`<br>`vfunc_26()` |
| 43 | own | `vfunc_43` | `0x1412997d0` | `virtual void`<br>`vfunc_43()` |
| 0 | IMessageListener | `OnMessage` | `0x141299dd0` | `virtual int`<br>`OnMessage(`<br>`UISwfEntity*`<br>`pSender, UIMsg*`<br>`pMsg)` |

### Vftable `0x142ed4028` · subobject +0x0 · 84 slots

COL `0x14328f1c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14129a240` | `UIHomeSummonDialog::~UIHomeSummonDialog` | yes |
| 1 | `0x141299780` | `UIHomeSummonDialog::GetTypeName` | yes |
| 2 | `0x1422db6c0` | `UISwfEntity::vfunc_2` | - |
| 3 | `0x1422db6d0` | `UISwfEntity::vfunc_3` | - |
| 4 | `0x1419237c0` | `UIDialog::vfunc_4` | yes |
| 5 | `0x141923a70` | `UIDialog::vfunc_5` | yes |
| 6 | `0x1419237a0` | `UIDialog::vfunc_6` | yes |
| 7 | `0x1422dbaf0` | `UISwfEntity::vfunc_7` | - |
| 8 | `0x141924780` | `UIDialog::vfunc_8` | yes |
| 9 | `0x1419247b0` | `UIDialog::vfunc_9` | yes |
| 10 | `0x1422dc4d0` | `UISwfEntity::vfunc_10` | - |
| 11 | `0x1422dc4e0` | `UISwfEntity::vfunc_11` | - |
| 12 | `0x1422dc4f0` | `UISwfEntity::vfunc_12` | - |
| 13 | `0x141299af0` | `UIHomeSummonDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1422dc520` | `UISwfEntity::vfunc_15` | - |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141299880` | `UIHomeSummonDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141299ab0` | `UIHomeSummonDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x141925a50` | `UIDialog::vfunc_28` | yes |
| 29 | `0x1422dc730` | `UISwfEntity::vfunc_29` | - |
| 30 | `0x1422dc750` | `UISwfEntity::vfunc_30` | - |
| 31 | `0x1422dc770` | `UISwfEntity::vfunc_31` | - |
| 32 | `0x141925c10` | `UIDialog::vfunc_32` | yes |
| 33 | `0x1422dc7d0` | `UISwfEntity::vfunc_33` | - |
| 34 | `0x1422dc7f0` | `UISwfEntity::vfunc_34` | - |
| 35 | `0x1422dc810` | `UISwfEntity::vfunc_35` | - |
| 36 | `0x1422dc830` | `UISwfEntity::vfunc_36` | - |
| 37 | `0x1422dc850` | `UISwfEntity::vfunc_37` | - |
| 38 | `0x1422dc870` | `UISwfEntity::vfunc_38` | - |
| 39 | `0x1422dc890` | `UISwfEntity::vfunc_39` | - |
| 40 | `0x1422dc8b0` | `UISwfEntity::vfunc_40` | - |
| 41 | `0x141925c50` | `UIDialog::vfunc_41` | yes |
| 42 | `0x141925d60` | `UIDialog::vfunc_42` | yes |
| 43 | `0x1412997d0` | `UIHomeSummonDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x14129a280` | `UIHomeSummonDialog::vfunc_48` | - |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |
| 52 | `0x141923530` | `UIDialog::vfunc_52` | yes |
| 53 | `0x141923c90` | `UIDialog::vfunc_53` | yes |
| 54 | `0x141923ed0` | `UIDialog::vfunc_54` | yes |
| 55 | `0x1419247d0` | `UIDialog::vfunc_55` | yes |
| 56 | `0x141924810` | `UIDialog::vfunc_56` | yes |
| 57 | `0x141924830` | `UIDialog::vfunc_57` | yes |
| 58 | `0x141924850` | `UIDialog::vfunc_58` | yes |
| 59 | `0x141924870` | `UIDialog::vfunc_59` | yes |
| 60 | `0x141924890` | `UIDialog::vfunc_60` | yes |
| 61 | `0x1419248e0` | `UIDialog::vfunc_61` | yes |
| 62 | `0x141924900` | `UIDialog::vfunc_62` | yes |
| 63 | `0x1419249d0` | `UIDialog::vfunc_63` | yes |
| 64 | `0x1419249f0` | `UIDialog::vfunc_64` | yes |
| 65 | `0x141924a10` | `UIDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x141924d70` | `UIDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x141925030` | `UIDialog::vfunc_72` | yes |
| 73 | `0x141925040` | `UIDialog::vfunc_73` | yes |
| 74 | `0x141925100` | `UIDialog::vfunc_74` | yes |
| 75 | `0x141925120` | `UIDialog::vfunc_75` | yes |
| 76 | `0x141925670` | `UIDialog::vfunc_76` | yes |
| 77 | `0x141925690` | `UIDialog::vfunc_77` | yes |
| 78 | `0x141925720` | `UIDialog::vfunc_78` | yes |
| 79 | `0x1419259c0` | `UIDialog::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |

### Vftable `0x142ed42d0` · subobject +0x18 · 1 slots

COL `0x14328f268` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141299dd0` | `UIHomeSummonDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/functioncubeobject.cpp:314`, `src/ms2/client/ms2/uiservice.cpp:2172`

## UIHouseDemolishDialog

**class** · size 0x188 (pin) · bases `UIDialog` (source) · vftable `0x142ef2988` · source `src/ms2/unnamed/unit_14134fc90.h:18` · status partial

RTTI `UIHouseDemolishDialog` · TD `0x143a82920` · 2 RTTI vftables, 86 slots · flags: rtti-vftables

> // UIHouseDemolishDialog (RTTI .?AVUIHouseDemolishDialog@@, 0x188 bytes, UI id 0x4ea1, swf "HouseDemolishDialog"): the small

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x178 | `bool` | `m_bShown` |  |
| +0x179 | `bool` | `m_bRefreshed` | Refresh ran once |
| +0x17c | `unsigned` | `m_nDirty` | pending Refresh flags |
| +0x180 | `Unk_IntervalTimer` | `m_tick` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIHouseDemolishDialog` | `0x14134fd40` | `virtual`<br>`~UIHouseDemolishDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x14134fd80` | `virtual CString`<br>`GetTypeName()` |
| 15 | own | `vfunc_15` | `0x141350320` | `virtual void vfunc_15(`<br>`)` |
| 22 | own | `OnLoadComplete` | `0x1413500a0` | `virtual void`<br>`OnLoadComplete()` |
| 26 | own | `vfunc_26` | `0x14134fe70` | `virtual void vfunc_26(`<br>`)` |
| 43 | own | `vfunc_43` | `0x141350260` | `virtual void vfunc_43(`<br>`)` |
| 67 | own | `vfunc_67` | `0x141350080` | `virtual void vfunc_67(`<br>`)` |
| 84 | own | `vfunc_84` | `0x14134fdd0` | `virtual int vfunc_84(`<br>`)` |

### Vftable `0x142ef2988` · subobject +0x0 · 85 slots

COL `0x143293338` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141350b70` | `UIHouseDemolishDialog::`<br>`~UIHouseDemolishDialog` | yes |
| 1 | `0x14134fd80` | `UIHouseDemolishDialog::GetTypeName` | yes |
| 2 | `0x1422db6c0` | `UISwfEntity::vfunc_2` | - |
| 3 | `0x1422db6d0` | `UISwfEntity::vfunc_3` | - |
| 4 | `0x1419237c0` | `UIDialog::vfunc_4` | yes |
| 5 | `0x141923a70` | `UIDialog::vfunc_5` | yes |
| 6 | `0x1419237a0` | `UIDialog::vfunc_6` | yes |
| 7 | `0x1422dbaf0` | `UISwfEntity::vfunc_7` | - |
| 8 | `0x141924780` | `UIDialog::vfunc_8` | yes |
| 9 | `0x1419247b0` | `UIDialog::vfunc_9` | yes |
| 10 | `0x1422dc4d0` | `UISwfEntity::vfunc_10` | - |
| 11 | `0x1422dc4e0` | `UISwfEntity::vfunc_11` | - |
| 12 | `0x1422dc4f0` | `UISwfEntity::vfunc_12` | - |
| 13 | `0x141925900` | `UIDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x141350320` | `UIHouseDemolishDialog::vfunc_15` | yes |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x1413500a0` | `UIHouseDemolishDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x14134fe70` | `UIHouseDemolishDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x141925a50` | `UIDialog::vfunc_28` | yes |
| 29 | `0x1422dc730` | `UISwfEntity::vfunc_29` | - |
| 30 | `0x1422dc750` | `UISwfEntity::vfunc_30` | - |
| 31 | `0x1422dc770` | `UISwfEntity::vfunc_31` | - |
| 32 | `0x141925c10` | `UIDialog::vfunc_32` | yes |
| 33 | `0x1422dc7d0` | `UISwfEntity::vfunc_33` | - |
| 34 | `0x1422dc7f0` | `UISwfEntity::vfunc_34` | - |
| 35 | `0x1422dc810` | `UISwfEntity::vfunc_35` | - |
| 36 | `0x1422dc830` | `UISwfEntity::vfunc_36` | - |
| 37 | `0x1422dc850` | `UISwfEntity::vfunc_37` | - |
| 38 | `0x1422dc870` | `UISwfEntity::vfunc_38` | - |
| 39 | `0x1422dc890` | `UISwfEntity::vfunc_39` | - |
| 40 | `0x1422dc8b0` | `UISwfEntity::vfunc_40` | - |
| 41 | `0x141925c50` | `UIDialog::vfunc_41` | yes |
| 42 | `0x141925d60` | `UIDialog::vfunc_42` | yes |
| 43 | `0x141350260` | `UIHouseDemolishDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x141350bb0` | `UIHouseDemolishDialog::vfunc_48` | - |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |
| 52 | `0x141923530` | `UIDialog::vfunc_52` | yes |
| 53 | `0x141923c90` | `UIDialog::vfunc_53` | yes |
| 54 | `0x141923ed0` | `UIDialog::vfunc_54` | yes |
| 55 | `0x1419247d0` | `UIDialog::vfunc_55` | yes |
| 56 | `0x141924810` | `UIDialog::vfunc_56` | yes |
| 57 | `0x141924830` | `UIDialog::vfunc_57` | yes |
| 58 | `0x141924850` | `UIDialog::vfunc_58` | yes |
| 59 | `0x141924870` | `UIDialog::vfunc_59` | yes |
| 60 | `0x141924890` | `UIDialog::vfunc_60` | yes |
| 61 | `0x1419248e0` | `UIDialog::vfunc_61` | yes |
| 62 | `0x141924900` | `UIDialog::vfunc_62` | yes |
| 63 | `0x1419249d0` | `UIDialog::vfunc_63` | yes |
| 64 | `0x1419249f0` | `UIDialog::vfunc_64` | yes |
| 65 | `0x141924a10` | `UIDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x141350080` | `UIHouseDemolishDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x141925030` | `UIDialog::vfunc_72` | yes |
| 73 | `0x141925040` | `UIDialog::vfunc_73` | yes |
| 74 | `0x141925100` | `UIDialog::vfunc_74` | yes |
| 75 | `0x141925120` | `UIDialog::vfunc_75` | yes |
| 76 | `0x141925670` | `UIDialog::vfunc_76` | yes |
| 77 | `0x141925690` | `UIDialog::vfunc_77` | yes |
| 78 | `0x141925720` | `UIDialog::vfunc_78` | yes |
| 79 | `0x1419259c0` | `UIDialog::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |
| 84 | `0x14134fdd0` | `UIHouseDemolishDialog::vfunc_84` | yes |

### Vftable `0x142ef2c38` · subobject +0x18 · 1 slots

COL `0x1432933d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2182`

## UIIGuideMovieDialog

**class** · size 0x180 (pin) · bases `UIModalDialog` (source) · vftable `0x142edcce8` · source `src/ms2/unnamed/unit_1412c3ac0.h:9` · status partial

RTTI `IIGuideMovieDialog` · TD `0x143a862f0` · 2 RTTI vftables, 85 slots · flags: no-fields, rtti-vftables

> // unit_1412c3ac0.h - UIIGuideMovieDialog (RTTI .?AUIIGuideMovieDialog / swf "GuideMovieDialog", 0x180 bytes, UIModalDialog,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIModalDialog` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 5 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 6 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIIGuideMovieDialog` | `0x1412c3b50` | `virtual`<br>`~UIIGuideMovieDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x1412c3b90` | `virtual CString`<br>`GetTypeName()` |
| 13 | own | `vfunc_13` | `0x1412c3d60` | `virtual int vfunc_13(`<br>`)` |
| 22 | own | `OnLoadComplete` | `0x1412c3c80` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | `0x1412c3dc0` | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 65 | own | `vfunc_65` | `0x1412c3be0` | `virtual int vfunc_65(`<br>`)` |
| 67 | own | `vfunc_67` | `0x1412c3c00` | `virtual void vfunc_67(`<br>`)` |
| 69 | own | `vfunc_69` | `0x1412c3c20` | `virtual void vfunc_69(`<br>`)` |

### Vftable `0x142edcce8` · subobject +0x0 · 84 slots

COL `0x1432900f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1412c3e10` | `UIIGuideMovieDialog::~UIIGuideMovieDialog` | yes |
| 1 | `0x1412c3b90` | `UIIGuideMovieDialog::GetTypeName` | yes |
| 2 | `0x1422db6c0` | `UISwfEntity::vfunc_2` | - |
| 3 | `0x1422db6d0` | `UISwfEntity::vfunc_3` | - |
| 4 | `0x1419237c0` | `UIDialog::vfunc_4` | yes |
| 5 | `0x141923a70` | `UIDialog::vfunc_5` | yes |
| 6 | `0x1419237a0` | `UIDialog::vfunc_6` | yes |
| 7 | `0x1422dbaf0` | `UISwfEntity::vfunc_7` | - |
| 8 | `0x141a55380` | `UIModalDialog::vfunc_8` | yes |
| 9 | `0x1419247b0` | `UIDialog::vfunc_9` | yes |
| 10 | `0x1422dc4d0` | `UISwfEntity::vfunc_10` | - |
| 11 | `0x1422dc4e0` | `UISwfEntity::vfunc_11` | - |
| 12 | `0x1422dc4f0` | `UISwfEntity::vfunc_12` | - |
| 13 | `0x1412c3d60` | `UIIGuideMovieDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1422dc520` | `UISwfEntity::vfunc_15` | - |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x1412c3c80` | `UIIGuideMovieDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x1412c3dc0` | `UIIGuideMovieDialog::vfunc_28` | yes |
| 29 | `0x1422dc730` | `UISwfEntity::vfunc_29` | - |
| 30 | `0x1422dc750` | `UISwfEntity::vfunc_30` | - |
| 31 | `0x1422dc770` | `UISwfEntity::vfunc_31` | - |
| 32 | `0x141925c10` | `UIDialog::vfunc_32` | yes |
| 33 | `0x1422dc7d0` | `UISwfEntity::vfunc_33` | - |
| 34 | `0x1422dc7f0` | `UISwfEntity::vfunc_34` | - |
| 35 | `0x1422dc810` | `UISwfEntity::vfunc_35` | - |
| 36 | `0x1422dc830` | `UISwfEntity::vfunc_36` | - |
| 37 | `0x1422dc850` | `UISwfEntity::vfunc_37` | - |
| 38 | `0x1422dc870` | `UISwfEntity::vfunc_38` | - |
| 39 | `0x1422dc890` | `UISwfEntity::vfunc_39` | - |
| 40 | `0x1422dc8b0` | `UISwfEntity::vfunc_40` | - |
| 41 | `0x141925c50` | `UIDialog::vfunc_41` | yes |
| 42 | `0x141925d60` | `UIDialog::vfunc_42` | yes |
| 43 | `0x1419257b0` | `UIDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x141a556d0` | `UIModalDialog::vfunc_47` | yes |
| 48 | `0x1412c3e50` | `UIIGuideMovieDialog::vfunc_48` | - |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |
| 52 | `0x141923530` | `UIDialog::vfunc_52` | yes |
| 53 | `0x141923c90` | `UIDialog::vfunc_53` | yes |
| 54 | `0x141923ed0` | `UIDialog::vfunc_54` | yes |
| 55 | `0x1419247d0` | `UIDialog::vfunc_55` | yes |
| 56 | `0x141924810` | `UIDialog::vfunc_56` | yes |
| 57 | `0x141924830` | `UIDialog::vfunc_57` | yes |
| 58 | `0x141924850` | `UIDialog::vfunc_58` | yes |
| 59 | `0x141924870` | `UIDialog::vfunc_59` | yes |
| 60 | `0x141924890` | `UIDialog::vfunc_60` | yes |
| 61 | `0x1419248e0` | `UIDialog::vfunc_61` | yes |
| 62 | `0x141924900` | `UIDialog::vfunc_62` | yes |
| 63 | `0x1419249d0` | `UIDialog::vfunc_63` | yes |
| 64 | `0x1419249f0` | `UIDialog::vfunc_64` | yes |
| 65 | `0x1412c3be0` | `UIIGuideMovieDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x1412c3c00` | `UIIGuideMovieDialog::vfunc_67` | yes |
| 68 | `0x141a555e0` | `UIModalDialog::vfunc_68` | yes |
| 69 | `0x1412c3c20` | `UIIGuideMovieDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x141925030` | `UIDialog::vfunc_72` | yes |
| 73 | `0x141925040` | `UIDialog::vfunc_73` | yes |
| 74 | `0x141925100` | `UIDialog::vfunc_74` | yes |
| 75 | `0x141925120` | `UIDialog::vfunc_75` | yes |
| 76 | `0x141925670` | `UIDialog::vfunc_76` | yes |
| 77 | `0x141925690` | `UIDialog::vfunc_77` | yes |
| 78 | `0x141925720` | `UIDialog::vfunc_78` | yes |
| 79 | `0x1419259c0` | `UIDialog::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |

### Vftable `0x142edcf90` · subobject +0x18 · 1 slots

COL `0x143290198` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2148`

## UILapenshardEquipTab

**class** · size 0x58 (pin) · bases `LapenshardSystemTabContents` (source) · vftable `0x142e0b850` · source `src/ms2/unnamed/unit_140c5d230.h:134` · status partial

TD `0x143a72638` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `LapenshardSystemTabContents` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `LapenshardPanelList` | `m_panels` |  |
| +0x48 | `MS2Ptr<ASUIComponent>` | `m_ui` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x140c5dd20` | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | `0x140c5dee0` | `virtual void vfunc_2(int nEvent)` |
| 3 | own | `vfunc_3` | `0x140c5dfd0` | `virtual void vfunc_3(MS2Ptr<`<br>`ASUIComponent> ui)` |
| 4 | own | `vfunc_4` | `0x140c5de10` | `virtual void vfunc_4()` |
| 6 | own | `vfunc_6` | `0x140c5e140` | `virtual int vfunc_6(const char*`<br>`szMethod, const Scaleform::GFx::`<br>`Value* pArgs, unsigned int nArgs)` |
| 8 | own | `vfunc_8` | `0x140c5e290` | `virtual int vfunc_8()` |
| 9 | own | `vfunc_9` | `0x140c5e2b0` | `virtual void vfunc_9(CInPacket&`<br>`packet)` |
| 10 | own | `vfunc_10` | `0x140c5e370` | `virtual void vfunc_10(void* a1,`<br>`bool b)` |

### Vftable `0x142e0b850` · subobject +0x0 · 12 slots

COL `0x143268d88` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c5e830` | `UILapenshardEquipTab::~UILapenshardEquipTab` | - |
| 1 | `0x140c5dd20` | `UILapenshardEquipTab::vfunc_1` | yes |
| 2 | `0x140c5dee0` | `UILapenshardEquipTab::vfunc_2` | yes |
| 3 | `0x140c5dfd0` | `UILapenshardEquipTab::vfunc_3` | yes |
| 4 | `0x140c5de10` | `UILapenshardEquipTab::vfunc_4` | yes |
| 5 | `0x140c5ed30` | `LapenshardSystemTabContents::vfunc_5` | yes |
| 6 | `0x140c5e140` | `UILapenshardEquipTab::vfunc_6` | yes |
| 7 | `0x140c5ecb0` | `LapenshardSystemTabContents::vfunc_7` | yes |
| 8 | `0x140c5e290` | `UILapenshardEquipTab::vfunc_8` | yes |
| 9 | `0x140c5e2b0` | `UILapenshardEquipTab::vfunc_9` | yes |
| 10 | `0x140c5e370` | `UILapenshardEquipTab::vfunc_10` | yes |
| 11 | `0x140c608f0` | `LapenshardSystemTabContents::vfunc_11` | yes |

## UILapenshardShieldBar

**class** · size 0xa8 (pin) · bases `UIHeadUpDisplay`, `UIEntityEventListener` (source) · vftable `0x142e0bb90` · source `src/ms2/unnamed/unit_140c5d230.h:355` · status partial

TD `0x143a68830` · 3 RTTI vftables, 59 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIHeadUpDisplay` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |
| 6 | `UIEntityEventListener` | 112 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x78 | `MS2Ptr<AdditionalCli>` | `m_spBuff` |  |
| +0x88 | `int` | `m_nPending` | the buff changed, "open"<br>is due |
| +0x90 | `CString` | `m_strBind` | the skill slot's bind id |
| +0x98 | `Unk_IntervalTimer` | `m_tick` |  |
| +0xa0 | `int` | `m_bImpending` |  |
| +0xa4 | `int` | `m_bEnded` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UILapenshardShieldBar` | `0x140c5f090` | `virtual`<br>`~UILapenshardShieldBar(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140c5f120` | `virtual CString`<br>`GetTypeName()` |
| 3 | own | `vfunc_3` | `0x140c5f5b0` | `virtual void vfunc_3(`<br>`)` |
| 15 | own | `vfunc_15` | `0x140c5f610` | `virtual void vfunc_15(`<br>`)` |
| 20 | own | `OnLoadInit` | `0x140c5f170` | `virtual void`<br>`OnLoadInit()` |
| 22 | own | `OnLoadComplete` | `0x140c5f1d0` | `virtual void`<br>`OnLoadComplete()` |
| 26 | own | `vfunc_26` | `0x140c5f200` | `virtual void vfunc_26(`<br>`)` |
| 28 | own | `vfunc_28` | `0x140c5f870` | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 43 | own | `vfunc_43` | `0x140c5f2a0` | `virtual void vfunc_43(`<br>`)` |

### Vftable `0x142e0bb90` · subobject +0x0 · 52 slots

COL `0x143268f20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c60770` | `UILapenshardShieldBar::`<br>`~UILapenshardShieldBar` | yes |
| 1 | `0x140c5f120` | `UILapenshardShieldBar::GetTypeName` | yes |
| 2 | `0x141986cc0` | `UIHeadUpDisplay::vfunc_2` | yes |
| 3 | `0x140c5f5b0` | `UILapenshardShieldBar::vfunc_3` | yes |
| 4 | `0x1422dbac0` | `UISwfEntity::vfunc_4` | - |
| 5 | `0x1422dbad0` | `UISwfEntity::vfunc_5` | - |
| 6 | `0x1422dbae0` | `UISwfEntity::vfunc_6` | - |
| 7 | `0x1422dbaf0` | `UISwfEntity::vfunc_7` | - |
| 8 | `0x1422dbc20` | `UISwfEntity::vfunc_8` | - |
| 9 | `0x1422dbcc0` | `UISwfEntity::vfunc_9` | - |
| 10 | `0x1422dc4d0` | `UISwfEntity::vfunc_10` | - |
| 11 | `0x1422dc4e0` | `UISwfEntity::vfunc_11` | - |
| 12 | `0x1422dc4f0` | `UISwfEntity::vfunc_12` | - |
| 13 | `0x1422dc500` | `UISwfEntity::vfunc_13` | - |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x140c5f610` | `UILapenshardShieldBar::vfunc_15` | yes |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1422dc540` | `UISwfEntity::vfunc_17` | - |
| 18 | `0x1422dc550` | `UISwfEntity::vfunc_18` | - |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x140c5f170` | `UILapenshardShieldBar::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x140c5f1d0` | `UILapenshardShieldBar::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x140c5f200` | `UILapenshardShieldBar::vfunc_26` | yes |
| 27 | `0x1422dc700` | `UISwfEntity::vfunc_27` | - |
| 28 | `0x140c5f870` | `UILapenshardShieldBar::vfunc_28` | yes |
| 29 | `0x1422dc730` | `UISwfEntity::vfunc_29` | - |
| 30 | `0x1422dc750` | `UISwfEntity::vfunc_30` | - |
| 31 | `0x1422dc770` | `UISwfEntity::vfunc_31` | - |
| 32 | `0x1422dc7b0` | `UISwfEntity::vfunc_32` | - |
| 33 | `0x1422dc7d0` | `UISwfEntity::vfunc_33` | - |
| 34 | `0x1422dc7f0` | `UISwfEntity::vfunc_34` | - |
| 35 | `0x1422dc810` | `UISwfEntity::vfunc_35` | - |
| 36 | `0x1422dc830` | `UISwfEntity::vfunc_36` | - |
| 37 | `0x1422dc850` | `UISwfEntity::vfunc_37` | - |
| 38 | `0x1422dc870` | `UISwfEntity::vfunc_38` | - |
| 39 | `0x1422dc890` | `UISwfEntity::vfunc_39` | - |
| 40 | `0x1422dc8b0` | `UISwfEntity::vfunc_40` | - |
| 41 | `0x141986c50` | `UIHeadUpDisplay::vfunc_41` | yes |
| 42 | `0x14131ee90` | `UIObject::vfunc_42` | yes |
| 43 | `0x140c5f2a0` | `UILapenshardShieldBar::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x140c607c0` | `UILapenshardShieldBar::vfunc_48` | - |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |

### Vftable `0x142e0bd38` · subobject +0x18 · 1 slots

COL `0x143269040` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422dc790` | `UISwfEntity::OnMessage` | - |

### Vftable `0x142e0bd48` · subobject +0x70 · 6 slots

COL `0x143269068` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c6075c` | `UILapenshardShieldBar::~UILapenshardShieldBar` | yes |
| 1 | `0x141930750` | `UIEntityEventListener::vfunc_1` | yes |
| 2 | `0x141930770` | `UIEntityEventListener::vfunc_o70_2` | yes |
| 3 | `0x141930790` | `UIEntityEventListener::vfunc_3` | yes |
| 4 | `0x1419307c0` | `UIEntityEventListener::vfunc_4` | yes |
| 5 | `0x1419307f0` | `UIEntityEventListener::vfunc_5` | yes |

*Other unit-local views:* `src/ms2/client/ms2/additionalcli_2.cpp:99`, `src/ms2/client/ms2/uiservice.cpp:2023`, `src/ms2/client/ms2/uiupperhpbar.cpp:52`

## UILapenshardSystemDialog

**class** · size 0x1c0 (scan) · bases `UIModalDialog`, `UIItemEventListener` (source) · vftable `0x142e0c2b8` · source `src/ms2/unnamed/unit_140c5d230.h:285` · status partial

TD `0x143a6b058` · 3 RTTI vftables, 120 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIModalDialog` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 5 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 6 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |
| 7 | `UIItemEventListener` | 384 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x188 | `LapenshardTabPtr` | `m_spPage` | the shown page |
| +0x198 | `ATL::CAtlArray<TabInfoPtr>` | `m_tabs` |  |
| +0x1b8 | `int` | `m_nSlot` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x140c612a0` | `virtual CString`<br>`GetTypeName()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3(void*`<br>`pItem, bool b)` |
| 22 | own | `OnLoadComplete` | `0x140c61870` | `virtual void OnLoadComplete(`<br>`)` |
| 25 | own | `vfunc_25` | `0x140c61de0` | `virtual void vfunc_25(`<br>`void* p1, TPtr<`<br>`Unk_UISwfEntity_25> p2,`<br>`void* p3, void* p4)` |
| 28 | own | `vfunc_28` | `0x140c61be0` | `virtual int vfunc_28(const`<br>`char* szMethod, const`<br>`Scaleform::GFx::Value*`<br>`pArgs, unsigned int nArgs)` |
| 45 | own | `vfunc_45` | `0x140c61b50` | `virtual void vfunc_45(`<br>`Scaleform::GFx::Value*`<br>`pRetVal, const CString&`<br>`strMethod, ASData* pArgs)` |
| 65 | own | `vfunc_65` | `0x140c612f0` | `virtual int vfunc_65()` |
| 67 | own | `vfunc_67` | `0x140c616f0` | `virtual void vfunc_67()` |
| 73 | own | `vfunc_73` | `0x140c62000` | `virtual int vfunc_73()` |
| 75 | own | `vfunc_75` | `0x140c62390` | `virtual bool vfunc_75()` |
| 79 | own | `vfunc_79` | `0x140c61f00` | `virtual void vfunc_79(`<br>`void* p)` |
| 82 | own | `vfunc_82` | `0x140c61ea0` | `virtual int vfunc_82()` |

### Vftable `0x142e0c2b8` · subobject +0x0 · 84 slots

COL `0x143269090` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c62e10` | `UILapenshardSystemDialog::`<br>`~UILapenshardSystemDialog` | - |
| 1 | `0x140c612a0` | `UILapenshardSystemDialog::GetTypeName` | yes |
| 2 | `0x1422db6c0` | `UISwfEntity::vfunc_2` | - |
| 3 | `0x1422db6d0` | `UISwfEntity::vfunc_3` | - |
| 4 | `0x1419237c0` | `UIDialog::vfunc_4` | yes |
| 5 | `0x141923a70` | `UIDialog::vfunc_5` | yes |
| 6 | `0x1419237a0` | `UIDialog::vfunc_6` | yes |
| 7 | `0x1422dbaf0` | `UISwfEntity::vfunc_7` | - |
| 8 | `0x141a55380` | `UIModalDialog::vfunc_8` | yes |
| 9 | `0x1419247b0` | `UIDialog::vfunc_9` | yes |
| 10 | `0x1422dc4d0` | `UISwfEntity::vfunc_10` | - |
| 11 | `0x1422dc4e0` | `UISwfEntity::vfunc_11` | - |
| 12 | `0x1422dc4f0` | `UISwfEntity::vfunc_12` | - |
| 13 | `0x141925900` | `UIDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1422dc520` | `UISwfEntity::vfunc_15` | - |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x140c61870` | `UILapenshardSystemDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x140c61de0` | `UILapenshardSystemDialog::vfunc_25` | yes |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140c61be0` | `UILapenshardSystemDialog::vfunc_28` | yes |
| 29 | `0x1422dc730` | `UISwfEntity::vfunc_29` | - |
| 30 | `0x1422dc750` | `UISwfEntity::vfunc_30` | - |
| 31 | `0x1422dc770` | `UISwfEntity::vfunc_31` | - |
| 32 | `0x141925c10` | `UIDialog::vfunc_32` | yes |
| 33 | `0x1422dc7d0` | `UISwfEntity::vfunc_33` | - |
| 34 | `0x1422dc7f0` | `UISwfEntity::vfunc_34` | - |
| 35 | `0x1422dc810` | `UISwfEntity::vfunc_35` | - |
| 36 | `0x1422dc830` | `UISwfEntity::vfunc_36` | - |
| 37 | `0x1422dc850` | `UISwfEntity::vfunc_37` | - |
| 38 | `0x1422dc870` | `UISwfEntity::vfunc_38` | - |
| 39 | `0x1422dc890` | `UISwfEntity::vfunc_39` | - |
| 40 | `0x1422dc8b0` | `UISwfEntity::vfunc_40` | - |
| 41 | `0x141925c50` | `UIDialog::vfunc_41` | yes |
| 42 | `0x141925d60` | `UIDialog::vfunc_42` | yes |
| 43 | `0x1419257b0` | `UIDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x140c61b50` | `UILapenshardSystemDialog::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x141a556d0` | `UIModalDialog::vfunc_47` | yes |
| 48 | `0x140c63030` | `UILapenshardSystemDialog::vfunc_48` | - |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |
| 52 | `0x141923530` | `UIDialog::vfunc_52` | yes |
| 53 | `0x141923c90` | `UIDialog::vfunc_53` | yes |
| 54 | `0x141923ed0` | `UIDialog::vfunc_54` | yes |
| 55 | `0x1419247d0` | `UIDialog::vfunc_55` | yes |
| 56 | `0x141924810` | `UIDialog::vfunc_56` | yes |
| 57 | `0x141924830` | `UIDialog::vfunc_57` | yes |
| 58 | `0x141924850` | `UIDialog::vfunc_58` | yes |
| 59 | `0x141924870` | `UIDialog::vfunc_59` | yes |
| 60 | `0x141924890` | `UIDialog::vfunc_60` | yes |
| 61 | `0x1419248e0` | `UIDialog::vfunc_61` | yes |
| 62 | `0x141924900` | `UIDialog::vfunc_62` | yes |
| 63 | `0x1419249d0` | `UIDialog::vfunc_63` | yes |
| 64 | `0x1419249f0` | `UIDialog::vfunc_64` | yes |
| 65 | `0x140c612f0` | `UILapenshardSystemDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x140c616f0` | `UILapenshardSystemDialog::vfunc_67` | yes |
| 68 | `0x141a555e0` | `UIModalDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x141925030` | `UIDialog::vfunc_72` | yes |
| 73 | `0x140c62000` | `UILapenshardSystemDialog::vfunc_73` | yes |
| 74 | `0x141925100` | `UIDialog::vfunc_74` | yes |
| 75 | `0x140c62390` | `UILapenshardSystemDialog::vfunc_75` | yes |
| 76 | `0x141925670` | `UIDialog::vfunc_76` | yes |
| 77 | `0x141925690` | `UIDialog::vfunc_77` | yes |
| 78 | `0x141925720` | `UIDialog::vfunc_78` | yes |
| 79 | `0x140c61f00` | `UILapenshardSystemDialog::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x140c61ea0` | `UILapenshardSystemDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |

### Vftable `0x142e0c560` · subobject +0x18 · 1 slots

COL `0x143269168` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

### Vftable `0x142e0c570` · subobject +0x180 · 35 slots

COL `0x143269190` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c62d80` | `UILapenshardSystemDialog::`<br>`~UILapenshardSystemDialog` | - |
| 1 | `0x1419cad60` | `UIItemEventListener::vfunc_il1` | yes |
| 2 | `0x140be5490` | `UIItemEventListener::vfunc_2` | - |
| 3 | `0x140c61f60` | `UILapenshardSystemDialog::vfunc_3` | yes |
| 4 | `0x140be54a0` | `UIItemEventListener::vfunc_4` | - |
| 5 | `0x140be54b0` | `UIItemEventListener::vfunc_5` | - |
| 6 | `0x140be54c0` | `UIItemEventListener::vfunc_il6` | - |
| 7 | `0x140be54e0` | `UIItemEventListener::vfunc_il7` | - |
| 8 | `0x140be54d0` | `UIItemEventListener::vfunc_il8` | - |
| 9 | `0x140be54f0` | `UIItemEventListener::vfunc_9` | - |
| 10 | `0x140be5520` | `UIItemEventListener::vfunc_10` | - |
| 11 | `0x140be5510` | `UIItemEventListener::vfunc_il11` | - |
| 12 | `0x140be5530` | `UICharacterCreateDialog::vfunc_12` | yes |
| 13 | `0x140be5500` | `UIItemEventListener::vfunc_il13` | - |
| 14 | `0x140be5570` | `UIItemEventListener::vfunc_14` | - |
| 15 | `0x140be55a0` | `UIItemEventListener::vfunc_15` | - |
| 16 | `0x140be5580` | `UIItemEventListener::vfunc_16` | - |
| 17 | `0x140be5590` | `UIItemEventListener::vfunc_17` | - |
| 18 | `0x140be5540` | `UIItemEventListener::vfunc_18` | - |
| 19 | `0x140be5560` | `UIItemEventListener::vfunc_19` | - |
| 20 | `0x140be5550` | `UIItemEventListener::vfunc_20` | - |
| 21 | `0x140be95e0` | `UIItemEventListener::vfunc_21` | - |
| 22 | `0x140be5420` | `UIItemEventListener::vfunc_22` | - |
| 23 | `0x140be5440` | `UIItemEventListener::vfunc_23` | - |
| 24 | `0x140be5410` | `UIItemEventListener::vfunc_24` | - |
| 25 | `0x140be5430` | `UIItemEventListener::vfunc_25` | - |
| 26 | `0x140be53e0` | `UIItemEventListener::vfunc_26` | - |
| 27 | `0x140be53f0` | `UIItemEventListener::vfunc_27` | - |
| 28 | `0x140be53d0` | `UIItemEventListener::vfunc_28` | - |
| 29 | `0x140be53c0` | `UIItemEventListener::vfunc_29` | - |
| 30 | `0x140be5480` | `UIItemEventListener::vfunc_30` | - |
| 31 | `0x140be5470` | `UIItemEventListener::vfunc_31` | - |
| 32 | `0x140be5450` | `UIItemEventListener::vfunc_32` | - |
| 33 | `0x140be53b0` | `UIItemEventListener::vfunc_33` | - |
| 34 | `0x140be5400` | `UIItemEventListener::vfunc_34` | - |

*Other unit-local views:* `src/ms2/client/ms2/lapenshardslot.cpp:39`, `src/ms2/client/ms2/uiservice.cpp:2290`

*Nested types:* `TabInfo`

## UILapenshardUpgradeTab

**class** · size 0xc8 (pin) · bases `LapenshardSystemTabContents` (source) · vftable `0x142e0b9` · source `src/ms2/unnamed/unit_140c5d230.h:238` · status partial

TD `0x143a729b8` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `LapenshardSystemTabContents` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `LapenshardPanelList` | `m_panels` |  |
| +0x48 | `int` | `m_nState` |  |
| +0x50 | `MS2Ptr<ASUIComponent>` | `m_ui` |  |
| +0x60 | `MS2Ptr<CItem>` | `m_spSource` |  |
| +0x70 | `ATL::CAtlMap<unsigned __int64,`<br>`int>` | `m_ingredients` | item uid -> count |
| +0xb8 | `int` | `m_nTotal` |  |
| +0xbc | `int` | `m_n_bc` |  |
| +0xc0 | `int` | `m_n_c0` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x140c68090` | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | `0x140c68260` | `virtual void vfunc_2(int nEvent)` |
| 3 | own | `vfunc_3` | `0x140c68390` | `virtual void vfunc_3(MS2Ptr<`<br>`ASUIComponent> ui)` |
| 4 | own | `vfunc_4` | `0x140c68190` | `virtual void vfunc_4()` |
| 6 | own | `vfunc_6` | `0x140c68500` | `virtual int vfunc_6(const char*`<br>`szMethod, const Scaleform::GFx::`<br>`Value* pArgs, unsigned int nArgs)` |
| 8 | own | `vfunc_8` | `0x140c68860` | `virtual int vfunc_8()` |
| 9 | own | `vfunc_9` | `0x140c68870` | `virtual void vfunc_9(CInPacket&`<br>`packet)` |
| 10 | own | `vfunc_10` | `0x140c68a30` | `virtual void vfunc_10(void* a1,`<br>`bool b)` |

### Vftable `0x142e0d3b8` · subobject +0x0 · 12 slots

COL `0x1432692b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c6a540` | `UILapenshardUpgradeTab::`<br>`~UILapenshardUpgradeTab` | - |
| 1 | `0x140c68090` | `UILapenshardUpgradeTab::vfunc_1` | yes |
| 2 | `0x140c68260` | `UILapenshardUpgradeTab::vfunc_2` | yes |
| 3 | `0x140c68390` | `UILapenshardUpgradeTab::vfunc_3` | yes |
| 4 | `0x140c68190` | `UILapenshardUpgradeTab::vfunc_4` | yes |
| 5 | `0x140c5ed30` | `LapenshardSystemTabContents::vfunc_5` | yes |
| 6 | `0x140c68500` | `UILapenshardUpgradeTab::vfunc_6` | yes |
| 7 | `0x140c5ecb0` | `LapenshardSystemTabContents::vfunc_7` | yes |
| 8 | `0x140c68860` | `UILapenshardUpgradeTab::vfunc_8` | yes |
| 9 | `0x140c68870` | `UILapenshardUpgradeTab::vfunc_9` | yes |
| 10 | `0x140c68a30` | `UILapenshardUpgradeTab::vfunc_10` | yes |
| 11 | `0x140c608f0` | `LapenshardSystemTabContents::vfunc_11` | yes |

## UILightDialog

**class** · size 0x178 (scan) · bases `UIDialog` (source) · vftable `0x142f13e80` · source `src/ms2/unnamed/unit_141448b90.cpp:82` · status partial

RTTI `UILightDialog` · TD `0x143a8add0` · 2 RTTI vftables, 85 slots · flags: unit-local-view, no-fields, rtti-vftables

> // UILightDialog: RTTI .?AVUILightDialog@@, vftables 0x142ea.... (primary) and +0x18 (IMessageListener). No members of its own.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UILightDialog` | `0x141448be0` | `virtual ~UILightDialog()` |
| 1 | own | `GetTypeName` | `0x141448c20` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x141448c90` | `virtual void OnLoadComplete(`<br>`)` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(const`<br>`char* szMethod, const`<br>`Scaleform::GFx::Value*`<br>`pArgs, unsigned int nArgs)` |
| 67 | own | `vfunc_67` | `0x141448c70` | `virtual void vfunc_67()` |

### Vftable `0x142f13e80` · subobject +0x0 · 84 slots

COL `0x14329a650` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141449210` | `UILightDialog::~UILightDialog` | yes |
| 1 | `0x141448c20` | `UILightDialog::GetTypeName` | yes |
| 2 | `0x1422db6c0` | `UISwfEntity::vfunc_2` | - |
| 3 | `0x1422db6d0` | `UISwfEntity::vfunc_3` | - |
| 4 | `0x1419237c0` | `UIDialog::vfunc_4` | yes |
| 5 | `0x141923a70` | `UIDialog::vfunc_5` | yes |
| 6 | `0x1419237a0` | `UIDialog::vfunc_6` | yes |
| 7 | `0x1422dbaf0` | `UISwfEntity::vfunc_7` | - |
| 8 | `0x141924780` | `UIDialog::vfunc_8` | yes |
| 9 | `0x1419247b0` | `UIDialog::vfunc_9` | yes |
| 10 | `0x1422dc4d0` | `UISwfEntity::vfunc_10` | - |
| 11 | `0x1422dc4e0` | `UISwfEntity::vfunc_11` | - |
| 12 | `0x1422dc4f0` | `UISwfEntity::vfunc_12` | - |
| 13 | `0x141925900` | `UIDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1422dc520` | `UISwfEntity::vfunc_15` | - |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141448c90` | `UILightDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x141448ce0` | `UILightDialog::vfunc_28` | yes |
| 29 | `0x1422dc730` | `UISwfEntity::vfunc_29` | - |
| 30 | `0x1422dc750` | `UISwfEntity::vfunc_30` | - |
| 31 | `0x1422dc770` | `UISwfEntity::vfunc_31` | - |
| 32 | `0x141925c10` | `UIDialog::vfunc_32` | yes |
| 33 | `0x1422dc7d0` | `UISwfEntity::vfunc_33` | - |
| 34 | `0x1422dc7f0` | `UISwfEntity::vfunc_34` | - |
| 35 | `0x1422dc810` | `UISwfEntity::vfunc_35` | - |
| 36 | `0x1422dc830` | `UISwfEntity::vfunc_36` | - |
| 37 | `0x1422dc850` | `UISwfEntity::vfunc_37` | - |
| 38 | `0x1422dc870` | `UISwfEntity::vfunc_38` | - |
| 39 | `0x1422dc890` | `UISwfEntity::vfunc_39` | - |
| 40 | `0x1422dc8b0` | `UISwfEntity::vfunc_40` | - |
| 41 | `0x141925c50` | `UIDialog::vfunc_41` | yes |
| 42 | `0x141925d60` | `UIDialog::vfunc_42` | yes |
| 43 | `0x1419257b0` | `UIDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x141449250` | `UILightDialog::vfunc_48` | - |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |
| 52 | `0x141923530` | `UIDialog::vfunc_52` | yes |
| 53 | `0x141923c90` | `UIDialog::vfunc_53` | yes |
| 54 | `0x141923ed0` | `UIDialog::vfunc_54` | yes |
| 55 | `0x1419247d0` | `UIDialog::vfunc_55` | yes |
| 56 | `0x141924810` | `UIDialog::vfunc_56` | yes |
| 57 | `0x141924830` | `UIDialog::vfunc_57` | yes |
| 58 | `0x141924850` | `UIDialog::vfunc_58` | yes |
| 59 | `0x141924870` | `UIDialog::vfunc_59` | yes |
| 60 | `0x141924890` | `UIDialog::vfunc_60` | yes |
| 61 | `0x1419248e0` | `UIDialog::vfunc_61` | yes |
| 62 | `0x141924900` | `UIDialog::vfunc_62` | yes |
| 63 | `0x1419249d0` | `UIDialog::vfunc_63` | yes |
| 64 | `0x1419249f0` | `UIDialog::vfunc_64` | yes |
| 65 | `0x141924a10` | `UIDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x141448c70` | `UILightDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x141925030` | `UIDialog::vfunc_72` | yes |
| 73 | `0x141925040` | `UIDialog::vfunc_73` | yes |
| 74 | `0x141925100` | `UIDialog::vfunc_74` | yes |
| 75 | `0x141925120` | `UIDialog::vfunc_75` | yes |
| 76 | `0x141925670` | `UIDialog::vfunc_76` | yes |
| 77 | `0x141925690` | `UIDialog::vfunc_77` | yes |
| 78 | `0x141925720` | `UIDialog::vfunc_78` | yes |
| 79 | `0x1419259c0` | `UIDialog::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |

### Vftable `0x142f14128` · subobject +0x18 · 1 slots

COL `0x14329a6f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2061`

## UIntUIntTreeNode

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/lib_nibsl_tail.cpp:19` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `UIntUIntTreeNode*` | `_Left` |  |
| - | `UIntUIntTreeNode*` | `_Parent` |  |
| - | `UIntUIntTreeNode*` | `_Right` |  |
| - | `char` | `_Color` |  |
| - | `char` | `_Isnil` |  |
| - | `std::pair<const unsigned int, unsigned int>` | `_Myval` |  |

## UIStanceBar

**class** · size 0x88 (pin) · bases `UIHeadUpDisplay` (source) · vftable `0x142deab50` · source `src/ms2/unnamed/unit_140ba2180.h:23` · status partial

RTTI `UIStanceBar` · TD `0x143a68758` · 2 RTTI vftables, 53 slots · flags: rtti-vftables

> // Recovered from MapleStory2.exe KMS2_DEV x64 (2022-04-13). UIStanceBar (RTTI .?AVUIStanceBar@@, 0x88 bytes), the HUD

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIHeadUpDisplay` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x70 | `MS2Ptr<ASTextField>` | `m_70` | (reset only) |
| +0x80 | `int` | `m_80` | current step (1 = first) |
| +0x84 | `bool` | `m_84` | stopped |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIStanceBar` | `0x140ba2220` | `virtual ~UIStanceBar()` |
| 1 | own | `GetTypeName` | `0x140ba2290` | `virtual CString GetTypeName(`<br>`)` |
| 3 | own | `vfunc_3` | `0x140ba22e0` | `virtual void vfunc_3()` |
| 15 | own | `vfunc_15` | `0x140ba2380` | `virtual void vfunc_15()` |
| 28 | own | `vfunc_28` | `0x140ba2330` | `virtual int vfunc_28(const`<br>`char* szMethod, const`<br>`Scaleform::GFx::Value* pArgs,`<br>`unsigned int nArgs)` |

### Vftable `0x142deab50` · subobject +0x0 · 52 slots

COL `0x143263390` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ba2910` | `UIStanceBar::~UIStanceBar` | yes |
| 1 | `0x140ba2290` | `UIStanceBar::GetTypeName` | yes |
| 2 | `0x141986cc0` | `UIHeadUpDisplay::vfunc_2` | yes |
| 3 | `0x140ba22e0` | `UIStanceBar::vfunc_3` | yes |
| 4 | `0x1422dbac0` | `UISwfEntity::vfunc_4` | - |
| 5 | `0x1422dbad0` | `UISwfEntity::vfunc_5` | - |
| 6 | `0x1422dbae0` | `UISwfEntity::vfunc_6` | - |
| 7 | `0x1422dbaf0` | `UISwfEntity::vfunc_7` | - |
| 8 | `0x1422dbc20` | `UISwfEntity::vfunc_8` | - |
| 9 | `0x1422dbcc0` | `UISwfEntity::vfunc_9` | - |
| 10 | `0x1422dc4d0` | `UISwfEntity::vfunc_10` | - |
| 11 | `0x1422dc4e0` | `UISwfEntity::vfunc_11` | - |
| 12 | `0x1422dc4f0` | `UISwfEntity::vfunc_12` | - |
| 13 | `0x1422dc500` | `UISwfEntity::vfunc_13` | - |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x140ba2380` | `UIStanceBar::vfunc_15` | yes |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1422dc540` | `UISwfEntity::vfunc_17` | - |
| 18 | `0x1422dc550` | `UISwfEntity::vfunc_18` | - |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x14131ec00` | `UIObject::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x14131ed10` | `UIObject::vfunc_26` | yes |
| 27 | `0x1422dc700` | `UISwfEntity::vfunc_27` | - |
| 28 | `0x140ba2330` | `UIStanceBar::vfunc_28` | yes |
| 29 | `0x1422dc730` | `UISwfEntity::vfunc_29` | - |
| 30 | `0x1422dc750` | `UISwfEntity::vfunc_30` | - |
| 31 | `0x1422dc770` | `UISwfEntity::vfunc_31` | - |
| 32 | `0x1422dc7b0` | `UISwfEntity::vfunc_32` | - |
| 33 | `0x1422dc7d0` | `UISwfEntity::vfunc_33` | - |
| 34 | `0x1422dc7f0` | `UISwfEntity::vfunc_34` | - |
| 35 | `0x1422dc810` | `UISwfEntity::vfunc_35` | - |
| 36 | `0x1422dc830` | `UISwfEntity::vfunc_36` | - |
| 37 | `0x1422dc850` | `UISwfEntity::vfunc_37` | - |
| 38 | `0x1422dc870` | `UISwfEntity::vfunc_38` | - |
| 39 | `0x1422dc890` | `UISwfEntity::vfunc_39` | - |
| 40 | `0x1422dc8b0` | `UISwfEntity::vfunc_40` | - |
| 41 | `0x141986c50` | `UIHeadUpDisplay::vfunc_41` | yes |
| 42 | `0x14131ee90` | `UIObject::vfunc_42` | yes |
| 43 | `0x1422dc950` | `UISwfEntity::vfunc_43` | - |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x140ba2950` | `UIStanceBar::vfunc_48` | - |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |

### Vftable `0x142deacf8` · subobject +0x18 · 1 slots

COL `0x1432635e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422dc790` | `UISwfEntity::OnMessage` | - |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2027`

## UIVisualTrackerListDialog

**class** · size 0x178 (pin) · bases `UIDialog` (source) · vftable `0x142ff41b0` · source `src/ms2/unnamed/unit_141b72f60.cpp:18` · status partial

TD `0x143a9e308` · 2 RTTI vftables, 85 slots · flags: unit-local-view, no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIVisualTrackerListDialog` | `0x141b72fb0` | `virtual`<br>`~UIVisualTrackerListDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x141b72ff0` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x141b73040` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 48 | own | `vfunc_48` | `0x141b732b0` | `virtual int vfunc_48(`<br>`)` |

### Vftable `0x142ff41b0` · subobject +0x0 · 84 slots

COL `0x1432cb020` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b73270` | `UIVisualTrackerListDialog::`<br>`~UIVisualTrackerListDialog` | yes |
| 1 | `0x141b72ff0` | `UIVisualTrackerListDialog::GetTypeName` | yes |
| 2 | `0x1422db6c0` | `UISwfEntity::vfunc_2` | - |
| 3 | `0x1422db6d0` | `UISwfEntity::vfunc_3` | - |
| 4 | `0x1419237c0` | `UIDialog::vfunc_4` | yes |
| 5 | `0x141923a70` | `UIDialog::vfunc_5` | yes |
| 6 | `0x1419237a0` | `UIDialog::vfunc_6` | yes |
| 7 | `0x1422dbaf0` | `UISwfEntity::vfunc_7` | - |
| 8 | `0x141924780` | `UIDialog::vfunc_8` | yes |
| 9 | `0x1419247b0` | `UIDialog::vfunc_9` | yes |
| 10 | `0x1422dc4d0` | `UISwfEntity::vfunc_10` | - |
| 11 | `0x1422dc4e0` | `UISwfEntity::vfunc_11` | - |
| 12 | `0x1422dc4f0` | `UISwfEntity::vfunc_12` | - |
| 13 | `0x141925900` | `UIDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1422dc520` | `UISwfEntity::vfunc_15` | - |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141b73040` | `UIVisualTrackerListDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x141b73100` | `UIVisualTrackerListDialog::vfunc_28` | yes |
| 29 | `0x1422dc730` | `UISwfEntity::vfunc_29` | - |
| 30 | `0x1422dc750` | `UISwfEntity::vfunc_30` | - |
| 31 | `0x1422dc770` | `UISwfEntity::vfunc_31` | - |
| 32 | `0x141925c10` | `UIDialog::vfunc_32` | yes |
| 33 | `0x1422dc7d0` | `UISwfEntity::vfunc_33` | - |
| 34 | `0x1422dc7f0` | `UISwfEntity::vfunc_34` | - |
| 35 | `0x1422dc810` | `UISwfEntity::vfunc_35` | - |
| 36 | `0x1422dc830` | `UISwfEntity::vfunc_36` | - |
| 37 | `0x1422dc850` | `UISwfEntity::vfunc_37` | - |
| 38 | `0x1422dc870` | `UISwfEntity::vfunc_38` | - |
| 39 | `0x1422dc890` | `UISwfEntity::vfunc_39` | - |
| 40 | `0x1422dc8b0` | `UISwfEntity::vfunc_40` | - |
| 41 | `0x141925c50` | `UIDialog::vfunc_41` | yes |
| 42 | `0x141925d60` | `UIDialog::vfunc_42` | yes |
| 43 | `0x1419257b0` | `UIDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x141b732b0` | `UIVisualTrackerListDialog::vfunc_48` | yes |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |
| 52 | `0x141923530` | `UIDialog::vfunc_52` | yes |
| 53 | `0x141923c90` | `UIDialog::vfunc_53` | yes |
| 54 | `0x141923ed0` | `UIDialog::vfunc_54` | yes |
| 55 | `0x1419247d0` | `UIDialog::vfunc_55` | yes |
| 56 | `0x141924810` | `UIDialog::vfunc_56` | yes |
| 57 | `0x141924830` | `UIDialog::vfunc_57` | yes |
| 58 | `0x141924850` | `UIDialog::vfunc_58` | yes |
| 59 | `0x141924870` | `UIDialog::vfunc_59` | yes |
| 60 | `0x141924890` | `UIDialog::vfunc_60` | yes |
| 61 | `0x1419248e0` | `UIDialog::vfunc_61` | yes |
| 62 | `0x141924900` | `UIDialog::vfunc_62` | yes |
| 63 | `0x1419249d0` | `UIDialog::vfunc_63` | yes |
| 64 | `0x1419249f0` | `UIDialog::vfunc_64` | yes |
| 65 | `0x141924a10` | `UIDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x141924d70` | `UIDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x141925030` | `UIDialog::vfunc_72` | yes |
| 73 | `0x141925040` | `UIDialog::vfunc_73` | yes |
| 74 | `0x141925100` | `UIDialog::vfunc_74` | yes |
| 75 | `0x141925120` | `UIDialog::vfunc_75` | yes |
| 76 | `0x141925670` | `UIDialog::vfunc_76` | yes |
| 77 | `0x141925690` | `UIDialog::vfunc_77` | yes |
| 78 | `0x141925720` | `UIDialog::vfunc_78` | yes |
| 79 | `0x1419259c0` | `UIDialog::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |

### Vftable `0x142ff4458` · subobject +0x18 · 1 slots

COL `0x1432cb0c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2066`

## Unk_1407a5270

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_1407a4f20_packetserializers.cpp:131` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_00` |  |
| - | `unsigned char` | `m_08` |  |

## Unk_1407a5a80

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_1407a4f20_packetserializers.cpp:214` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int m_00,` | `m_04` |  |

## Unk_1407a5b50

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_1407a4f20_packetserializers.cpp:233` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_00` |  |

## Unk_1407a5bd0

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_1407a4f20_packetserializers.cpp:244` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `std::vector<std::pair<int,int> >` | `list` |  |

## Unk_1407a5d80

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_1407a4f20_packetserializers.cpp:272` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int m_00, m_04,` | `m_08` |  |
| - | `short` | `m_0c` |  |
| - | `int m_10,` | `m_14` |  |

## Unk_1407a5f60

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_1407a4f20_packetserializers.cpp:299` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `bool` | `m_00` |  |
| - | `__int64` | `m_08` |  |
| - | `CStringW` | `m_10` |  |

## Unk_1407a6090

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_1407a4f20_packetserializers.cpp:315` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int m_00,` | `m_04` |  |
| - | `short` | `m_08` |  |
| - | `CStringW` | `m_10` |  |

## Unk_1407a6220

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_1407a4f20_packetserializers.cpp:333` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_00` |  |
| - | `short` | `m_04` |  |
| - | `CStringW` | `m_08` |  |

## Unk_1407a6420

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_1407a4f20_packetserializers.cpp:362` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `ATL::CAtlArray<unsigned __int64>` | `m_ids` |  |

## Unk_1407a65c0

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_1407a4f20_packetserializers.cpp:384` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64 m_00, m_08,` | `m_10` |  |
| - | `int` | `m_18` |  |
| - | `CStringW` | `m_20` |  |
| - | `__int64 m_28,` | `m_30` |  |

## Unk_1407a67a0

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_1407a4f20_packetserializers.cpp:408` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64 m_00,` | `m_08` |  |

## Unk_1407a6840

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_1407a4f20_packetserializers.cpp:422` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_00` |  |
| - | `unsigned __int64` | `m_08` |  |

## Unk_1407a68e0

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_1407a4f20_packetserializers.cpp:436` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64 m_00, m_08, m_10, m_18, m_20,` | `m_28` |  |

## Unk_1407a6a40

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_1407a4f20_packetserializers.cpp:458` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64 m_00, m_08,` | `m_10` |  |

## Unk_1407a6b20

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_1407a4f20_packetserializers.cpp:474` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int m_00,` | `m_04` |  |
| - | `__int64 m_08,` | `m_10` |  |
| - | `CStringW m_18,` | `m_20` |  |

## Unk_1407a6d10

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_1407a4f20_packetserializers.cpp:496` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_00` |  |
| - | `int` | `m_04` |  |

## Unk_1407a6db0

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_1407a4f20_packetserializers.cpp:510` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_00` |  |
| - | `int` | `m_08` |  |

## Unk_1407a6f80

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_1407a4f20_packetserializers.cpp:548` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `long m_00,` | `m_04` |  |
| - | `CStringW` | `m_08` |  |

## Unk_1407a7040

**struct** · size unknown · bases `Unk_1407a71a0` (source) · vftable unknown · source `src/ms2/unnamed/unit_1407a4f20_packetserializers.cpp:565` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_1407a6f80` | `m_28` |  |

## Unk_1407a71a0

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_1407a4f20_packetserializers.cpp:564` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned int` | `m_00` |  |
| - | `ATL::CAtlArray<unsigned __int64>` | `m_08` |  |

## Unk_1407a72c0

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_1407a4f20_packetserializers.cpp:609` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CString m_00,` | `m_08` |  |

## Unk_1407a7480

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_1407a4f20_packetserializers.cpp:636` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_00` |  |
| - | `int` | `m_08` |  |
| - | `CStringW` | `m_10` |  |
| - | `__int64 m_18,` | `m_20` |  |

## Unk_1407a7600

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_1407a4f20_packetserializers.cpp:656` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_00` |  |

## Unk_1407a7680

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_1407a4f20_packetserializers.cpp:662` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_00` |  |
| - | `CStringW` | `m_08` |  |

## Unk_1407a7770

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_1407a4f20_packetserializers.cpp:676` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_00` |  |
| - | `unsigned char` | `m_08` |  |
| - | `CStringW` | `m_10` |  |
| - | `int` | `m_18` |  |

## Unk_1407a7eb0

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_1407a4f20_packetserializers.cpp:768` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_00` |  |
| - | `CStringW` | `m_08` |  |
| - | `unsigned char` | `m_10` |  |
| - | `CStringW` | `m_18` |  |

## Unk_1407a81b0

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_1407a4f20_packetserializers.cpp:803` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_00` |  |
| - | `__int64 m_08, m_10,` | `m_18` |  |
| - | `bool` | `m_20` |  |

## Unk_1407a82f0

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_1407a4f20_packetserializers.cpp:823` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_00` |  |
| - | `__int64` | `m_08` |  |

## Unk_1409c4ef0

**class** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_1409c4b40_registryassociationregistration.cpp:14` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `HKEY` | `m_hKey` |  |

## Unk_140e45740

**class** · size unknown · bases `UIAlignWidgetManager` (source) · vftable unknown · source `src/ms2/unnamed/unit_140e3efd0_uiadpushdialog.cpp:112` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_1414a6b50Ptr

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_1414a6b50.cpp:12` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `pad_00` |  |
| - | `void*` | `m_p` |  |

## Unk_1415eb480

**struct** · size 0xc (pin) · vftable unknown · source `src/ms2/unnamed/unit_1415eb400.cpp:31` · status full

flags: placeholder-name, unit-local-view

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `unsigned int` | `m_kind` |  |
| +0x04 | `unsigned int` | `m_hi` |  |
| +0x08 | `unsigned int` | `m_lo` |  |

## Unk_141753b80

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_141753550.cpp:77` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_0[0x138]` |  |
| +0x138 | `void*` | `m_138` |  |

## Unk_1418036b0

**class** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_140107420_globalheaderstatics.cpp:49` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_p` |  |
| - | `int` | `m_n` |  |

*Other unit-local views:* `src/ms2/unnamed/unit_140135c50_gfxuiheaderstatics.cpp:242`, `src/ms2/unnamed/unit_141803210.cpp:157`

## Unk_1418036e0

**class** · size unknown · bases `Unk_BuddyHandleBase` (source) · vftable unknown · source `src/ms2/unnamed/unit_141803210.cpp:156` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/unnamed/unit_140107420_globalheaderstatics.cpp:48`, `src/ms2/unnamed/unit_140135c50_gfxuiheaderstatics.cpp:241`

## Unk_141bb1490_Obj8

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_141bb1490.cpp:33` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x8]` |  |
| +0x08 | `void*` | `m_pField8` |  |

## Unk_AasImage

**class** · size 0x90 (comment) · bases `AScript` (source) · vftable unknown · source `src/ms2/unnamed/unit_140cff310_gfxutilwrappers.cpp:48` · status full

flags: placeholder-name, unit-local-view, no-fields

*Other unit-local views:* `src/ms2/client/ms2/uinoticedialog.cpp:31`, `src/ms2/client/ms2/uitencentaas2dialog.cpp:27`, `src/ms2/client/ms2/uitencentcashchargedialog.cpp:23`

## Unk_AasImagePtrView

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_140cff310_gfxutilwrappers.cpp:689` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_0` |  |
| - | `Unk_AasImage*` | `m_p` |  |

## Unk_AdActor

**class** · size unknown · bases `PCBase` (source) · vftable unknown · source `src/ms2/unnamed/unit_140e3efd0_uiadpushdialog.cpp:105` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_AdItemInfo

**class** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_140e3efd0.h:55` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x18]` |  |

## Unk_AdLevelView

**struct** · size unknown · vftable unknown · source `src/ms2/unnamed/unit_140e3efd0_uiadpushdialog.cpp:111` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `Unk_Slot0` | - | `virtual void Unk_Slot0()` |
| 1 | own | `Unk_Slot1` | - | `virtual void Unk_Slot1()` |
| 2 | own | `Unk_Slot2` | - | `virtual void Unk_Slot2()` |
| 3 | own | `Unk_Slot3` | - | `virtual void Unk_Slot3()` |
| 4 | own | `Unk_Slot4` | - | `virtual void Unk_Slot4()` |
| 5 | own | `Unk_Slot5` | - | `virtual void Unk_Slot5()` |
| 6 | own | `Unk_Slot6` | - | `virtual void Unk_Slot6()` |
| 7 | own | `Unk_Slot7` | - | `virtual void Unk_Slot7()` |
| 8 | own | `Unk_Slot8` | - | `virtual void Unk_Slot8()` |
| 9 | own | `Unk_Slot9` | - | `virtual void Unk_Slot9()` |
| 10 | own | `Unk_Slot10` | - | `virtual void Unk_Slot10()` |
| 11 | own | `Unk_Slot11` | - | `virtual void Unk_Slot11()` |
| 12 | own | `Unk_Slot12` | - | `virtual void Unk_Slot12()` |
| 13 | own | `Unk_Slot13` | - | `virtual void Unk_Slot13()` |
| 14 | own | `Unk_Slot14` | - | `virtual void Unk_Slot14()` |
| 15 | own | `Unk_Slot15` | - | `virtual void Unk_Slot15()` |
| 16 | own | `Unk_Slot16` | - | `virtual void Unk_Slot16()` |
| 17 | own | `Unk_Slot17` | - | `virtual void Unk_Slot17()` |
| 18 | own | `Unk_Slot18` | - | `virtual void Unk_Slot18()` |
| 19 | own | `Unk_Slot19` | - | `virtual void Unk_Slot19()` |
| 20 | own | `Unk_Slot20` | - | `virtual void Unk_Slot20()` |
| 21 | own | `Unk_Slot21` | - | `virtual void Unk_Slot21()` |
| 22 | own | `Unk_Slot22` | - | `virtual void Unk_Slot22()` |
| 23 | own | `Unk_Slot23` | - | `virtual void Unk_Slot23()` |
| 24 | own | `Unk_Slot24` | - | `virtual void Unk_Slot24()` |
| 25 | own | `Unk_Slot25` | - | `virtual void Unk_Slot25()` |
| 26 | own | `Unk_Slot26` | - | `virtual void Unk_Slot26()` |
| 27 | own | `Unk_Slot27` | - | `virtual void Unk_Slot27()` |
| 28 | own | `Unk_Slot28` | - | `virtual void Unk_Slot28()` |
| 29 | own | `Unk_Slot29` | - | `virtual void Unk_Slot29()` |
| 30 | own | `Unk_Slot30` | - | `virtual void Unk_Slot30()` |
| 31 | own | `Unk_Slot31` | - | `virtual void Unk_Slot31()` |
| 32 | own | `Unk_Slot32` | - | `virtual void Unk_Slot32()` |
| 33 | own | `Unk_Slot33` | - | `virtual void Unk_Slot33()` |
| 34 | own | `Unk_Slot34` | - | `virtual void Unk_Slot34()` |
| 35 | own | `Unk_Slot35` | - | `virtual void Unk_Slot35()` |
| 36 | own | `Unk_Slot36` | - | `virtual void Unk_Slot36()` |
| 37 | own | `Unk_Slot37` | - | `virtual void Unk_Slot37()` |
| 38 | own | `Unk_Slot38` | - | `virtual void Unk_Slot38()` |
| 39 | own | `Unk_Slot39` | - | `virtual void Unk_Slot39()` |
| 40 | own | `Unk_Slot40` | - | `virtual void Unk_Slot40()` |
| 41 | own | `Unk_Slot41` | - | `virtual void Unk_Slot41()` |
| 42 | own | `Unk_Slot42` | - | `virtual void Unk_Slot42()` |
| 43 | own | `Unk_Slot43` | - | `virtual void Unk_Slot43()` |
| 44 | own | `Unk_Slot44` | - | `virtual void Unk_Slot44()` |
| 45 | own | `Unk_Slot45` | - | `virtual void Unk_Slot45()` |
| 46 | own | `Unk_Slot46` | - | `virtual void Unk_Slot46()` |
| 47 | own | `Unk_Slot47` | - | `virtual void Unk_Slot47()` |
| 48 | own | `Unk_Slot48` | - | `virtual void Unk_Slot48()` |
| 49 | own | `Unk_Slot49` | - | `virtual void Unk_Slot49()` |
| 50 | own | `Unk_Slot50` | - | `virtual void Unk_Slot50()` |
| 51 | own | `Unk_Slot51` | - | `virtual void Unk_Slot51()` |
| 52 | own | `Unk_Slot52` | - | `virtual void Unk_Slot52()` |
| 53 | own | `Unk_Slot53` | - | `virtual void Unk_Slot53()` |
| 54 | own | `Unk_Slot54` | - | `virtual void Unk_Slot54()` |
| 55 | own | `Unk_Slot55` | - | `virtual void Unk_Slot55()` |
| 56 | own | `Unk_Slot56` | - | `virtual void Unk_Slot56()` |
| 57 | own | `Unk_Slot57` | - | `virtual void Unk_Slot57()` |
| 58 | own | `Unk_Slot58` | - | `virtual void Unk_Slot58()` |
| 59 | own | `Unk_Slot59` | - | `virtual void Unk_Slot59()` |
| 60 | own | `Unk_Slot60` | - | `virtual void Unk_Slot60()` |
| 61 | own | `Unk_Slot61` | - | `virtual void Unk_Slot61()` |
| 62 | own | `Unk_Slot62` | - | `virtual void Unk_Slot62()` |
| 63 | own | `Unk_Slot63` | - | `virtual void Unk_Slot63()` |
| 64 | own | `Unk_Slot64` | - | `virtual void Unk_Slot64()` |
| 65 | own | `Unk_Slot65` | - | `virtual void Unk_Slot65()` |
| 66 | own | `Unk_Slot66` | - | `virtual void Unk_Slot66()` |
| 67 | own | `Unk_Slot67` | - | `virtual void Unk_Slot67()` |
| 68 | own | `Unk_Slot68` | - | `virtual void Unk_Slot68()` |
| 69 | own | `Unk_Slot69` | - | `virtual void Unk_Slot69()` |
| 70 | own | `Unk_Slot70` | - | `virtual void Unk_Slot70()` |
| 71 | own | `Unk_Slot71` | - | `virtual void Unk_Slot71()` |
| 72 | own | `Unk_Slot72` | - | `virtual void Unk_Slot72()` |
| 73 | own | `Unk_Slot73` | - | `virtual void Unk_Slot73()` |
| 74 | own | `Unk_Slot74` | - | `virtual void Unk_Slot74()` |
| 75 | own | `Unk_Slot75` | - | `virtual void Unk_Slot75()` |
| 76 | own | `Unk_Slot76` | - | `virtual void Unk_Slot76()` |
| 77 | own | `Unk_Slot77` | - | `virtual void Unk_Slot77()` |
| 78 | own | `vfunc_78` | - | `virtual unsigned short vfunc_78()` |

---
[Class Atlas](Class-Atlas) · [Class Atlas - unnamed](Class-Atlas---unnamed)

