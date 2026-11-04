# Recovered placeholders (src/ms2/placeholder) (C - C)

[Class Atlas](Class-Atlas) · [Class Atlas - placeholder](Class-Atlas---placeholder) · 142 classes.

The vftable tables are the exe RTTI slot tables, one per subobject offset. `In source` is yes when the target VA is an explicit source slot address or the symbol names a virtual declared by the source class. Source virtual declarations are kept on their own table; inherited slots are not repeated.

## CGameMenuTable

**class** · size 0xb8 (pin) · bases `TSingleton<CGameMenuTable>` (source) · vftable `0x142e23be8` · source `src/ms2/placeholder/cgamemenutable.h:82` · status partial

RTTI `CGameMenuTable` · TD `0x143a75000` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CGameMenuTable>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `ATL::CRBMap<int,`<br>`MS2Ptr<CGameMenuDef>,`<br>`ATL::`<br>`CDefaultElementTraits<`<br>`int> >` | `m_defs` | (key by const&) |
| +0x38 | `ATL::CAtlArray<MS2Ptr<`<br>`CGameMenuItem> >` | `m_sets[GAMEMENU_SET_COUNT]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGameMenuTable` | `0x140cf1060` | `virtual ~CGameMenuTable(`<br>`)` |

### Vftable `0x142e23be8` · subobject +0x0 · 1 slots

COL `0x14326e280` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cf9970` | `CGameMenuTable::~CGameMenuTable` | yes |

Vftable symbol(s): `??_7CGameMenuTable@@6B@`

## CGameOption

**class** · size 0x468 (pin) · bases `TSingleton<CGameOption>` (source) · vftable `0x142ec70a0` · source `src/ms2/placeholder/cgameoption.h:47` · status partial

RTTI `CGameOption` · TD `0x143a84cd8` · 1 RTTI vftables, 1 slots · flags: assumed-names, offsets-incomplete, rtti-vftables

> // cgameoption.h - PLACEHOLDER for CGameOption (RTTI .?AVCGameOption@@, 0x468 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CGameOption>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `Unk_CameraState` | `m_camera` | ctor 0x14125b400 |
| +0x18 | `Unk_InterfaceState` | `m_interface` | ctor 0x14125b770 |
| +0x30 | `Unk_InterfaceFlag` | `m_interfaceChar` | ctor 0x14125bc30 |
| - | `char` | `m_pad31[3]` |  |
| +0x34 | `Unk_StatusState` | `m_status` | ctor 0x14125bda0 |
| +0x50 | `Unk_StatusFlag` | `m_statusChar` | ctor 0x14125c880 |
| - | `char` | `m_pad51[3]` |  |
| +0x54 | `Unk_BattleState` | `m_battle` | ctor 0x14125ca80 |
| +0x68 | `Unk_CommunityStateA` | `m_communityA` | ctor 0x14125d130 |
| - | `char` | `m_pad6b` |  |
| +0x6c | `Unk_GraphicState` | `m_graphic` | ctor 0x14125d890 |
| +0x9c | `Unk_GraphicState2` | `m_graphic2` | ctor 0x14125ec20 |
| +0xb0 | `Unk_SoundState` | `m_sound` | ctor 0x14125f710 |
| +0xe4 | `Unk_SoundFlag` | `m_soundChar` | ctor 0x141260380 |
| - | `char` | `m_pade5[3]` |  |
| +0xe8 | `Unk_GoConnect` | `m_connect` | ctor 0x1412604b0 |
| +0x140 | `Unk_CommunityStateB` | `m_account` | ctor 0x14125d330 |
| +0x14c | `Unk_GoAutoLoot` | `m_autoLoot` | ctor 0x141260ea0 |
| +0x160 | `Unk_GoEtc` | `m_etc` | ctor 0x141261750 |
| +0x198 | `Unk_LgState` | `m_language` | ctor 0x14125f090 |
| +0x1a0 | `Unk_GpState` | `m_gamepad` | ctor 0x14125f290 |
| +0x1b0 | `Unk_GoChroma` | `m_chroma` | ctor 0x141261670 |
| +0x1b4 | `Unk_PiAgreeState` | `m_agree` | ctor 0x141261cf0 |
| +0x1c0 | `TiXmlDocument` | `m_docGame` |  |
| +0x230 | `TiXmlDocument` | `m_docGameDefault` |  |
| +0x2a0 | `TiXmlDocument` | `m_docAccount` |  |
| +0x310 | `TiXmlDocument` | `m_docAccountDefault` |  |
| +0x380 | `TiXmlDocument` | `m_docCharacter` |  |
| +0x3f0 | `TiXmlDocument` | `m_docCharacterDefault` |  |
| +0x460 | `int` | `m_nBenchmark` | (-1 until computed) |
| +0x464 | `int` | `m_n464` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGameOption` | `0x141241aa0` | `virtual ~CGameOption()` |

### Vftable `0x142ec70a0` · subobject +0x0 · 1 slots

COL `0x14328d698` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141245a10` | `CGameOption::~CGameOption` | yes |

Vftable symbol(s): `??_7CGameOption@@6B@`

## CGameOptionCommon::PendingKeyInput

**struct** · size 0x20 (pin) · bases `CPtred` (source) · namespace `CGameOptionCommon` · vftable `0x142df50f8` · source `src/ms2/placeholder/pendingkeyinput.h:13` · status partial

RTTI `PendingKeyInput::CGameOptionCommon` · TD `0x143a70288` · 1 RTTI vftables, 3 slots · flags: assumed-names, rtti-vftables

> // pendingkeyinput.h - PLACEHOLDER for CGameOptionCommon::PendingKeyInput (RTTI .?AUPendingKeyInput@CGameOptionCommon@@,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `bool` | `m_bBusy` |  |
| +0x1c | `unsigned` | `m_nKey` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `Clear` | `0x1412530b0` | `virtual void Clear()` |

### Vftable `0x142df50f8` · subobject +0x0 · 3 slots

COL `0x1432651f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140be3f60` | `PendingKeyInput::CGameOptionCommon::`<br>`~CGameOptionCommon` | - |
| 1 | `0x1412530b0` | `CGameOptionCommon::PendingKeyInput::Clear` | yes |
| 2 | `0x140be4cb0` | `CGameOptionCommon::PendingKeyInput::Ready` | - |

Vftable symbol(s): `??_7PendingKeyInput@CGameOptionCommon@@6B@`, `??_7PendingKeyInput@UICloset@@6B@`

## CGameRankingParam

**class** · size 0x50 (pin) · bases `CPtred` (source) · vftable `0x142ddf4b8` · source `src/ms2/placeholder/gamerankingcli.h:72` · status partial

RTTI `CGameRankingParam` · TD `0x143a6d618` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `struct` | `Key` | the real key (client/ms2/gamerankingcli.h);<br>Unk_RankKey here |
| +0x18 | `Unk_RankKey` | `m_key` |  |
| +0x24 | `int` | `m_24` | (DAT_143ab2830) |
| +0x28 | `__int64` | `m_28` | (DAT_143ab2820) |
| +0x30 | `__int64` | `m_30` | (DAT_143ab2828) |
| +0x38 | `void*` | `m_38` | the board's cached answer |
| +0x40 | `CStringW` | `m_search` | search text |
| - | `void*` | `m_48` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGameRankingParam` | `0x140b436f0` | `virtual`<br>`~CGameRankingParam()` |

### Vftable `0x142ddf4b8` · subobject +0x0 · 1 slots

COL `0x14325ffe0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b452b0` | `CGameRankingParam::~CGameRankingParam` | yes |

Vftable symbol(s): `??_7CGameRankingParam@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/gamerankingcli.h:344`

## CGemStoneItem

**class** · size 0x40 (pin) · bases `CPtred` (source) · vftable `0x142e085e0` · source `src/ms2/placeholder/cgemstoneitem.h:5` · status partial

RTTI `CGemStoneItem` · TD `0x143a72108` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `MS2Ptr<CItem>` | `m_equipment` |  |
| +0x28 | `MS2Ptr<CItem>` | `m_gemstone` |  |
| +0x38 | `bool` | `m_locked` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGemStoneItem` | - | `virtual ~CGemStoneItem()` |

### Vftable `0x142e085e0` · subobject +0x0 · 1 slots

COL `0x143268300` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c4e660` | `CGemStoneItem::~CGemStoneItem` | yes |

Vftable symbol(s): `??_7CGemStoneItem@@6B@`

## CGFxLanguage

**class** · size 0x30 (pin) · bases `TSingleton<CGFxLanguage>`, `CCacheData` (source) · vftable `0x142f804c0` (base subobject) · source `src/ms2/placeholder/cgfxlanguage.h:11` · status full

RTTI `CGFxLanguage` · TD `0x143a96e60` · 2 RTTI vftables, 2 slots · flags: assumed-names, vtable-base-only, no-fields, rtti-vftables

> // cgfxlanguage.h - PLACEHOLDER for CGFxLanguage (RTTI .?AVCGFxLanguage@@, 0x30 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CGFxLanguage>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CCacheData` | 8 | -1 | 0 | 1 | 64 | yes |
| 3 | `CPtred` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f804c0` · subobject +0x0 · 1 slots

COL `0x1432b9970` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418173b0` | `CGFxLanguage::~CGFxLanguage` | - |

### Vftable `0x142f804d0` · subobject +0x8 · 1 slots

COL `0x1432b9a00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141817290` | `CGFxLanguage::~CGFxLanguage` | - |

Vftable symbol(s): `??_7CGFxLanguage@@6B?$TSingleton@VCGFxLanguage@@@@@`, `??_7CGFxLanguage@@6BCCacheData@@@`

## CGloabalFactor

**class** · size 0x1608 (pin) · bases `TSingleton<CGloabalFactor>`, `CValidData<CGloabalFactor>` (source) · vftable `0x142d4e4d8` (base subobject) · source `src/ms2/placeholder/cgloabalfactor.h:20` · status partial

RTTI `CGloabalFactor` · TD `0x143a5c388` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // cgloabalfactor.h - CGloabalFactor (RTTI .?AVCGloabalFactor@@, 0x1608 bytes). NOT an original header (the unit is

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CGloabalFactor>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CGloabalFactor>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` | DAT_143aaef10 |
| +0x15f0 | `std::vector<MultiMap>` | `m_multi` | [MULTI_*] |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGloabalFactor` | `0x1404c1220` | `virtual ~CGloabalFactor(`<br>`)` |

### Vftable `0x142d4e4d8` · subobject +0x0 · 1 slots

COL `0x1432390e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1404c3e90` | `CGloabalFactor::~CGloabalFactor` | yes |

### Vftable `0x142d4e4e8` · subobject +0x8 · 1 slots

COL `0x143239230` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1404c3dc0` | `CGloabalFactor::~CGloabalFactor` | yes |

Vftable symbol(s): `??_7CGloabalFactor@@6B?$TSingleton@VCGloabalFactor@@@@@`, `??_7CGloabalFactor@@6B?$CValidData@VCGloabalFactor@@@@@`

## CGraphicOptionTable

**class** · size 0x168 (pin) · bases `TSingleton<CGraphicOptionTable>` (source) · vftable `0x142efb5b0` · source `src/ms2/placeholder/cgraphicoptiontable.h:13` · status partial

RTTI `CGraphicOptionTable` · TD `0x143a885b8` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // cgraphicoptiontable.h - CGraphicOptionTable (RTTI .?AVCGraphicOptionTable@@, 0x168 bytes): the quality levels read from

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CGraphicOptionTable>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `TiXmlDocument` | `m_doc` |  |
| +0x78 | `ATL::CAtlMap<CString, unsigned int,`<br>`ATL::CStringElementTraits<CString>`<br>`>` | `m_mapLevel` |  |
| +0xc0 | `ATL::CAtlMap<CString, int, ATL::`<br>`CStringElementTraits<CString> >` | `m_mapShadow1` |  |
| +0x108 | `ATL::CAtlMap<CString, int, ATL::`<br>`CStringElementTraits<CString> >` | `m_mapShadow2` |  |
| +0x150 | `int` | `m_multisample[5]` |  |
| - | `int` | `m_pad_164` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGraphicOptionTable` | - | `virtual`<br>`~CGraphicOptionTable()` |

### Vftable `0x142efb5b0` · subobject +0x0 · 1 slots

COL `0x1432940e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141376ba0` | `CGraphicOptionTable::~CGraphicOptionTable` | yes |

Vftable symbol(s): `??_7CGraphicOptionTable@@6B@`

## CGuideAction

**class** · size 0x18 (pin) · bases `ClassObject` (source) · vftable `0x142efdad8` · source `src/ms2/placeholder/cguideaction.h:22` · status partial

RTTI `CGuideAction` · TD `0x143a88858` · 1 RTTI vftables, 6 slots · flags: assumed-names, no-fields, rtti-vftables

> // cguideaction.h - PLACEHOLDER for the guide-quest action classes (RTTI .?AVCGuideAction@@ and its subclasses): the

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGuideAction` | `0x141382d60` | `virtual ~CGuideAction()` |
| 2 | own | `vfunc_2` | `0x141382d90` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x141382db0` | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | `0x141382dc0` | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | `0x141382dd0` | `virtual int vfunc_5()` |

### Vftable `0x142efdad8` · subobject +0x0 · 6 slots

COL `0x143294650` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141387c90` | `CGuideAction::~CGuideAction` | yes |
| 1 | `0x1401f8450` | `ClassObject::GetTypeName` | yes |
| 2 | `0x141382d90` | `CGuideAction::vfunc_2` | yes |
| 3 | `0x141382db0` | `CGuideAction::vfunc_3` | yes |
| 4 | `0x141382dc0` | `CGuideAction::vfunc_4` | yes |
| 5 | `0x141382dd0` | `CGuideAction::vfunc_5` | yes |

Vftable symbol(s): `??_7CGuideAction@@6B@`

## CGuideActionClearTutorial

**class** · size 0x18 (pin) · bases `CGuideAction` (source) · vftable `0x142efdfa8` · source `src/ms2/placeholder/cguideaction.h:384` · status partial

RTTI `CGuideActionClearTutorial` · TD `0x143a88ca0` · 1 RTTI vftables, 6 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideAction` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413865b0` | `virtual CStringW GetTypeName(`<br>`)` |
| 3 | own | `vfunc_3` | `0x141386600` | `virtual void vfunc_3()` |

### Vftable `0x142efdfa8` · subobject +0x0 · 6 slots

COL `0x1432952d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141387cd0` | `CGuideActionClearTutorial::`<br>`~CGuideActionClearTutorial` | - |
| 1 | `0x1413865b0` | `CGuideActionClearTutorial::GetTypeName` | yes |
| 2 | `0x141382d90` | `CGuideAction::vfunc_2` | yes |
| 3 | `0x141386600` | `CGuideActionClearTutorial::vfunc_3` | yes |
| 4 | `0x141382dc0` | `CGuideAction::vfunc_4` | yes |
| 5 | `0x141382dd0` | `CGuideAction::vfunc_5` | yes |

Vftable symbol(s): `??_7CGuideActionClearTutorial@@6B@`

## CGuideActionConditionAction

**class** · size 0x60 (pin) · bases `CGuideAction` (source) · vftable `0x142efddb0` · source `src/ms2/placeholder/cguideaction.h:252` · status partial

RTTI `CGuideActionConditionAction` · TD `0x143a88ac0` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideAction` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_started` |  |
| +0x20 | `ATL::CAtlArray<MS2Ptr<CGuideCondition>`<br>`>` | `m_conditions` |  |
| +0x40 | `ATL::CAtlArray<MS2Ptr<CGuideAction> >` | `m_actions` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x141385000` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x141385050` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x1413851b0` | `virtual void vfunc_3()` |
| 5 | own | `vfunc_5` | `0x1413852b0` | `virtual int vfunc_5()` |

### Vftable `0x142efddb0` · subobject +0x0 · 6 slots

COL `0x143294dc0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141387d10` | `CGuideActionConditionAction::`<br>`~CGuideActionConditionAction` | - |
| 1 | `0x141385000` | `CGuideActionConditionAction::GetTypeName` | yes |
| 2 | `0x141385050` | `CGuideActionConditionAction::vfunc_2` | yes |
| 3 | `0x1413851b0` | `CGuideActionConditionAction::vfunc_3` | yes |
| 4 | `0x141382dc0` | `CGuideAction::vfunc_4` | yes |
| 5 | `0x1413852b0` | `CGuideActionConditionAction::vfunc_5` | yes |

Vftable symbol(s): `??_7CGuideActionConditionAction@@6B@`

## CGuideActionEffect

**class** · size 0x40 (pin) · bases `CGuideAction` (source) · vftable `0x142efdb80` · source `src/ms2/placeholder/cguideaction.h:65` · status partial

RTTI `CGuideActionEffect` · TD `0x143a888e8` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideAction` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CStringA` | `m_path` |  |
| +0x20 | `ATL::CAtlArray<Cube>` | `m_cubes` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x141383160` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x1413831b0` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x1413832d0` | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | `0x141383490` | `virtual void vfunc_4()` |

### Vftable `0x142efdb80` · subobject +0x0 · 6 slots

COL `0x1432947f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141387d50` | `CGuideActionEffect::~CGuideActionEffect` | - |
| 1 | `0x141383160` | `CGuideActionEffect::GetTypeName` | yes |
| 2 | `0x1413831b0` | `CGuideActionEffect::vfunc_2` | yes |
| 3 | `0x1413832d0` | `CGuideActionEffect::vfunc_3` | yes |
| 4 | `0x141383490` | `CGuideActionEffect::vfunc_4` | yes |
| 5 | `0x141382dd0` | `CGuideAction::vfunc_5` | yes |

Vftable symbol(s): `??_7CGuideActionEffect@@6B@`

*Nested types:* `Cube`

## CGuideActionEquipWeaponTutorial

**class** · size 0x20 (pin) · bases `CGuideAction` (source) · vftable `0x142efdde8` · source `src/ms2/placeholder/cguideaction.h:268` · status partial

RTTI `CGuideActionEquipWeaponTutorial` · TD `0x143a88af8` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideAction` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_isUse` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413853b0` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x141385400` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x141385460` | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | `0x141385490` | `virtual void vfunc_4()` |

### Vftable `0x142efdde8` · subobject +0x0 · 6 slots

COL `0x143294e50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141387d90` | `CGuideActionEquipWeaponTutorial::`<br>`~CGuideActionEquipWeaponTutorial` | - |
| 1 | `0x1413853b0` | `CGuideActionEquipWeaponTutorial::`<br>`GetTypeName` | yes |
| 2 | `0x141385400` | `CGuideActionEquipWeaponTutorial::vfunc_2` | yes |
| 3 | `0x141385460` | `CGuideActionEquipWeaponTutorial::vfunc_3` | yes |
| 4 | `0x141385490` | `CGuideActionEquipWeaponTutorial::vfunc_4` | yes |
| 5 | `0x141382dd0` | `CGuideAction::vfunc_5` | yes |

Vftable symbol(s): `??_7CGuideActionEquipWeaponTutorial@@6B@`

## CGuideActionForceClear

**class** · size 0x20 (pin) · bases `CGuideAction` (source) · vftable `0x142efde20` · source `src/ms2/placeholder/cguideaction.h:282` · status partial

RTTI `CGuideActionForceClear` · TD `0x143a88b30` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideAction` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_id` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x141385520` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x141385570` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x1413855f0` | `virtual void vfunc_3()` |

### Vftable `0x142efde20` · subobject +0x0 · 6 slots

COL `0x143294ee0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141387dd0` | `CGuideActionForceClear::`<br>`~CGuideActionForceClear` | - |
| 1 | `0x141385520` | `CGuideActionForceClear::GetTypeName` | yes |
| 2 | `0x141385570` | `CGuideActionForceClear::vfunc_2` | yes |
| 3 | `0x1413855f0` | `CGuideActionForceClear::vfunc_3` | yes |
| 4 | `0x141382dc0` | `CGuideAction::vfunc_4` | yes |
| 5 | `0x141382dd0` | `CGuideAction::vfunc_5` | yes |

Vftable symbol(s): `??_7CGuideActionForceClear@@6B@`

## CGuideActionGameMenuLimit

**class** · size 0x20 (pin) · bases `CGuideAction` (source) · vftable `0x142efdf00` · source `src/ms2/placeholder/cguideaction.h:340` · status partial

RTTI `CGuideActionGameMenuLimit` · TD `0x143a88c08` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideAction` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_menuID` |  |
| +0x1c | `int` | `m_enabled` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x141385f30` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x141385f80` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x141385ff0` | `virtual void vfunc_3()` |

### Vftable `0x142efdf00` · subobject +0x0 · 6 slots

COL `0x143295120` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141387e10` | `CGuideActionGameMenuLimit::`<br>`~CGuideActionGameMenuLimit` | - |
| 1 | `0x141385f30` | `CGuideActionGameMenuLimit::GetTypeName` | yes |
| 2 | `0x141385f80` | `CGuideActionGameMenuLimit::vfunc_2` | yes |
| 3 | `0x141385ff0` | `CGuideActionGameMenuLimit::vfunc_3` | yes |
| 4 | `0x141382dc0` | `CGuideAction::vfunc_4` | yes |
| 5 | `0x141382dd0` | `CGuideAction::vfunc_5` | yes |

Vftable symbol(s): `??_7CGuideActionGameMenuLimit@@6B@`

## CGuideActionLimit

**class** · size 0x20 (pin) · bases `CGuideAction` (source) · vftable `0x142efdbb8` · source `src/ms2/placeholder/cguideaction.h:90` · status partial

RTTI `CGuideActionLimit` · TD `0x143a88918` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideAction` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_limit` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413835b0` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x141383600` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x141383700` | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | `0x141383730` | `virtual void vfunc_4()` |

### Vftable `0x142efdbb8` · subobject +0x0 · 6 slots

COL `0x143294888` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141387e50` | `CGuideActionLimit::~CGuideActionLimit` | - |
| 1 | `0x1413835b0` | `CGuideActionLimit::GetTypeName` | yes |
| 2 | `0x141383600` | `CGuideActionLimit::vfunc_2` | yes |
| 3 | `0x141383700` | `CGuideActionLimit::vfunc_3` | yes |
| 4 | `0x141383730` | `CGuideActionLimit::vfunc_4` | yes |
| 5 | `0x141382dd0` | `CGuideAction::vfunc_5` | yes |

Vftable symbol(s): `??_7CGuideActionLimit@@6B@`

## CGuideActionLimitDialog

**class** · size 0x20 (pin) · bases `CGuideAction` (source) · vftable `0x142efdbf0` · source `src/ms2/placeholder/cguideaction.h:108` · status partial

RTTI `CGuideActionLimitDialog` · TD `0x143a88940` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideAction` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CStringA` | `m_dialogName` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413838c0` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x141383910` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x1413839d0` | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | `0x141383a20` | `virtual void vfunc_4()` |

### Vftable `0x142efdbf0` · subobject +0x0 · 6 slots

COL `0x143294918` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141387e90` | `CGuideActionLimitDialog::`<br>`~CGuideActionLimitDialog` | - |
| 1 | `0x1413838c0` | `CGuideActionLimitDialog::GetTypeName` | yes |
| 2 | `0x141383910` | `CGuideActionLimitDialog::vfunc_2` | yes |
| 3 | `0x1413839d0` | `CGuideActionLimitDialog::vfunc_3` | yes |
| 4 | `0x141383a20` | `CGuideActionLimitDialog::vfunc_4` | yes |
| 5 | `0x141382dd0` | `CGuideAction::vfunc_5` | yes |

Vftable symbol(s): `??_7CGuideActionLimitDialog@@6B@`

## CGuideActionMinimapMaximize

**class** · size 0x20 (pin) · bases `CGuideAction` (source) · vftable `0x142efdb10` · source `src/ms2/placeholder/cguideaction.h:38` · status partial

RTTI `CGuideActionMinimapMaximize` · TD `0x143a88880` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideAction` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_isOn` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x141382e50` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x141382ea0` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x141382ef0` | `virtual void vfunc_3()` |

### Vftable `0x142efdb10` · subobject +0x0 · 6 slots

COL `0x1432946d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141387ed0` | `CGuideActionMinimapMaximize::`<br>`~CGuideActionMinimapMaximize` | - |
| 1 | `0x141382e50` | `CGuideActionMinimapMaximize::GetTypeName` | yes |
| 2 | `0x141382ea0` | `CGuideActionMinimapMaximize::vfunc_2` | yes |
| 3 | `0x141382ef0` | `CGuideActionMinimapMaximize::vfunc_3` | yes |
| 4 | `0x141382dc0` | `CGuideAction::vfunc_4` | yes |
| 5 | `0x141382dd0` | `CGuideAction::vfunc_5` | yes |

Vftable symbol(s): `??_7CGuideActionMinimapMaximize@@6B@`

## CGuideActionOpenDialog

**class** · size 0x28 (pin) · bases `CGuideAction` (source) · vftable `0x142efdb48` · source `src/ms2/placeholder/cguideaction.h:51` · status partial

RTTI `CGuideActionOpenDialog` · TD `0x143a888b8` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideAction` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_dialogID` |  |
| +0x20 | `CStringA` | `m_dialogName` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x141382fb0` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x141383000` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x141383070` | `virtual void vfunc_3()` |

### Vftable `0x142efdb48` · subobject +0x0 · 6 slots

COL `0x143294768` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141387f10` | `CGuideActionOpenDialog::`<br>`~CGuideActionOpenDialog` | - |
| 1 | `0x141382fb0` | `CGuideActionOpenDialog::GetTypeName` | yes |
| 2 | `0x141383000` | `CGuideActionOpenDialog::vfunc_2` | yes |
| 3 | `0x141383070` | `CGuideActionOpenDialog::vfunc_3` | yes |
| 4 | `0x141382dc0` | `CGuideAction::vfunc_4` | yes |
| 5 | `0x141382dd0` | `CGuideAction::vfunc_5` | yes |

Vftable symbol(s): `??_7CGuideActionOpenDialog@@6B@`

## CGuideActionRequestTutorialItem

**class** · size 0x18 (pin) · bases `CGuideAction` (source) · vftable `0x142efdf38` · source `src/ms2/placeholder/cguideaction.h:354` · status partial

RTTI `CGuideActionRequestTutorialItem` · TD `0x143a88c38` · 1 RTTI vftables, 6 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideAction` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413860d0` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x141386120` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x141386150` | `virtual void vfunc_3()` |

### Vftable `0x142efdf38` · subobject +0x0 · 6 slots

COL `0x1432951b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141387f50` | `CGuideActionRequestTutorialItem::`<br>`~CGuideActionRequestTutorialItem` | - |
| 1 | `0x1413860d0` | `CGuideActionRequestTutorialItem::`<br>`GetTypeName` | yes |
| 2 | `0x141386120` | `CGuideActionRequestTutorialItem::vfunc_2` | yes |
| 3 | `0x141386150` | `CGuideActionRequestTutorialItem::vfunc_3` | yes |
| 4 | `0x141382dc0` | `CGuideAction::vfunc_4` | yes |
| 5 | `0x141382dd0` | `CGuideAction::vfunc_5` | yes |

Vftable symbol(s): `??_7CGuideActionRequestTutorialItem@@6B@`

## CGuideActionSequenceCamera

**class** · size 0x48 (pin) · bases `CGuideAction` (source) · vftable `0x142efde58` · source `src/ms2/placeholder/cguideaction.h:295` · status partial

RTTI `CGuideActionSequenceCamera` · TD `0x143a88b60` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideAction` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_isUseCinematicCutScene` |  |
| +0x20 | `ATL::CAtlArray<int>` | `m_triggerCameraId` |  |
| +0x40 | `float` | `m_endInterpolationTime` |  |
| +0x44 | `int` | `m_skipped` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x141385680` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x1413856d0` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x141385770` | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | `0x141385a40` | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | `0x141385b50` | `virtual int vfunc_5()` |

### Vftable `0x142efde58` · subobject +0x0 · 6 slots

COL `0x143294f70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141387f90` | `CGuideActionSequenceCamera::`<br>`~CGuideActionSequenceCamera` | - |
| 1 | `0x141385680` | `CGuideActionSequenceCamera::GetTypeName` | yes |
| 2 | `0x1413856d0` | `CGuideActionSequenceCamera::vfunc_2` | yes |
| 3 | `0x141385770` | `CGuideActionSequenceCamera::vfunc_3` | yes |
| 4 | `0x141385a40` | `CGuideActionSequenceCamera::vfunc_4` | yes |
| 5 | `0x141385b50` | `CGuideActionSequenceCamera::vfunc_5` | yes |

Vftable symbol(s): `??_7CGuideActionSequenceCamera@@6B@`

## CGuideActionServerTriggerEvent

**class** · size 0x20 (pin) · bases `CGuideAction` (source) · vftable `0x142efdec8` · source `src/ms2/placeholder/cguideaction.h:327` · status partial

RTTI `CGuideActionServerTriggerEvent` · TD `0x143a88bd0` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideAction` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_eventID` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x141385db0` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x141385e00` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x141385e60` | `virtual void vfunc_3()` |

### Vftable `0x142efdec8` · subobject +0x0 · 6 slots

COL `0x143295090` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141387fd0` | `CGuideActionServerTriggerEvent::`<br>`~CGuideActionServerTriggerEvent` | - |
| 1 | `0x141385db0` | `CGuideActionServerTriggerEvent::GetTypeName` | yes |
| 2 | `0x141385e00` | `CGuideActionServerTriggerEvent::vfunc_2` | yes |
| 3 | `0x141385e60` | `CGuideActionServerTriggerEvent::vfunc_3` | yes |
| 4 | `0x141382dc0` | `CGuideAction::vfunc_4` | yes |
| 5 | `0x141382dd0` | `CGuideAction::vfunc_5` | yes |

Vftable symbol(s): `??_7CGuideActionServerTriggerEvent@@6B@`

## CGuideActionSideNpcTalk

**class** · size 0x50 (pin) · bases `CGuideAction` (source) · vftable `0x142efdf70` · source `src/ms2/placeholder/cguideaction.h:365` · status partial

RTTI `CGuideActionSideNpcTalk` · TD `0x143a88c70` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideAction` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_uiType` |  |
| +0x20 | `CStringA` | `m_usm` |  |
| +0x28 | `unsigned` | `m_scriptID` |  |
| +0x30 | `CStringA` | `m_illust` |  |
| +0x38 | `unsigned` | `m_duration` | ms (3000) |
| +0x40 | `CStringA` | `m_voice` |  |
| +0x48 | `CStringA` | `m_sound` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x141386200` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x141386250` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x141386360` | `virtual void vfunc_3()` |

### Vftable `0x142efdf70` · subobject +0x0 · 6 slots

COL `0x143295240` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141388010` | `CGuideActionSideNpcTalk::`<br>`~CGuideActionSideNpcTalk` | - |
| 1 | `0x141386200` | `CGuideActionSideNpcTalk::GetTypeName` | yes |
| 2 | `0x141386250` | `CGuideActionSideNpcTalk::vfunc_2` | yes |
| 3 | `0x141386360` | `CGuideActionSideNpcTalk::vfunc_3` | yes |
| 4 | `0x141382dc0` | `CGuideAction::vfunc_4` | yes |
| 5 | `0x141382dd0` | `CGuideAction::vfunc_5` | yes |

Vftable symbol(s): `??_7CGuideActionSideNpcTalk@@6B@`

## CGuideActionSmartRecommend

**class** · size 0x20 (pin) · bases `CGuideAction` (source) · vftable `0x142efde90` · source `src/ms2/placeholder/cguideaction.h:314` · status partial

RTTI `CGuideActionSmartRecommend` · TD `0x143a88b98` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideAction` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_recommendCode` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x141385c20` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x141385c70` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x141385cd0` | `virtual void vfunc_3()` |

### Vftable `0x142efde90` · subobject +0x0 · 6 slots

COL `0x143295000` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141388050` | `CGuideActionSmartRecommend::`<br>`~CGuideActionSmartRecommend` | - |
| 1 | `0x141385c20` | `CGuideActionSmartRecommend::GetTypeName` | yes |
| 2 | `0x141385c70` | `CGuideActionSmartRecommend::vfunc_2` | yes |
| 3 | `0x141385cd0` | `CGuideActionSmartRecommend::vfunc_3` | yes |
| 4 | `0x141382dc0` | `CGuideAction::vfunc_4` | yes |
| 5 | `0x141382dd0` | `CGuideAction::vfunc_5` | yes |

Vftable symbol(s): `??_7CGuideActionSmartRecommend@@6B@`

## CGuideActionUIArrow

**class** · size 0x40 (pin) · bases `CGuideActionUITextBase` (source) · vftable `0x142efdcd0` · source `src/ms2/placeholder/cguideaction.h:189` · status partial

RTTI `CGuideActionUIArrow` · TD `0x143a88a00` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideActionUITextBase` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `CGuideAction` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `Vector3` | `m_offset` |  |
| +0x34 | `unsigned` | `m_direction` |  |
| +0x38 | `unsigned` | `m_align` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x141384510` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x141384560` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x141384680` | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | `0x1413847f0` | `virtual void vfunc_4()` |

### Vftable `0x142efdcd0` · subobject +0x0 · 6 slots

COL `0x143294b60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141388090` | `CGuideActionUIArrow::~CGuideActionUIArrow` | - |
| 1 | `0x141384510` | `CGuideActionUIArrow::GetTypeName` | yes |
| 2 | `0x141384560` | `CGuideActionUIArrow::vfunc_2` | yes |
| 3 | `0x141384680` | `CGuideActionUIArrow::vfunc_3` | yes |
| 4 | `0x1413847f0` | `CGuideActionUIArrow::vfunc_4` | yes |
| 5 | `0x141382dd0` | `CGuideAction::vfunc_5` | yes |

Vftable symbol(s): `??_7CGuideActionUIArrow@@6B@`

## CGuideActionUIArrowClose

**class** · size 0x20 (pin) · bases `CGuideAction` (source) · vftable `0x142efdd78` · source `src/ms2/placeholder/cguideaction.h:235` · status partial

RTTI `CGuideActionUIArrowClose` · TD `0x143a88a90` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideAction` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_entityId` |  |
| +0x1c | `int` | `m_isAtOpen` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x141384e30` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x141384e80` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x141384f00` | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | `0x141384f50` | `virtual void vfunc_4()` |

### Vftable `0x142efdd78` · subobject +0x0 · 6 slots

COL `0x143294d30` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413880d0` | `CGuideActionUIArrowClose::`<br>`~CGuideActionUIArrowClose` | - |
| 1 | `0x141384e30` | `CGuideActionUIArrowClose::GetTypeName` | yes |
| 2 | `0x141384e80` | `CGuideActionUIArrowClose::vfunc_2` | yes |
| 3 | `0x141384f00` | `CGuideActionUIArrowClose::vfunc_3` | yes |
| 4 | `0x141384f50` | `CGuideActionUIArrowClose::vfunc_4` | yes |
| 5 | `0x141382dd0` | `CGuideAction::vfunc_5` | yes |

Vftable symbol(s): `??_7CGuideActionUIArrowClose@@6B@`

## CGuideActionUIArrowDialog

**class** · size 0xa8 (pin) · bases `CGuideActionUIArrow` (source) · vftable `0x142efdd40` · source `src/ms2/placeholder/cguideaction.h:216` · status partial

RTTI `CGuideActionUIArrowDialog` · TD `0x143a88a60` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideActionUIArrow` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `CGuideActionUITextBase` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `CGuideAction` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `unsigned` | `m_dialogID` |  |
| +0x48 | `CStringA` | `m_dialogName` |  |
| +0x50 | `int` | `m_childIndex` |  |
| +0x58 | `ATL::CAtlArray<`<br>`CStringA>` | `m_childName` | the "."-separated<br>element path |
| +0x78 | `ATL::CAtlArray<`<br>`CStringA>` | `m_focusDialogName` |  |
| +0x98 | `CStringA` | `m_customPosType` |  |
| +0xa0 | `int` | `m_customPosValue` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x141384a20` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x141384a70` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x141384bd0` | `virtual void vfunc_3()` |

### Vftable `0x142efdd40` · subobject +0x0 · 6 slots

COL `0x143294c90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141388110` | `CGuideActionUIArrowDialog::`<br>`~CGuideActionUIArrowDialog` | - |
| 1 | `0x141384a20` | `CGuideActionUIArrowDialog::GetTypeName` | yes |
| 2 | `0x141384a70` | `CGuideActionUIArrowDialog::vfunc_2` | yes |
| 3 | `0x141384bd0` | `CGuideActionUIArrowDialog::vfunc_3` | yes |
| 4 | `0x1413847f0` | `CGuideActionUIArrow::vfunc_4` | yes |
| 5 | `0x141382dd0` | `CGuideAction::vfunc_5` | yes |

Vftable symbol(s): `??_7CGuideActionUIArrowDialog@@6B@`

## CGuideActionUISummary

**class** · size 0x28 (pin) · bases `CGuideActionUITextBase` (source) · vftable `0x142efdc98` · source `src/ms2/placeholder/cguideaction.h:176` · status partial

RTTI `CGuideActionUISummary` · TD `0x143a889d0` · 1 RTTI vftables, 6 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideActionUITextBase` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `CGuideAction` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x141384300` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x141384350` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x141384390` | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | `0x1413843f0` | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | `0x141384450` | `virtual int vfunc_5()` |

### Vftable `0x142efdc98` · subobject +0x0 · 6 slots

COL `0x143294ac8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141388150` | `CGuideActionUISummary::`<br>`~CGuideActionUISummary` | - |
| 1 | `0x141384300` | `CGuideActionUISummary::GetTypeName` | yes |
| 2 | `0x141384350` | `CGuideActionUISummary::vfunc_2` | yes |
| 3 | `0x141384390` | `CGuideActionUISummary::vfunc_3` | yes |
| 4 | `0x1413843f0` | `CGuideActionUISummary::vfunc_4` | yes |
| 5 | `0x141384450` | `CGuideActionUISummary::vfunc_5` | yes |

Vftable symbol(s): `??_7CGuideActionUISummary@@6B@`

## CGuideActionUITextBase

**class** · size 0x28 (pin) · bases `CGuideAction` (source) · vftable `0x142efdc60` · source `src/ms2/placeholder/cguideaction.h:160` · status partial

RTTI `CGuideActionUITextBase` · TD `0x143a889a0` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideAction` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_entityId` |  |
| +0x1c | `unsigned` | `m_textId` |  |
| +0x20 | `int` | `m_isNotClose` |  |
| +0x24 | `CGuideControllerType` | `m_controllerType` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413840e0` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x141384130` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |

### Vftable `0x142efdc60` · subobject +0x0 · 6 slots

COL `0x143294a38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141388190` | `CGuideActionUITextBase::`<br>`~CGuideActionUITextBase` | - |
| 1 | `0x1413840e0` | `CGuideActionUITextBase::GetTypeName` | yes |
| 2 | `0x141384130` | `CGuideActionUITextBase::vfunc_2` | yes |
| 3 | `0x141382db0` | `CGuideAction::vfunc_3` | yes |
| 4 | `0x141382dc0` | `CGuideAction::vfunc_4` | yes |
| 5 | `0x141382dd0` | `CGuideAction::vfunc_5` | yes |

Vftable symbol(s): `??_7CGuideActionUITextBase@@6B@`

## CGuideActionUITextTip

**class** · size 0x28 (pin) · bases `CGuideActionUITextBase` (source) · vftable `0x142efdd08` · source `src/ms2/placeholder/cguideaction.h:205` · status partial

RTTI `CGuideActionUITextTip` · TD `0x143a88a30` · 1 RTTI vftables, 6 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideActionUITextBase` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `CGuideAction` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413848b0` | `virtual CStringW GetTypeName(`<br>`)` |
| 3 | own | `vfunc_3` | `0x141384900` | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | `0x141384960` | `virtual void vfunc_4()` |

### Vftable `0x142efdd08` · subobject +0x0 · 6 slots

COL `0x143294bf8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413881d0` | `CGuideActionUITextTip::`<br>`~CGuideActionUITextTip` | - |
| 1 | `0x1413848b0` | `CGuideActionUITextTip::GetTypeName` | yes |
| 2 | `0x141384130` | `CGuideActionUITextBase::vfunc_2` | yes |
| 3 | `0x141384900` | `CGuideActionUITextTip::vfunc_3` | yes |
| 4 | `0x141384960` | `CGuideActionUITextTip::vfunc_4` | yes |
| 5 | `0x141382dd0` | `CGuideAction::vfunc_5` | yes |

Vftable symbol(s): `??_7CGuideActionUITextTip@@6B@`

## CGuideActionUITutorial

**class** · size 0x48 (pin) · bases `CGuideAction` (source) · vftable `0x142efdc28` · source `src/ms2/placeholder/cguideaction.h:126` · status partial

RTTI `CGuideActionUITutorial` · TD `0x143a88970` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideAction` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_entityId` |  |
| +0x1c | `unsigned` | `m_tick` | the start of the current step<br>(0: not started) |
| +0x20 | `unsigned` | `m_index` |  |
| +0x28 | `ATL::CAtlArray<Step>` | `m_steps` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x141383c60` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x141383cb0` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x141383d90` | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | `0x141383e40` | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | `0x141383ea0` | `virtual int vfunc_5()` |

### Vftable `0x142efdc28` · subobject +0x0 · 6 slots

COL `0x1432949a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141388210` | `CGuideActionUITutorial::`<br>`~CGuideActionUITutorial` | - |
| 1 | `0x141383c60` | `CGuideActionUITutorial::GetTypeName` | yes |
| 2 | `0x141383cb0` | `CGuideActionUITutorial::vfunc_2` | yes |
| 3 | `0x141383d90` | `CGuideActionUITutorial::vfunc_3` | yes |
| 4 | `0x141383e40` | `CGuideActionUITutorial::vfunc_4` | yes |
| 5 | `0x141383ea0` | `CGuideActionUITutorial::vfunc_5` | yes |

Vftable symbol(s): `??_7CGuideActionUITutorial@@6B@`

*Nested types:* `Step`

## CGuideCondition

**class** · size 0x28 (pin) · bases `ClassObject` (source) · vftable `0x142f05b80` · source `src/ms2/placeholder/cguidecondition.h:32` · status partial

RTTI `CGuideCondition` · TD `0x143a88ea8` · 1 RTTI vftables, 9 slots · flags: assumed-names, rtti-vftables

> // cguidecondition.h - PLACEHOLDER for the guide-quest condition classes (RTTI .?AVCGuideCondition@@ and subclasses): the

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_n18` |  |
| +0x1c | `bool` | `m_b1c` |  |
| +0x20 | `int` | `m_n20` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGuideCondition` | `0x1413a5540` | `virtual ~CGuideCondition(`<br>`)` |
| 2 | own | `vfunc_2` | `0x1413a5670` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x1413a56d0` | `virtual int vfunc_3()` |
| 4 | own | `vfunc_4` | `0x1413a56e0` | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | `0x1413a56f0` | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | `0x1413a5740` | `virtual bool vfunc_6(`<br>`Unk_GcCondList* pFailed)` |
| 7 | own | `vfunc_7` | `0x1413a5760` | `virtual CStringW vfunc_7(`<br>`)` |
| 8 | own | `vfunc_8` | `0x1413a5810` | `virtual int vfunc_8()` |

### Vftable `0x142f05b80` · subobject +0x0 · 9 slots

COL `0x1432957e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b4200` | `CGuideCondition::~CGuideCondition` | yes |
| 1 | `0x1401f8450` | `ClassObject::GetTypeName` | yes |
| 2 | `0x1413a5670` | `CGuideCondition::vfunc_2` | yes |
| 3 | `0x1413a56d0` | `CGuideCondition::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a5760` | `CGuideCondition::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideCondition@@6B@`

## CGuideConditionAchieveExistTrophy

**class** · size 0x30 (pin) · bases `CGuideCondition` (source) · vftable `0x142f06670` · source `src/ms2/placeholder/cguidecondition.h:553` · status partial

RTTI `CGuideConditionAchieveExistTrophy` · TD `0x143a895a0` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `Unk_GcOptInt` | `m_type` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413aa5e0` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x1413aa630` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x1413aa680` | `virtual int vfunc_3()` |
| 7 | own | `vfunc_7` | `0x1413aa6c0` | `virtual CStringW vfunc_7()` |

### Vftable `0x142f06670` · subobject +0x0 · 9 slots

COL `0x143296b90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b4240` | `CGuideConditionAchieveExistTrophy::`<br>`~CGuideConditionAchieveExistTrophy` | - |
| 1 | `0x1413aa5e0` | `CGuideConditionAchieveExistTrophy::`<br>`GetTypeName` | yes |
| 2 | `0x1413aa630` | `CGuideConditionAchieveExistTrophy::vfunc_2` | yes |
| 3 | `0x1413aa680` | `CGuideConditionAchieveExistTrophy::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413aa6c0` | `CGuideConditionAchieveExistTrophy::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionAchieveExistTrophy@@6B@`

## CGuideConditionAchieveTab

**class** · size 0x28 (pin) · bases `CGuideCondition` (source) · vftable `0x142f06300` · source `src/ms2/placeholder/cguidecondition.h:376` · status partial

RTTI `CGuideConditionAchieveTab` · TD `0x143a89370` · 1 RTTI vftables, 9 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413a8830` | `virtual CStringW GetTypeName(`<br>`)` |
| 3 | own | `vfunc_3` | `0x1413a8880` | `virtual int vfunc_3()` |

### Vftable `0x142f06300` · subobject +0x0 · 9 slots

COL `0x143296558` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b4280` | `CGuideConditionAchieveTab::`<br>`~CGuideConditionAchieveTab` | - |
| 1 | `0x1413a8830` | `CGuideConditionAchieveTab::GetTypeName` | yes |
| 2 | `0x1413a5670` | `CGuideCondition::vfunc_2` | yes |
| 3 | `0x1413a8880` | `CGuideConditionAchieveTab::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a5760` | `CGuideCondition::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionAchieveTab@@6B@`

## CGuideConditionActionInput

**class** · size 0x28 (pin) · bases `CGuideCondition` (source) · vftable `0x142f05d60` · source `src/ms2/placeholder/cguidecondition.h:123` · status partial

RTTI `CGuideConditionActionInput` · TD `0x143a88fc0` · 1 RTTI vftables, 9 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413a6910` | `virtual CStringW GetTypeName(`<br>`)` |
| 3 | own | `vfunc_3` | `0x1413a6960` | `virtual int vfunc_3()` |

### Vftable `0x142f05d60` · subobject +0x0 · 9 slots

COL `0x143295b38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b42c0` | `CGuideConditionActionInput::`<br>`~CGuideConditionActionInput` | - |
| 1 | `0x1413a6910` | `CGuideConditionActionInput::GetTypeName` | yes |
| 2 | `0x1413a5670` | `CGuideCondition::vfunc_2` | yes |
| 3 | `0x1413a6960` | `CGuideConditionActionInput::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a5760` | `CGuideCondition::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionActionInput@@6B@`

## CGuideConditionAllOf

**class** · size 0x48 (pin) · bases `CGuideCondition` (source) · vftable `0x142f06620` · source `src/ms2/placeholder/cguidecondition.h:538` · status partial

RTTI `CGuideConditionAllOf` · TD `0x143a89570` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `Unk_GcCondList` | `m_conds` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413aa340` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x1413aa390` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x1413aa500` | `virtual int vfunc_3()` |
| 6 | own | `vfunc_6` | `0x1413aa440` | `virtual bool vfunc_6(`<br>`Unk_GcCondList* pFailed)` |

### Vftable `0x142f06620` · subobject +0x0 · 9 slots

COL `0x143296b00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b4300` | `CGuideConditionAllOf::~CGuideConditionAllOf` | - |
| 1 | `0x1413aa340` | `CGuideConditionAllOf::GetTypeName` | yes |
| 2 | `0x1413aa390` | `CGuideConditionAllOf::vfunc_2` | yes |
| 3 | `0x1413aa500` | `CGuideConditionAllOf::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413aa440` | `CGuideConditionAllOf::vfunc_6` | yes |
| 7 | `0x1413a5760` | `CGuideCondition::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionAllOf@@6B@`

## CGuideConditionAnyOne

**class** · size 0x48 (pin) · bases `CGuideCondition` (source) · vftable `0x142f065d0` · source `src/ms2/placeholder/cguidecondition.h:523` · status partial

RTTI `CGuideConditionAnyOne` · TD `0x143a89540` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `Unk_GcCondList` | `m_conds` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413aa0d0` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x1413aa120` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x1413aa1d0` | `virtual int vfunc_3()` |
| 4 | own | `vfunc_4` | `0x1413aa250` | `virtual void vfunc_4()` |

### Vftable `0x142f065d0` · subobject +0x0 · 9 slots

COL `0x143296a70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b4340` | `CGuideConditionAnyOne::`<br>`~CGuideConditionAnyOne` | - |
| 1 | `0x1413aa0d0` | `CGuideConditionAnyOne::GetTypeName` | yes |
| 2 | `0x1413aa120` | `CGuideConditionAnyOne::vfunc_2` | yes |
| 3 | `0x1413aa1d0` | `CGuideConditionAnyOne::vfunc_3` | yes |
| 4 | `0x1413aa250` | `CGuideConditionAnyOne::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a5760` | `CGuideCondition::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionAnyOne@@6B@`

## CGuideConditionBattleState

**class** · size 0x28 (pin) · bases `CGuideCondition` (source) · vftable `0x142f06da0` · source `src/ms2/placeholder/cguidecondition.h:818` · status partial

RTTI `CGuideConditionBattleState` · TD `0x143a89a80` · 1 RTTI vftables, 9 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413adb60` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x1413adbb0` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x1413adbf0` | `virtual int vfunc_3()` |
| 8 | own | `vfunc_8` | `0x1413adc50` | `virtual int vfunc_8()` |

### Vftable `0x142f06da0` · subobject +0x0 · 9 slots

COL `0x143297880` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b4380` | `CGuideConditionBattleState::`<br>`~CGuideConditionBattleState` | - |
| 1 | `0x1413adb60` | `CGuideConditionBattleState::GetTypeName` | yes |
| 2 | `0x1413adbb0` | `CGuideConditionBattleState::vfunc_2` | yes |
| 3 | `0x1413adbf0` | `CGuideConditionBattleState::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a5760` | `CGuideCondition::vfunc_7` | yes |
| 8 | `0x1413adc50` | `CGuideConditionBattleState::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionBattleState@@6B@`

## CGuideConditionButtonSelected

**class** · size 0x50 (pin) · bases `CGuideCondition` (source) · vftable `0x142f071b0` · source `src/ms2/placeholder/cguidecondition.h:1041` · status partial

RTTI `CGuideConditionButtonSelected` · TD `0x143a89d70` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `CStringA` | `m_strDialog` |  |
| +0x30 | `CAtlArray<CString>` | `m_children` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413aed00` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x1413af0c0` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x1413aedb0` | `virtual int vfunc_3()` |
| 7 | own | `vfunc_7` | `0x1413af190` | `virtual CStringW vfunc_7()` |

### Vftable `0x142f071b0` · subobject +0x0 · 9 slots

COL `0x143297fd0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b43c0` | `CGuideConditionButtonSelected::`<br>`~CGuideConditionButtonSelected` | - |
| 1 | `0x1413aed00` | `CGuideConditionButtonSelected::GetTypeName` | yes |
| 2 | `0x1413af0c0` | `CGuideConditionButtonSelected::vfunc_2` | yes |
| 3 | `0x1413aedb0` | `CGuideConditionButtonSelected::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413af190` | `CGuideConditionButtonSelected::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionButtonSelected@@6B@`

## CGuideConditionCanObserveMode

**class** · size 0x28 (pin) · bases `CGuideCondition` (source) · vftable `0x142f06800` · source `src/ms2/placeholder/cguidecondition.h:627` · status partial

RTTI `CGuideConditionCanObserveMode` · TD `0x143a896a8` · 1 RTTI vftables, 9 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413ab020` | `virtual CStringW GetTypeName(`<br>`)` |
| 3 | own | `vfunc_3` | `0x1413ab070` | `virtual int vfunc_3()` |

### Vftable `0x142f06800` · subobject +0x0 · 9 slots

COL `0x143296e60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b4400` | `CGuideConditionCanObserveMode::`<br>`~CGuideConditionCanObserveMode` | - |
| 1 | `0x1413ab020` | `CGuideConditionCanObserveMode::GetTypeName` | yes |
| 2 | `0x1413a5670` | `CGuideCondition::vfunc_2` | yes |
| 3 | `0x1413ab070` | `CGuideConditionCanObserveMode::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a5760` | `CGuideCondition::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionCanObserveMode@@6B@`

## CGuideConditionChatEmoticon

**class** · size 0x28 (pin) · bases `CGuideCondition` (source) · vftable `0x142f072f0` · source `src/ms2/placeholder/cguidecondition.h:1101` · status partial

RTTI `CGuideConditionChatEmoticon` · TD `0x143a89e40` · 1 RTTI vftables, 9 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413afb80` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x1413afc10` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x1413afc50` | `virtual int vfunc_3()` |
| 8 | own | `vfunc_8` | `0x1413afca0` | `virtual int vfunc_8()` |

### Vftable `0x142f072f0` · subobject +0x0 · 9 slots

COL `0x143298210` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b4440` | `CGuideConditionChatEmoticon::`<br>`~CGuideConditionChatEmoticon` | - |
| 1 | `0x1413afb80` | `CGuideConditionChatEmoticon::GetTypeName` | yes |
| 2 | `0x1413afc10` | `CGuideConditionChatEmoticon::vfunc_2` | yes |
| 3 | `0x1413afc50` | `CGuideConditionChatEmoticon::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a5760` | `CGuideCondition::vfunc_7` | yes |
| 8 | `0x1413afca0` | `CGuideConditionChatEmoticon::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionChatEmoticon@@6B@`

## CGuideConditionConstructable

**class** · size 0x28 (pin) · bases `CGuideCondition` (source) · vftable `0x142f06260` · source `src/ms2/placeholder/cguidecondition.h:354` · status partial

RTTI `CGuideConditionConstructable` · TD `0x143a89308` · 1 RTTI vftables, 9 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413a8650` | `virtual CStringW GetTypeName(`<br>`)` |
| 3 | own | `vfunc_3` | `0x1413a86a0` | `virtual int vfunc_3()` |

### Vftable `0x142f06260` · subobject +0x0 · 9 slots

COL `0x143296438` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b4500` | `CGuideConditionConstructable::`<br>`~CGuideConditionConstructable` | - |
| 1 | `0x1413a8650` | `CGuideConditionConstructable::GetTypeName` | yes |
| 2 | `0x1413a5670` | `CGuideCondition::vfunc_2` | yes |
| 3 | `0x1413a86a0` | `CGuideConditionConstructable::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a5760` | `CGuideCondition::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionConstructable@@6B@`

## CGuideConditionConstructMode

**class** · size 0x28 (pin) · bases `CGuideCondition` (source) · vftable `0x142f061c0` · source `src/ms2/placeholder/cguidecondition.h:258` · status partial

RTTI `CGuideConditionConstructMode` · TD `0x143a892a0` · 1 RTTI vftables, 9 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413a82d0` | `virtual CStringW GetTypeName(`<br>`)` |
| 3 | own | `vfunc_3` | `0x1413a8320` | `virtual int vfunc_3()` |

### Vftable `0x142f061c0` · subobject +0x0 · 9 slots

COL `0x143296318` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b4480` | `CGuideConditionConstructMode::`<br>`~CGuideConditionConstructMode` | - |
| 1 | `0x1413a82d0` | `CGuideConditionConstructMode::GetTypeName` | yes |
| 2 | `0x1413a5670` | `CGuideCondition::vfunc_2` | yes |
| 3 | `0x1413a8320` | `CGuideConditionConstructMode::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a5760` | `CGuideCondition::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionConstructMode@@6B@`

## CGuideConditionConstructSlot

**class** · size 0x30 (pin) · bases `CGuideCondition` (source) · vftable `0x142f06a80` · source `src/ms2/placeholder/cguidecondition.h:742` · status partial

RTTI `CGuideConditionConstructSlot` · TD `0x143a89868` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_nSlotIdx` |  |
| +0x2c | `bool` | `m_bIndoor` |  |
| +0x2d | `bool` | `m_bOutdoor` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413ac400` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x1413ac450` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x1413ac4f0` | `virtual int vfunc_3()` |
| 5 | own | `vfunc_5` | `0x1413ac510` | `virtual void vfunc_5()` |
| 7 | own | `vfunc_7` | `0x1413ac520` | `virtual CStringW vfunc_7()` |

### Vftable `0x142f06a80` · subobject +0x0 · 9 slots

COL `0x1432972e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b44c0` | `CGuideConditionConstructSlot::`<br>`~CGuideConditionConstructSlot` | - |
| 1 | `0x1413ac400` | `CGuideConditionConstructSlot::GetTypeName` | yes |
| 2 | `0x1413ac450` | `CGuideConditionConstructSlot::vfunc_2` | yes |
| 3 | `0x1413ac4f0` | `CGuideConditionConstructSlot::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413ac510` | `CGuideConditionConstructSlot::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413ac520` | `CGuideConditionConstructSlot::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionConstructSlot@@6B@`

## CGuideConditionContinentCode

**class** · size 0x28 (pin) · bases `CGuideCondition` (source) · vftable `0x142f06580` · source `src/ms2/placeholder/cguidecondition.h:512` · status partial

RTTI `CGuideConditionContinentCode` · TD `0x143a89508` · 1 RTTI vftables, 9 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413a9f70` | `virtual CStringW GetTypeName(`<br>`)` |
| 3 | own | `vfunc_3` | `0x1413a9fc0` | `virtual int vfunc_3()` |

### Vftable `0x142f06580` · subobject +0x0 · 9 slots

COL `0x1432969e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b4540` | `CGuideConditionContinentCode::`<br>`~CGuideConditionContinentCode` | - |
| 1 | `0x1413a9f70` | `CGuideConditionContinentCode::GetTypeName` | yes |
| 2 | `0x1413a5670` | `CGuideCondition::vfunc_2` | yes |
| 3 | `0x1413a9fc0` | `CGuideConditionContinentCode::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a5760` | `CGuideCondition::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionContinentCode@@6B@`

## CGuideConditionContract

**class** · size 0x40 (pin) · bases `CGuideCondition` (source) · vftable `0x142f07200` · source `src/ms2/placeholder/cguidecondition.h:1056` · status partial

RTTI `CGuideConditionContract` · TD `0x143a89da8` · 1 RTTI vftables, 9 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `unsigned` | `m_nDialogId` |  |
| - | `int` | `m_pad_2c` |  |
| +0x30 | `CStringA` | `m_strChild` |  |
| +0x38 | `CStringA` | `m_strDialog` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413af2e0` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x1413af560` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x1413af3b0` | `virtual int vfunc_3()` |
| 7 | own | `vfunc_7` | `0x1413af5e0` | `virtual CStringW vfunc_7()` |

### Vftable `0x142f07200` · subobject +0x0 · 9 slots

COL `0x143298060` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b4580` | `CGuideConditionContract::`<br>`~CGuideConditionContract` | - |
| 1 | `0x1413af2e0` | `CGuideConditionContract::GetTypeName` | yes |
| 2 | `0x1413af560` | `CGuideConditionContract::vfunc_2` | yes |
| 3 | `0x1413af3b0` | `CGuideConditionContract::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413af5e0` | `CGuideConditionContract::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionContract@@6B@`

## CGuideConditionCountInDoorInstallItem

**class** · size 0x38 (pin) · bases `CGuideConditionCountItem` (source) · vftable `0x142f064e0` · source `src/ms2/placeholder/cguidecondition.h:92` · status partial

RTTI `CGuideConditionCountInDoorInstallItem` · TD `0x143a89498` · 1 RTTI vftables, 9 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideConditionCountItem` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413a9960` | `virtual CStringW GetTypeName(`<br>`)` |
| 3 | own | `vfunc_3` | `0x1413a99b0` | `virtual int vfunc_3()` |
| 5 | own | `vfunc_5` | `0x1413a9a50` | `virtual void vfunc_5()` |

### Vftable `0x142f064e0` · subobject +0x0 · 9 slots

COL `0x1432968b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b45c0` | `CGuideConditionCountInDoorInstallItem::`<br>`~CGuideConditionCountInDoorInstallItem` | - |
| 1 | `0x1413a9960` | `CGuideConditionCountInDoorInstallItem::`<br>`GetTypeName` | yes |
| 2 | `0x1413a96c0` | `CGuideConditionCountItem::vfunc_2` | yes |
| 3 | `0x1413a99b0` | `CGuideConditionCountInDoorInstallItem::`<br>`vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a9a50` | `CGuideConditionCountInDoorInstallItem::`<br>`vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a9820` | `CGuideConditionCountItem::vfunc_7` | yes |
| 8 | `0x1413a98f0` | `CGuideConditionCountItem::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionCountInDoorInstallItem@@6B@`

## CGuideConditionCountItem

**class** · size 0x38 (pin) · bases `CGuideCondition` (source) · vftable `0x142f06490` · source `src/ms2/placeholder/cguidecondition.h:73` · status partial

RTTI `CGuideConditionCountItem` · TD `0x143a89468` · 1 RTTI vftables, 9 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_nItemType` |  |
| +0x2c | `int` | `m_nMin` |  |
| +0x30 | `int` | `m_nMax` |  |
| - | `int` | `m_pad_34` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413a9670` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x1413a96c0` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x1413a9770` | `virtual int vfunc_3()` |
| 7 | own | `vfunc_7` | `0x1413a9820` | `virtual CStringW vfunc_7()` |
| 8 | own | `vfunc_8` | `0x1413a98f0` | `virtual int vfunc_8()` |

### Vftable `0x142f06490` · subobject +0x0 · 9 slots

COL `0x143296828` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b4600` | `CGuideConditionCountItem::`<br>`~CGuideConditionCountItem` | - |
| 1 | `0x1413a9670` | `CGuideConditionCountItem::GetTypeName` | yes |
| 2 | `0x1413a96c0` | `CGuideConditionCountItem::vfunc_2` | yes |
| 3 | `0x1413a9770` | `CGuideConditionCountItem::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a9820` | `CGuideConditionCountItem::vfunc_7` | yes |
| 8 | `0x1413a98f0` | `CGuideConditionCountItem::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionCountItem@@6B@`

## CGuideConditionCubeHolderSelectItem

**class** · size 0x28 (pin) · bases `CGuideCondition` (source) · vftable `0x142f070c0` · source `src/ms2/placeholder/cguidecondition.h:831` · status partial

RTTI `CGuideConditionCubeHolderSelectItem` · TD `0x143a89cc0` · 1 RTTI vftables, 9 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413ae790` | `virtual CStringW GetTypeName(`<br>`)` |
| 3 | own | `vfunc_3` | `0x1413ae7e0` | `virtual int vfunc_3()` |

### Vftable `0x142f070c0` · subobject +0x0 · 9 slots

COL `0x143297e20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b4640` | `CGuideConditionCubeHolderSelectItem::`<br>`~CGuideConditionCubeHolderSelectItem` | - |
| 1 | `0x1413ae790` | `CGuideConditionCubeHolderSelectItem::`<br>`GetTypeName` | yes |
| 2 | `0x1413a5670` | `CGuideCondition::vfunc_2` | yes |
| 3 | `0x1413ae7e0` | `CGuideConditionCubeHolderSelectItem::`<br>`vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a5760` | `CGuideCondition::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionCubeHolderSelectItem@@6B@`

## CGuideConditionDead

**class** · size 0x28 (pin) · bases `CGuideCondition` (source) · vftable `0x142f06170` · source `src/ms2/placeholder/cguidecondition.h:245` · status partial

RTTI `CGuideConditionDead` · TD `0x143a89270` · 1 RTTI vftables, 9 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413a8180` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x1413a81d0` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x1413a8210` | `virtual int vfunc_3()` |
| 8 | own | `vfunc_8` | `0x1413a8260` | `virtual int vfunc_8()` |

### Vftable `0x142f06170` · subobject +0x0 · 9 slots

COL `0x143296288` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b4680` | `CGuideConditionDead::~CGuideConditionDead` | - |
| 1 | `0x1413a8180` | `CGuideConditionDead::GetTypeName` | yes |
| 2 | `0x1413a81d0` | `CGuideConditionDead::vfunc_2` | yes |
| 3 | `0x1413a8210` | `CGuideConditionDead::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a5760` | `CGuideCondition::vfunc_7` | yes |
| 8 | `0x1413a8260` | `CGuideConditionDead::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionDead@@6B@`

## CGuideConditionDesignItem

**class** · size 0x30 (pin) · bases `CGuideCondition` (source) · vftable `0x142f063f0` · source `src/ms2/placeholder/cguidecondition.h:420` · status partial

RTTI `CGuideConditionDesignItem` · TD `0x143a89408` · 1 RTTI vftables, 9 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_nItemType` |  |
| - | `int` | `m_pad_2c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413a9020` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x1413a9070` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x1413a90d0` | `virtual int vfunc_3()` |
| 7 | own | `vfunc_7` | `0x1413a9260` | `virtual CStringW vfunc_7()` |
| 8 | own | `vfunc_8` | `0x1413a9310` | `virtual int vfunc_8()` |

### Vftable `0x142f063f0` · subobject +0x0 · 9 slots

COL `0x143296708` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b46c0` | `CGuideConditionDesignItem::`<br>`~CGuideConditionDesignItem` | - |
| 1 | `0x1413a9020` | `CGuideConditionDesignItem::GetTypeName` | yes |
| 2 | `0x1413a9070` | `CGuideConditionDesignItem::vfunc_2` | yes |
| 3 | `0x1413a90d0` | `CGuideConditionDesignItem::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a9260` | `CGuideConditionDesignItem::vfunc_7` | yes |
| 8 | `0x1413a9310` | `CGuideConditionDesignItem::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionDesignItem@@6B@`

## CGuideConditionDialog

**class** · size 0x60 (pin) · bases `CGuideCondition` (source) · vftable `0x142f05cc0` · source `src/ms2/placeholder/cguidecondition.h:270` · status partial

RTTI `CGuideConditionDialog` · TD `0x143a88f60` · 1 RTTI vftables, 9 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_nIsOpen` | "isOpen" (1) |
| +0x2c | `unsigned` | `m_nDialogID` | "dialogID" |
| +0x30 | `CStringA` | `m_strDialog` | "dialogName" |
| +0x38 | `int` | `m_nSubIndex` | "subIndex" (-1) |
| - | `int` | `m_pad_3c` |  |
| +0x40 | `ATL::CAtlArray<`<br>`CString>` | `m_arrControl` | "control": the child names<br>that must be visible |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413a6070` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x1413a6480` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x1413a6140` | `virtual int vfunc_3()` |
| 7 | own | `vfunc_7` | `0x1413a6300` | `virtual CStringW vfunc_7()` |
| 8 | own | `vfunc_8` | `0x1413a6430` | `virtual int vfunc_8()` |

### Vftable `0x142f05cc0` · subobject +0x0 · 9 slots

COL `0x143295a18` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b4700` | `CGuideConditionDialog::`<br>`~CGuideConditionDialog` | - |
| 1 | `0x1413a6070` | `CGuideConditionDialog::GetTypeName` | yes |
| 2 | `0x1413a6480` | `CGuideConditionDialog::vfunc_2` | yes |
| 3 | `0x1413a6140` | `CGuideConditionDialog::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a6300` | `CGuideConditionDialog::vfunc_7` | yes |
| 8 | `0x1413a6430` | `CGuideConditionDialog::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionDialog@@6B@`

## CGuideConditionEnterDungeon

**class** · size 0x28 (pin) · bases `CGuideCondition` (source) · vftable `0x142f072a0` · source `src/ms2/placeholder/cguidecondition.h:1088` · status partial

RTTI `CGuideConditionEnterDungeon` · TD `0x143a89e08` · 1 RTTI vftables, 9 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413af9e0` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x1413afa70` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x1413afab0` | `virtual int vfunc_3()` |
| 8 | own | `vfunc_8` | `0x1413afb10` | `virtual int vfunc_8()` |

### Vftable `0x142f072a0` · subobject +0x0 · 9 slots

COL `0x143298180` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b4740` | `CGuideConditionEnterDungeon::`<br>`~CGuideConditionEnterDungeon` | - |
| 1 | `0x1413af9e0` | `CGuideConditionEnterDungeon::GetTypeName` | yes |
| 2 | `0x1413afa70` | `CGuideConditionEnterDungeon::vfunc_2` | yes |
| 3 | `0x1413afab0` | `CGuideConditionEnterDungeon::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a5760` | `CGuideCondition::vfunc_7` | yes |
| 8 | `0x1413afb10` | `CGuideConditionEnterDungeon::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionEnterDungeon@@6B@`

## CGuideConditionEquipItem

**class** · size 0x48 (pin) · bases `CGuideCondition` (source) · vftable `0x142f06350` · source `src/ms2/placeholder/cguidecondition.h:388` · status partial

RTTI `CGuideConditionEquipItem` · TD `0x143a893a0` · 1 RTTI vftables, 9 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `unsigned` | `m_nSlotType` |  |
| - | `int` | `m_pad_2c` |  |
| +0x30 | `CStringA` | `m_strSlotName` |  |
| +0x38 | `unsigned` | `m_nItemID` |  |
| +0x3c | `unsigned` | `m_nItemRangeBegin` |  |
| +0x40 | `unsigned` | `m_nItemRangeLast` |  |
| - | `int` | `m_pad_44` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413a8960` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x1413a89b0` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x1413a8aa0` | `virtual int vfunc_3()` |
| 7 | own | `vfunc_7` | `0x1413a8da0` | `virtual CStringW vfunc_7()` |

### Vftable `0x142f06350` · subobject +0x0 · 9 slots

COL `0x1432965e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b4780` | `CGuideConditionEquipItem::`<br>`~CGuideConditionEquipItem` | - |
| 1 | `0x1413a8960` | `CGuideConditionEquipItem::GetTypeName` | yes |
| 2 | `0x1413a89b0` | `CGuideConditionEquipItem::vfunc_2` | yes |
| 3 | `0x1413a8aa0` | `CGuideConditionEquipItem::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a8da0` | `CGuideConditionEquipItem::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionEquipItem@@6B@`

## CGuideConditionEquipSkill

**class** · size 0x30 (pin) · bases `CGuideCondition` (source) · vftable `0x142f06210` · source `src/ms2/placeholder/cguidecondition.h:338` · status partial

RTTI `CGuideConditionEquipSkill` · TD `0x143a892d8` · 1 RTTI vftables, 9 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_nIsEquip` |  |
| - | `int` | `m_pad_2c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413a83d0` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x1413a8460` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x1413a84b0` | `virtual int vfunc_3()` |
| 7 | own | `vfunc_7` | `0x1413a8530` | `virtual CStringW vfunc_7()` |

### Vftable `0x142f06210` · subobject +0x0 · 9 slots

COL `0x1432963a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b47c0` | `CGuideConditionEquipSkill::`<br>`~CGuideConditionEquipSkill` | - |
| 1 | `0x1413a83d0` | `CGuideConditionEquipSkill::GetTypeName` | yes |
| 2 | `0x1413a8460` | `CGuideConditionEquipSkill::vfunc_2` | yes |
| 3 | `0x1413a84b0` | `CGuideConditionEquipSkill::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a8530` | `CGuideConditionEquipSkill::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionEquipSkill@@6B@`

## CGuideConditionExistItem

**class** · size 0x38 (pin) · bases `CGuideCondition` (source) · vftable `0x142f06440` · source `src/ms2/placeholder/cguidecondition.h:437` · status partial

RTTI `CGuideConditionExistItem` · TD `0x143a89438` · 1 RTTI vftables, 9 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_nItemId` |  |
| +0x2c | `int` | `m_nItemType` |  |
| +0x30 | `int` | `m_nIconType` |  |
| - | `int` | `m_pad_34` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413a9380` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x1413a93d0` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x1413a9480` | `virtual int vfunc_3()` |
| 7 | own | `vfunc_7` | `0x1413a9540` | `virtual CStringW vfunc_7()` |

### Vftable `0x142f06440` · subobject +0x0 · 9 slots

COL `0x143296798` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b4800` | `CGuideConditionExistItem::`<br>`~CGuideConditionExistItem` | - |
| 1 | `0x1413a9380` | `CGuideConditionExistItem::GetTypeName` | yes |
| 2 | `0x1413a93d0` | `CGuideConditionExistItem::vfunc_2` | yes |
| 3 | `0x1413a9480` | `CGuideConditionExistItem::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a9540` | `CGuideConditionExistItem::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionExistItem@@6B@`

## CGuideConditionExistShortcut

**class** · size 0x30 (pin) · bases `CGuideCondition` (source) · vftable `0x142f06760` · source `src/ms2/placeholder/cguidecondition.h:600` · status partial

RTTI `CGuideConditionExistShortcut` · TD `0x143a89638` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_nSlotIndex` |  |
| +0x2c | `int` | `m_nSkillId` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413aace0` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x1413aad30` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x1413aadb0` | `virtual int vfunc_3()` |
| 7 | own | `vfunc_7` | `0x1413aae10` | `virtual CStringW vfunc_7()` |

### Vftable `0x142f06760` · subobject +0x0 · 9 slots

COL `0x143296d40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b4840` | `CGuideConditionExistShortcut::`<br>`~CGuideConditionExistShortcut` | - |
| 1 | `0x1413aace0` | `CGuideConditionExistShortcut::GetTypeName` | yes |
| 2 | `0x1413aad30` | `CGuideConditionExistShortcut::vfunc_2` | yes |
| 3 | `0x1413aadb0` | `CGuideConditionExistShortcut::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413aae10` | `CGuideConditionExistShortcut::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionExistShortcut@@6B@`

## CGuideConditionFalse

**class** · size 0x28 (pin) · bases `CGuideCondition` (source) · vftable `0x142f05bd0` · source `src/ms2/placeholder/cguidecondition.h:842` · status partial

RTTI `CGuideConditionFalse` · TD `0x143a88ed0` · 1 RTTI vftables, 9 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413a5940` | `virtual CStringW GetTypeName(`<br>`)` |
| 3 | own | `vfunc_3` | `0x1413a5990` | `virtual int vfunc_3()` |

### Vftable `0x142f05bd0` · subobject +0x0 · 9 slots

COL `0x143295868` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b4880` | `CGuideConditionFalse::~CGuideConditionFalse` | - |
| 1 | `0x1413a5940` | `CGuideConditionFalse::GetTypeName` | yes |
| 2 | `0x1413a5670` | `CGuideCondition::vfunc_2` | yes |
| 3 | `0x1413a5990` | `CGuideConditionFalse::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a5760` | `CGuideCondition::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionFalse@@6B@`

## CGuideConditionFieldId

**class** · size 0x30 (pin) · bases `CGuideCondition` (source) · vftable `0x142f06530` · source `src/ms2/placeholder/cguidecondition.h:56` · status partial

RTTI `CGuideConditionFieldId` · TD `0x143a894d8` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_nRangeBeg` |  |
| +0x2c | `int` | `m_nRangeEnd` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413a9c20` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x1413a9c70` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x1413a9d40` | `virtual int vfunc_3()` |
| 7 | own | `vfunc_7` | `0x1413a9df0` | `virtual CStringW vfunc_7()` |
| 8 | own | `vfunc_8` | `0x1413a9ec0` | `virtual int vfunc_8()` |

### Vftable `0x142f06530` · subobject +0x0 · 9 slots

COL `0x143296950` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b48c0` | `CGuideConditionFieldId::`<br>`~CGuideConditionFieldId` | - |
| 1 | `0x1413a9c20` | `CGuideConditionFieldId::GetTypeName` | yes |
| 2 | `0x1413a9c70` | `CGuideConditionFieldId::vfunc_2` | yes |
| 3 | `0x1413a9d40` | `CGuideConditionFieldId::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a9df0` | `CGuideConditionFieldId::vfunc_7` | yes |
| 8 | `0x1413a9ec0` | `CGuideConditionFieldId::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionFieldId@@6B@`

## CGuideConditionGameScene

**class** · size 0x28 (pin) · bases `CGuideCondition` (source) · vftable `0x142f05fe0` · source `src/ms2/placeholder/cguidecondition.h:182` · status partial

RTTI `CGuideConditionGameScene` · TD `0x143a89168` · 1 RTTI vftables, 9 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413a7b30` | `virtual CStringW GetTypeName(`<br>`)` |
| 3 | own | `vfunc_3` | `0x1413a7b80` | `virtual int vfunc_3()` |

### Vftable `0x142f05fe0` · subobject +0x0 · 9 slots

COL `0x143295fb8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b4900` | `CGuideConditionGameScene::`<br>`~CGuideConditionGameScene` | - |
| 1 | `0x1413a7b30` | `CGuideConditionGameScene::GetTypeName` | yes |
| 2 | `0x1413a5670` | `CGuideCondition::vfunc_2` | yes |
| 3 | `0x1413a7b80` | `CGuideConditionGameScene::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a5760` | `CGuideCondition::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionGameScene@@6B@`

## CGuideConditionGuideClear

**class** · size 0x30 (pin) · bases `CGuideCondition` (source) · vftable `0x142f06710` · source `src/ms2/placeholder/cguidecondition.h:584` · status partial

RTTI `CGuideConditionGuideClear` · TD `0x143a89608` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_nGuideId` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413aaab0` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x1413aab00` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x1413aab60` | `virtual int vfunc_3()` |
| 7 | own | `vfunc_7` | `0x1413aaba0` | `virtual CStringW vfunc_7()` |
| 8 | own | `vfunc_8` | `0x1413aac50` | `virtual int vfunc_8()` |

### Vftable `0x142f06710` · subobject +0x0 · 9 slots

COL `0x143296cb0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b4940` | `CGuideConditionGuideClear::`<br>`~CGuideConditionGuideClear` | - |
| 1 | `0x1413aaab0` | `CGuideConditionGuideClear::GetTypeName` | yes |
| 2 | `0x1413aab00` | `CGuideConditionGuideClear::vfunc_2` | yes |
| 3 | `0x1413aab60` | `CGuideConditionGuideClear::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413aaba0` | `CGuideConditionGuideClear::vfunc_7` | yes |
| 8 | `0x1413aac50` | `CGuideConditionGuideClear::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionGuideClear@@6B@`

## CGuideConditionGuideOpen

**class** · size 0x30 (pin) · bases `CGuideCondition` (source) · vftable `0x142f066c0` · source `src/ms2/placeholder/cguidecondition.h:568` · status partial

RTTI `CGuideConditionGuideOpen` · TD `0x143a895d8` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_nGuideId` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413aa840` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x1413aa890` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x1413aa8f0` | `virtual int vfunc_3()` |
| 7 | own | `vfunc_7` | `0x1413aa990` | `virtual CStringW vfunc_7()` |
| 8 | own | `vfunc_8` | `0x1413aaa40` | `virtual int vfunc_8()` |

### Vftable `0x142f066c0` · subobject +0x0 · 9 slots

COL `0x143296c20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b4980` | `CGuideConditionGuideOpen::`<br>`~CGuideConditionGuideOpen` | - |
| 1 | `0x1413aa840` | `CGuideConditionGuideOpen::GetTypeName` | yes |
| 2 | `0x1413aa890` | `CGuideConditionGuideOpen::vfunc_2` | yes |
| 3 | `0x1413aa8f0` | `CGuideConditionGuideOpen::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413aa990` | `CGuideConditionGuideOpen::vfunc_7` | yes |
| 8 | `0x1413aaa40` | `CGuideConditionGuideOpen::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionGuideOpen@@6B@`

## CGuideConditionGuildPvpPeriod

**class** · size 0x28 (pin) · bases `CGuideCondition` (source) · vftable `0x142f06c10` · source `src/ms2/placeholder/cguidecondition.h:853` · status partial

RTTI `CGuideConditionGuildPvpPeriod` · TD `0x143a89968` · 1 RTTI vftables, 9 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413ad410` | `virtual CStringW GetTypeName(`<br>`)` |
| 3 | own | `vfunc_3` | `0x1413ad460` | `virtual int vfunc_3()` |

### Vftable `0x142f06c10` · subobject +0x0 · 9 slots

COL `0x1432975b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b49c0` | `CGuideConditionGuildPvpPeriod::`<br>`~CGuideConditionGuildPvpPeriod` | - |
| 1 | `0x1413ad410` | `CGuideConditionGuildPvpPeriod::GetTypeName` | yes |
| 2 | `0x1413a5670` | `CGuideCondition::vfunc_2` | yes |
| 3 | `0x1413ad460` | `CGuideConditionGuildPvpPeriod::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a5760` | `CGuideCondition::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionGuildPvpPeriod@@6B@`

## CGuideConditionHasManufacture

**class** · size 0x28 (pin) · bases `CGuideCondition` (source) · vftable `0x142f06b70` · source `src/ms2/placeholder/cguidecondition.h:788` · status partial

RTTI `CGuideConditionHasManufacture` · TD `0x143a89900` · 1 RTTI vftables, 9 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413acdc0` | `virtual CStringW GetTypeName(`<br>`)` |
| 3 | own | `vfunc_3` | `0x1413ace10` | `virtual int vfunc_3()` |

### Vftable `0x142f06b70` · subobject +0x0 · 9 slots

COL `0x143297490` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b4a00` | `CGuideConditionHasManufacture::`<br>`~CGuideConditionHasManufacture` | - |
| 1 | `0x1413acdc0` | `CGuideConditionHasManufacture::GetTypeName` | yes |
| 2 | `0x1413a5670` | `CGuideCondition::vfunc_2` | yes |
| 3 | `0x1413ace10` | `CGuideConditionHasManufacture::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a5760` | `CGuideCondition::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionHasManufacture@@6B@`

## CGuideConditionHasMoney

**class** · size 0x30 (pin) · bases `CGuideCondition` (source) · vftable `0x142f06bc0` · source `src/ms2/placeholder/cguidecondition.h:800` · status partial

RTTI `CGuideConditionHasMoney` · TD `0x143a89938` · 1 RTTI vftables, 9 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_nMoneyType` |  |
| - | `int` | `m_pad_2c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413acea0` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x1413acef0` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x1413ad020` | `virtual int vfunc_3()` |
| 7 | own | `vfunc_7` | `0x1413ad250` | `virtual CStringW vfunc_7()` |

### Vftable `0x142f06bc0` · subobject +0x0 · 9 slots

COL `0x143297520` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b4a40` | `CGuideConditionHasMoney::`<br>`~CGuideConditionHasMoney` | - |
| 1 | `0x1413acea0` | `CGuideConditionHasMoney::GetTypeName` | yes |
| 2 | `0x1413acef0` | `CGuideConditionHasMoney::vfunc_2` | yes |
| 3 | `0x1413ad020` | `CGuideConditionHasMoney::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413ad250` | `CGuideConditionHasMoney::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionHasMoney@@6B@`

## CGuideConditionHasStatPoint

**class** · size 0x28 (pin) · bases `CGuideCondition` (source) · vftable `0x142f07110` · source `src/ms2/placeholder/cguidecondition.h:864` · status partial

RTTI `CGuideConditionHasStatPoint` · TD `0x143a89d00` · 1 RTTI vftables, 9 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413ae8a0` | `virtual CStringW GetTypeName(`<br>`)` |
| 3 | own | `vfunc_3` | `0x1413ae8f0` | `virtual int vfunc_3()` |

### Vftable `0x142f07110` · subobject +0x0 · 9 slots

COL `0x143297eb0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b4a80` | `CGuideConditionHasStatPoint::`<br>`~CGuideConditionHasStatPoint` | - |
| 1 | `0x1413ae8a0` | `CGuideConditionHasStatPoint::GetTypeName` | yes |
| 2 | `0x1413a5670` | `CGuideCondition::vfunc_2` | yes |
| 3 | `0x1413ae8f0` | `CGuideConditionHasStatPoint::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a5760` | `CGuideCondition::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionHasStatPoint@@6B@`

## CGuideConditionHomeMode

**class** · size 0x30 (pin) · bases `CGuideCondition` (source) · vftable `0x142f07250` · source `src/ms2/placeholder/cguidecondition.h:1073` · status partial

RTTI `CGuideConditionHomeMode` · TD `0x143a89dd8` · 1 RTTI vftables, 9 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_nMode` |  |
| - | `int` | `m_pad_2c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413af7a0` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x1413af880` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x1413af830` | `virtual int vfunc_3()` |
| 7 | own | `vfunc_7` | `0x1413af8d0` | `virtual CStringW vfunc_7()` |

### Vftable `0x142f07250` · subobject +0x0 · 9 slots

COL `0x1432980f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b4ac0` | `CGuideConditionHomeMode::`<br>`~CGuideConditionHomeMode` | - |
| 1 | `0x1413af7a0` | `CGuideConditionHomeMode::GetTypeName` | yes |
| 2 | `0x1413af880` | `CGuideConditionHomeMode::vfunc_2` | yes |
| 3 | `0x1413af830` | `CGuideConditionHomeMode::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413af8d0` | `CGuideConditionHomeMode::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionHomeMode@@6B@`

## CGuideConditionInput

**class** · size 0x30 (pin) · bases `CGuideCondition` (source) · vftable `0x142f05d10` · source `src/ms2/placeholder/cguidecondition.h:106` · status partial

RTTI `CGuideConditionInput` · TD `0x143a88f90` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `unsigned` | `m_nTick` |  |
| +0x2c | `int` | `m_nDeadline` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413a65e0` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x1413a6670` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x1413a66c0` | `virtual int vfunc_3()` |
| 4 | own | `vfunc_4` | `0x1413a67d0` | `virtual void vfunc_4()` |
| 7 | own | `vfunc_7` | `0x1413a6800` | `virtual CStringW vfunc_7()` |

### Vftable `0x142f05d10` · subobject +0x0 · 9 slots

COL `0x143295aa8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b4b00` | `CGuideConditionInput::~CGuideConditionInput` | - |
| 1 | `0x1413a65e0` | `CGuideConditionInput::GetTypeName` | yes |
| 2 | `0x1413a6670` | `CGuideConditionInput::vfunc_2` | yes |
| 3 | `0x1413a66c0` | `CGuideConditionInput::vfunc_3` | yes |
| 4 | `0x1413a67d0` | `CGuideConditionInput::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a6800` | `CGuideConditionInput::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionInput@@6B@`

## CGuideConditionInteractable

**class** · size 0x28 (pin) · bases `CGuideCondition` (source) · vftable `0x142f05ef0` · source `src/ms2/placeholder/cguidecondition.h:327` · status partial

RTTI `CGuideConditionInteractable` · TD `0x143a890c8` · 1 RTTI vftables, 9 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413a7520` | `virtual CStringW GetTypeName(`<br>`)` |
| 3 | own | `vfunc_3` | `0x1413a7570` | `virtual int vfunc_3()` |

### Vftable `0x142f05ef0` · subobject +0x0 · 9 slots

COL `0x143295e08` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b4b80` | `CGuideConditionInteractable::`<br>`~CGuideConditionInteractable` | - |
| 1 | `0x1413a7520` | `CGuideConditionInteractable::GetTypeName` | yes |
| 2 | `0x1413a5670` | `CGuideCondition::vfunc_2` | yes |
| 3 | `0x1413a7570` | `CGuideConditionInteractable::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a5760` | `CGuideCondition::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionInteractable@@6B@`

## CGuideConditionInteractObject

**class** · size 0x38 (pin) · bases `CGuideCondition` (source) · vftable `0x142f069e0` · source `src/ms2/placeholder/cguidecondition.h:710` · status partial

RTTI `CGuideConditionInteractObject` · TD `0x143a897f8` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_nInteractId` |  |
| +0x2c | `float` | `m_fDistance` |  |
| +0x30 | `int` | `m_nState` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413abdf0` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x1413abe40` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x1413abec0` | `virtual int vfunc_3()` |
| 7 | own | `vfunc_7` | `0x1413ac050` | `virtual CStringW vfunc_7()` |

### Vftable `0x142f069e0` · subobject +0x0 · 9 slots

COL `0x1432971c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b4b40` | `CGuideConditionInteractObject::`<br>`~CGuideConditionInteractObject` | - |
| 1 | `0x1413abdf0` | `CGuideConditionInteractObject::GetTypeName` | yes |
| 2 | `0x1413abe40` | `CGuideConditionInteractObject::vfunc_2` | yes |
| 3 | `0x1413abec0` | `CGuideConditionInteractObject::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413ac050` | `CGuideConditionInteractObject::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionInteractObject@@6B@`

## CGuideConditionInventoryTab

**class** · size 0x28 (pin) · bases `CGuideCondition` (source) · vftable `0x142f05f90` · source `src/ms2/placeholder/cguidecondition.h:171` · status partial

RTTI `CGuideConditionInventoryTab` · TD `0x143a89130` · 1 RTTI vftables, 9 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413a7a00` | `virtual CStringW GetTypeName(`<br>`)` |
| 3 | own | `vfunc_3` | `0x1413a7a50` | `virtual int vfunc_3()` |

### Vftable `0x142f05f90` · subobject +0x0 · 9 slots

COL `0x143295f28` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b4bc0` | `CGuideConditionInventoryTab::`<br>`~CGuideConditionInventoryTab` | - |
| 1 | `0x1413a7a00` | `CGuideConditionInventoryTab::GetTypeName` | yes |
| 2 | `0x1413a5670` | `CGuideCondition::vfunc_2` | yes |
| 3 | `0x1413a7a50` | `CGuideConditionInventoryTab::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a5760` | `CGuideCondition::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionInventoryTab@@6B@`

## CGuideConditionIsMyHome

**class** · size 0x28 (pin) · bases `CGuideCondition` (source) · vftable `0x142f062b0` · source `src/ms2/placeholder/cguidecondition.h:365` · status partial

RTTI `CGuideConditionIsMyHome` · TD `0x143a89340` · 1 RTTI vftables, 9 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413a8750` | `virtual CStringW GetTypeName(`<br>`)` |
| 3 | own | `vfunc_3` | `0x1413a87a0` | `virtual int vfunc_3()` |

### Vftable `0x142f062b0` · subobject +0x0 · 9 slots

COL `0x1432964c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b4c00` | `CGuideConditionIsMyHome::`<br>`~CGuideConditionIsMyHome` | - |
| 1 | `0x1413a8750` | `CGuideConditionIsMyHome::GetTypeName` | yes |
| 2 | `0x1413a5670` | `CGuideCondition::vfunc_2` | yes |
| 3 | `0x1413a87a0` | `CGuideConditionIsMyHome::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a5760` | `CGuideCondition::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionIsMyHome@@6B@`

## CGuideConditionJobCode

**class** · size 0x28 (pin) · bases `CGuideCondition` (source) · vftable `0x142f06d00` · source `src/ms2/placeholder/cguidecondition.h:875` · status partial

RTTI `CGuideConditionJobCode` · TD `0x143a89a20` · 1 RTTI vftables, 9 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413ad840` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x1413ad890` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x1413ad8d0` | `virtual int vfunc_3()` |
| 8 | own | `vfunc_8` | `0x1413ad940` | `virtual int vfunc_8()` |

### Vftable `0x142f06d00` · subobject +0x0 · 9 slots

COL `0x143297760` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b4c40` | `CGuideConditionJobCode::`<br>`~CGuideConditionJobCode` | - |
| 1 | `0x1413ad840` | `CGuideConditionJobCode::GetTypeName` | yes |
| 2 | `0x1413ad890` | `CGuideConditionJobCode::vfunc_2` | yes |
| 3 | `0x1413ad8d0` | `CGuideConditionJobCode::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a5760` | `CGuideCondition::vfunc_7` | yes |
| 8 | `0x1413ad940` | `CGuideConditionJobCode::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionJobCode@@6B@`

## CGuideConditionJoinGuild

**class** · size 0x28 (pin) · bases `CGuideCondition` (source) · vftable `0x142f06e40` · source `src/ms2/placeholder/cguidecondition.h:888` · status partial

RTTI `CGuideConditionJoinGuild` · TD `0x143a89ae8` · 1 RTTI vftables, 9 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413addd0` | `virtual CStringW GetTypeName(`<br>`)` |
| 3 | own | `vfunc_3` | `0x1413ade20` | `virtual int vfunc_3()` |

### Vftable `0x142f06e40` · subobject +0x0 · 9 slots

COL `0x1432979a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b4c80` | `CGuideConditionJoinGuild::`<br>`~CGuideConditionJoinGuild` | - |
| 1 | `0x1413addd0` | `CGuideConditionJoinGuild::GetTypeName` | yes |
| 2 | `0x1413a5670` | `CGuideCondition::vfunc_2` | yes |
| 3 | `0x1413ade20` | `CGuideConditionJoinGuild::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a5760` | `CGuideCondition::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionJoinGuild@@6B@`

## CGuideConditionLastClosedTextTip

**class** · size 0x30 (pin) · bases `CGuideCondition` (source) · vftable `0x142f06a30` · source `src/ms2/placeholder/cguidecondition.h:727` · status partial

RTTI `CGuideConditionLastClosedTextTip` · TD `0x143a89830` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_nEntityId` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413ac180` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x1413ac1d0` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x1413ac290` | `virtual int vfunc_3()` |
| 7 | own | `vfunc_7` | `0x1413ac2f0` | `virtual CStringW vfunc_7()` |

### Vftable `0x142f06a30` · subobject +0x0 · 9 slots

COL `0x143297250` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b4cc0` | `CGuideConditionLastClosedTextTip::`<br>`~CGuideConditionLastClosedTextTip` | - |
| 1 | `0x1413ac180` | `CGuideConditionLastClosedTextTip::`<br>`GetTypeName` | yes |
| 2 | `0x1413ac1d0` | `CGuideConditionLastClosedTextTip::vfunc_2` | yes |
| 3 | `0x1413ac290` | `CGuideConditionLastClosedTextTip::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413ac2f0` | `CGuideConditionLastClosedTextTip::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionLastClosedTextTip@@6B@`

## CGuideConditionMasteryMainTabIndex

**class** · size 0x28 (pin) · bases `CGuideCondition` (source) · vftable `0x142f06f30` · source `src/ms2/placeholder/cguidecondition.h:899` · status partial

RTTI `CGuideConditionMasteryMainTabIndex` · TD `0x143a89b80` · 1 RTTI vftables, 9 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413ae230` | `virtual CStringW GetTypeName(`<br>`)` |
| 3 | own | `vfunc_3` | `0x1413ae280` | `virtual int vfunc_3()` |

### Vftable `0x142f06f30` · subobject +0x0 · 9 slots

COL `0x143297b50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b4d00` | `CGuideConditionMasteryMainTabIndex::`<br>`~CGuideConditionMasteryMainTabIndex` | - |
| 1 | `0x1413ae230` | `CGuideConditionMasteryMainTabIndex::`<br>`GetTypeName` | yes |
| 2 | `0x1413a5670` | `CGuideCondition::vfunc_2` | yes |
| 3 | `0x1413ae280` | `CGuideConditionMasteryMainTabIndex::`<br>`vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a5760` | `CGuideCondition::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionMasteryMainTabIndex@@6B@`

## CGuideConditionMasterySubTabIndex

**class** · size 0x28 (pin) · bases `CGuideCondition` (source) · vftable `0x142f06f80` · source `src/ms2/placeholder/cguidecondition.h:910` · status partial

RTTI `CGuideConditionMasterySubTabIndex` · TD `0x143a89bc0` · 1 RTTI vftables, 9 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413ae340` | `virtual CStringW GetTypeName(`<br>`)` |
| 3 | own | `vfunc_3` | `0x1413ae390` | `virtual int vfunc_3()` |

### Vftable `0x142f06f80` · subobject +0x0 · 9 slots

COL `0x143297be0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b4d40` | `CGuideConditionMasterySubTabIndex::`<br>`~CGuideConditionMasterySubTabIndex` | - |
| 1 | `0x1413ae340` | `CGuideConditionMasterySubTabIndex::`<br>`GetTypeName` | yes |
| 2 | `0x1413a5670` | `CGuideCondition::vfunc_2` | yes |
| 3 | `0x1413ae390` | `CGuideConditionMasterySubTabIndex::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a5760` | `CGuideCondition::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionMasterySubTabIndex@@6B@`

## CGuideConditionMentoringPage

**class** · size 0x30 (pin) · bases `CGuideCondition` (source) · vftable `0x142f07160` · source `src/ms2/placeholder/cguidecondition.h:921` · status partial

RTTI `CGuideConditionMentoringPage` · TD `0x143a89d38` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `CStringA` | `m_strPageName` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413ae9f0` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x1413aea40` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x1413aea80` | `virtual int vfunc_3()` |
| 7 | own | `vfunc_7` | `0x1413aebb0` | `virtual CStringW vfunc_7()` |

### Vftable `0x142f07160` · subobject +0x0 · 9 slots

COL `0x143297f40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b4d80` | `CGuideConditionMentoringPage::`<br>`~CGuideConditionMentoringPage` | - |
| 1 | `0x1413ae9f0` | `CGuideConditionMentoringPage::GetTypeName` | yes |
| 2 | `0x1413aea40` | `CGuideConditionMentoringPage::vfunc_2` | yes |
| 3 | `0x1413aea80` | `CGuideConditionMentoringPage::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413aebb0` | `CGuideConditionMentoringPage::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionMentoringPage@@6B@`

## CGuideConditionMenuExpand

**class** · size 0x30 (pin) · bases `CGuideCondition` (source) · vftable `0x142f06e90` · source `src/ms2/placeholder/cguidecondition.h:935` · status partial

RTTI `CGuideConditionMenuExpand` · TD `0x143a89b18` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `CStringA` | `m_strMenuName` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413adeb0` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x1413adf00` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x1413adf50` | `virtual int vfunc_3()` |
| 7 | own | `vfunc_7` | `0x1413adfd0` | `virtual CStringW vfunc_7()` |

### Vftable `0x142f06e90` · subobject +0x0 · 9 slots

COL `0x143297a30` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b4dc0` | `CGuideConditionMenuExpand::`<br>`~CGuideConditionMenuExpand` | - |
| 1 | `0x1413adeb0` | `CGuideConditionMenuExpand::GetTypeName` | yes |
| 2 | `0x1413adf00` | `CGuideConditionMenuExpand::vfunc_2` | yes |
| 3 | `0x1413adf50` | `CGuideConditionMenuExpand::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413adfd0` | `CGuideConditionMenuExpand::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionMenuExpand@@6B@`

## CGuideConditionMoney

**class** · size 0x28 (pin) · bases `CGuideCondition` (source) · vftable `0x142f068a0` · source `src/ms2/placeholder/cguidecondition.h:651` · status partial

RTTI `CGuideConditionMoney` · TD `0x143a89718` · 1 RTTI vftables, 9 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413ab2b0` | `virtual CStringW GetTypeName(`<br>`)` |
| 3 | own | `vfunc_3` | `0x1413ab300` | `virtual int vfunc_3()` |

### Vftable `0x142f068a0` · subobject +0x0 · 9 slots

COL `0x143296f80` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b4e00` | `CGuideConditionMoney::~CGuideConditionMoney` | - |
| 1 | `0x1413ab2b0` | `CGuideConditionMoney::GetTypeName` | yes |
| 2 | `0x1413a5670` | `CGuideCondition::vfunc_2` | yes |
| 3 | `0x1413ab300` | `CGuideConditionMoney::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a5760` | `CGuideCondition::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionMoney@@6B@`

## CGuideConditionMovement

**class** · size 0x38 (pin) · bases `CGuideCondition` (source) · vftable `0x142f05f40` · source `src/ms2/placeholder/cguidecondition.h:156` · status partial

RTTI `CGuideConditionMovement` · TD `0x143a89100` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `Vector3` | `m_vLastPos` | the player position at the previous check |
| +0x34 | `float` | `m_fMoved` | the distance walked so far |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413a7750` | `virtual CStringW GetTypeName(`<br>`)` |
| 3 | own | `vfunc_3` | `0x1413a7820` | `virtual int vfunc_3()` |
| 4 | own | `vfunc_4` | `0x1413a7950` | `virtual void vfunc_4()` |

### Vftable `0x142f05f40` · subobject +0x0 · 9 slots

COL `0x143295e98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b4e40` | `CGuideConditionMovement::`<br>`~CGuideConditionMovement` | - |
| 1 | `0x1413a7750` | `CGuideConditionMovement::GetTypeName` | yes |
| 2 | `0x1413a5670` | `CGuideCondition::vfunc_2` | yes |
| 3 | `0x1413a7820` | `CGuideConditionMovement::vfunc_3` | yes |
| 4 | `0x1413a7950` | `CGuideConditionMovement::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a5760` | `CGuideCondition::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionMovement@@6B@`

## CGuideConditionMyPlayerLevel

**class** · size 0x28 (pin) · bases `CGuideCondition` (source) · vftable `0x142f06850` · source `src/ms2/placeholder/cguidecondition.h:638` · status partial

RTTI `CGuideConditionMyPlayerLevel` · TD `0x143a896e0` · 1 RTTI vftables, 9 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413ab140` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x1413ab190` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x1413ab1d0` | `virtual int vfunc_3()` |
| 8 | own | `vfunc_8` | `0x1413ab240` | `virtual int vfunc_8()` |

### Vftable `0x142f06850` · subobject +0x0 · 9 slots

COL `0x143296ef0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b4e80` | `CGuideConditionMyPlayerLevel::`<br>`~CGuideConditionMyPlayerLevel` | - |
| 1 | `0x1413ab140` | `CGuideConditionMyPlayerLevel::GetTypeName` | yes |
| 2 | `0x1413ab190` | `CGuideConditionMyPlayerLevel::vfunc_2` | yes |
| 3 | `0x1413ab1d0` | `CGuideConditionMyPlayerLevel::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a5760` | `CGuideCondition::vfunc_7` | yes |
| 8 | `0x1413ab240` | `CGuideConditionMyPlayerLevel::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionMyPlayerLevel@@6B@`

## CGuideConditionNext

**class** · size 0x30 (pin) · bases `CGuideCondition` (source) · vftable `0x142f06030` · source `src/ms2/placeholder/cguidecondition.h:193` · status partial

RTTI `CGuideConditionNext` · TD `0x143a89198` · 1 RTTI vftables, 9 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `unsigned` | `m_nStart` | the clock at the first check (0 = not started) |
| - | `int` | `m_pad_2c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413a7c20` | `virtual CStringW GetTypeName(`<br>`)` |
| 3 | own | `vfunc_3` | `0x1413a7cb0` | `virtual int vfunc_3()` |
| 4 | own | `vfunc_4` | `0x1413a7d40` | `virtual void vfunc_4()` |

### Vftable `0x142f06030` · subobject +0x0 · 9 slots

COL `0x143296048` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b4ec0` | `CGuideConditionNext::~CGuideConditionNext` | - |
| 1 | `0x1413a7c20` | `CGuideConditionNext::GetTypeName` | yes |
| 2 | `0x1413a5670` | `CGuideCondition::vfunc_2` | yes |
| 3 | `0x1413a7cb0` | `CGuideConditionNext::vfunc_3` | yes |
| 4 | `0x1413a7d40` | `CGuideConditionNext::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a5760` | `CGuideCondition::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionNext@@6B@`

## CGuideConditionPlaceUgcCube

**class** · size 0x40 (pin) · bases `CGuideCondition` (source) · vftable `0x142f068f0` · source `src/ms2/placeholder/cguidecondition.h:662` · status partial

RTTI `CGuideConditionPlaceUgcCube` · TD `0x143a89748` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_nItemId` |  |
| +0x2c | `Unk_GcOptInt` | `m_min` |  |
| +0x34 | `Unk_GcOptInt` | `m_max` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413ab3b0` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x1413ab400` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x1413ab490` | `virtual int vfunc_3()` |
| 7 | own | `vfunc_7` | `0x1413ab5b0` | `virtual CStringW vfunc_7()` |

### Vftable `0x142f068f0` · subobject +0x0 · 9 slots

COL `0x143297010` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b4f00` | `CGuideConditionPlaceUgcCube::`<br>`~CGuideConditionPlaceUgcCube` | - |
| 1 | `0x1413ab3b0` | `CGuideConditionPlaceUgcCube::GetTypeName` | yes |
| 2 | `0x1413ab400` | `CGuideConditionPlaceUgcCube::vfunc_2` | yes |
| 3 | `0x1413ab490` | `CGuideConditionPlaceUgcCube::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413ab5b0` | `CGuideConditionPlaceUgcCube::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionPlaceUgcCube@@6B@`

## CGuideConditionPlaceUgcCubeByIconType

**class** · size 0x30 (pin) · bases `CGuideCondition` (source) · vftable `0x142f06990` · source `src/ms2/placeholder/cguidecondition.h:695` · status partial

RTTI `CGuideConditionPlaceUgcCubeByIconType` · TD `0x143a897b8` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_nIconType` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413abbe0` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x1413abc30` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x1413abc90` | `virtual int vfunc_3()` |
| 7 | own | `vfunc_7` | `0x1413abce0` | `virtual CStringW vfunc_7()` |

### Vftable `0x142f06990` · subobject +0x0 · 9 slots

COL `0x143297130` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b4f40` | `CGuideConditionPlaceUgcCubeByIconType::`<br>`~CGuideConditionPlaceUgcCubeByIconType` | - |
| 1 | `0x1413abbe0` | `CGuideConditionPlaceUgcCubeByIconType::`<br>`GetTypeName` | yes |
| 2 | `0x1413abc30` | `CGuideConditionPlaceUgcCubeByIconType::`<br>`vfunc_2` | yes |
| 3 | `0x1413abc90` | `CGuideConditionPlaceUgcCubeByIconType::`<br>`vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413abce0` | `CGuideConditionPlaceUgcCubeByIconType::`<br>`vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionPlaceUgcCubeByIconType@@6B@`

## CGuideConditionPlaceUgcCubeItem

**class** · size 0x40 (pin) · bases `CGuideCondition` (source) · vftable `0x142f06940` · source `src/ms2/placeholder/cguidecondition.h:679` · status partial

RTTI `CGuideConditionPlaceUgcCubeItem` · TD `0x143a89780` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `Unk_GcOptVec3` | `m_pos` |  |
| +0x38 | `Unk_GcOptBool` | `m_attachable` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413ab7b0` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x1413ab800` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x1413ab870` | `virtual int vfunc_3()` |
| 7 | own | `vfunc_7` | `0x1413ab9e0` | `virtual CStringW vfunc_7()` |

### Vftable `0x142f06940` · subobject +0x0 · 9 slots

COL `0x1432970a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b4f80` | `CGuideConditionPlaceUgcCubeItem::`<br>`~CGuideConditionPlaceUgcCubeItem` | - |
| 1 | `0x1413ab7b0` | `CGuideConditionPlaceUgcCubeItem::`<br>`GetTypeName` | yes |
| 2 | `0x1413ab800` | `CGuideConditionPlaceUgcCubeItem::vfunc_2` | yes |
| 3 | `0x1413ab870` | `CGuideConditionPlaceUgcCubeItem::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413ab9e0` | `CGuideConditionPlaceUgcCubeItem::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionPlaceUgcCubeItem@@6B@`

## CGuideConditionPlayingInstrument

**class** · size 0x28 (pin) · bases `CGuideCondition` (source) · vftable `0x142f07070` · source `src/ms2/placeholder/cguidecondition.h:949` · status partial

RTTI `CGuideConditionPlayingInstrument` · TD `0x143a89c88` · 1 RTTI vftables, 9 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413ae660` | `virtual CStringW GetTypeName(`<br>`)` |
| 3 | own | `vfunc_3` | `0x1413ae6b0` | `virtual int vfunc_3()` |

### Vftable `0x142f07070` · subobject +0x0 · 9 slots

COL `0x143297d90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b5040` | `CGuideConditionPlayingInstrument::`<br>`~CGuideConditionPlayingInstrument` | - |
| 1 | `0x1413ae660` | `CGuideConditionPlayingInstrument::`<br>`GetTypeName` | yes |
| 2 | `0x1413a5670` | `CGuideCondition::vfunc_2` | yes |
| 3 | `0x1413ae6b0` | `CGuideConditionPlayingInstrument::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a5760` | `CGuideCondition::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionPlayingInstrument@@6B@`

## CGuideConditionPlayInstrumentHasSelectItem

**class** · size 0x28 (pin) · bases `CGuideCondition` (source) · vftable `0x142f07020` · source `src/ms2/placeholder/cguidecondition.h:960` · status partial

RTTI `CGuideConditionPlayInstrumentHasSelectItem` · TD `0x143a89c40` · 1 RTTI vftables, 9 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413ae560` | `virtual CStringW GetTypeName(`<br>`)` |
| 3 | own | `vfunc_3` | `0x1413ae5b0` | `virtual int vfunc_3()` |

### Vftable `0x142f07020` · subobject +0x0 · 9 slots

COL `0x143297d00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b4fc0` | `CGuideConditionPlayInstrumentHasSelectItem::`<br>`~CGuideConditionPlayInstrumentHasSelectItem` | - |
| 1 | `0x1413ae560` | `CGuideConditionPlayInstrumentHasSelectItem::`<br>`GetTypeName` | yes |
| 2 | `0x1413a5670` | `CGuideCondition::vfunc_2` | yes |
| 3 | `0x1413ae5b0` | `CGuideConditionPlayInstrumentHasSelectItem::`<br>`vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a5760` | `CGuideCondition::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionPlayInstrumentHasSelectItem@@6B@`

## CGuideConditionPlayInstrumentTabIndex

**class** · size 0x28 (pin) · bases `CGuideCondition` (source) · vftable `0x142f06fd0` · source `src/ms2/placeholder/cguidecondition.h:971` · status partial

RTTI `CGuideConditionPlayInstrumentTabIndex` · TD `0x143a89bf8` · 1 RTTI vftables, 9 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413ae450` | `virtual CStringW GetTypeName(`<br>`)` |
| 3 | own | `vfunc_3` | `0x1413ae4a0` | `virtual int vfunc_3()` |

### Vftable `0x142f06fd0` · subobject +0x0 · 9 slots

COL `0x143297c70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b5000` | `CGuideConditionPlayInstrumentTabIndex::`<br>`~CGuideConditionPlayInstrumentTabIndex` | - |
| 1 | `0x1413ae450` | `CGuideConditionPlayInstrumentTabIndex::`<br>`GetTypeName` | yes |
| 2 | `0x1413a5670` | `CGuideCondition::vfunc_2` | yes |
| 3 | `0x1413ae4a0` | `CGuideConditionPlayInstrumentTabIndex::`<br>`vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a5760` | `CGuideCondition::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionPlayInstrumentTabIndex@@6B@`

## CGuideConditionPortalEnable

**class** · size 0x28 (pin) · bases `CGuideCondition` (source) · vftable `0x142f05e00` · source `src/ms2/placeholder/cguidecondition.h:145` · status partial

RTTI `CGuideConditionPortalEnable` · TD `0x143a89030` · 1 RTTI vftables, 9 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413a6d00` | `virtual CStringW GetTypeName(`<br>`)` |
| 3 | own | `vfunc_3` | `0x1413a6d50` | `virtual int vfunc_3()` |

### Vftable `0x142f05e00` · subobject +0x0 · 9 slots

COL `0x143295c58` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b5080` | `CGuideConditionPortalEnable::`<br>`~CGuideConditionPortalEnable` | - |
| 1 | `0x1413a6d00` | `CGuideConditionPortalEnable::GetTypeName` | yes |
| 2 | `0x1413a5670` | `CGuideCondition::vfunc_2` | yes |
| 3 | `0x1413a6d50` | `CGuideConditionPortalEnable::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a5760` | `CGuideCondition::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionPortalEnable@@6B@`

## CGuideConditionPosition

**class** · size 0x48 (pin) · bases `CGuideCondition` (source) · vftable `0x142f05e50` · source `src/ms2/placeholder/cguidecondition.h:301` · status partial

RTTI `CGuideConditionPosition` · TD `0x143a89068` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `ATL::CAtlArray<Unk_GuideCube>` | `m_arrCube` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413a6e90` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x1413a6f30` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x1413a70e0` | `virtual int vfunc_3()` |
| 7 | own | `vfunc_7` | `0x1413a7220` | `virtual CStringW vfunc_7()` |

### Vftable `0x142f05e50` · subobject +0x0 · 9 slots

COL `0x143295ce8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b50c0` | `CGuideConditionPosition::`<br>`~CGuideConditionPosition` | - |
| 1 | `0x1413a6e90` | `CGuideConditionPosition::GetTypeName` | yes |
| 2 | `0x1413a6f30` | `CGuideConditionPosition::vfunc_2` | yes |
| 3 | `0x1413a70e0` | `CGuideConditionPosition::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a7220` | `CGuideConditionPosition::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionPosition@@6B@`

## CGuideConditionQuestComplete

**class** · size 0x28 (pin) · bases `CGuideCondition` (source) · vftable `0x142f060d0` · source `src/ms2/placeholder/cguidecondition.h:219` · status partial

RTTI `CGuideConditionQuestComplete` · TD `0x143a89200` · 1 RTTI vftables, 9 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413a7ec0` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x1413a7f10` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x1413a7f50` | `virtual int vfunc_3()` |
| 8 | own | `vfunc_8` | `0x1413a7f90` | `virtual int vfunc_8()` |

### Vftable `0x142f060d0` · subobject +0x0 · 9 slots

COL `0x143296168` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b5100` | `CGuideConditionQuestComplete::`<br>`~CGuideConditionQuestComplete` | - |
| 1 | `0x1413a7ec0` | `CGuideConditionQuestComplete::GetTypeName` | yes |
| 2 | `0x1413a7f10` | `CGuideConditionQuestComplete::vfunc_2` | yes |
| 3 | `0x1413a7f50` | `CGuideConditionQuestComplete::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a5760` | `CGuideCondition::vfunc_7` | yes |
| 8 | `0x1413a7f90` | `CGuideConditionQuestComplete::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionQuestComplete@@6B@`

## CGuideConditionQuestProgress

**class** · size 0x28 (pin) · bases `CGuideCondition` (source) · vftable `0x142f06120` · source `src/ms2/placeholder/cguidecondition.h:232` · status partial

RTTI `CGuideConditionQuestProgress` · TD `0x143a89238` · 1 RTTI vftables, 9 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413a8020` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x1413a8070` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x1413a80b0` | `virtual int vfunc_3()` |
| 8 | own | `vfunc_8` | `0x1413a80f0` | `virtual int vfunc_8()` |

### Vftable `0x142f06120` · subobject +0x0 · 9 slots

COL `0x1432961f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b5140` | `CGuideConditionQuestProgress::`<br>`~CGuideConditionQuestProgress` | - |
| 1 | `0x1413a8020` | `CGuideConditionQuestProgress::GetTypeName` | yes |
| 2 | `0x1413a8070` | `CGuideConditionQuestProgress::vfunc_2` | yes |
| 3 | `0x1413a80b0` | `CGuideConditionQuestProgress::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a5760` | `CGuideCondition::vfunc_7` | yes |
| 8 | `0x1413a80f0` | `CGuideConditionQuestProgress::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionQuestProgress@@6B@`

## CGuideConditionQuestSatisfied

**class** · size 0x28 (pin) · bases `CGuideCondition` (source) · vftable `0x142f06080` · source `src/ms2/placeholder/cguidecondition.h:208` · status partial

RTTI `CGuideConditionQuestSatisfied` · TD `0x143a891c8` · 1 RTTI vftables, 9 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413a7dd0` | `virtual CStringW GetTypeName(`<br>`)` |
| 3 | own | `vfunc_3` | `0x1413a7e20` | `virtual int vfunc_3()` |

### Vftable `0x142f06080` · subobject +0x0 · 9 slots

COL `0x1432960d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b5180` | `CGuideConditionQuestSatisfied::`<br>`~CGuideConditionQuestSatisfied` | - |
| 1 | `0x1413a7dd0` | `CGuideConditionQuestSatisfied::GetTypeName` | yes |
| 2 | `0x1413a5670` | `CGuideCondition::vfunc_2` | yes |
| 3 | `0x1413a7e20` | `CGuideConditionQuestSatisfied::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a5760` | `CGuideCondition::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionQuestSatisfied@@6B@`

## CGuideConditionRealEstateExpireDays

**class** · size 0x28 (pin) · bases `CGuideCondition` (source) · vftable `0x142f06c60` · source `src/ms2/placeholder/cguidecondition.h:982` · status partial

RTTI `CGuideConditionRealEstateExpireDays` · TD `0x143a899a0` · 1 RTTI vftables, 9 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413ad520` | `virtual CStringW GetTypeName(`<br>`)` |
| 3 | own | `vfunc_3` | `0x1413ad570` | `virtual int vfunc_3()` |

### Vftable `0x142f06c60` · subobject +0x0 · 9 slots

COL `0x143297640` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b51c0` | `CGuideConditionRealEstateExpireDays::`<br>`~CGuideConditionRealEstateExpireDays` | - |
| 1 | `0x1413ad520` | `CGuideConditionRealEstateExpireDays::`<br>`GetTypeName` | yes |
| 2 | `0x1413a5670` | `CGuideCondition::vfunc_2` | yes |
| 3 | `0x1413ad570` | `CGuideConditionRealEstateExpireDays::`<br>`vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a5760` | `CGuideCondition::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionRealEstateExpireDays@@6B@`

## CGuideConditionReturnPortal

**class** · size 0x28 (pin) · bases `CGuideCondition` (source) · vftable `0x142f05db0` · source `src/ms2/placeholder/cguidecondition.h:134` · status partial

RTTI `CGuideConditionReturnPortal` · TD `0x143a88ff8` · 1 RTTI vftables, 9 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413a6c20` | `virtual CStringW GetTypeName(`<br>`)` |
| 3 | own | `vfunc_3` | `0x1413a6c70` | `virtual int vfunc_3()` |

### Vftable `0x142f05db0` · subobject +0x0 · 9 slots

COL `0x143295bc8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b5200` | `CGuideConditionReturnPortal::`<br>`~CGuideConditionReturnPortal` | - |
| 1 | `0x1413a6c20` | `CGuideConditionReturnPortal::GetTypeName` | yes |
| 2 | `0x1413a5670` | `CGuideCondition::vfunc_2` | yes |
| 3 | `0x1413a6c70` | `CGuideConditionReturnPortal::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a5760` | `CGuideCondition::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionReturnPortal@@6B@`

## CGuideConditionSelectItemEnchant

**class** · size 0x28 (pin) · bases `CGuideCondition` (source) · vftable `0x142f06ee0` · source `src/ms2/placeholder/cguidecondition.h:993` · status partial

RTTI `CGuideConditionSelectItemEnchant` · TD `0x143a89b48` · 1 RTTI vftables, 9 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413ae120` | `virtual CStringW GetTypeName(`<br>`)` |
| 3 | own | `vfunc_3` | `0x1413ae170` | `virtual int vfunc_3()` |

### Vftable `0x142f06ee0` · subobject +0x0 · 9 slots

COL `0x143297ac0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b5240` | `CGuideConditionSelectItemEnchant::`<br>`~CGuideConditionSelectItemEnchant` | - |
| 1 | `0x1413ae120` | `CGuideConditionSelectItemEnchant::`<br>`GetTypeName` | yes |
| 2 | `0x1413a5670` | `CGuideCondition::vfunc_2` | yes |
| 3 | `0x1413ae170` | `CGuideConditionSelectItemEnchant::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a5760` | `CGuideCondition::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionSelectItemEnchant@@6B@`

## CGuideConditionServerTime

**class** · size 0x38 (pin) · bases `CGuideCondition` (source) · vftable `0x142f06b20` · source `src/ms2/placeholder/cguidecondition.h:772` · status partial

RTTI `CGuideConditionServerTime` · TD `0x143a898d0` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `CMsTime` | `m_time` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413ac7f0` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x1413ac840` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x1413ac890` | `virtual int vfunc_3()` |
| 5 | own | `vfunc_5` | `0x1413ac8e0` | `virtual void vfunc_5()` |
| 7 | own | `vfunc_7` | `0x1413acbe0` | `virtual CStringW vfunc_7()` |

### Vftable `0x142f06b20` · subobject +0x0 · 9 slots

COL `0x143297400` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b5280` | `CGuideConditionServerTime::`<br>`~CGuideConditionServerTime` | - |
| 1 | `0x1413ac7f0` | `CGuideConditionServerTime::GetTypeName` | yes |
| 2 | `0x1413ac840` | `CGuideConditionServerTime::vfunc_2` | yes |
| 3 | `0x1413ac890` | `CGuideConditionServerTime::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413ac8e0` | `CGuideConditionServerTime::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413acbe0` | `CGuideConditionServerTime::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionServerTime@@6B@`

## CGuideConditionState

**class** · size 0x28 (pin) · bases `CGuideCondition` (source) · vftable `0x142f05ea0` · source `src/ms2/placeholder/cguidecondition.h:316` · status partial

RTTI `CGuideConditionState` · TD `0x143a89098` · 1 RTTI vftables, 9 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413a7400` | `virtual CStringW GetTypeName(`<br>`)` |
| 3 | own | `vfunc_3` | `0x1413a7450` | `virtual int vfunc_3()` |

### Vftable `0x142f05ea0` · subobject +0x0 · 9 slots

COL `0x143295d78` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b52c0` | `CGuideConditionState::~CGuideConditionState` | - |
| 1 | `0x1413a7400` | `CGuideConditionState::GetTypeName` | yes |
| 2 | `0x1413a5670` | `CGuideCondition::vfunc_2` | yes |
| 3 | `0x1413a7450` | `CGuideConditionState::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a5760` | `CGuideCondition::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionState@@6B@`

## CGuideConditionSubJobCode

**class** · size 0x48 (pin) · bases `CGuideCondition` (source) · vftable `0x142f06d50` · source `src/ms2/placeholder/cguidecondition.h:1004` · status partial

RTTI `CGuideConditionSubJobCode` · TD `0x143a89a50` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `CAtlArray<int>` | `m_subJobCodes` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413ad9b0` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x1413ada00` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x1413ada50` | `virtual int vfunc_3()` |

### Vftable `0x142f06d50` · subobject +0x0 · 9 slots

COL `0x1432977f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b5300` | `CGuideConditionSubJobCode::`<br>`~CGuideConditionSubJobCode` | - |
| 1 | `0x1413ad9b0` | `CGuideConditionSubJobCode::GetTypeName` | yes |
| 2 | `0x1413ada00` | `CGuideConditionSubJobCode::vfunc_2` | yes |
| 3 | `0x1413ada50` | `CGuideConditionSubJobCode::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a5760` | `CGuideCondition::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionSubJobCode@@6B@`

## CGuideConditionSummonPet

**class** · size 0x28 (pin) · bases `CGuideCondition` (source) · vftable `0x142f06df0` · source `src/ms2/placeholder/cguidecondition.h:1017` · status partial

RTTI `CGuideConditionSummonPet` · TD `0x143a89ab8` · 1 RTTI vftables, 9 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413adcc0` | `virtual CStringW GetTypeName(`<br>`)` |
| 3 | own | `vfunc_3` | `0x1413add10` | `virtual int vfunc_3()` |

### Vftable `0x142f06df0` · subobject +0x0 · 9 slots

COL `0x143297910` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b5340` | `CGuideConditionSummonPet::`<br>`~CGuideConditionSummonPet` | - |
| 1 | `0x1413adcc0` | `CGuideConditionSummonPet::GetTypeName` | yes |
| 2 | `0x1413a5670` | `CGuideCondition::vfunc_2` | yes |
| 3 | `0x1413add10` | `CGuideConditionSummonPet::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a5760` | `CGuideCondition::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionSummonPet@@6B@`

## CGuideConditionTimeout

**class** · size 0x30 (pin) · bases `CGuideCondition` (source) · vftable `0x142f05c70` · source `src/ms2/placeholder/cguidecondition.h:1133` · status partial

RTTI `CGuideConditionTimeout` · TD `0x143a88f30` · 1 RTTI vftables, 9 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_n28` |  |
| - | `int` | `m_pad_2c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413a5ef0` | `virtual CStringW GetTypeName(`<br>`)` |
| 3 | own | `vfunc_3` | `0x1413a5f80` | `virtual int vfunc_3()` |
| 4 | own | `vfunc_4` | `0x1413a5fe0` | `virtual void vfunc_4()` |

### Vftable `0x142f05c70` · subobject +0x0 · 9 slots

COL `0x143295988` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b5380` | `CGuideConditionTimeout::`<br>`~CGuideConditionTimeout` | - |
| 1 | `0x1413a5ef0` | `CGuideConditionTimeout::GetTypeName` | yes |
| 2 | `0x1413a5670` | `CGuideCondition::vfunc_2` | yes |
| 3 | `0x1413a5f80` | `CGuideConditionTimeout::vfunc_3` | yes |
| 4 | `0x1413a5fe0` | `CGuideConditionTimeout::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a5760` | `CGuideCondition::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionTimeout@@6B@`

## CGuideConditionTitle

**class** · size 0x28 (pin) · bases `CGuideCondition` (source) · vftable `0x142f06ad0` · source `src/ms2/placeholder/cguidecondition.h:760` · status partial

RTTI `CGuideConditionTitle` · TD `0x143a898a0` · 1 RTTI vftables, 9 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413ac650` | `virtual CStringW GetTypeName(`<br>`)` |
| 3 | own | `vfunc_3` | `0x1413ac6a0` | `virtual int vfunc_3()` |
| 5 | own | `vfunc_5` | `0x1413ac700` | `virtual void vfunc_5()` |

### Vftable `0x142f06ad0` · subobject +0x0 · 9 slots

COL `0x143297370` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b53c0` | `CGuideConditionTitle::~CGuideConditionTitle` | - |
| 1 | `0x1413ac650` | `CGuideConditionTitle::GetTypeName` | yes |
| 2 | `0x1413a5670` | `CGuideCondition::vfunc_2` | yes |
| 3 | `0x1413ac6a0` | `CGuideConditionTitle::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413ac700` | `CGuideConditionTitle::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a5760` | `CGuideCondition::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionTitle@@6B@`

## CGuideConditionTrigger

**class** · size 0x48 (pin) · bases `CGuideCondition` (source) · vftable `0x142f05c20` · source `src/ms2/placeholder/cguidecondition.h:1114` · status partial

RTTI `CGuideConditionTrigger` · TD `0x143a88f00` · 1 RTTI vftables, 9 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_n28` |  |
| +0x2c | `Unk_GcOptInt` | `m_a` |  |
| +0x34 | `Unk_GcOptInt` | `m_b` |  |
| +0x3c | `Unk_GeRange` | `m_range` |  |
| - | `int` | `m_pad_44` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413a5a00` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x1413a5ad0` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x1413a5bb0` | `virtual int vfunc_3()` |
| 7 | own | `vfunc_7` | `0x1413a5c80` | `virtual CStringW vfunc_7()` |

### Vftable `0x142f05c20` · subobject +0x0 · 9 slots

COL `0x1432958f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b5400` | `CGuideConditionTrigger::`<br>`~CGuideConditionTrigger` | - |
| 1 | `0x1413a5a00` | `CGuideConditionTrigger::GetTypeName` | yes |
| 2 | `0x1413a5ad0` | `CGuideConditionTrigger::vfunc_2` | yes |
| 3 | `0x1413a5bb0` | `CGuideConditionTrigger::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a5c80` | `CGuideConditionTrigger::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionTrigger@@6B@`

## CGuideConditionUgcCollectMoney

**class** · size 0x28 (pin) · bases `CGuideCondition` (source) · vftable `0x142f067b0` · source `src/ms2/placeholder/cguidecondition.h:616` · status partial

RTTI `CGuideConditionUgcCollectMoney` · TD `0x143a89670` · 1 RTTI vftables, 9 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413aaf30` | `virtual CStringW GetTypeName(`<br>`)` |
| 3 | own | `vfunc_3` | `0x1413aaf80` | `virtual int vfunc_3()` |

### Vftable `0x142f067b0` · subobject +0x0 · 9 slots

COL `0x143296dd0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b5440` | `CGuideConditionUgcCollectMoney::`<br>`~CGuideConditionUgcCollectMoney` | - |
| 1 | `0x1413aaf30` | `CGuideConditionUgcCollectMoney::GetTypeName` | yes |
| 2 | `0x1413a5670` | `CGuideCondition::vfunc_2` | yes |
| 3 | `0x1413aaf80` | `CGuideConditionUgcCollectMoney::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a5760` | `CGuideCondition::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionUgcCollectMoney@@6B@`

## CGuideConditionUgcManagementTab

**class** · size 0x28 (pin) · bases `CGuideCondition` (source) · vftable `0x142f063a0` · source `src/ms2/placeholder/cguidecondition.h:409` · status partial

RTTI `CGuideConditionUgcManagementTab` · TD `0x143a893d0` · 1 RTTI vftables, 9 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413a8f10` | `virtual CStringW GetTypeName(`<br>`)` |
| 3 | own | `vfunc_3` | `0x1413a8f60` | `virtual int vfunc_3()` |

### Vftable `0x142f063a0` · subobject +0x0 · 9 slots

COL `0x143296678` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b5480` | `CGuideConditionUgcManagementTab::`<br>`~CGuideConditionUgcManagementTab` | - |
| 1 | `0x1413a8f10` | `CGuideConditionUgcManagementTab::`<br>`GetTypeName` | yes |
| 2 | `0x1413a5670` | `CGuideCondition::vfunc_2` | yes |
| 3 | `0x1413a8f60` | `CGuideConditionUgcManagementTab::vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a5760` | `CGuideCondition::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionUgcManagementTab@@6B@`

## CGuideConditionUgcProductExpireDays

**class** · size 0x28 (pin) · bases `CGuideCondition` (source) · vftable `0x142f06cb0` · source `src/ms2/placeholder/cguidecondition.h:1028` · status partial

RTTI `CGuideConditionUgcProductExpireDays` · TD `0x143a899e0` · 1 RTTI vftables, 9 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1413ad6c0` | `virtual CStringW GetTypeName(`<br>`)` |
| 3 | own | `vfunc_3` | `0x1413ad710` | `virtual int vfunc_3()` |

### Vftable `0x142f06cb0` · subobject +0x0 · 9 slots

COL `0x1432976d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413b54c0` | `CGuideConditionUgcProductExpireDays::`<br>`~CGuideConditionUgcProductExpireDays` | - |
| 1 | `0x1413ad6c0` | `CGuideConditionUgcProductExpireDays::`<br>`GetTypeName` | yes |
| 2 | `0x1413a5670` | `CGuideCondition::vfunc_2` | yes |
| 3 | `0x1413ad710` | `CGuideConditionUgcProductExpireDays::`<br>`vfunc_3` | yes |
| 4 | `0x1413a56e0` | `CGuideCondition::vfunc_4` | yes |
| 5 | `0x1413a56f0` | `CGuideCondition::vfunc_5` | yes |
| 6 | `0x1413a5740` | `CGuideCondition::vfunc_6` | yes |
| 7 | `0x1413a5760` | `CGuideCondition::vfunc_7` | yes |
| 8 | `0x1413a5810` | `CGuideCondition::vfunc_8` | yes |

Vftable symbol(s): `??_7CGuideConditionUgcProductExpireDays@@6B@`

## CGuideManager

**class** · size 0x1d0 (pin) · bases `TSingleton<CGuideManager>`, `UIItemEventListener`, `UIUGCEventListener`, `UIStatusEventListener` (source) · vftable `0x142f00c90` (base subobject) · source `src/ms2/placeholder/cguidemanager.h:30` · status partial

RTTI `CGuideManager` · TD `0x143a88df0` · 4 RTTI vftables, 76 slots · flags: assumed-names, vtable-base-only, rtti-vftables

> // cguidemanager.h - PLACEHOLDER for CGuideManager (RTTI .?AVCGuideManager@@, 0x1d0 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CGuideManager>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `UIItemEventListener` | 8 | -1 | 0 | 0 | 64 | yes |
| 3 | `UIUGCEventListener` | 16 | -1 | 0 | 0 | 64 | yes |
| 4 | `UIStatusEventListener` | 24 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `int` | `m_n20` |  |
| +0x24 | `int` | `m_n24` |  |
| +0x28 | `int` | `m_nDebug` | nonzero logs every trigger |
| +0x2c | `char` | `m_pad_2c` |  |
| +0x2d | `Unk_PartyBits` | `m_bits` | (a 1-byte bitset, ctor<br>0x1402e49d0; ReceiveStates<br>reads it) |
| +0x2e | `char` | `m_pad_2e[2]` |  |
| +0x30 | `ATL::CRBMap<unsigned,`<br>`MS2Ptr<CGuideEntity> >` | `m_entities` | guide id -> entity |
| +0x60 | `ATL::CRBMap<unsigned,`<br>`unsigned>` | `m_map60` |  |
| +0x90 | `ATL::CRBMap<unsigned,`<br>`unsigned>` | `m_map90` |  |
| +0xc0 | `ATL::CAtlArray<MS2Ptr<`<br>`CCacheData> >` | `m_caches` | the loaded guide xml files |
| +0xe0 | `ATL::CAtlMap<`<br>`TriggerType, MS2Ptr<`<br>`GuideTriggerEventGroup>`<br>`>` | `m_triggers` |  |
| +0x128 | `ATL::CAtlArray<`<br>`CStringW>` | `m_names` |  |
| +0x148 | `std::set<Occurrence>` | `m_setPending` | occurrences raised since<br>the last update |
| +0x158 | `std::set<Occurrence>` | `m_setPlain` | raised without a sub value |
| +0x168 | `std::set<Occurrence>` | `m_setIndexed` | occurrences with a<br>sub-value index |
| +0x178 | `std::vector<std::`<br>`pair<Occurrence, int> >` | `m_vecSub` | raised (occurrence, sub<br>value) pairs |
| +0x190 | `std::map<Occurrence,`<br>`GuideOccurContainer>` | `m_byOccur` |  |
| +0x1a0 | `std::set<unsigned int>` | `m_setQueued` | ids of the queued entities |
| +0x1b0 | `std::list<MS2Ptr<`<br>`CGuideEntity> >` | `m_listQueued` |  |
| +0x1c0 | `std::map<CStringA,`<br>`int>` | `m_mapNames` | interned occurrence names |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGuideManager` | - | `virtual ~CGuideManager()` |

### Vftable `0x142f00c90` · subobject +0x0 · 1 slots

COL `0x1432954e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413994c0` | `CGuideManager::~CGuideManager` | yes |

### Vftable `0x142f00ca0` · subobject +0x8 · 35 slots

COL `0x143295640` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14139935c` | `CGuideManager::~CGuideManager` | yes |
| 1 | `0x1419cad60` | `UIItemEventListener::vfunc_il1` | yes |
| 2 | `0x14138e940` | `CGuideManager::vfunc_2` | - |
| 3 | `0x14138ea00` | `CGuideManager::vfunc_3` | - |
| 4 | `0x14138ead0` | `CGuideManager::vfunc_4` | - |
| 5 | `0x14138ea70` | `CGuideManager::vfunc_5` | - |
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

### Vftable `0x142f00dc0` · subobject +0x10 · 8 slots

COL `0x143295668` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141399368` | `CGuideManager::~CGuideManager` | yes |
| 1 | `0x140bc0ab0` | `UIUGCEventListener::vfunc_ugc_1` | - |
| 2 | `0x140bc0a80` | `UIUGCEventListener::vfunc_ugc_2` | - |
| 3 | `0x1413391e0` | `UIUGCEventListener::vfunc_ugc_3` | - |
| 4 | `0x140bc0ae0` | `UIUGCEventListener::vfunc_ugc_4` | - |
| 5 | `0x14138eb30` | `CGuideManager::vfunc_ugc_5` | - |
| 6 | `0x14138eb60` | `CGuideManager::vfunc_ugc_6` | - |
| 7 | `0x140bc0b00` | `UIUGCEventListener::vfunc_ugc_7` | - |

### Vftable `0x142f00e08` · subobject +0x18 · 32 slots

COL `0x143295690` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141399374` | `CGuideManager::~CGuideManager` | yes |
| 1 | `0x141b0cc40` | `UIStatusEventListener::vfunc_oa0_1` | yes |
| 2 | `0x140aa6d70` | `UIStatusEventListener::vfunc_oa0_2` | yes |
| 3 | `0x140ba4fc0` | `UIStatusEventListener::vfunc_oa0_3` | - |
| 4 | `0x140ba4fe0` | `UIStatusEventListener::vfunc_oa0_4` | - |
| 5 | `0x140aa6d80` | `UIStatusEventListener::vfunc_oa0_5` | yes |
| 6 | `0x140aa6d90` | `UIStatusEventListener::vfunc_oa0_6` | yes |
| 7 | `0x14138ec70` | `CGuideManager::vfunc_oa0_7` | - |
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

Vftable symbol(s): `??_7CGuideManager@@6B?$TSingleton@VCGuideManager@@@@@`, `??_7CGuideManager@@6BUIItemEventListener@@@`, `??_7CGuideManager@@6BUIUGCEventListener@@@`, `??_7CGuideManager@@6BUIStatusEventListener@@@`

## CGuildPVPSeasonHistoryData

**class** · size 0x70 (pin) · bases `CPtred` (source) · vftable `0x142d52a28` · source `src/ms2/placeholder/cguildxmldata.h:30` · status partial

RTTI `CGuildPVPSeasonHistoryData` · TD `0x143a5c720` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `f18` |  |
| - | `CStringW` | `f30` |  |
| +0x48 | `CString` | `f48` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGuildPVPSeasonHistoryData` | - | `virtual`<br>`~CGuildPVPSeasonHistoryData(`<br>`)` |

### Vftable `0x142d52a28` · subobject +0x0 · 1 slots

COL `0x143239b20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1404f2c50` | `Unk_Sdd_2c50` | - |

Vftable symbol(s): `??_7CGuildPVPSeasonHistoryData@@6B@`

## CGuildQuest

**class** · size 0x80 (pin) · bases `CStoryQuest` (source) · vftable `0x142f7f318` (base subobject) · source `src/ms2/placeholder/questkinds.h:55` · status partial

RTTI `CGuildQuest` · TD `0x143a96c78` · 2 RTTI vftables, 31 slots · flags: vtable-base-only, no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CStoryQuest` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `CQuest` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `CQuestCommon` | 24 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGuildQuest` | - | `virtual ~CGuildQuest()` |

### Vftable `0x142f7f318` · subobject +0x0 · 20 slots

COL `0x1432b9330` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141810870` | `CGuildQuest::~CGuildQuest` | yes |
| 1 | `0x1416c6510` | `CQuest::Init` | yes |
| 2 | `0x1416c6610` | `CQuest::GetFlag` | yes |
| 3 | `0x1416c6b70` | `CQuest::GetTrackingState` | yes |
| 4 | `0x14180f5c0` | `CStoryQuest::FUN_140d73960` | - |
| 5 | `0x14180fa50` | `CStoryQuest::FUN_140d73950` | - |
| 6 | `0x14180fa70` | `CStoryQuest::FUN_140d73970` | - |
| 7 | `0x14180fbb0` | `CStoryQuest::FUN_140d738e0` | - |
| 8 | `0x14180fbe0` | `CStoryQuest::FUN_140d738c0` | - |
| 9 | `0x14180fc30` | `CStoryQuest::FUN_140d738d0` | - |
| 10 | `0x1416c6ec0` | `CQuest::ShowProgress` | yes |
| 11 | `0x1416c7130` | `CQuest::PlayAcceptSound` | yes |
| 12 | `0x1416c71d0` | `CQuest::PlayProgressSound` | yes |
| 13 | `0x1416c7270` | `CQuest::PlayRewardSound` | yes |
| 14 | `0x1416c7310` | `CQuest::ShowRewards` | yes |
| 15 | `0x141810960` | `CGuildQuest::GetQuestType` | - |
| 16 | `0x14180f0d0` | `CStoryQuest::DecodeStart` | - |
| 17 | `0x14180f290` | `CStoryQuest::DecodeProgress` | - |
| 18 | `0x14180f2c0` | `CStoryQuest::Complete` | - |
| 19 | `0x1416c7c40` | `CQuest::ShowExpired` | yes |

### Vftable `0x142f7f3c0` · subobject +0x18 · 11 slots

COL `0x1432b93c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416c6360` | `CQuest::GetData` | - |
| 1 | `0x1416c63b0` | `CQuest::IsComplete` | - |
| 2 | `0x1416c6470` | `CQuest::IsActive` | - |
| 3 | `0x1416c64b0` | `CQuest::IsRewarded` | - |
| 4 | `0x1416c64f0` | `CQuest::GetStartTime` | - |
| 5 | `0x1407441f0` | `CQuestCommon::FUN_1407441f0` | yes |
| 6 | `0x1416c6de0` | `CQuest::FUN_1407443e0` | - |
| 7 | `0x1416c6e80` | `CQuest::FUN_140744670` | - |
| 8 | `0x1407447c0` | `CQuestCommon::FUN_1407447c0` | yes |
| 9 | `0x1407448a0` | `CQuestCommon::FUN_1407448a0` | yes |
| 10 | `0x140744b90` | `CQuestCommon::FUN_140744b90` | yes |

Vftable symbol(s): `??_7CGuildQuest@@6BCPtred@@@`, `??_7CGuildQuest@@6BCQuestCommon@@@`

## CGuildXmlData

**class** · size 0x1818 (pin) · bases `TSingleton<CGuildXmlData>`, `CValidData<CGuildXmlData>` (source) · vftable `0x142d52ac8` (base subobject) · source `src/ms2/placeholder/cguildxmldata.h:41` · status partial

RTTI `CGuildXmlData` · TD `0x143a5c420` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CGuildXmlData>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CGuildXmlData>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `std::map<int,Unk_PayloadPtr<`<br>`GuildProperty>>` | `property` |  |
| - | `std::map<int,std::vector<`<br>`Unk_PayloadPtr<GuildSkill>>>` | `skill` |  |
| - | `std::map<int,Unk_PayloadPtr<`<br>`GuildEvent>>` | `event` |  |
| - | `std::map<std::pair<int,int>,`<br>`Unk_PayloadPtr<GuildHouse>>` | `house` |  |
| - | `std::map<std::pair<`<br>`Unk_GuildNpcKind,int>,`<br>`Unk_PayloadPtr<GuildNpc>>` | `npc` |  |
| - | `std::map<unsigned,Unk_PayloadPtr<`<br>`GuildRaid>>` | `raid` |  |
| - | `std::map<int,Unk_PayloadPtr<`<br>`GuildRaidReward>>` | `reward` |  |
| +0x17f0 | `int` | `contribution[10]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGuildXmlData` | - | `virtual ~CGuildXmlData()` |

### Vftable `0x142d52ac8` · subobject +0x0 · 1 slots

COL `0x143239ba0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1404f2d50` | `Unk_Sdd_2d50` | - |

### Vftable `0x142d52ad8` · subobject +0x8 · 1 slots

COL `0x143239cf0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1404f24fc` | `CGuildXmlData::~CGuildXmlData` | yes |

Vftable symbol(s): `??_7CGuildXmlData@@6B?$TSingleton@VCGuildXmlData@@@@@`, `??_7CGuildXmlData@@6B?$CValidData@VCGuildXmlData@@@@@`

*Nested types:* `GuildProperty`, `GuildSkill`, `GuildEvent`, `GuildHouse`, `GuildNpc`, `GuildRaid`, `GuildRaidReward`

## CHairExtraData

**class** · size 0xa0 (pin) · bases `CItemExtraData` (source) · vftable `0x142d61718` · source `src/ms2/placeholder/citemextradata.h:88` · status partial

RTTI `CHairExtraData` · TD `0x143a5e0f8` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CItemExtraData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x58 | `float` | `m_fScale[2]` |  |
| +0x60 | `Vector3` | `m_aPt1[2]` |  |
| +0x78 | `Vector3` | `m_aPt2[2]` |  |
| +0x90 | `int m_bUseScale,`<br>`m_bUsePt2,` | `m_bUsePt1` | +0x94 +0x98 which of the<br>values the item lets the<br>player override |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 2 | own | `vfunc_2` | - | `virtual int vfunc_2(const`<br>`CItemExtraData*)` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3(const`<br>`CItemExtraData*)` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4(CItemData*)` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5(COutputStream&)` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6(CInputStream&)` |

### Vftable `0x142d61718` · subobject +0x0 · 9 slots

COL `0x14323d218` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14059cff0` | `CHairExtraData::~CHairExtraData` | - |
| 1 | `0x140598f70` | `CItemExtraData::vfunc_1` | yes |
| 2 | `0x14059b1e0` | `CHairExtraData::vfunc_2` | yes |
| 3 | `0x14059ad20` | `CHairExtraData::vfunc_3` | yes |
| 4 | `0x14059aaa0` | `CHairExtraData::vfunc_4` | yes |
| 5 | `0x14059ae50` | `CHairExtraData::vfunc_5` | yes |
| 6 | `0x14059af30` | `CHairExtraData::vfunc_6` | yes |
| 7 | `0x1405992d0` | `CItemExtraData::vfunc_7` | yes |
| 8 | `0x140599340` | `CItemExtraData::vfunc_8` | yes |

Vftable symbol(s): `??_7CHairExtraData@@6B@`

## CharacterDecalData

**class** · size 0x48 (pin) · bases `CPtred` (source) · vftable `0x142ceffa0` · source `src/ms2/placeholder/characterdecaldata.h:15` · status partial

RTTI `CharacterDecalData` · TD `0x143a54bb8` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // characterdecaldata.h - PLACEHOLDER for CharacterDecalData (RTTI .?AVCharacterDecalData@@, 0x48 bytes), the decal

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CString` | `unknown18` |  |
| +0x20 | `float` | `unknown20` |  |
| +0x24 | `float` | `unknown24` |  |
| +0x28 | `float` | `unknown28` |  |
| +0x2c | `float` | `unknown2c` | (default 1.0) |
| +0x30 | `std::vector<MS2Ptr<ItemCustom>`<br>`>` | `customs` | <custom> children |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CharacterDecalData` | `0x1401e4e40` | `virtual`<br>`~CharacterDecalData()`<br>`= default` |

### Vftable `0x142ceffa0` · subobject +0x0 · 1 slots

COL `0x143227ac8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401e4ed0` | `CharacterDecalData::~CharacterDecalData` | yes |

Vftable symbol(s): `??_7CharacterDecalData@@6B@`

## CHeadEmotionAction

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142f0c438` · source `src/ms2/placeholder/heademotionaction.h:11` · status partial

RTTI `CHeadEmotionAction` · TD `0x143a8a2e0` · 1 RTTI vftables, 7 slots · flags: rtti-vftables

> // heademotionaction.h - CHeadEmotionAction (RTTI .?AVCHeadEmotionAction@@, vftable 0x142f0c438, 0x38 bytes, base

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_n18` |  |
| +0x1c | `int` | `m_n1c` |  |
| +0x20 | `int` | `m_n20` |  |
| +0x28 | `MS2Ptr<Unk_PCD88>` | `m_spD88` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CHeadEmotionAction` | `0x1413f9300` | `virtual`<br>`~CHeadEmotionAction()` |
| 1 | own | `vfunc_1` | `0x1413f9340` | `virtual bool vfunc_1(`<br>`int nA, int nB, int nC)` |
| 2 | own | `vfunc_2` | `0x1413f93b0` | `virtual void vfunc_2(`<br>`)` |
| 3 | own | `vfunc_3` | `0x1413f93c0` | `virtual bool vfunc_3(`<br>`)` |
| 4 | own | `vfunc_4` | `0x1413f93d0` | `virtual bool vfunc_4(`<br>`)` |
| 5 | own | `vfunc_5` | `0x1413f93e0` | `virtual bool vfunc_5(`<br>`)` |
| 6 | own | `vfunc_6` | `0x1413f93f0` | `virtual void vfunc_6(`<br>`double f)` |

### Vftable `0x142f0c438` · subobject +0x0 · 7 slots

COL `0x143298960` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413f9500` | `CHeadEmotionAction::~CHeadEmotionAction` | yes |
| 1 | `0x1413f9340` | `CHeadEmotionAction::vfunc_1` | yes |
| 2 | `0x1413f93b0` | `CHeadEmotionAction::vfunc_2` | yes |
| 3 | `0x1413f93c0` | `CHeadEmotionAction::vfunc_3` | yes |
| 4 | `0x1413f93d0` | `CHeadEmotionAction::vfunc_4` | yes |
| 5 | `0x1413f93e0` | `CHeadEmotionAction::vfunc_5` | yes |
| 6 | `0x1413f93f0` | `CHeadEmotionAction::vfunc_6` | yes |

Vftable symbol(s): `??_7CHeadEmotionAction@@6B@`

## CHomePrivilege

**class** · size 0x20 (pin) · bases `CPtred` (source) · vftable `0x142d52f78` · source `src/ms2/placeholder/chomeprivilege.h:10` · status partial

RTTI `CHomePrivilege` · TD `0x143a5ca18` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // chomeprivilege.h - CHomePrivilege (RTTI .?AVCHomePrivilege@@, CPtred, 0x20 bytes): what the local player may use in

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `MyPC*` | `m_pOwner` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CHomePrivilege` | `0x14050d500` | `virtual ~CHomePrivilege(`<br>`)` |

### Vftable `0x142d52f78` · subobject +0x0 · 1 slots

COL `0x14323a370` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14050def0` | `CHomePrivilege::~CHomePrivilege` | yes |

Vftable symbol(s): `??_7CHomePrivilege@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/actionkeyobject.cpp:507`, `src/ms2/client/ms2/mypc.cpp:138`, `src/ms2/client/ms2/pcbase.cpp:597`, `src/ms2/client/ms2/scenestategame.cpp:11834`

## ChromaColorTable

**class** · size 0x50 (pin) · vftable unknown · source `src/ms2/placeholder/chromacolortable.h:8` · status full

flags: assumed-names

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `unsigned` | `m_colors[16]` |  |
| +0x40 | `std::map<int, std::pair<`<br>`int, int>>` | `m_levels` | (level -> colour pair) |

## ChromaSDK::IChromaManager

**class** · size 0x8 (pin) · namespace `ChromaSDK` · vftable `0x142dcf828` · source `src/ms2/placeholder/ichromamanager.h:40` · status partial

RTTI `IChromaManager::ChromaSDK` · TD `0x143a6bb98` · 1 RTTI vftables, 29 slots · flags: assumed-names, no-fields, rtti-vftables

> // ichromamanager.h - PLACEHOLDER for ChromaSDK::IChromaManager (RTTI .?AVIChromaManager@ChromaSDK@@), the Razer Chroma

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `Initialize` | - | `virtual bool Initialize(`<br>`) = 0` |
| 2 | own | `Finalize` | - | `virtual void Finalize()`<br>`= 0` |
| 3 | own | `GetKeyboardKey` | - | `virtual int`<br>`GetKeyboardKey(int`<br>`nKey) = 0` |
| 4 | own | `DeleteReservedEffects` | - | `virtual void`<br>`DeleteReservedEffects(`<br>`) = 0` |
| 5 | own | `ReserveDeleteEffect` | - | `virtual void`<br>`ReserveDeleteEffect(`<br>`RZEFFECTID effectId) = 0` |
| 6 | own | `OnKeyName` | - | `virtual void OnKeyName(`<br>`const CStringW& strName)`<br>`= 0` |
| 7 | own | `OnKeySkill` | - | `virtual void OnKeySkill(`<br>`int nSkill, bool bKeep) =`<br>`0` |
| 8 | own | `ResetKeys` | - | `virtual void ResetKeys(`<br>`bool bForce) = 0` |
| 9 | own | `RefreshKeys` | - | `virtual void RefreshKeys(`<br>`) = 0` |
| 10 | own | `SetState` | - | `virtual void SetState(`<br>`int nState) = 0` |
| 11 | own | `GetState` | - | `virtual int GetState()`<br>`= 0` |
| 12 | own | `Pause` | - | `virtual void Pause() = 0` |
| 13 | own | `Resume` | - | `virtual void Resume() =`<br>`0` |
| 14 | own | `SetColorMode` | - | `virtual void`<br>`SetColorMode(int nMode)`<br>`= 0` |
| 15 | own | `GetColor` | - | `virtual COLORREF`<br>`GetColor(int nIndex) =`<br>`0` |
| 16 | own | `SetCooldown` | - | `virtual void SetCooldown(`<br>`int nSlot, int a2, __int64`<br>`a3, float fTime) = 0` |
| 17 | own | `ResetCooldown` | - | `virtual void`<br>`ResetCooldown(int`<br>`nSlot) = 0` |
| 18 | own | `CreateEffect` | - | `virtual RZRESULT`<br>`CreateEffect(RZDEVICEID`<br>`DeviceId, ChromaSDK::`<br>`EFFECT_TYPE Effect,`<br>`PRZPARAM pParam,`<br>`RZEFFECTID* pEffectId) =`<br>`0` |
| 19 | own | `CreateChromaLinkEffect` | - | `virtual RZRESULT`<br>`CreateChromaLinkEffect(`<br>`int Effect, PRZPARAM`<br>`pParam, RZEFFECTID*`<br>`pEffectId) = 0` |
| 20 | own | `CreateHeadsetEffect` | - | `virtual RZRESULT`<br>`CreateHeadsetEffect(int`<br>`Effect, PRZPARAM pParam,`<br>`RZEFFECTID* pEffectId) =`<br>`0` |
| 21 | own | `CreateKeyboardEffect` | - | `virtual RZRESULT`<br>`CreateKeyboardEffect(`<br>`int Effect, PRZPARAM`<br>`pParam, RZEFFECTID*`<br>`pEffectId) = 0` |
| 22 | own | `CreateKeypadEffect` | - | `virtual RZRESULT`<br>`CreateKeypadEffect(int`<br>`Effect, PRZPARAM pParam,`<br>`RZEFFECTID* pEffectId) =`<br>`0` |
| 23 | own | `CreateMouseEffect` | - | `virtual RZRESULT`<br>`CreateMouseEffect(int`<br>`Effect, PRZPARAM pParam,`<br>`RZEFFECTID* pEffectId) =`<br>`0` |
| 24 | own | `CreateMousepadEffect` | - | `virtual RZRESULT`<br>`CreateMousepadEffect(`<br>`int Effect, PRZPARAM`<br>`pParam, RZEFFECTID*`<br>`pEffectId) = 0` |
| 25 | own | `SetEffect` | - | `virtual RZRESULT`<br>`SetEffect(RZEFFECTID`<br>`EffectId) = 0` |
| 26 | own | `DeleteEffect` | - | `virtual RZRESULT`<br>`DeleteEffect(RZEFFECTID`<br>`EffectId) = 0` |
| 27 | own | `PlayEffect` | - | `virtual RZRESULT`<br>`PlayEffect(RZEFFECTID`<br>`EffectId) = 0` |
| 28 | own | `RemoveEffect` | - | `virtual RZRESULT`<br>`RemoveEffect(RZEFFECTID`<br>`EffectId) = 0` |

### Vftable `0x142dcf828` · subobject +0x0 · 29 slots

COL `0x14325bfd8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140aa6cc0` | `IChromaManager::ChromaSDK::~ChromaSDK` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 4 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 5 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 6 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 7 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 8 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 9 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 10 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 11 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 12 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 13 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 14 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 15 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 16 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 17 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 18 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 19 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 20 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 21 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 22 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 23 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 24 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 25 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 26 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 27 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 28 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

Vftable symbol(s): `??_7IChromaManager@ChromaSDK@@6B@`

## CIgnoreFile

**class** · size 0x30 (pin) · bases `TSingleton<CIgnoreFile>` (source) · vftable `0x142d532f8` · source `src/ms2/placeholder/cignorefile.h:12` · status partial

RTTI `CIgnoreFile` · TD `0x143a5ca40` · 1 RTTI vftables, 1 slots · flags: assumed-names, offsets-incomplete, rtti-vftables

> // cignorefile.h - PLACEHOLDER for CIgnoreFile (RTTI .?AVCIgnoreFile@@, 0x30 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CIgnoreFile>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `int` | `m_nMode` | the mode the lists were<br>filtered for |
| - | `int` | `m_pad_c` |  |
| +0x10 | `std::set<std::string>` | `m_setDirs` |  |
| +0x20 | `std::set<std::string>` | `m_setFiles` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CIgnoreFile` | - | `virtual ~CIgnoreFile()` |

### Vftable `0x142d532f8` · subobject +0x0 · 1 slots

COL `0x14323a3f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14050fc30` | `CIgnoreFile::~CIgnoreFile` | yes |

Vftable symbol(s): `??_7CIgnoreFile@@6B@`

## CInPacket

**class** · size 0x50 (pin) · bases `CIOBuffer`, `CInputStream` (source) · vftable `0x142d81120` (base subobject) · source `src/ms2/placeholder/cinpacket.h:10` · status full

RTTI `CInPacket` · TD `0x143a62228` · 2 RTTI vftables, 19 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // CInPacket: wire input buffer (RTTI .?AVCInPacket@@, CIOBuffer at +0, CInputStream at +8); layout from

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CIOBuffer` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CInputStream` | 8 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `ATL::CAtlArray<unsigned char>` | `m_data` |  |
| - | `unsigned` | `m_length` |  |
| +0x3c | `unsigned short` | `m_opcode` |  |
| - | `unsigned` | `m_offset` |  |
| - | `int` | `m_sequence` |  |

### Vftable `0x142d81120` · subobject +0x0 · 2 slots

COL `0x143246520` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140714fb0` | `CInPacket::GetOffset` | - |
| 1 | `0x140714fd0` | `CInPacket::GetType` | - |

### Vftable `0x142d81138` · subobject +0x8 · 17 slots

COL `0x1432465a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14070feb0` | `CInPacket::ReadBool` | - |
| 1 | `0x140713a60` | `CInPacket::ReadUInt8` | - |
| 2 | `0x140713bd0` | `CInPacket::ReadInt16` | - |
| 3 | `0x140713d40` | `CInPacket::ReadInt32` | - |
| 4 | `0x140713ea0` | `CInPacket::ReadInt64` | - |
| 5 | `0x140714ba0` | `CInPacket::ReadFloat` | - |
| 6 | `0x140714190` | `CInPacket::ReadUnicodeStringA` | - |
| 7 | `0x140714520` | `CInPacket::ReadString` | - |
| 8 | `0x140714900` | `CInPacket::ReadUnicodeString` | - |
| 9 | `0x140714020` | `CInPacket::ReadBytes` | - |
| 10 | `0x1407149c0` | `CInPacket::ReadVector3` | - |
| 11 | `0x1407149f0` | `CInPacket::ReadVector3Short` | - |
| 12 | `0x140714c70` | `CInPacket::ReadShortX10` | - |
| 13 | `0x140714c20` | `CInPacket::ReadShortX100` | - |
| 14 | `0x140714cc0` | `CInPacket::ReadShortScaled` | - |
| 15 | `0x140714d10` | `CInPacket::ReadShortDiv10` | - |
| 16 | `0x140714d60` | `CInPacket::ReadShortDivScaled` | - |

Vftable symbol(s): `??_7CInPacket@@6BCIOBuffer@@@`, `??_7CInPacket@@6BCInputStream@@@`

*Other unit-local views:* `src/ms2/client/ms2/uiattendgiftdialog.cpp:78`, `src/ms2/client/ms2/uicashattenddialog.cpp:152`, `src/ms2/client/ms2/uidungeonlobby.cpp:28`, `src/ms2/client/ms2/uidungeonpopuprewarddialog.cpp:22`, `src/ms2/client/ms2/uidungeonrewarddialog.cpp:55`, `src/ms2/client/ms2/uidungeonsearchdialog.cpp:111`, `src/ms2/client/ms2/uimentoringrewardpage.cpp:35`, `src/ms2/client/ms2/uishadowexpeditionbossbar.cpp:44`, `src/ms2/client/ms2/uiworldchampionrewarddialog.cpp:54`

## CInputKeyHandler

**class** · size 0x10 (pin) · bases `TSingleton<CInputKeyHandler>` (source) · vftable `0x142eb4858` · source `src/ms2/placeholder/cinputkeyhandler.h:10` · status partial

RTTI `CInputKeyHandler` · TD `0x143a82dc0` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // cinputkeyhandler.h - PLACEHOLDER for CInputKeyHandler (RTTI .?AVCInputKeyHandler@@, 0x10 bytes, TSingleton<CInputKeyHandler>

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CInputKeyHandler>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `bool` | `m_bDebugMode` |  |
| +0x09 | `bool` | `m_bModifier1` |  |
| +0x0a | `bool` | `m_bModifier2` |  |
| +0x0b | `bool` | `m_b0b` |  |
| +0x0c | `bool` | `m_b0c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CInputKeyHandler` | `0x14116d5a0` | `virtual`<br>`~CInputKeyHandler()` |

### Vftable `0x142eb4858` · subobject +0x0 · 1 slots

COL `0x143289000` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14116df90` | `CInputKeyHandler::~CInputKeyHandler` | yes |

Vftable symbol(s): `??_7CInputKeyHandler@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/mainsystem.cpp:64`

## CInstrumentCategoryData

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142d83438` · source `src/ms2/placeholder/cinstrumentdatatable.h:19` · status partial

RTTI `CInstrumentCategoryData` · TD `0x143a624b0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // One <category> row. RTTI CInstrumentCategoryData, 0x38 bytes, base CPtred.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nId` | "id" |
| +0x1c | `int` | `m_nGMId` | "GMId" |
| +0x20 | `int` | `m_nPercussionId` | "percussionId" |
| +0x28 | `CString` | `m_strIcon` | "icon" |
| +0x30 | `CString` | `m_strDefaultOctave` | "defaultOctave" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CInstrumentCategoryData` | `0x14072c420` | `virtual`<br>`~CInstrumentCategoryData(`<br>`)` |

### Vftable `0x142d83438` · subobject +0x0 · 1 slots

COL `0x143246d60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14072d680` | `CInstrumentCategoryData::`<br>`~CInstrumentCategoryData` | yes |

Vftable symbol(s): `??_7CInstrumentCategoryData@@6B@`

## CInstrumentData

**class** · size 0x78 (pin) · bases `CPtred` (source) · vftable `0x142d83428` · source `src/ms2/placeholder/cinstrumentdatatable.h:36` · status partial

RTTI `CInstrumentData` · TD `0x143a62488` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // One <instrument> row. RTTI CInstrumentData, 0x78 bytes, base CPtred.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nId` | "id" |
| +0x1c | `int` | `m_nCategory` | "category" |
| +0x20 | `bool` | `m_bExpensive` | "isExpensive" |
| +0x28 | `CString` | `m_strAsset` | "asset" |
| +0x30 | `int` | `m_nEquipItemId` | "equipItemId" |
| +0x34 | `int` | `m_nSoloRelayScoreCount` | "soloRelayScoreCount"<br>(default 1) |
| +0x38 | `CString` | `m_strReadyEffect` | "readyEffect" |
| +0x40 | `CString` | `m_strPlayEffect` | "playEffect" |
| +0x48 | `CString` | `m_strAnimationReady` | "animationReady" |
| +0x50 | `CString` | `m_strAnimationPlayIdle` | "animationPlayIdle" |
| +0x58 | `CString` | `m_strAnimationPlayLevel1` | "animationPlayLevel1" |
| +0x60 | `CString` | `m_strAnimationPlayLevel2` | "animationPlayLevel2" |
| +0x68 | `CString` | `m_strAnimationPlayLevel3` | "animationPlayLevel3" |
| +0x70 | `CString` | `m_strAnimationPlayLevel4` | "animationPlayLevel4" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CInstrumentData` | `0x14072c080` | `virtual ~CInstrumentData(`<br>`)` |

### Vftable `0x142d83428` · subobject +0x0 · 1 slots

COL `0x143246ce0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14072d6c0` | `CInstrumentData::~CInstrumentData` | yes |

Vftable symbol(s): `??_7CInstrumentData@@6B@`

## CInstrumentDataTable

**class** · size 0xa0 (pin) · bases `TSingleton<CInstrumentDataTable>`, `CValidData<CInstrumentDataTable>` (source) · vftable `0x142d83468` (base subobject) · source `src/ms2/placeholder/cinstrumentdatatable.h:63` · status partial

RTTI `CInstrumentDataTable` · TD `0x143a62458` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // cinstrumentdatatable.h - CInstrumentDataTable (RTTI .?AVCInstrumentDataTable@@, 0xa0 bytes) and its row types

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CInstrumentDataTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CInstrumentDataTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` |  |
| +0x10 | `ATL::CAtlMap<int, InstrumentPtr>` | `m_instruments` | id -> row |
| +0x58 | `ATL::CAtlMap<int, CategoryPtr>` | `m_categories` | id -> row |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CInstrumentDataTable` | `0x14072c600` | `virtual`<br>`~CInstrumentDataTable(`<br>`)` |

### Vftable `0x142d83468` · subobject +0x0 · 1 slots

COL `0x143246de0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14072d700` | `CInstrumentDataTable::~CInstrumentDataTable` | yes |

### Vftable `0x142d83478` · subobject +0x8 · 1 slots

COL `0x143246f30` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14072d5f0` | `CInstrumentDataTable::~CInstrumentDataTable` | yes |

Vftable symbol(s): `??_7CInstrumentDataTable@@6B?$TSingleton@VCInstrumentDataTable@@@@@`, `??_7CInstrumentDataTable@@6B?$CValidData@VCInstrumentDataTable@@@@@`

## CInteractObjectData

**class** · size 0x320 (pin) · bases `CCacheData`, `CValidData<CInteractObjectData>` (source) · vftable `0x142d568a0` (base subobject) · source `src/ms2/placeholder/cinteractobjectdata.h:46` · status partial

RTTI `CInteractObjectData` · TD `0x143a5cc50` · 2 RTTI vftables, 2 slots · flags: assumed-names, vtable-base-only, offsets-incomplete, rtti-vftables

> // cinteractobjectdata.h - PLACEHOLDER for CInteractObjectData (RTTI .?AVCInteractObjectData@@, 0x320 bytes), one

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CCacheData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `CValidData<class`<br>`CInteractObjectData>` | 40 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `ATL::CAtlMap<int,`<br>`MS2Ptr<`<br>`CInteractObjectData> >` | `s_table` |  |
| static | `CLockCriticalSection` | `s_lock` |  |
| static | `bool` | `s_bInit` |  |
| +0x30 | `unsigned` | `m_nId` | "id" (the table key) |
| +0x34 | `Unk_InteractObjectType` | `m_eType` | "type" |
| +0x38 | `QuestMask` | `m_maskUse` | <quest> condition to use<br>the object at all |
| +0x78 | `int` | `m_nCollection` | "collection"<br>(scenestategame 0x63<br>mode 13 announces the<br>first use) |
| +0x7c | `unsigned` | `m_nReactCount` | "reactCount" |
| +0x80 | `Mesh` | `m_mesh` |  |
| +0xa0 | `Ui` | `m_ui` |  |
| +0xb0 | `Validate` | `m_validate` |  |
| +0xb8 | `Gathering` | `m_gathering` |  |
| +0xbc | `unsigned` | `m_nResetTime` | <time> milliseconds |
| +0xc0 | `unsigned` | `m_nReactTime` |  |
| +0xc4 | `unsigned` | `m_nHideTime` |  |
| +0xc8 | `User` | `m_user` |  |
| +0xf8 | `Reward` | `m_reward` |  |
| +0x110 | `Skill` | `m_skill` |  |
| +0x128 | `AdditionalEffect` | `m_modify` | <additionalEffect><modify> |
| +0x138 | `Effect` | `m_effect` |  |
| +0x218 | `Item` | `m_item` |  |
| +0x228 | `ConditionEffectList` | `m_aReqItem` | <conditionAdditionalEffect> |
| +0x240 | `Drop` | `m_drop` |  |
| +0x280 | `Room` | `m_room` |  |
| +0x294 | `HomePrivilege` | `m_homePrivilege` |  |
| +0x298 | `WebOpen` | `m_webOpen` |  |
| +0x2a8 | `DisplayUrl` | `m_displayUrl` |  |
| +0x2b8 | `Display` | `m_display` |  |
| +0x2c8 | `Arena` | `m_arena` |  |
| +0x2cc | `Portal` | `m_portal` |  |
| +0x2d0 | `Guild` | `m_guild` |  |
| +0x2d4 | `Weapon` | `m_weapon` |  |
| +0x2d8 | `Mastery` | `m_mastery` |  |
| +0x2e0 | `ATL::CAtlArray<`<br>`Spawn>` | `m_aSpawn` |  |
| +0x300 | `ATL::CAtlArray<`<br>`AdditionalEffect>` | `m_aInvoke` | <additionalEffect><invoke> |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CInteractObjectData` | `0x14051cd40` | `virtual`<br>`~CInteractObjectData(`<br>`)` |

### Vftable `0x142d568a0` · subobject +0x0 · 1 slots

COL `0x14323aa70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140521340` | `CInteractObjectData::~CInteractObjectData` | yes |

### Vftable `0x142d568b0` · subobject +0x28 · 1 slots

COL `0x14323ab78` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405212f0` | `CInteractObjectData::~CInteractObjectData` | yes |

Vftable symbol(s): `??_7CInteractObjectData@@6BCCacheData@@@`, `??_7CInteractObjectData@@6B?$CValidData@VCInteractObjectData@@@@@`

*Nested types:* `Mesh`, `Ui`, `Validate`, `Gathering`, `User`, `ExpInfo`, `Reward`, `Skill`, `AdditionalEffect`, `Effect`, `Item`, `ConditionEffectList`, `Drop`, `Room`, `HomePrivilege`, `WebOpen`, `DisplayUrl`, `Display`, `Arena`, `Portal`, `Guild`, `Weapon`, `Mastery`, `Spawn`

## CInteractWebObject

**class** · size 0xb0 (scan) · bases `CInteractObject` (source) · vftable `0x142ffed30` · source `src/ms2/placeholder/cinteractwebobject.h:9` · status partial

RTTI `CInteractWebObject` · TD `0x143a9ed58` · 1 RTTI vftables, 17 slots · flags: no-fields, rtti-vftables

> // cinteractwebobject.h - CInteractWebObject (RTTI .?AVCInteractWebObject@@): the interact object that opens a web page.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CInteractObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ffed30` · subobject +0x0 · 17 slots

COL `0x1432ccb48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141bfa170` | `CInteractWebObject::~CInteractWebObject` | - |
| 1 | `0x1413fd460` | `CInteractObject::vfunc_1` | yes |
| 2 | `0x1413fd6b0` | `CInteractObject::vfunc_2` | yes |
| 3 | `0x1413fd6d0` | `CInteractObject::vfunc_3` | yes |
| 4 | `0x1413fd740` | `CInteractObject::vfunc_4` | yes |
| 5 | `0x141c002d0` | `CInteractWebObject::vfunc_5` | - |
| 6 | `0x1413fd9b0` | `CInteractObject::vfunc_6` | yes |
| 7 | `0x141404070` | `CInteractObject::vfunc_7` | yes |
| 8 | `0x1413fe370` | `CInteractObject::vfunc_8` | yes |
| 9 | `0x1413fe430` | `CInteractObject::vfunc_9` | yes |
| 10 | `0x1413fe440` | `CInteractObject::vfunc_10` | yes |
| 11 | `0x1413fe580` | `CInteractObject::vfunc_11` | yes |
| 12 | `0x1413fe5d0` | `CInteractObject::vfunc_12` | yes |
| 13 | `0x1413fe7d0` | `CInteractObject::vfunc_13` | yes |
| 14 | `0x1414040c0` | `CInteractObject::vfunc_14` | yes |
| 15 | `0x141403f90` | `CInteractObject::vfunc_15` | yes |
| 16 | `0x141403f10` | `CInteractObject::vfunc_16` | yes |

Vftable symbol(s): `??_7CInteractWebObject@@6B@`

## CItem

**class** · size 0x1a0 (pin) · bases `CPtred` (source) · vftable `0x142d57838` · source `src/ms2/placeholder/citem.h:96` · status partial

RTTI `CItem` · TD `0x143a5ccc0` · 1 RTTI vftables, 6 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CString` | `m_strName` |  |
| - | `int` | `m_20` |  |
| - | `int` | `m_24` |  |
| - | `unsigned` | `m_28` |  |
| - | `int` | `m_2c` |  |
| - | `unsigned char` | `m_30` |  |
| - | `char` | `m_pad_31[3]` |  |
| - | `int` | `m_34` |  |
| - | `int` | `m_38` |  |
| - | `int` | `m_3c` |  |
| - | `__int64` | `m_40` |  |
| - | `__int64` | `m_48` |  |
| - | `__int64` | `m_50` |  |
| - | `int` | `m_58` |  |
| - | `int` | `m_5c` |  |
| - | `int` | `m_60` |  |
| - | `int` | `m_64` |  |
| - | `int` | `m_68` |  |
| - | `int` | `m_6c` |  |
| - | `int` | `m_70` |  |
| - | `char` | `m_pad_74[12]` |  |
| - | `__int64` | `m_80` |  |
| - | `__int64` | `m_88` |  |
| - | `__int64` | `m_90` |  |
| - | `int` | `m_98` |  |
| - | `int` | `m_9c` |  |
| - | `int` | `m_a0` |  |
| - | `int` | `m_a4` |  |
| - | `__int64` | `m_a8` |  |
| - | `int` | `m_b0` |  |
| - | `int` | `m_b4` |  |
| +0xb8 | `CStringW` | `m_strB8` |  |
| - | `__int64` | `m_c0` |  |
| - | `int` | `m_c8` |  |
| - | `unsigned short` | `m_cc` |  |
| - | `char` | `m_pad_ce[2]` |  |
| - | `int` | `m_d0` |  |
| - | `bool` | `m_d4` |  |
| - | `char` | `m_pad_d5[3]` |  |
| - | `int` | `m_d8` |  |
| - | `int` | `m_dc` |  |
| +0xe0 | `CStringW` | `m_strE0` |  |
| +0xe8 | `MS2Ptr<CItemData>` | `m_spData` | (the pointer is at +0xf0):<br>the item's table row |
| +0xf8 | `MS2Ptr<CItemStatus>` | `m_spStatus` | enchant/status block<br>(CItemStatus, 0x48) |
| +0x108 | `MS2Ptr<`<br>`Unk_UserProxyItemData>` | `m_spProxy` |  |
| +0x118 | `MS2Ptr<CItemUgc>` | `m_spUgc` | (CItemUgc, 0xd8) |
| +0x128 | `MS2Ptr<CItemGem>` | `m_spGem` | (CItemGem, 0x28) |
| +0x138 | `MS2Ptr<CItemTransfer>` | `m_spTransfer` | (CItemTransfer, 0x58) |
| +0x148 | `MS2Ptr<`<br>`CItemCustomMusicScore>` | `m_spMusic` | (0x78) |
| +0x158 | `MS2Ptr<CItemSocket>` | `m_spSocket` | (CItemSocket, 0xf0) |
| +0x168 | `MS2Ptr<CItemCoupleInfo>` | `m_spCouple` | (CItemCoupleInfo, 0x30) |
| +0x178 | `MS2Ptr<CItemTransfer:`<br>`:CItemBinding>` | `m_spBinding` | (CItemTransfer::CItemBinding,<br>0x28) |
| +0x188 | `Unk_ItemSlot188` | `m_slot188` | (ctor 0x14052c0d0 zeroes<br>+8; dtor 0x14027e150) |
| - | `unsigned char` | `m_198` |  |
| - | `char` | `m_pad_199[3]` |  |
| - | `int` | `m_19c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CItem` | - | `virtual ~CItem()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3(int)` |
| 4 | own | `vfunc_4` | - | `virtual int vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5(bool)` |

### Vftable `0x142d57838` · subobject +0x0 · 6 slots

COL `0x14323abc8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14052cf00` | `CItem::~CItem` | yes |
| 1 | `0x140524240` | `CItem::vfunc_1` | yes |
| 2 | `0x1405268c0` | `CItem::vfunc_2` | yes |
| 3 | `0x140526d80` | `CItem::vfunc_3` | yes |
| 4 | `0x140526dc0` | `CItem::vfunc_4` | yes |
| 5 | `0x14052b120` | `CItem::vfunc_5` | yes |

Vftable symbol(s): `??_7CItem@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/cashcallmanager.cpp:44`, `src/ms2/client/ms2/itemcustomizecontroller_4.cpp:55`, `src/ms2/client/ms2/magicdata.cpp:829`, `src/ms2/client/ms2/nifmodel.cpp:108`, `src/ms2/client/ms2/uiattendgiftdialog.cpp:80`, `src/ms2/client/ms2/uidteventdialog.cpp:77`, `src/ms2/client/ms2/uidungeonrewarddialog.cpp:226`

## CItemData

**class** · size 0x390 (pin) · bases `CPtred`, `CValidData<CItemData>`, `CObjectCount<CItemData>` (source) · vftable `0x142d598e0` (base subobject) · source `src/ms2/placeholder/citemdata.h:333` · status partial

RTTI `and` · TD `0x143a5d1d0` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, rtti-vftables

> // CItemData, RTTI and 0x390 allocation/layout from itemdata.cpp.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CObjectCount<class`<br>`CItemData>` | 32 | -1 | 0 | 0 | 64 | yes |
| 3 | `CValidData<class`<br>`CItemData>` | 24 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `int` | `id` |  |
| +0x24 | `int` | `type` | <property type> |
| +0x28 | `int` | `subtype` |  |
| +0x2c | `int` | `iconCode` |  |
| +0x30 | `int` | `itemGroup` |  |
| +0x34 | `int` | `skinType` |  |
| +0x38 | `int` | `rank` |  |
| +0x3c | `int` | `itemPreset` | <tool itemPreset> |
| +0x40 | `int` | `originID` | <basic originID> |
| +0x44 | `int` | `stringTag` | <basic stringTag><br>(looked up in the<br>string tag table) |
| +0x48 | `int` | `param1` |  |
| +0x4c | `int` | `param2` |  |
| +0x50 | `ItemSkill` | `skill` | <skill skillID<br>skillLevel> |
| +0x58 | `bool` | `bPCBang` | <PCBang> |
| +0x5c | `int` | `constantID` | <option constantID> |
| +0x60 | `int` | `randomID` |  |
| +0x64 | `int` | `optionLevel` | (default 1) |
| +0x68 | `int` | `optionLevelFactor` |  |
| +0x70 | `ItemProperty` | `property` | <property> block |
| +0x108 | `ItemMaterial` | `material` | <material> |
| +0x110 | `ItemPeriod` | `period` | <usePeriod ...> |
| +0x138 | `ItemLimit` | `limit` | <limit ...> |
| +0x1a8 | `ItemInstallData` | `install` | <install> (CItemData<br>operator!= 0x14053c170<br>compares it with<br>0x140548aa0) |
| +0x208 | `ItemUccMesh` | `cubeTextureName` | <ucc mesh>, read by<br>CNifCubeGuide::FUN_1410b0680 |
| +0x210 | `ItemEffect` | `effect` | <effect ...> |
| +0x240 | `ItemFusion` | `fusion` | <fusion> |
| +0x248 | `ItemAdditionalEffect` | `additionalEffect` | <AdditionalEffect> |
| +0x290 | `ItemFunction` | `function` | <function ...> |
| +0x380 | `MS2Ptr<ItemModelData>` | `model` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CItemData` | `0x14053b730` | `virtual ~CItemData()` |

### Vftable `0x142d598e0` · subobject +0x0 · 1 slots

COL `0x14323b640` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140541480` | `CItemData::~CItemData` | yes |

### Vftable `0x142d598f0` · subobject +0x18 · 1 slots

COL `0x14323b7c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405413b0` | `CItemData::~CItemData` | yes |

Vftable symbol(s): `??_7CItemData@@6BCPtred@@@`, `??_7CItemData@@6B?$CValidData@VCItemData@@@@@`

*Other unit-local views:* `src/ms2/client/ms2/cashinventorybag.cpp:108`, `src/ms2/client/ms2/uibootypopup.cpp:42`, `src/ms2/client/ms2/uisnowmaneventdialog.cpp:68`, `src/ms2/commonfiles/banktable.cpp:49`

## CItemEnchantUtil

**class** · size 0x50 (pin) · bases `TSingleton<CItemEnchantUtil>` (source) · vftable `0x142d609e8` · source `src/ms2/placeholder/citemenchantutil.h:11` · status partial

RTTI `CItemEnchantUtil` · TD `0x143a5de68` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // citemenchantutil.h - PLACEHOLDER for CItemEnchantUtil (RTTI .?AVCItemEnchantUtil@@, 0x50 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CItemEnchantUtil>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `std::vector<int>` | `m_rates8` |  |
| +0x20 | `std::vector<int>` | `m_rates20` |  |
| +0x38 | `std::vector<int>` | `m_rates38` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CItemEnchantUtil` | `0x140594350` | `virtual`<br>`~CItemEnchantUtil()` |

### Vftable `0x142d609e8` · subobject +0x0 · 1 slots

COL `0x14323caa8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140594ff0` | `CItemEnchantUtil::~CItemEnchantUtil` | yes |

Vftable symbol(s): `??_7CItemEnchantUtil@@6B@`

## CItemExtraData

**class** · size 0x58 (pin) · bases `CPtred` (source) · vftable `0x142d61678` · source `src/ms2/placeholder/citemextradata.h:30` · status partial

RTTI `table` · TD `0x143a5e080` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

> // CItemExtraData: RTTI table 0x142d61678, allocation size 0x58 in 0x14053e6c0. The per-item colouring state of an item

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nIndex` | the colour slot cycling now<br>(m_bMulti) |
| +0x1c | `int` | `m_nPick` | the preset picked at random<br>(-1) |
| +0x20 | `bool` | `m_bMulti` | one colour slot per preset<br>(m_colors) |
| +0x24 | `unsigned` | `m_nNextTick` | the tick of the next cycle<br>step |
| +0x28 | `int` | `m_nKind` | 0 plain, 1 decal, 2 hair, 3<br>cap |
| +0x30 | `ColorPtr` | `m_spColor` |  |
| +0x40 | `std::vector<ColorPtr>` | `m_colors` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CItemExtraData` | - | `virtual ~CItemExtraData()` |
| 1 | own | `vfunc_1` | - | `virtual int vfunc_1(const`<br>`CItemExtraData*)` |
| 2 | own | `vfunc_2` | - | `virtual int vfunc_2(const`<br>`CItemExtraData*)` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3(const`<br>`CItemExtraData*)` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4(`<br>`CItemData*)` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5(`<br>`COutputStream&)` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6(`<br>`CInputStream&)` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7(`<br>`COutputStream&)` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8(`<br>`CInputStream&)` |

### Vftable `0x142d61678` · subobject +0x0 · 9 slots

COL `0x14323d090` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14059d030` | `CItemExtraData::~CItemExtraData` | yes |
| 1 | `0x140598f70` | `CItemExtraData::vfunc_1` | yes |
| 2 | `0x140598ff0` | `CItemExtraData::vfunc_2` | yes |
| 3 | `0x1405990c0` | `CItemExtraData::vfunc_3` | yes |
| 4 | `0x140599050` | `CItemExtraData::vfunc_4` | yes |
| 5 | `0x1405991e0` | `CItemExtraData::vfunc_5` | yes |
| 6 | `0x140599250` | `CItemExtraData::vfunc_6` | yes |
| 7 | `0x1405992d0` | `CItemExtraData::vfunc_7` | yes |
| 8 | `0x140599340` | `CItemExtraData::vfunc_8` | yes |

Vftable symbol(s): `??_7CItemExtraData@@6B@`

## CItemGemPropertyTable

**class** · size 0xa8 (pin) · bases `TSingleton<CItemGemPropertyTable>`, `CValidData<CItemGemPropertyTable>` (source) · vftable `0x142d63510` (base subobject) · source `src/ms2/placeholder/citemgempropertytable.h:23` · status partial

RTTI `CItemGemPropertyTable` · TD `0x143a5e4b0` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // citemgempropertytable.h - CItemGemPropertyTable (RTTI .?AVCItemGemPropertyTable@@, 0xa8 bytes). NOT an original header

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CItemGemPropertyTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CItemGemPropertyTable>` | 8 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` | DAT_143aafd10 |
| +0x10 | `CLockCriticalSection` | `m_lock` |  |
| +0x40 | `ATL::CAtlArray<MS2Ptr<`<br>`CCacheData> >` | `m_caches` | one per loaded xml (path,<br>write time) |
| +0x60 | `ATL::CAtlMap<int,`<br>`MS2Ptr<CGemDataBase> >` | `m_gems` | gem id -> row |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CItemGemPropertyTable` | `0x1405abdc0` | `virtual`<br>`~CItemGemPropertyTable(`<br>`)` |

### Vftable `0x142d63510` · subobject +0x0 · 1 slots

COL `0x14323dd08` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405af940` | `CItemGemPropertyTable::`<br>`~CItemGemPropertyTable` | yes |

### Vftable `0x142d63520` · subobject +0x8 · 1 slots

COL `0x14323de58` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405af770` | `CItemGemPropertyTable::`<br>`~CItemGemPropertyTable` | yes |

Vftable symbol(s): `??_7CItemGemPropertyTable@@6B?$TSingleton@VCItemGemPropertyTable@@@@@`, `??_7CItemGemPropertyTable@@6B?$CValidData@VCItemGemPropertyTable@@@@@`

## CItemMergeOption

**class** · size 0xb0 (pin) · bases `CPtred` (source) · vftable `0x142d65268` · source `src/ms2/placeholder/citemmergeoptionproxy.h:92` · status full

RTTI `CItemMergeOption` · TD `0x143a5ea48` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nNormal` | the stat id of a normal<br>option, -1 for a special<br>one |
| +0x1c | `int` | `m_nSpecial` | the special ability id (0<br>for a normal option) |
| +0x20 | `CItemMergeOptionVariation` | `m_kFirst` | the whole range (first min<br>.. last max) |
| +0x48 | `CItemMergeOptionVariation` | `m_kSecond` | the range of the rolled<br>step (see Data::LoadXml) |
| +0x70 | `CItemMergeOptionVariation` | `m_kThird` | the last step |
| +0x98 | `MergePoolRecord<`<br>`CItemMergeOptionVariation>` | `m_pool` |  |

### Vftable `0x142d65268` · subobject +0x0 · 1 slots

COL `0x14323eea8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405c4fd0` | `CItemMergeOption::~CItemMergeOption` | - |

Vftable symbol(s): `??_7CItemMergeOption@@6B@`

## CItemMergeOptionData

**class** · size 0x80 (pin) · bases `CPtred` (source) · vftable `0x142d65278` · source `src/ms2/placeholder/citemmergeoptionproxy.h:107` · status partial

RTTI `CItemMergeOptionData` · TD `0x143a5e9b8` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nId` | the part id of the slot |
| +0x20 | `ATL::CAtlArray<unsigned>` | `m_aPartLimit` | "partLimit" |
| +0x40 | `MergePoolRecord<`<br>`CItemMergeOption>` | `m_pool` |  |
| +0x58 | `ATL::CAtlArray<MS2Ptr<`<br>`CItemMergeOption> >` | `m_aOptions` | the <slot>'s <option>s |
| +0x78 | `int` | `m_nProbVer` | "probVer" |
| - | `int` | `m_pad_7c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CItemMergeOptionData` | `0x1405bf410` | `virtual`<br>`~CItemMergeOptionData(`<br>`)` |

### Vftable `0x142d65278` · subobject +0x0 · 1 slots

COL `0x14323ed28` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405c5010` | `CItemMergeOptionData::~CItemMergeOptionData` | yes |

Vftable symbol(s): `??_7CItemMergeOptionData@@6B@`

## CItemMergeOptionProxy

**class** · size 0x100 (pin) · bases `CPtred` (source) · vftable `0x142d65258` · source `src/ms2/placeholder/citemmergeoptionproxy.h:124` · status full

RTTI `CItemMergeOptionProxy` · TD `0x143a5ea18` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_nMeso` | the price |
| +0x20 | `CIngredientContainer` | `m_ingredients` | the needed ingredients |
| +0x50 | `ATL::CAtlArray<int>` | `m_values` |  |
| +0x70 | `ATL::CAtlMap<`<br>`MergeNormalOption,`<br>`CItemMergeOptionVariation>` | `m_normal` | normal stat ranges |
| +0xb8 | `ATL::CAtlMap<`<br>`MergeSpecialOption,`<br>`CItemMergeOptionVariation>` | `m_special` | special ability ranges |

### Vftable `0x142d65258` · subobject +0x0 · 1 slots

COL `0x14323ee28` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405c5050` | `CItemMergeOptionProxy::`<br>`~CItemMergeOptionProxy` | - |

Vftable symbol(s): `??_7CItemMergeOptionProxy@@6B@`

## CItemMergeOptionTable

**class** · size 0x20 (pin) · bases `TSingleton<CItemMergeOptionTable>`, `CValidData<CItemMergeOptionTable>` (source) · vftable `0x142d652a8` (base subobject) · source `src/ms2/placeholder/citemmergeoptiontable.h:18` · status partial

RTTI `CItemMergeOptionTable` · TD `0x143a5e988` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // citemmergeoptiontable.h - CItemMergeOptionTable (RTTI .?AVCItemMergeOptionTable@@, 0x20 bytes), the item merge option

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CItemMergeOptionTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CItemMergeOptionTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` | the "initialized" flag of<br>CValidData |
| +0x10 | `std::map<std::pair<int,`<br>`int>, DataPtr>` | `m_data` | (item category, part) -><br>slot data |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CItemMergeOptionTable` | `0x1405bfc10` | `virtual`<br>`~CItemMergeOptionTable(`<br>`)` |

### Vftable `0x142d652a8` · subobject +0x0 · 1 slots

COL `0x14323ef28` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405c5090` | `CItemMergeOptionTable::`<br>`~CItemMergeOptionTable` | yes |

### Vftable `0x142d652b8` · subobject +0x8 · 1 slots

COL `0x14323f078` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405c4df8` | `CItemMergeOptionTable::`<br>`~CItemMergeOptionTable` | yes |

Vftable symbol(s): `??_7CItemMergeOptionTable@@6B?$TSingleton@VCItemMergeOptionTable@@@@@`, `??_7CItemMergeOptionTable@@6B?$CValidData@VCItemMergeOptionTable@@@@@`

## CItemMergeOptionVariation

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142d65248` · source `src/ms2/placeholder/citemmergeoptionproxy.h:38` · status full

RTTI `CItemMergeOptionVariation` · TD `0x143a5e9e8` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `Unk_MergeRange` | `m_range` |  |
| +0x20 | `int` | `m_nIndex` | the step of the <slot> the range<br>belongs to |
| - | `int` | `m_pad_24` |  |

### Vftable `0x142d65248` · subobject +0x0 · 1 slots

COL `0x14323eda8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405c50d0` | `CItemMergeOptionVariation::`<br>`~CItemMergeOptionVariation` | - |

Vftable symbol(s): `??_7CItemMergeOptionVariation@@6B@`

## CItemRemakeOptionIngredient

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142de9a48` · source `src/ms2/placeholder/itemremakeoption.h:65` · status full

RTTI `CItemRemakeOptionIngredient` · TD `0x143a6e918` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI CItemRemakeOptionIngredient (0x28 bytes, vftable 0x142de9a48): the cost box of an option remake, filled by

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `MS2SvrPtr<CIngredientContainer>` | `m_spContainer` |  |

### Vftable `0x142de9a48` · subobject +0x0 · 1 slots

COL `0x143262bc0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b9a870` | `CItemRemakeOptionIngredient::`<br>`~CItemRemakeOptionIngredient` | - |

Vftable symbol(s): `??_7CItemRemakeOptionIngredient@@6B@`

*Other unit-local views:* `src/ms2/commonfiles/itemoptiondata_3.cpp:144`

## CItemRemakeOptionUtil::TStatInfo

**class** · size 0x28 (pin) · bases `CPtred` (source) · namespace `CItemRemakeOptionUtil` · vftable `0x142d69fc0` · source `src/ms2/placeholder/itemremakeoption.h:48` · status full

RTTI `TStatInfo` · TD `0x143a5fcb8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nKind` | 0 = stat, 1 = special stat |
| +0x1c | `int` | `m_nId` | the stat / special id |
| +0x20 | `int` | `m_nValue` |  |

### Vftable `0x142d69fc0` · subobject +0x0 · 1 slots

COL `0x143240138` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14061b190` | `TStatInfo::CItemRemakeOptionUtil::`<br>`~CItemRemakeOptionUtil` | - |

Vftable symbol(s): `??_7TStatInfo@CItemRemakeOptionUtil@@6B@`

## CItemRemakeScrollData

**class** · size 0x90 (pin) · bases `CPtred` (source) · vftable `0x142d69f60` · source `src/ms2/placeholder/citemremakescrolldata.h:16` · status partial

RTTI `CItemRemakeScrollData` · TD `0x143a5fc08` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // citemremakescrolldata.h - PLACEHOLDER for CItemRemakeScrollData (RTTI .?AVCItemRemakeScrollData@@, 0x90 bytes, base CPtred;

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned short` | `m_nLevelMin` | "minLv" |
| +0x1a | `unsigned short` | `m_nLevelMax` | "maxLv" |
| +0x1c | `int` | `m_nPetKind` | "onlyPet" nonzero: the<br>scroll is for pets |
| +0x20 | `ATL::CAtlArray<`<br>`unsigned>` | `m_arrSlots` | "slot" the equipment<br>slots (item scrolls) |
| +0x40 | `ATL::CAtlArray<`<br>`unsigned>` | `m_arrItemTypes` | "item" the allowed item<br>ids (empty: unrestricted) |
| +0x60 | `ATL::CAtlArray<`<br>`unsigned>` | `m_arrRanks` | "rank" the allowed ranks |
| +0x80 | `RemakeScrollOpValue` | `m_nLockOption` | "representOpValue" option<br>locking enabled |
| +0x84 | `RemakeScrollOpKind` | `m_nOptionKind` | "addOpKind" index for the<br>kind text (kind_x /<br>kind_o) |
| +0x88 | `RemakeScrollOpValue` | `m_nOptionValue` | "addOpValue" index for<br>the value text; 0: none |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CItemRemakeScrollData` | `0x1406154d0` | `virtual`<br>`~CItemRemakeScrollData(`<br>`)` |

### Vftable `0x142d69f60` · subobject +0x0 · 1 slots

COL `0x14323feb8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14061af50` | `CItemRemakeScrollData::`<br>`~CItemRemakeScrollData` | yes |

Vftable symbol(s): `??_7CItemRemakeScrollData@@6B@`

## CItemRemakeScrollTable

**class** · size 0xb0 (pin) · bases `TSingleton<CItemRemakeScrollTable>`, `CCacheData`, `CValidData<CItemRemakeScrollTable>` (source) · vftable `0x142d69f90` (base subobject) · source `src/ms2/placeholder/citemremakescrolltable.h:15` · status partial

RTTI `CItemRemakeScrollTable` · TD `0x143a5fbd8` · 3 RTTI vftables, 3 slots · flags: assumed-names, vtable-base-only, offsets-incomplete, rtti-vftables

> // citemremakescrolltable.h - PLACEHOLDER for CItemRemakeScrollTable (RTTI .?AVCItemRemakeScrollTable@@, 0xb0 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CItemRemakeScrollTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CCacheData` | 8 | -1 | 0 | 1 | 64 | yes |
| 3 | `CPtred` | 8 | -1 | 0 | 0 | 64 | - |
| 4 | `CValidData<class`<br>`CItemRemakeScrollTable>` | 48 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` | DAT_143aaff18 |
| +0x38 | `CLockCriticalSection` | `m_lock` |  |
| +0x68 | `ATL::CAtlMap<int,`<br>`CItemRemakeScrollDataPtr>` | `m_map` | id -> row |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CItemRemakeScrollTable` | `0x140615640` | `virtual`<br>`~CItemRemakeScrollTable(`<br>`)` |

### Vftable `0x142d69f90` · subobject +0x0 · 1 slots

COL `0x14323ff38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14061af90` | `CItemRemakeScrollTable::`<br>`~CItemRemakeScrollTable` | yes |

### Vftable `0x142d69fa0` · subobject +0x8 · 1 slots

COL `0x143240098` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14061ae2c` | `CItemRemakeScrollTable::`<br>`~CItemRemakeScrollTable` | yes |

### Vftable `0x142d69fb0` · subobject +0x30 · 1 slots

COL `0x1432400c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14061ae38` | `CItemRemakeScrollTable::`<br>`~CItemRemakeScrollTable` | yes |

Vftable symbol(s): `??_7CItemRemakeScrollTable@@6B?$TSingleton@VCItemRemakeScrollTable@@@@@`, `??_7CItemRemakeScrollTable@@6BCCacheData@@@`, `??_7CItemRemakeScrollTable@@6B?$CValidData@VCItemRemakeScrollTable@@@@@`

## CItemService

**class** · size 0x68 (pin) · bases `efd::ISystemService`, `TSingleton<CItemService>` (source) · vftable `0x142f10b58` (base subobject) · source `src/ms2/placeholder/citemservice.h:26` · status partial

RTTI `CItemService` · TD `0x143a8a780` · 2 RTTI vftables, 17 slots · flags: assumed-names, vtable-base-only, rtti-vftables

> // citemservice.h - PLACEHOLDER for CItemService (RTTI .?AVCItemService@@, 0x68 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::ISystemService` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 4 | `TSingleton<class`<br>`CItemService>` | 24 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `efd::Category` | `m_catGlobal` | the message service's<br>unique category |
| +0x30 | `efd::SmartPointer<efd:`<br>`:MessageService>` | `m_spMessages` |  |
| +0x38 | `ATL::CRBMap<unsigned`<br>`__int64, MS2Ptr<`<br>`CKfmModel> >` | `m_mapModels` | entity id -> loading KFM<br>model |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CItemService` | `0x141419ea0` | `virtual ~CItemService()` |
| 1 | own | `GetDisplayName` | `0x141419f30` | `virtual const char*`<br>`GetDisplayName() const` |
| 2 | own | `OnPreInit` | `0x14141b360` | `virtual efd::SyncResult`<br>`OnPreInit(efd::`<br>`IDependencyRegistrar*`<br>`pRegistrar)` |
| 3 | own | `OnInit` | `0x14141b3e0` | `virtual efd::AsyncResult`<br>`OnInit()` |
| 4 | own | `OnTick` | `0x14141b660` | `virtual efd::AsyncResult`<br>`OnTick()` |
| 5 | own | `OnShutdown` | `0x14141b680` | `virtual efd::AsyncResult`<br>`OnShutdown()` |

### Vftable `0x142f10b58` · subobject +0x0 · 16 slots

COL `0x143299930` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14141cb80` | `CItemService::DeleteThis` | - |
| 1 | `0x14141dc00` | `CItemService::IncRefCount` | - |
| 2 | `0x14141cb40` | `CItemService::DecRefCount` | - |
| 3 | `0x14141cec0` | `CItemService::GetRefCount` | - |
| 4 | `0x14141f2f0` | `CItemService::TypeCast` | - |
| 5 | `0x14141f2a0` | `CItemService::TypeCast` | - |
| 6 | `0x14141ce20` | `CItemService::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x14141caa0` | `CItemService::~CItemService` | yes |
| 9 | `0x14209cf70` | `efd::ISystemService::OnServiceRegistered` | - |
| 10 | `0x14209cf50` | `efd::ISystemService::OnPreInit` | - |
| 11 | `0x14141b360` | `CItemService::OnPreInit` | yes |
| 12 | `0x14141b3e0` | `CItemService::OnInit` | yes |
| 13 | `0x14141b660` | `CItemService::OnTick` | yes |
| 14 | `0x14141b680` | `CItemService::OnShutdown` | yes |
| 15 | `0x141419f30` | `CItemService::GetDisplayName` | yes |

### Vftable `0x142f10be0` · subobject +0x18 · 1 slots

COL `0x143299a40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14141c7f0` | `CItemService::~CItemService` | yes |

Vftable symbol(s): `??_7CItemService@@6BISystemService@efd@@@`, `??_7CItemService@@6B?$TSingleton@VCItemService@@@@@`

## CItemTransfer

**class** · size 0x58 (pin) · bases `CPtred` (source) · vftable `0x142d6c728` · source `src/ms2/placeholder/citem.h:18` · status partial

RTTI `CItemTransfer` · TD `0x143a602e8` · 1 RTTI vftables, 3 slots · flags: assumed-names, offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `class` | `CItemBinding` |  |
| +0x18 | `CItem*` | `m_pItem` | the owner item (not owned) |
| +0x20 | `unsigned` | `m_nRule` | transfer rule mask (0x4,<br>0x8, 0x10 tested) |
| +0x24 | `int` | `m_n24` |  |
| +0x28 | `int` | `m_nType` | the data record's transfer<br>type |
| +0x2c | `unsigned char` | `m_b2C` |  |
| +0x30 | `int` | `m_nCount` | remaining transfers |
| +0x34 | `int` | `m_nMax` | transfers used |
| +0x38 | `bool` | `m_b38` |  |
| +0x39 | `unsigned char` | `m_b39` |  |
| +0x3a | `unsigned char` | `m_b3A` |  |
| +0x3b | `unsigned char` | `m_b3B` |  |
| +0x3c | `unsigned char` | `m_b3C` |  |
| +0x3d | `unsigned char` | `m_b3D` |  |
| +0x3e | `unsigned char` | `m_b3E` |  |
| +0x3f | `unsigned char` | `m_b3F` |  |
| +0x40 | `unsigned char` | `m_b40` |  |
| +0x41 | `unsigned char` | `m_b41` |  |
| +0x42 | `unsigned char` | `m_b42` |  |
| +0x48 | `MS2Ptr<CItemBinding>` | `m_spBinding` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CItemTransfer` | `0x140634930` | `virtual ~CItemTransfer()` |
| 1 | own | `vfunc_1` | `0x140634d00` | `virtual void vfunc_1(`<br>`COutputStream&)` |
| 2 | own | `vfunc_2` | `0x140634e30` | `virtual void vfunc_2(`<br>`CInputStream&)` |

### Vftable `0x142d6c728` · subobject +0x0 · 3 slots

COL `0x143241070` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140635e80` | `CItemTransfer::~CItemTransfer` | yes |
| 1 | `0x140634d00` | `CItemTransfer::vfunc_1` | yes |
| 2 | `0x140634e30` | `CItemTransfer::vfunc_2` | yes |

Vftable symbol(s): `??_7CItemTransfer@@6B@`

## CJPPlatformProxy

**class** · size 0x80 (pin) · bases `CPlatformProxy` (source) · vftable `0x142da5dd0` · source `src/ms2/placeholder/cplatformproxy.h:114` · status partial

RTTI `CJPPlatformProxy` · TD `0x143a67630` · 1 RTTI vftables, 62 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPlatformProxy` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_28` |  |
| - | `int m_30, m_34,` | `m_38` |  |
| - | `__int64` | `m_40` |  |
| - | `CLockCriticalSection` | `m_lock` |  |
| - | `CString` | `m_78` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CJPPlatformProxy` | - | `virtual ~CJPPlatformProxy()`<br>`= default` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2(`<br>`CPlatformProxy *p)` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3(`<br>`COutputStream &s)` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4(`<br>`CInputStream &s)` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5(`<br>`COutputStream &s)` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6(`<br>`CInPacket &p)` |
| 8 | own | `vfunc_8` | - | `virtual __int64 vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9(__int64`<br>`p)` |
| 10 | own | `vfunc_10` | - | `virtual CString vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11(CString`<br>`p)` |
| 12 | own | `vfunc_12` | - | `virtual int vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13(int p)` |
| 14 | own | `vfunc_14` | - | `virtual int vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15(int p)` |
| 16 | own | `vfunc_16` | - | `virtual int vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17(int p)` |
| 18 | own | `vfunc_18` | - | `virtual __int64 vfunc_18()` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19(__int64`<br>`p)` |
| 28 | own | `vfunc_28` | - | `virtual __int64 vfunc_28()` |
| 33 | own | `vfunc_33` | - | `virtual __int64 vfunc_33()` |
| 58 | own | `vfunc_58` | - | `virtual CString vfunc_58()` |
| 59 | own | `vfunc_59` | - | `virtual void vfunc_59(CString`<br>`p)` |
| 60 | own | `vfunc_60` | - | `virtual int vfunc_60()` |
| 61 | own | `vfunc_61` | - | `virtual void vfunc_61(int p)` |

### Vftable `0x142da5dd0` · subobject +0x0 · 62 slots

COL `0x1432510d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1408f29f0` | `CJPPlatformProxy::~CJPPlatformProxy` | yes |
| 1 | `0x1408e7a20` | `CJPPlatformProxy::vfunc_1` | yes |
| 2 | `0x1408e7ac0` | `CJPPlatformProxy::vfunc_2` | yes |
| 3 | `0x1408e7ba0` | `CJPPlatformProxy::vfunc_3` | yes |
| 4 | `0x1408e7c90` | `CJPPlatformProxy::vfunc_4` | yes |
| 5 | `0x1408e7d70` | `CJPPlatformProxy::vfunc_5` | yes |
| 6 | `0x1408e7df0` | `CJPPlatformProxy::vfunc_6` | yes |
| 7 | `0x1408f4660` | `CPlatformProxy::vfunc_7` | yes |
| 8 | `0x1408f37e0` | `CJPPlatformProxy::vfunc_8` | yes |
| 9 | `0x1408f4450` | `CJPPlatformProxy::vfunc_9` | yes |
| 10 | `0x1408f35e0` | `CJPPlatformProxy::vfunc_10` | yes |
| 11 | `0x1408f4290` | `CJPPlatformProxy::vfunc_11` | yes |
| 12 | `0x1408f3570` | `CJPPlatformProxy::vfunc_12` | yes |
| 13 | `0x1408f4240` | `CJPPlatformProxy::vfunc_13` | yes |
| 14 | `0x1408f3540` | `CJPPlatformProxy::vfunc_14` | yes |
| 15 | `0x1408f41f0` | `CJPPlatformProxy::vfunc_15` | yes |
| 16 | `0x1408f3810` | `CJPPlatformProxy::vfunc_16` | yes |
| 17 | `0x1408f44b0` | `CJPPlatformProxy::vfunc_17` | yes |
| 18 | `0x1408f3500` | `CJPPlatformProxy::vfunc_18` | yes |
| 19 | `0x1408f4180` | `CJPPlatformProxy::vfunc_19` | yes |
| 20 | `0x1408f33e0` | `CPlatformProxy::vfunc_20` | yes |
| 21 | `0x1408f4080` | `CPlatformProxy::vfunc_21` | yes |
| 22 | `0x1408f31b0` | `CPlatformProxy::vfunc_22` | yes |
| 23 | `0x1408f3d80` | `CPlatformProxy::vfunc_23` | yes |
| 24 | `0x1408f3300` | `CPlatformProxy::vfunc_24` | yes |
| 25 | `0x1408f3fa0` | `CPlatformProxy::vfunc_25` | yes |
| 26 | `0x1408f3a50` | `CPlatformProxy::vfunc_26` | yes |
| 27 | `0x1408f40c0` | `CPlatformProxy::vfunc_27` | yes |
| 28 | `0x1408e7e80` | `CJPPlatformProxy::vfunc_28` | yes |
| 29 | `0x1408f4090` | `CPlatformProxy::vfunc_29` | yes |
| 30 | `0x1408f3af0` | `CPlatformProxy::vfunc_30` | yes |
| 31 | `0x1408f3a70` | `CPlatformProxy::vfunc_31` | yes |
| 32 | `0x1408f4100` | `CPlatformProxy::vfunc_32` | yes |
| 33 | `0x1408e7ec0` | `CJPPlatformProxy::vfunc_33` | yes |
| 34 | `0x1408f40d0` | `CPlatformProxy::vfunc_34` | yes |
| 35 | `0x1408f3b00` | `CPlatformProxy::vfunc_35` | yes |
| 36 | `0x1408f4680` | `CPlatformProxy::vfunc_36` | yes |
| 37 | `0x1408f3a30` | `CPlatformProxy::vfunc_37` | yes |
| 38 | `0x1408f32e0` | `CPlatformProxy::vfunc_38` | yes |
| 39 | `0x1408f3f50` | `CPlatformProxy::vfunc_39` | yes |
| 40 | `0x1408f2fe0` | `CPlatformProxy::vfunc_40` | yes |
| 41 | `0x1408f3b90` | `CPlatformProxy::vfunc_41` | yes |
| 42 | `0x1408f3090` | `CPlatformProxy::vfunc_42` | yes |
| 43 | `0x1408f3c10` | `CPlatformProxy::vfunc_43` | yes |
| 44 | `0x1408f3110` | `CPlatformProxy::vfunc_44` | yes |
| 45 | `0x1408f3c80` | `CPlatformProxy::vfunc_45` | yes |
| 46 | `0x1408f3130` | `CPlatformProxy::vfunc_46` | yes |
| 47 | `0x1408f3cf0` | `CPlatformProxy::vfunc_47` | yes |
| 48 | `0x1408f3900` | `CPlatformProxy::vfunc_48` | yes |
| 49 | `0x1408f45b0` | `CPlatformProxy::vfunc_49` | yes |
| 50 | `0x1408f32d0` | `CPlatformProxy::vfunc_50` | yes |
| 51 | `0x1408f3f40` | `CPlatformProxy::vfunc_51` | yes |
| 52 | `0x1408f3860` | `CPlatformProxy::vfunc_52` | yes |
| 53 | `0x1408f4520` | `CPlatformProxy::vfunc_53` | yes |
| 54 | `0x1408f3160` | `CPlatformProxy::vfunc_54` | yes |
| 55 | `0x1408f3d20` | `CPlatformProxy::vfunc_55` | yes |
| 56 | `0x1408f3190` | `CPlatformProxy::vfunc_56` | yes |
| 57 | `0x1408f3d50` | `CPlatformProxy::vfunc_57` | yes |
| 58 | `0x1408f3350` | `CJPPlatformProxy::vfunc_58` | yes |
| 59 | `0x1408f3fd0` | `CJPPlatformProxy::vfunc_59` | yes |
| 60 | `0x1408f34c0` | `CJPPlatformProxy::vfunc_60` | yes |
| 61 | `0x1408f4130` | `CJPPlatformProxy::vfunc_61` | yes |

Vftable symbol(s): `??_7CJPPlatformProxy@@6B@`

---
[Class Atlas](Class-Atlas) · [Class Atlas - placeholder](Class-Atlas---placeholder)

