# Client gameplay (src/ms2/client/ms2) (U - U)

[Class Atlas](Class-Atlas) · [Class Atlas - client-ms2](Class-Atlas---client-ms2) · 565 classes.

The vftable tables are the exe RTTI slot tables, one per subobject offset. `In source` is yes when the target VA is an explicit source slot address or the symbol names a virtual declared by the source class. Source virtual declarations are kept on their own table; inherited slots are not repeated.

## Unk_MagicLinkPtr

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/magicdata.cpp:493` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad` |  |
| - | `Unk_MagicTag*` | `m_p` |  |

## Unk_MagicNode

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubecraft_1.cpp:186` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_MagicNode*` | `m_pNext` |  |
| - | `void*` | `m_pPrev` |  |
| - | `MS2Ptr<Unk_MagicTarget>` | `m_spData` |  |

## Unk_MagicNpc

**class** · size unknown · bases `Unk_MagicEntity` (source) · vftable unknown · source `src/ms2/client/ms2/magicdata.cpp:811` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MagicRowFlag

**struct** · size 0xc (comment) · vftable unknown · source `src/ms2/client/ms2/magicdata.cpp:420` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_nPad` |  |
| - | `int` | `m_nValue` |  |
| - | `int` | `m_nPad2` |  |

## Unk_MagicSkillRow

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/magicdata.cpp:423` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad00[0x28]` |  |
| +0x28 | `int` | `m_n28` | skill state key |
| - | `char` | `m_pad2c[4]` |  |
| +0x30 | `unsigned` | `m_nMagicId` | id into magicPath.xml |
| +0x34 | `int` | `m_n34` | target-tracking projectile |
| +0x38 | `int` | `m_n38` | aim type of the projectile |
| - | `char` | `m_pad3c[4]` |  |
| +0x40 | `int` | `m_n40` | spawn a hit marker |
| - | `char` | `m_pad44[0x58]` |  |
| +0x9c | `float` | `m_f9c` | height offset |
| - | `char` | `m_pada0[0x10]` |  |
| +0xb0 | `float` | `m_fb0` | height offset |
| +0xb4 | `Vector3` | `m_ptB4` | collision offset |
| +0xc0 | `float` | `m_fC0` | collision offset z |
| - | `char` | `m_padc4[8]` |  |
| +0xcc | `unsigned` | `m_nCC` | flags (2: sort the hits) |
| - | `char` | `m_padd0[0x30]` |  |
| +0x100 | `Unk_MagicRowFlag` | `m_flag100` | (+0x104: spawn the hit effect) |
| +0x10c | `int` | `m_n10c` |  |
| +0x110 | `int` | `m_n110` | hit count limit |
| - | `char` | `m_pad114[8]` |  |
| +0x11c | `int` | `m_n11c` | beam mode (0: from the caster,<br>1: chained, 2: along the aim) |
| +0x120 | `int` | `m_n120` |  |
| +0x124 | `Vector3` | `m_ptBox` | box collision size |
| +0x130 | `Vector3` | `m_ptBoxSize` | box collision extent (y, z) |
| - | `char` | `m_pad13c[0xc]` |  |
| +0x148 | `CString` | `m_str148` | end effect |
| +0x150 | `CString` | `m_str150` | end effect when the flight was<br>cut short |
| +0x158 | `CString` | `m_str158` | spawn effect |
| +0x160 | `CString` | `m_str160` | piercing hit effect |
| - | `char` | `m_pad168[0x18]` |  |
| +0x180 | `int` | `m_n180` | throttle key of the hit effect |
| - | `char` | `m_pad184[4]` |  |
| +0x188 | `CString` | `m_str188` | hit effect |
| - | `char` | `m_pad190[0xc]` |  |
| +0x19c | `char` | `m_b19c` | hit effect flag |
| - | `char` | `m_pad19d[3]` |  |
| +0x1a0 | `int` | `m_n1a0` | hit effect id (0: take it from<br>the worn weapon) |
| - | `char` | `m_pad1a4[0x5c]` |  |
| +0x200 | `int` | `m_n200` | entity type that is skipped |
| - | `char` | `m_pad204[0x6c]` |  |
| +0x270 | `CString` | `m_str270` | beam effect |

## Unk_MagicSlot

**struct** · size 0x28 (pin) · vftable unknown · source `src/ms2/client/ms2/magicdata.h:127` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `ATL::CAtlArray<Unk_MagicNodeLink*>` | `m_ids` |  |
| - | `int` | `m_nEffect` |  |

## Unk_MagicSrcPtr

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/magicdata.cpp:492` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad` |  |
| - | `Unk_SkillSrc*` | `m_p` |  |

## Unk_MagicTag

**struct** · size 0xd8 (pin) · bases `CPtred` (source) · vftable `0x142f5faf8` · source `src/ms2/client/ms2/scenestategame.cpp:5482` · status partial

flags: placeholder-name, unit-local-view

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned long long` | `m_nTagId` |  |
| +0x20 | `unsigned long long` | `m_nTagSub` |  |
| +0x28 | `int` | `m_nCasterId` |  |
| +0x2c | `int` | `m_nOwnerId` |  |
| +0x30 | `int` | `m_nTimeMode` |  |
| +0x38 | `MS2Ptr<SkillData>` | `m_spSkill` |  |
| +0x48 | `MS2Ptr<`<br>`Unk_SSGSkillLevel>` | `m_spLevel` |  |
| +0x58 | `int` | `m_nSrcLevel` |  |
| +0x5c | `int` | `m_nSrcIndex` |  |
| +0x60 | `Vector3` | `m_ptDir` |  |
| +0x70 | `Unk_MagicTagPtr` | `m_spLinked` | the cast this one<br>continues into |
| +0x80 | `int` | `m_n80` |  |
| +0x84 | `int` | `m_n84` |  |
| +0x88 | `int` | `m_nStartTick` |  |
| +0x8c | `int` | `m_n8c` |  |
| +0x90 | `ATL::CAtlMap<__int64,`<br>`int>` | `m_mapHit` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~Unk_MagicTag` | `0x141746cb0` | `virtual ~Unk_MagicTag() =`<br>`default` |

Vftable symbol(s): `??_7Unk_MagicTag@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/magicdata.cpp:496`

## Unk_MagicTagLookup

**struct** · size 0x8 (pin) · vftable unknown · source `src/ms2/client/ms2/magicdata.cpp:565` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_p` |  |

## Unk_MagicTagPtr

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/client/ms2/magicdata.h:97` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad` |  |
| - | `Unk_MagicTag*` | `m_p` |  |

## Unk_MagicTarget

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/cubecraft_1.cpp:184` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x40]` |  |

## Unk_MagicTargetList

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubecraft_1.cpp:187` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pHead` |  |

## Unk_MagicTime

**class** · size unknown · bases `CMainSystem` (source) · vftable unknown · source `src/ms2/client/ms2/magicdata.cpp:577` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MagicValPtr

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/client/ms2/magicdata.h:111` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad` |  |
| - | `void*` | `m_p` |  |

## Unk_MagicWorld

**class** · size unknown · bases `WorldService` (source) · vftable unknown · source `src/ms2/client/ms2/magicdata.cpp:571` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MagicXform

**struct** · size 0x34 (pin) · vftable unknown · source `src/ms2/client/ms2/magicdata.cpp:620` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_NiMatrix3` | `m_rotate` |  |
| - | `Unk_NiPoint3` | `m_translate` |  |
| - | `float` | `m_fScale` |  |

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:637`

## Unk_MaidConsts

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uimaiddialog.cpp:78` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_pad_00[0xa118]` |  |
| +0xa118 | `Unk_MaidLimitBox` | `m_maxChars1` |  |
| +0xa1c8 | `Unk_MaidLimitBox` | `m_maxChars2` |  |

## Unk_MaidLimitBox

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uimaiddialog.cpp:77` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m[0xb0]` |  |

## Unk_MaidWorld

**class** · size unknown · bases `WorldService` (source) · vftable unknown · source `src/ms2/client/ms2/uimaiddialog.cpp:68` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MailSendInfo

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uimaillistdialog.cpp:170` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CStringW` | `m_strReceiver` |  |
| - | `CStringW` | `m_strTitle` |  |
| - | `CStringW` | `m_strContent` |  |

## Unk_MakeupConfig

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/makeupcontroller.cpp:88` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0000[0x2de8]` |  |
| - | `Unk_MakeupConfigFloat` | `m_2de8` | wheel step |
| - | `Unk_MakeupConfigFloat` | `m_2e40` | drag scale |

## Unk_MakeupConfigFloat

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/makeupcontroller.cpp:87` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x58]` |  |

## Unk_MakeupCursor

**struct** · size unknown · bases `CWindowService` (source) · vftable unknown · source `src/ms2/client/ms2/makeupcontroller.cpp:84` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_MakeupListener

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/makeupcontroller.cpp:97` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0(`<br>`CItemCustomizeController* pController,`<br>`int nValue)` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1(`<br>`CItemCustomizeController* pController)` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2(`<br>`CItemCustomizeController* pController,`<br>`float fValue, int nIndex)` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3(`<br>`CItemCustomizeController* pController,`<br>`float fDegrees)` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4(`<br>`CItemCustomizeController* pController,`<br>`const NiPoint3& kPos)` |

## Unk_MakeupPlayer

**struct** · size unknown · bases `GameObject` (source) · vftable unknown · source `src/ms2/client/ms2/makeupcontroller.cpp:73` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_MakeupPreset

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/makeupcontroller.cpp:40` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x18]` |  |
| +0x18 | `float` | `m_fX` |  |
| +0x1c | `float` | `m_fY` |  |

## Unk_MakeupProxyData

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/makeupcontroller.cpp:56` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x58]` |  |
| +0x58 | `float` | `m_fX` |  |
| +0x5c | `float` | `m_fY` |  |
| +0x60 | `float` | `m_fScale` |  |
| +0x64 | `float` | `m_fAngle` |  |

## Unk_MapController

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uichaoslightdialog.cpp:93` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x58]` |  |
| - | `NiTexturingProperty::Map*` | `m_pMap` |  |

## Unk_MapIt

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/fieldpropertycli.cpp:49` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p` |  |

## Unk_MapPair

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/fieldpropertycli.cpp:50` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `a[4]` |  |

## Unk_MArray

**class** · size unknown · bases `ASArray` (source) · vftable unknown · source `src/ms2/client/ms2/uimasterydialog.cpp:142` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MasteryCraft

**struct** · size 0x14 (pin) · vftable unknown · source `src/ms2/client/ms2/uimasterydialog.h:34` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_nType` |  |
| - | `int` | `m_nTotal` |  |
| - | `int` | `m_nDone` |  |
| - | `int` | `m_nId` |  |
| - | `int` | `m_nPending` |  |

## Unk_MaterialEntry

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/ms2materialswapprocessor.cpp:24` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x540]` |  |
| - | `unsigned` | `m_nState` |  |

*Other unit-local views:* `src/ms2/client/ms2/ms2renderlistprocessor.cpp:67`, `src/ms2/client/ms2/statuseffectparam.cpp:51`, `src/ms2/unnamed/unit_1415154d0.cpp:22`

## Unk_MbConfig

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uimessenger.cpp:2624` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x60]` |  |
| - | `CString` | `m_strRoot` |  |

## Unk_MbKeys

**class** · size unknown · bases `CInputKeyHandler` (source) · vftable unknown · source `src/ms2/client/ms2/uimarketbilldialog.cpp:97` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MC

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_tail3.cpp:188` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `v[N + 1]` |  |

*Other unit-local views:* `src/ms2/unnamed/unit_14111eb90_treecomparatorconstructors.cpp:89`, `src/ms2/unnamed/unit_141121cf0_cubemapinformationserviceconstructorcomdats.cpp:85`

## Unk_MCastingBar

**class** · size unknown · bases `UICastingBar` (source) · vftable unknown · source `src/ms2/client/ms2/uimasterydialog.cpp:127` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_McCategoryEntry

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/uimeratmarketcommon.cpp:1210` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `MS2Ptr<CPtred>` | `m_sp18` |  |

## Unk_McConfig

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiitemmultiopenboxdialog.cpp:26` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0xa2e8]` |  |
| +0xa2e8 | `Unk_McConstVal` | `m_multiOpenMax` |  |

## Unk_McConsts

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/microgamemanagercli.cpp:61` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x3890]` |  |
| - | `Unk_McSlot` | `m_boxSeconds` |  |

## Unk_McConstVal

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiitemmultiopenboxdialog.cpp:25` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_0` |  |
| - | `void*` | `m_8` |  |

## Unk_McInventoryDialog

**class** · size unknown · bases `UIDialog` (source) · vftable unknown · source `src/ms2/client/ms2/uiitemmultiopenboxdialog.cpp:34` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_178[0x19c - 0x178]` |  |
| - | `unsigned` | `m_19c` |  |

## Unk_McMan

**class** · size unknown · bases `CMeratMarketMan` (source) · vftable unknown · source `src/ms2/client/ms2/uimeratmarketcommon.cpp:530` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_McMarket

**class** · size unknown · bases `CMeratMarketMan` (source) · vftable unknown · source `src/ms2/client/ms2/uimeratmarketcommon.cpp:142` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_McPayback

**class** · size unknown · bases `CUgcGetCostTable` (source) · vftable unknown · source `src/ms2/client/ms2/uimeratmarketcommon.cpp:793` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MCPPtr

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/ms2meshcullingprocess.cpp:11` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `MS2MeshCullingProcess*` | `m_p` |  |

## Unk_McSlot

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/microgamemanagercli.cpp:58` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_unknown` |  |

## Unk_McSortTabInfo

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/uimeratmarketcommon.cpp:1219` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x78 - 0x18]` |  |
| - | `bool` | `m_b78` |  |
| - | `bool` | `m_b79` |  |

## Unk_McTimeKey

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uimeratmarketcommon.cpp:980` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `a` |  |
| - | `int` | `b` |  |
| - | `void*` | `c` | a pointer-size id (a pointer member keeps /GS off, as<br>in the exe) |
| - | `__int64` | `d` |  |

## Unk_MCtl

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uimasterydialog.cpp:184` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3(int n)` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13()` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | - | `virtual void vfunc_18()` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20()` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22()` |
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23()` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24(bool b)` |

## Unk_McUi

**class** · size unknown · bases `CUIService` (source) · vftable unknown · source `src/ms2/client/ms2/uimeratmarketcommon.cpp:144` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MData

**class** · size unknown · bases `CMasteryTable` (source) · vftable unknown · source `src/ms2/client/ms2/actionkeyobject.cpp:402` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/uimasterydialog.cpp:149`

## Unk_MdCtl

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uimaidrecipelistdialog.cpp:113` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13()` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | - | `virtual void vfunc_18()` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20()` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22()` |
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23()` |
| 24 | own | `vfunc_24` | `0x1422c80c0` | `virtual void vfunc_24(bool`<br>`bInvalidate)` |

## Unk_MdEntry

**struct** · size 0x28 (pin) · vftable unknown · source `src/ms2/client/ms2/messengerdata.cpp:208` · status full

flags: placeholder-name, unit-local-view

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `unsigned` | `m_nKind` |  |
| +0x08 | `__int64` | `m_nId` |  |
| +0x10 | `CStringW` | `m_strImage` |  |
| +0x18 | `CStringW` | `m_strName` |  |
| +0x20 | `CStringW` | `m_strInfo` |  |

*Other unit-local views:* `src/ms2/client/ms2/uigroupmessenger.cpp:220`

## Unk_MdHomeDocs

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uimaidrecipelistdialog.cpp:1278` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `TiXmlDocument` | `m_docMerat` |  |
| - | `ATL::CAtlList<int>` | `m_snsMerat` |  |
| - | `TiXmlDocument` | `m_docPremium` |  |
| - | `ATL::CAtlList<int>` | `m_snsPremium` |  |
| - | `TiXmlDocument` | `m_docDesigners` |  |

## Unk_MdItemData

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/uimaidrecipelistdialog.cpp:149` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MdItemInfo

**class** · size unknown · bases `CItemData` (source) · vftable unknown · source `src/ms2/client/ms2/uimaidrecipelistdialog.cpp:749` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MdLayoutItem

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uimaidrecipelistdialog.cpp:960` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_sn` | the product sn |
| +0x04 | `int` | `m_index` | the slot |
| +0x08 | `bool` | `m_visible` |  |
| +0x09 | `bool` | `m_category` |  |
| +0x0a | `bool` | `m_editable` |  |

## Unk_MdLevels

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uimaidrecipelistdialog.cpp:139` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x5180]` |  |
| +0x5180 | `Unk_MdLevelInfo` | `m_5180` |  |

## Unk_MdMember

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/messengerdata.cpp:230` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_pad[0x18]` |  |
| - | `Unk_MdName` | `m_name` |  |
| - | `__int64` | `m_nOwner` |  |

## Unk_MdNames

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/messengerdata.cpp:47` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CStringW` | `m_strCurrent` |  |
| +0x08 | `ATL::CAtlList<CStringW>` | `m_names` |  |

## Unk_MdPlayer

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/messengerdata.cpp:77` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~Unk_MdPlayer` | - | `virtual ~Unk_MdPlayer()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13()` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | - | `virtual void vfunc_18()` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20()` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22()` |
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23()` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24()` |
| 25 | own | `vfunc_25` | - | `virtual void vfunc_25()` |
| 26 | own | `vfunc_26` | - | `virtual void vfunc_26()` |
| 27 | own | `vfunc_27` | - | `virtual void vfunc_27()` |
| 28 | own | `vfunc_28` | - | `virtual void vfunc_28()` |
| 29 | own | `vfunc_29` | - | `virtual void vfunc_29()` |
| 30 | own | `vfunc_30` | - | `virtual void vfunc_30()` |
| 31 | own | `vfunc_31` | - | `virtual void vfunc_31()` |
| 32 | own | `vfunc_32` | - | `virtual void vfunc_32()` |
| 33 | own | `vfunc_33` | - | `virtual void vfunc_33()` |
| 34 | own | `vfunc_34` | - | `virtual void vfunc_34()` |
| 35 | own | `vfunc_35` | - | `virtual void vfunc_35()` |
| 36 | own | `vfunc_36` | - | `virtual void vfunc_36()` |
| 37 | own | `vfunc_37` | - | `virtual void vfunc_37()` |
| 38 | own | `vfunc_38` | - | `virtual void vfunc_38()` |
| 39 | own | `vfunc_39` | - | `virtual void vfunc_39()` |
| 40 | own | `vfunc_40` | - | `virtual void vfunc_40()` |
| 41 | own | `vfunc_41` | - | `virtual void vfunc_41()` |
| 42 | own | `vfunc_42` | - | `virtual void vfunc_42()` |
| 43 | own | `vfunc_43` | - | `virtual void vfunc_43()` |
| 44 | own | `vfunc_44` | - | `virtual void vfunc_44()` |
| 45 | own | `vfunc_45` | - | `virtual void vfunc_45()` |
| 46 | own | `vfunc_46` | - | `virtual void vfunc_46()` |
| 47 | own | `vfunc_47` | - | `virtual void vfunc_47()` |
| 48 | own | `vfunc_48` | - | `virtual void vfunc_48()` |
| 49 | own | `vfunc_49` | - | `virtual void vfunc_49()` |
| 50 | own | `vfunc_50` | - | `virtual void vfunc_50()` |
| 51 | own | `vfunc_51` | - | `virtual void vfunc_51()` |
| 52 | own | `vfunc_52` | - | `virtual void vfunc_52()` |
| 53 | own | `vfunc_53` | - | `virtual void vfunc_53()` |
| 54 | own | `vfunc_54` | - | `virtual void vfunc_54()` |
| 55 | own | `vfunc_55` | - | `virtual void vfunc_55()` |
| 56 | own | `vfunc_56` | - | `virtual void vfunc_56()` |
| 57 | own | `vfunc_57` | - | `virtual void vfunc_57()` |
| 58 | own | `vfunc_58` | - | `virtual void vfunc_58()` |
| 59 | own | `vfunc_59` | - | `virtual void vfunc_59()` |
| 60 | own | `vfunc_60` | - | `virtual void vfunc_60()` |
| 61 | own | `vfunc_61` | - | `virtual void vfunc_61()` |
| 62 | own | `vfunc_62` | - | `virtual void vfunc_62()` |
| 63 | own | `vfunc_63` | - | `virtual void vfunc_63()` |
| 64 | own | `vfunc_64` | - | `virtual void vfunc_64()` |
| 65 | own | `vfunc_65` | - | `virtual void vfunc_65()` |
| 66 | own | `vfunc_66` | - | `virtual void vfunc_66()` |
| 67 | own | `vfunc_67` | - | `virtual void vfunc_67()` |
| 68 | own | `vfunc_68` | - | `virtual void vfunc_68()` |
| 69 | own | `vfunc_69` | - | `virtual void vfunc_69()` |
| 70 | own | `vfunc_70` | - | `virtual void vfunc_70()` |
| 71 | own | `vfunc_71` | - | `virtual void vfunc_71()` |
| 72 | own | `vfunc_72` | - | `virtual void vfunc_72()` |
| 73 | own | `vfunc_73` | - | `virtual void vfunc_73()` |
| 74 | own | `vfunc_74` | - | `virtual void vfunc_74()` |
| 75 | own | `vfunc_75` | - | `virtual void vfunc_75()` |
| 76 | own | `vfunc_76` | - | `virtual void vfunc_76()` |
| 77 | own | `vfunc_77` | - | `virtual CStringW vfunc_77()` |
| 78 | own | `vfunc_78` | - | `virtual unsigned short vfunc_78()` |

## Unk_MdShopPanel

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uimaidrecipelistdialog.cpp:826` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MdSrcA

**class** · size unknown · bases `CBuddy` (source) · vftable unknown · source `src/ms2/client/ms2/messengerdata.cpp:164` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MdSrcB

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/messengerdata.cpp:165` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_pad_00[0x28]` |  |
| +0x28 | `Unk_MdName` | `m_name` |  |
| +0x30 | `__int64` | `m_nId` |  |
| - | `unsigned char` | `m_pad_38[0x24]` |  |
| +0x5c | `unsigned short` | `m_nLevel` |  |
| - | `unsigned char` | `m_pad_5e[0xa]` |  |
| +0x68 | `int` | `m_nJob` |  |

## Unk_MdSrcC

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/messengerdata.cpp:177` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_pad_00[0x20]` |  |
| +0x20 | `Unk_MdNameC` | `m_name` |  |
| +0x28 | `__int64` | `m_nId` |  |
| - | `unsigned char` | `m_pad_30[4]` |  |
| +0x34 | `int` | `m_nClass` |  |
| - | `unsigned char` | `m_pad_38[4]` |  |
| +0x3c | `unsigned short` | `m_nLevel` |  |
| - | `unsigned char` | `m_pad_3e[0x11a]` |  |
| +0x158 | `int` | `m_nState` |  |

## Unk_MdSrcD

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/messengerdata.cpp:190` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_pad_00[0x18]` |  |
| +0x18 | `Unk_MdName` | `m_name` |  |
| +0x20 | `__int64` | `m_nId` |  |
| - | `unsigned char` | `m_pad_28[0x24]` |  |
| +0x4c | `unsigned short` | `m_nLevel` |  |
| - | `unsigned char` | `m_pad_4e[0xa]` |  |
| +0x58 | `int` | `m_nJob` |  |

## Unk_MdState

**struct** · size 0x58 (pin) · vftable unknown · source `src/ms2/client/ms2/messengerdata.cpp:59` · status full

flags: placeholder-name, unit-local-view

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `Unk_MdNames` | `m_names` |  |
| +0x38 | `int` | `m_n38` |  |
| +0x40 | `void*` | `m_p40` |  |
| +0x48 | `UIMessengerBrowser*` | `m_pChat` |  |
| +0x50 | `void*` | `m_p50` |  |

*Other unit-local views:* `src/ms2/client/ms2/uigroupmessenger.cpp:154`, `src/ms2/client/ms2/uitalkpanelsettingdialog.cpp:42`

## Unk_MdText

**class** · size unknown · bases `ASTextField` (source) · vftable unknown · source `src/ms2/client/ms2/uimaidrecipelistdialog.cpp:825` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MdTime

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/messengerdata.cpp:204` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned short` | `m_nTime` |  |
| - | `unsigned short` | `m_pad` |  |

## Unk_MenteeConfig

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/menteesearch.cpp:54` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[8]` |  |
| - | `Unk_MenteeBanFlags` | `m_8` |  |

## Unk_MenteeRole

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uimentoringmenteeregisterpage.cpp:94` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_nRole` |  |

## Unk_MentorActor

**class** · size unknown · bases `PC` (source) · vftable unknown · source `src/ms2/client/ms2/uimentoringrewardpage.cpp:39` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MentorActorV

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uimentoringmenteeregisterpage.cpp:28` · status partial

RTTI `unknown` · flags: placeholder-name, unit-local-view, size-unknown, no-fields

> // The player actor (RTTI unknown): slot 77 returns the character name.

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
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13()` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | - | `virtual void vfunc_18()` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20()` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22()` |
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23()` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24()` |
| 25 | own | `vfunc_25` | - | `virtual void vfunc_25()` |
| 26 | own | `vfunc_26` | - | `virtual void vfunc_26()` |
| 27 | own | `vfunc_27` | - | `virtual void vfunc_27()` |
| 28 | own | `vfunc_28` | - | `virtual void vfunc_28()` |
| 29 | own | `vfunc_29` | - | `virtual void vfunc_29()` |
| 30 | own | `vfunc_30` | - | `virtual void vfunc_30()` |
| 31 | own | `vfunc_31` | - | `virtual void vfunc_31()` |
| 32 | own | `vfunc_32` | - | `virtual void vfunc_32()` |
| 33 | own | `vfunc_33` | - | `virtual void vfunc_33()` |
| 34 | own | `vfunc_34` | - | `virtual void vfunc_34()` |
| 35 | own | `vfunc_35` | - | `virtual void vfunc_35()` |
| 36 | own | `vfunc_36` | - | `virtual void vfunc_36()` |
| 37 | own | `vfunc_37` | - | `virtual void vfunc_37()` |
| 38 | own | `vfunc_38` | - | `virtual void vfunc_38()` |
| 39 | own | `vfunc_39` | - | `virtual void vfunc_39()` |
| 40 | own | `vfunc_40` | - | `virtual void vfunc_40()` |
| 41 | own | `vfunc_41` | - | `virtual void vfunc_41()` |
| 42 | own | `vfunc_42` | - | `virtual void vfunc_42()` |
| 43 | own | `vfunc_43` | - | `virtual void vfunc_43()` |
| 44 | own | `vfunc_44` | - | `virtual void vfunc_44()` |
| 45 | own | `vfunc_45` | - | `virtual void vfunc_45()` |
| 46 | own | `vfunc_46` | - | `virtual void vfunc_46()` |
| 47 | own | `vfunc_47` | - | `virtual void vfunc_47()` |
| 48 | own | `vfunc_48` | - | `virtual void vfunc_48()` |
| 49 | own | `vfunc_49` | - | `virtual void vfunc_49()` |
| 50 | own | `vfunc_50` | - | `virtual void vfunc_50()` |
| 51 | own | `vfunc_51` | - | `virtual void vfunc_51()` |
| 52 | own | `vfunc_52` | - | `virtual void vfunc_52()` |
| 53 | own | `vfunc_53` | - | `virtual void vfunc_53()` |
| 54 | own | `vfunc_54` | - | `virtual void vfunc_54()` |
| 55 | own | `vfunc_55` | - | `virtual void vfunc_55()` |
| 56 | own | `vfunc_56` | - | `virtual void vfunc_56()` |
| 57 | own | `vfunc_57` | - | `virtual void vfunc_57()` |
| 58 | own | `vfunc_58` | - | `virtual void vfunc_58()` |
| 59 | own | `vfunc_59` | - | `virtual void vfunc_59()` |
| 60 | own | `vfunc_60` | - | `virtual void vfunc_60()` |
| 61 | own | `vfunc_61` | - | `virtual void vfunc_61()` |
| 62 | own | `vfunc_62` | - | `virtual void vfunc_62()` |
| 63 | own | `vfunc_63` | - | `virtual void vfunc_63()` |
| 64 | own | `vfunc_64` | - | `virtual void vfunc_64()` |
| 65 | own | `vfunc_65` | - | `virtual void vfunc_65()` |
| 66 | own | `vfunc_66` | - | `virtual void vfunc_66()` |
| 67 | own | `vfunc_67` | - | `virtual void vfunc_67()` |
| 68 | own | `vfunc_68` | - | `virtual void vfunc_68()` |
| 69 | own | `vfunc_69` | - | `virtual void vfunc_69()` |
| 70 | own | `vfunc_70` | - | `virtual void vfunc_70()` |
| 71 | own | `vfunc_71` | - | `virtual void vfunc_71()` |
| 72 | own | `vfunc_72` | - | `virtual void vfunc_72()` |
| 73 | own | `vfunc_73` | - | `virtual void vfunc_73()` |
| 74 | own | `vfunc_74` | - | `virtual void vfunc_74()` |
| 75 | own | `vfunc_75` | - | `virtual void vfunc_75()` |
| 76 | own | `vfunc_76` | - | `virtual void vfunc_76()` |
| 77 | own | `GetName` | - | `virtual CStringW GetName()` |

*Other unit-local views:* `src/ms2/client/ms2/uimentoringmentorpage.cpp:267`

## Unk_MentorClip

**class** · size unknown · bases `ASMovieClip` (source) · vftable unknown · source `src/ms2/client/ms2/uimentoringmenteepage.cpp:71` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MentorEntry

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/uimentoringmenteepage.cpp:25` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_pad_18[0x18]` |  |
| - | `unsigned __int64` | `m_30` |  |
| - | `CStringW` | `m_38` |  |
| - | `CStringW` | `m_40` |  |
| - | `CStringW` | `m_48` |  |
| - | `int` | `m_50` |  |
| - | `int` | `m_54` |  |
| - | `bool` | `m_58` |  |

*Other unit-local views:* `src/ms2/client/ms2/uimentoringmentorpage.cpp:69`

## Unk_MentorFlags

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiinvitementoringdialog.cpp:50` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p0` |  |
| - | `Unk_MentorFlag` | `flags` |  |

*Other unit-local views:* `src/ms2/client/ms2/uimentoringmenteepage.cpp:48`, `src/ms2/client/ms2/uimentoringmentorpage.cpp:92`, `src/ms2/client/ms2/uimentoringrewardpage.cpp:43`

## Unk_MentorInput

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uimentoringrewardpage.cpp:34` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual bool vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual unsigned char vfunc_1()` |

## Unk_MentorInstance

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uimentoringmentorpage.cpp:408` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_pad_00[0x18]` |  |
| +0x18 | `Unk_MentorProgress` | `m_progress` |  |

## Unk_MentorInstPtr

**class** · size 0x10 (pin) · vftable unknown · source `src/ms2/client/ms2/uimentoringmentorpage.cpp:421` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_0` |  |
| - | `void*` | `m_8` |  |

## Unk_MentorMissionScript

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uimentoringmentorpage.cpp:444` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MentorProgress

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uimentoringmentorpage.cpp:398` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual MS2Ptr<class CQuestData>`<br>`vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual int vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual int vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual __int64 vfunc_4()` |

## Unk_MentorPtr

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uimentoringrewardpage.h:13` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_0` |  |
| - | `T*` | `p` |  |

*Other unit-local views:* `src/ms2/commonfiles/mentor.h:14`, `src/ms2/unnamed/unit_1413a9df0_2.cpp:170`

## Unk_MentorQuest

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uimentoringmentorpage.cpp:386` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_pad_00[0x358]` |  |
| +0x358 | `int` | `m_nDay` |  |
| +0x360 | `CString` | `m_strIcon` |  |

## Unk_MentorQuestGlobal

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uimentoringmentorpage.cpp:441` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_0` |  |
| - | `void*` | `m_8` |  |
| - | `Unk_MentorQuestState` | `state` |  |

## Unk_MentorQuestState

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uimentoringmentorpage.cpp:433` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual Unk_MentorInstPtr vfunc_0(int`<br>`nQuest)` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual Unk_MentorInstPtr vfunc_3(int`<br>`nQuest)` |

## Unk_MentorRewards

**class** · size unknown · bases `MentoringDataTable` (source) · vftable unknown · source `src/ms2/client/ms2/uimentoringrewardpage.cpp:49` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MentorRole

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uimentoringmentorpage.cpp:298` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_nRole` |  |

## Unk_MentorSchedule

**class** · size unknown · bases `CGameEventValueMentoring` (source) · vftable unknown · source `src/ms2/client/ms2/uiinvitementoringdialog.cpp:44` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MentorScript

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uimentoringmenteepage.cpp:72` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/uimentoringmentorpage.cpp:101`

## Unk_MeratEquipEntry

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/asitemslot.cpp:1728` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `Unk_MeratOid` | `m_oid` |  |
| +0x28 | `int` | `m_nState` |  |
| +0x30 | `Unk_MeratPremium` | `m_premium` |  |
| +0x268 | `Unk_MeratUgc` | `m_ugc` |  |

*Other unit-local views:* `src/ms2/client/ms2/asequipicon.cpp:20`, `src/ms2/client/ms2/uiadpushlimiteddialog.cpp:70`, `src/ms2/client/ms2/uiavatarbase.cpp:2255`, `src/ms2/client/ms2/uiblueprintmarketdialog.cpp:140`, `src/ms2/client/ms2/uimeratmarketdialog.cpp:312`, `src/ms2/commonfiles/ugcdef.cpp:102`

## Unk_MeratFilter

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/asitemslot.cpp:1745` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/uimeratmarketdialog.cpp:313`

## Unk_MeratKeyState

**class** · size unknown · bases `CInputKeyHandler` (source) · vftable unknown · source `src/ms2/client/ms2/uiblueprintmarketdialog.cpp:128` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/uimeratmarketdialog.cpp:269`

## Unk_MeratMarketMan

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uimeratmarketdialog.cpp:321` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x38]` |  |
| +0x38 | `Unk_MmProductMap` | `m_productMap` |  |
| +0x68 | `Unk_MmSellerMap` | `m_sellers` |  |
| +0x98 | `Unk_MmHistoryMap` | `m_history` | the sellers I bought<br>from |
| - | `char` | `m_pad_c8[0x100 -`<br>`0xc8]` |  |
| +0x100 | `Unk_MmProductArray` | `m_shop` |  |
| - | `char` | `m_pad_120[0x1c4 -`<br>`0x120]` |  |
| +0x1c4 | `int` | `m_n1c4` | the seller notice days<br>(7) |
| - | `int` | `m_pad_1c8[2]` |  |
| +0x1d0 | `ATL::CAtlArray<`<br>`MS2Ptr<`<br>`CMeratMarketBasket>`<br>`>` | `m_basket` |  |
| - | `char` | `m_pad_1f0[0x228 -`<br>`0x1f0]` |  |
| +0x228 | `Unk_MmProductArray` | `m_premium` |  |
| +0x248 | `Unk_MmProductArray` | `m_second` |  |
| +0x268 | `int` | `m_nFlags` |  |
| - | `int` | `m_pad_26c` |  |
| +0x270 | `Unk_MmProductArray` | `m_products` |  |

## Unk_MeratOid

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/client/ms2/asitemslot.cpp:1522` · status full

flags: placeholder-name, unit-local-view

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nPremiumId` |  |
| +0x08 | `__int64` | `m_nUgcId` |  |

*Other unit-local views:* `src/ms2/client/ms2/uiadpushlimiteddialog.cpp:76`, `src/ms2/client/ms2/uimeratmarketdialog.cpp:315`

## Unk_MeratPremium

**class** · size 0x238 (pin) · vftable unknown · source `src/ms2/client/ms2/asitemslot.cpp:1561` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x18]` |  |
| +0x18 | `int` | `m_nSn` |  |
| - | `char` | `m_pad_1c[0x0c]` |  |
| +0x28 | `int` | `m_nType` | 3 limited, 6 home timed, 7<br>random payback, 8 random coupon |
| - | `char` | `m_pad_2c[0x10]` |  |
| +0x3c | `int` | `m_nSaleTag` | (2 special, 4 sale) |
| - | `char` | `m_pad_40[0x20]` |  |
| +0x60 | `CMsTime` | `m_tStart` |  |
| +0x70 | `CMsTime` | `m_tEnd` |  |
| - | `char` | `m_pad_80[0x08]` |  |
| +0x88 | `int` | `m_nBuyLimitKind` |  |
| +0x8c | `int` | `m_nBuyLimitArg` |  |
| +0x90 | `int` | `m_nBuyLimitCount` |  |
| +0x94 | `unsigned short` | `m_nBuyLimit94` |  |
| +0x96 | `unsigned short` | `m_nBuyLimit96` |  |
| - | `int` | `m_pad_98` |  |
| +0x9c | `int` | `m_nBg` |  |
| - | `char` | `m_pad_a0[0x08]` |  |
| +0xa8 | `int` | `m_nCoinShopId` |  |
| +0xac | `int` | `m_nItemGrade` |  |
| - | `char` | `m_pad_b0[0x10]` |  |
| +0xc0 | `int` | `m_nLimitCount` |  |
| - | `char` | `m_pad_c4[0x34]` |  |
| +0xf8 | `int` | `m_nAchieveId` |  |
| +0xfc | `int` | `m_nAchieveGrade` |  |
| - | `char` | `m_pad_100[0x6c]` |  |
| +0x16c | `int` | `m_nFirstSale` |  |
| - | `char` | `m_pad_170[0x08]` |  |
| +0x178 | `CMsTime` | `m_tSaleStart` |  |
| +0x188 | `CMsTime` | `m_tSaleEnd` |  |
| +0x198 | `CMsTime` | `m_tNextSale` |  |
| - | `int` | `m_pad_1a8` |  |
| +0x1ac | `unsigned int` | `m_nRandomSaleId` |  |
| +0x1b0 | `unsigned int` | `m_nCouponRate` |  |
| - | `char` | `m_pad_1b4[0x18]` |  |
| +0x1cc | `int` | `m_nSoldCount` |  |
| +0x1d0 | `int` | `m_nSoldCountHome` |  |
| - | `char` | `m_pad_1d4[0x64]` |  |

## Unk_MeratRecipeDialog

**class** · size unknown · bases `UIMaidRecipeListDialog` (source) · vftable unknown · source `src/ms2/client/ms2/uimeratmarketdialog.cpp:368` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MeratSound

**class** · size unknown · bases `CInstrumentManager` (source) · vftable unknown · source `src/ms2/client/ms2/uimeratmarketdialog.cpp:350` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MeratUgc

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/asitemslot.cpp:1664` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x20]` |  |
| +0x20 | `unsigned __int64` | `m_nAccountId` |  |
| +0x28 | `int` | `m_nSaleState` |  |
| +0x2c | `int` | `m_nItemId` |  |
| - | `int` | `m_pad_30` |  |
| +0x34 | `int` | `m_nGender` |  |
| - | `int` | `m_pad_38` |  |
| +0x3c | `int` | `m_nSaleCount` |  |
| - | `int` | `m_pad_40` |  |
| +0x44 | `int` | `m_nSaleCountTotal` |  |
| - | `char` | `m_pad_48[0x08]` |  |
| +0x50 | `__int64` | `m_nPrice` |  |
| - | `char` | `m_pad_58[0x10]` |  |
| +0x68 | `__int64` | `m_nPeriod` |  |
| +0x70 | `int` | `m_nResale` | (3 free resale) |
| - | `int` | `m_pad_74` |  |
| +0x78 | `__int64` | `m_nCreateTime` |  |
| - | `char` | `m_pad_80[0x38]` |  |
| +0xb8 | `unsigned __int64` | `m_nSellerCharId` |  |
| - | `char` | `m_pad_c0[0x10]` |  |
| +0xd0 | `CUgcItemLook` | `m_look` |  |
| +0x138 | `Unk_MeratUgcTemplate` | `m_template` |  |
| +0x1f8 | `int` | `m_nItemGrade` |  |

## Unk_MeratUgcTemplate

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/asitemslot.cpp:1649` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0xc0]` |  |

## Unk_MergeClip

**class** · size unknown · bases `ASMovieClip` (source) · vftable unknown · source `src/ms2/client/ms2/uiitemmergeoptiondialog.cpp:176` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MergeDialogAS

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uiitemmergeoptiondialog.cpp:178` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MergeFeature

**class** · size unknown · bases `CInputKeyHandler` (source) · vftable unknown · source `src/ms2/client/ms2/uiitemmergeoptiondialog.cpp:187` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MergePlayerCfg

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiitemmergeoptiondialog.cpp:216` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x69f8]` |  |
| - | `Common::Constants::Value<int>` | `m_talk` |  |

## Unk_MessageBoxActor

**class** · size unknown · bases `PCBase` (source) · vftable unknown · source `src/ms2/client/ms2/uimessagebox.cpp:336` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MessageBoxConsts

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uimessagebox.cpp:271` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0xc130]` |  |
| +0xc130 | `Unk_MessageBoxConstSlot` | `m_sellConfirmPrice` |  |
| - | `char` | `m_pad_c188[0xd2f8 - 0xc188]` |  |
| +0xd2f8 | `Unk_MessageBoxConstSlot` | `m_guideUrl` |  |
| - | `char` | `m_pad_d350[0x8]` |  |
| +0xd358 | `Unk_MessageBoxConstSlot` | `m_guideId` |  |

## Unk_MessageBoxConstSlot

**struct** · size 0x58 (comment) · vftable unknown · source `src/ms2/client/ms2/uimessagebox.cpp:270` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x58]` |  |

## Unk_MessageBoxContents

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uimessagebox.cpp:251` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_0` |  |
| - | `Unk_MessageBoxShutdown` | `m_shutdown` |  |

## Unk_MessageBoxEntity

**class** · size unknown · bases `ASGameEntity` (source) · vftable unknown · source `src/ms2/client/ms2/uimessagebox.cpp:155` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13()` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | - | `virtual void vfunc_18()` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20()` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22()` |
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23()` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24()` |
| 25 | own | `vfunc_25` | - | `virtual void vfunc_25()` |

## Unk_MessageBoxGameOption

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uimessagebox.cpp:266` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x10]` |  |
| - | `__time64_t` | `m_nFuncItemAsk` |  |
| - | `__time64_t` | `m_nCurrencyAsk` |  |

## Unk_MessageBoxGameOptions

**class** · size unknown · bases `CGameOption` (source) · vftable unknown · source `src/ms2/client/ms2/uimessagebox.cpp:267` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MessageBoxGuideDialog

**class** · size unknown · bases `UICartoonDialog` (source) · vftable unknown · source `src/ms2/client/ms2/uimessagebox.cpp:243` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MessageBoxKeys

**class** · size unknown · bases `CInputKeyHandler` (source) · vftable unknown · source `src/ms2/client/ms2/uimessagebox.cpp:179` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MessageBoxNameDialog

**class** · size unknown · bases `UICharacterListDialog` (source) · vftable unknown · source `src/ms2/client/ms2/uimessagebox.cpp:253` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MessageBoxPC

**class** · size unknown · bases `MyPC` (source) · vftable unknown · source `src/ms2/client/ms2/uimessagebox.cpp:337` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MessageBoxPt3

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uimessagebox.cpp:284` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float x, y,` | `z` |  |

## Unk_MessageBoxSkills

**class** · size unknown · bases `CSkillSystem` (source) · vftable unknown · source `src/ms2/client/ms2/uimessagebox.cpp:321` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MessageBoxSocket

**class** · size unknown · bases `CNetworkService` (source) · vftable unknown · source `src/ms2/client/ms2/uimessagebox.cpp:215` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MessageBoxSound

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uimessagebox.cpp:209` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1(int nUiId)` |

## Unk_MessageBoxStatic

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uimessageboxdata.h:38` · status partial

flags: placeholder-name, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `Unk_MsgPoint2` | `m_pos` |  |
| +0x08 | `Unk_MsgPoint2` | `m_stage` |  |
| +0x10 | `int` | `m_bSaved` |  |

## Unk_MessageBoxXform

**struct** · size 0x34 (pin) · vftable unknown · source `src/ms2/client/ms2/uimessagebox.cpp:286` · status full

flags: placeholder-name, unit-local-view

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `Unk_MessageBoxRot` | `m_rotate` |  |
| +0x24 | `Unk_MessageBoxPt3` | `m_translate` |  |
| +0x30 | `float` | `m_fScale` |  |

## Unk_MessageHook

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/windowservice.cpp:79` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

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
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13()` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | - | `virtual int vfunc_18(HWND, UINT,`<br>`WPARAM, LPARAM)` |

## Unk_MfCubeService

**class** · size unknown · bases `efd::ISystemService` (source) · vftable unknown · source `src/ms2/client/ms2/manufacturemanager.cpp:120` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/uimanufacturedialog.cpp:148`

## Unk_MfIngredient

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/manufacturemanager.cpp:53` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nCount` |  |
| +0x04 | `int` | `m_nRarity` |  |
| +0x08 | `unsigned` | `m_nItemId` |  |
| +0x0c | `int` | `m_nGroup` |  |

## Unk_MfMaidMsg

**struct** · size 0x40 (pin) · vftable unknown · source `src/ms2/client/ms2/manufacturemanager.cpp:60` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nMaidId` |  |
| - | `int` | `m_pad_04` |  |
| +0x08 | `CStringW` | `m_strSelectItem` |  |
| +0x10 | `CStringW` | `m_strCraftRequest` |  |
| +0x18 | `CStringW` | `m_strReceiveItem` |  |
| +0x20 | `CStringW` | `m_strReceiveJackpot` |  |
| +0x28 | `CStringW` | `m_strCraftCancel` |  |
| +0x30 | `CStringW` | `m_strNotEnoughIgd` |  |
| +0x38 | `CStringW` | `m_strExpired` |  |

## Unk_MfRecipe

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/manufacturemanager.cpp:104` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_pad_00[7]` |  |
| +0x1c | `int` | `m_nMeso` |  |
| - | `char` | `m_pad_20[0x38 - 0x20]` |  |
| +0x38 | `std::vector<Unk_MfValuePtr<`<br>`Unk_MfIngredient> >` | `m_aIngredients` |  |

## Unk_MfValuePtr

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/manufacturemanager.cpp:74` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad` |  |
| - | `T*` | `m_p` |  |

## Unk_MfWordTable

**class** · size unknown · bases `CReservedWordTable` (source) · vftable unknown · source `src/ms2/client/ms2/manufacturemanager.cpp:121` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MgDanceText

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/client/ms2/statemicrogame.cpp:119` · status full

flags: placeholder-name, unit-local-view

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CStringW` | `m_strAnim` | the motion of the stage |
| +0x08 | `CStringW` | `m_strMessage` | the message |

## Unk_MgPos

**class** · size 0xc (comment) · vftable unknown · source `src/ms2/client/ms2/statemicrogame.cpp:59` · status partial

flags: placeholder-name, unit-local-view, no-fields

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
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13()` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | - | `virtual Vector3 vfunc_18()` |

## Unk_MHouseRec

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/uimasterydialog.cpp:249` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[8]` |  |
| - | `unsigned short` | `m_nLevel` |  |

## Unk_MiConsts

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uimyinfodialog.cpp:165` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x9100]` |  |
| - | `unsigned` | `m_aStatCap[1]` |  |

## Unk_MidiDevice

**class** · size 0x290 (pin) · vftable unknown · source `src/ms2/client/ms2/midimessage.h:65` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `unsigned int` | `m_uDeviceId` |  |
| +0x08 | `HMIDIOUT` | `m_hMidiOut` |  |
| +0x10 | `Unk_MidiQueue` | `m_queues[16]` |  |

## Unk_MidiEvent

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/midimessage.h:42` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned int` | `m_time` |  |
| - | `unsigned int` | `m_msg` |  |

## Unk_MidiQueue

**class** · size 0x28 (pin) · vftable unknown · source `src/ms2/client/ms2/midimessage.h:49` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `std::deque<Unk_MidiEvent>` | `m_events` |  |

## Unk_MInvoker

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uimasterydialog.cpp:297` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MiPc

**class** · size unknown · bases `MyPC` (source) · vftable unknown · source `src/ms2/client/ms2/uimyinfodialog.cpp:116` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MiPlayer

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/mouseinteract.cpp:196` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x1338]` |  |
| - | `char` | `m_actionState[8]` |  |

## Unk_MiProxyObj

**class** · size unknown · bases `CProxyGameObject` (source) · vftable unknown · source `src/ms2/client/ms2/uimyinfodialog.cpp:185` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MiScore

**class** · size unknown · bases `Unk_IntTriple` (source) · vftable unknown · source `src/ms2/client/ms2/uimyinfodialog.cpp:179` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MiScript

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uimyinfodialog.cpp:124` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MLevelCtrl

**class** · size unknown · bases `Unk_MCtl` (source) · vftable unknown · source `src/ms2/client/ms2/uimasterydialog.cpp:203` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MmActor

**class** · size unknown · bases `GameObject` (source) · vftable unknown · source `src/ms2/client/ms2/uiminimapentity.cpp:2602` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MMapNode

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uimasterydialog.cpp:1989` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x18]` |  |
| - | `Unk_MMapNode*` | `m_pNext` |  |

## Unk_MMapRaw

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uimasterydialog.cpp:1990` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_MMapNode**` | `m_ppBins` |  |
| - | `unsigned __int64` | `m_nElements` |  |
| - | `unsigned int` | `m_nBins` |  |

## Unk_MmConfig

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/meratmarketman.cpp:224` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0[0x47c8]` |  |
| +0x47c8 | `Unk_MmConstSlot` | `m_sellerLimit` | the merat amount of a UGC<br>seller |
| +0x6aa8 | `Unk_MmConstSlot` | `m_pcBangLevel` | the PC bang level needed |

## Unk_MmConstSlot

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/meratmarketman.cpp:223` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[8]` |  |

## Unk_MmEnumSetter

**class** · size unknown · bases `ASObj` (source) · vftable unknown · source `src/ms2/client/ms2/uimeratmarketdialog.cpp:390` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MmFiles

**class** · size unknown · bases `CFileSystem` (source) · vftable unknown · source `src/ms2/client/ms2/uimeratmarketdialog.cpp:443` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MmGameConfig

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiminimapentity.cpp:164` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0xae70]` |  |
| +0xae70 | `Unk_MmConfig` | `m_colors` | NameTagColorFriendly |
| - | `char` | `m_pad_ae71[0xda48 -`<br>`0xae71]` |  |
| +0xda48 | `Unk_MmConfigValue` | `m_minimapCell` | MinimapScaleSkipSplitPixel |

## Unk_MmHouseNotice

**class** · size unknown · bases `UIBlueprintMarketDialog` (source) · vftable unknown · source `src/ms2/client/ms2/uimeratmarketdialog.cpp:499` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MMIdPacket6

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/mentoringmanager.h:85` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `protocol` |  |
| - | `__int64` | `id` |  |

## Unk_MMIdPacket7

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/mentoringmanager.h:91` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `protocol` |  |
| - | `__int64` | `id` |  |

## Unk_MmItemEvents

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/meratmarketman.cpp:185` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~Unk_MmItemEvents` | - | `virtual ~Unk_MmItemEvents()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1(void*`<br>`pItem)` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2(void*`<br>`pItem, bool b)` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3(void*`<br>`pItem, int n)` |

## Unk_MMListPacket2

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/mentoringmanager.h:72` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `protocol` |  |
| - | `ATL::CAtlArray<Unk_MentorPtr<CMentor> >` | `entries` |  |

## Unk_MMListPacket3

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/mentoringmanager.cpp:95` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `protocol` |  |
| - | `MentorArray` | `entries` |  |

## Unk_MmMusicScore

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/uimeratmarketdialog.cpp:416` · status partial

flags: placeholder-name, assumed-names, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_n18` |  |
| - | `int` | `m_n1c` | the instrument category of the score |
| - | `CStringW` | `m_str20` |  |
| - | `CStringW` | `m_str28` |  |
| - | `CString` | `m_str30` | the score text |

## Unk_MMNamePacket5

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/mentoringmanager.h:78` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `protocol` |  |
| - | `__int64` | `id` |  |
| - | `CStringW` | `name` |  |

## Unk_MMPairPacket15

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/mentoringmanager.cpp:121` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `protocol` |  |
| - | `ATL::CAtlArray<CMentorPairModePacket::`<br>`CPairMode>` | `entries` |  |

## Unk_MmPlayer

**class** · size unknown · bases `PC` (source) · vftable unknown · source `src/ms2/client/ms2/masterymanager.cpp:37` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MMPlayer

**class** · size unknown · bases `PC` (source) · vftable unknown · source `src/ms2/client/ms2/mentoringmanager.cpp:35` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MmQuestData

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiminimapentity.cpp:212` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual MS2Ptr<class CQuestData>`<br>`vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual int vfunc_1()` |

## Unk_MmQuestIconOptions

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiminimapentity.cpp:2086` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x20]` |  |
| +0x20 | `bool` | `m_epic` |  |
| +0x21 | `bool` | `m_world` |  |
| +0x22 | `bool` | `m_repeat` |  |

## Unk_MmQuestMgr

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/masterymanager.cpp:56` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x10]` |  |
| - | `Unk_MmQuests` | `m_10` |  |

## Unk_MMResultPacket1

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/mentoringmanager.cpp:89` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char protocol,` | `result` |  |
| - | `int` | `value` |  |

## Unk_MMResultPacket16

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/mentoringmanager.cpp:127` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char protocol,` | `result` |  |
| - | `int` | `value` |  |

## Unk_MmScaleInfo

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiminimapentity.cpp:1438` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_pad_00` |  |
| - | `float` | `m_fValue` |  |

## Unk_MmScript

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uiminimapentity.cpp:1943` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MmSellerInfo

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/uimeratmarketdialog.cpp:301` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_n18` |  |
| +0x20 | `__int64` | `m_nCharId` |  |
| +0x28 | `CStringW` | `m_strName` |  |
| +0x30 | `CString` | `m_strProfile` |  |

## Unk_MmTable

**class** · size unknown · bases `CMasteryTable` (source) · vftable unknown · source `src/ms2/client/ms2/masterymanager.cpp:45` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MMTwoIdPacket12

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/mentoringmanager.cpp:115` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `protocol` |  |
| - | `__int64 a,` | `b` |  |

## Unk_MMTwoValuePacket11

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/mentoringmanager.cpp:108` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `protocol` |  |
| - | `int a,` | `b` |  |
| - | `__int64` | `id` |  |

## Unk_MmUid

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/meratmarketman.cpp:156` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_n` |  |

## Unk_MMValuePacket10

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/mentoringmanager.cpp:101` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `protocol` |  |
| - | `int` | `value` |  |
| - | `__int64` | `id` |  |

## Unk_MmViewScope

**class** · size 0x18 (pin) · vftable unknown · source `src/ms2/client/ms2/uimeratmarketdialog.h:73` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `bool` | `m_bDebug` |  |
| +0x08 | `MS2Ptr<UIMeratMarketCommon::WeaponType>` | `m_spFilter` |  |

## Unk_MmWorld

**class** · size unknown · bases `WorldService` (source) · vftable unknown · source `src/ms2/client/ms2/uiminimapentity.cpp:148` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MObjSetter

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uimasterydialog.cpp:304` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_Mode

**class** · size unknown · bases `Unk_ActionKeyManager` (source) · vftable unknown · source `src/ms2/client/ms2/uicoupledanceeventdialog.cpp:64` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_ModelActor

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/kfmmodel_actor.h:5` · status partial

flags: placeholder-name, size-unknown, no-fields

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
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13()` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | - | `virtual void vfunc_18()` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20()` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22()` |
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23()` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24()` |
| 25 | own | `vfunc_25` | - | `virtual void vfunc_25()` |
| 26 | own | `vfunc_26` | - | `virtual void vfunc_26()` |
| 27 | own | `vfunc_27` | - | `virtual void vfunc_27()` |
| 28 | own | `vfunc_28` | - | `virtual void vfunc_28()` |
| 29 | own | `vfunc_29` | - | `virtual void vfunc_29()` |
| 30 | own | `vfunc_30` | - | `virtual void vfunc_30()` |
| 31 | own | `vfunc_31` | - | `virtual void vfunc_31()` |
| 32 | own | `vfunc_32` | - | `virtual void vfunc_32()` |
| 33 | own | `vfunc_33` | - | `virtual void vfunc_33()` |
| 34 | own | `vfunc_34` | - | `virtual void vfunc_34()` |
| 35 | own | `vfunc_35` | - | `virtual void vfunc_35()` |
| 36 | own | `vfunc_36` | - | `virtual void vfunc_36()` |
| 37 | own | `vfunc_37` | - | `virtual void vfunc_37()` |
| 38 | own | `vfunc_38` | - | `virtual void vfunc_38()` |
| 39 | own | `vfunc_39` | - | `virtual void vfunc_39()` |
| 40 | own | `vfunc_40` | - | `virtual void vfunc_40()` |
| 41 | own | `vfunc_41` | - | `virtual void vfunc_41()` |
| 42 | own | `vfunc_42` | - | `virtual void vfunc_42()` |
| 43 | own | `vfunc_43` | - | `virtual void vfunc_43()` |
| 44 | own | `vfunc_44` | - | `virtual void vfunc_44()` |
| 45 | own | `vfunc_45` | - | `virtual void vfunc_45()` |
| 46 | own | `vfunc_46` | - | `virtual void vfunc_46()` |
| 47 | own | `vfunc_47` | - | `virtual void vfunc_47()` |
| 48 | own | `vfunc_48` | - | `virtual int vfunc_48()` |
| 49 | own | `vfunc_49` | - | `virtual void vfunc_49()` |
| 50 | own | `vfunc_50` | - | `virtual void vfunc_50()` |
| 51 | own | `vfunc_51` | - | `virtual void vfunc_51()` |
| 52 | own | `vfunc_52` | - | `virtual void vfunc_52()` |
| 53 | own | `vfunc_53` | - | `virtual void vfunc_53()` |
| 54 | own | `vfunc_54` | - | `virtual void vfunc_54()` |
| 55 | own | `vfunc_55` | - | `virtual void vfunc_55()` |
| 56 | own | `vfunc_56` | - | `virtual void vfunc_56()` |
| 57 | own | `vfunc_57` | - | `virtual void vfunc_57()` |
| 58 | own | `vfunc_58` | - | `virtual void vfunc_58()` |
| 59 | own | `vfunc_59` | - | `virtual void vfunc_59()` |
| 60 | own | `vfunc_60` | - | `virtual void vfunc_60()` |
| 61 | own | `vfunc_61` | - | `virtual void vfunc_61()` |
| 62 | own | `vfunc_62` | - | `virtual void vfunc_62()` |
| 63 | own | `vfunc_63` | - | `virtual void vfunc_63()` |
| 64 | own | `vfunc_64` | - | `virtual void vfunc_64()` |
| 65 | own | `vfunc_65` | - | `virtual int vfunc_65()` |
| 66 | own | `vfunc_66` | - | `virtual void vfunc_66()` |
| 67 | own | `vfunc_67` | - | `virtual void vfunc_67()` |
| 68 | own | `vfunc_68` | - | `virtual void vfunc_68()` |
| 69 | own | `vfunc_69` | - | `virtual void vfunc_69()` |
| 70 | own | `vfunc_70` | - | `virtual void vfunc_70()` |
| 71 | own | `vfunc_71` | - | `virtual void vfunc_71()` |
| 72 | own | `vfunc_72` | - | `virtual void vfunc_72()` |
| 73 | own | `vfunc_73` | - | `virtual void vfunc_73()` |
| 74 | own | `vfunc_74` | - | `virtual void vfunc_74()` |
| 75 | own | `vfunc_75` | - | `virtual void vfunc_75()` |
| 76 | own | `vfunc_76` | - | `virtual void vfunc_76()` |
| 77 | own | `vfunc_77` | - | `virtual void vfunc_77()` |
| 78 | own | `vfunc_78` | - | `virtual void vfunc_78()` |
| 79 | own | `vfunc_79` | - | `virtual void vfunc_79()` |
| 80 | own | `vfunc_80` | - | `virtual void vfunc_80()` |
| 81 | own | `vfunc_81` | - | `virtual void vfunc_81()` |
| 82 | own | `vfunc_82` | - | `virtual void vfunc_82()` |
| 83 | own | `vfunc_83` | - | `virtual void vfunc_83()` |
| 84 | own | `vfunc_84` | - | `virtual void vfunc_84()` |
| 85 | own | `vfunc_85` | - | `virtual void vfunc_85()` |
| 86 | own | `vfunc_86` | - | `virtual void vfunc_86()` |
| 87 | own | `vfunc_87` | - | `virtual void vfunc_87()` |
| 88 | own | `vfunc_88` | - | `virtual void vfunc_88()` |
| 89 | own | `vfunc_89` | - | `virtual void vfunc_89()` |
| 90 | own | `vfunc_90` | - | `virtual void vfunc_90()` |
| 91 | own | `vfunc_91` | - | `virtual void vfunc_91()` |
| 92 | own | `vfunc_92` | - | `virtual void vfunc_92()` |
| 93 | own | `vfunc_93` | - | `virtual void vfunc_93()` |
| 94 | own | `vfunc_94` | - | `virtual void vfunc_94()` |
| 95 | own | `vfunc_95` | - | `virtual void vfunc_95()` |
| 96 | own | `vfunc_96` | - | `virtual void vfunc_96()` |
| 97 | own | `vfunc_97` | - | `virtual void vfunc_97()` |
| 98 | own | `vfunc_98` | - | `virtual void vfunc_98()` |
| 99 | own | `vfunc_99` | - | `virtual void vfunc_99()` |
| 100 | own | `vfunc_100` | - | `virtual void vfunc_100()` |
| 101 | own | `vfunc_101` | - | `virtual void vfunc_101()` |
| 102 | own | `vfunc_102` | - | `virtual void vfunc_102()` |
| 103 | own | `vfunc_103` | - | `virtual void vfunc_103()` |
| 104 | own | `vfunc_104` | - | `virtual void vfunc_104()` |
| 105 | own | `vfunc_105` | - | `virtual void vfunc_105()` |
| 106 | own | `vfunc_106` | - | `virtual void vfunc_106()` |
| 107 | own | `vfunc_107` | - | `virtual void vfunc_107()` |
| 108 | own | `vfunc_108` | - | `virtual void vfunc_108()` |
| 109 | own | `vfunc_109` | - | `virtual void vfunc_109()` |
| 110 | own | `vfunc_110` | - | `virtual void vfunc_110()` |
| 111 | own | `vfunc_111` | - | `virtual void vfunc_111()` |
| 112 | own | `vfunc_112` | - | `virtual void vfunc_112()` |
| 113 | own | `vfunc_113` | - | `virtual void vfunc_113()` |
| 114 | own | `vfunc_114` | - | `virtual void vfunc_114()` |
| 115 | own | `vfunc_115` | - | `virtual void vfunc_115()` |
| 116 | own | `vfunc_116` | - | `virtual void vfunc_116()` |
| 117 | own | `vfunc_117` | - | `virtual void vfunc_117()` |
| 118 | own | `vfunc_118` | - | `virtual void vfunc_118()` |
| 119 | own | `vfunc_119` | - | `virtual void vfunc_119()` |
| 120 | own | `vfunc_120` | - | `virtual void vfunc_120()` |
| 121 | own | `vfunc_121` | - | `virtual void vfunc_121()` |
| 122 | own | `vfunc_122` | - | `virtual void vfunc_122()` |
| 123 | own | `vfunc_123` | - | `virtual void vfunc_123()` |
| 124 | own | `vfunc_124` | - | `virtual void vfunc_124()` |
| 125 | own | `vfunc_125` | - | `virtual void vfunc_125()` |
| 126 | own | `vfunc_126` | - | `virtual void vfunc_126()` |
| 127 | own | `vfunc_127` | - | `virtual void vfunc_127()` |
| 128 | own | `vfunc_128` | - | `virtual void vfunc_128()` |
| 129 | own | `vfunc_129` | - | `virtual void vfunc_129()` |
| 130 | own | `vfunc_130` | - | `virtual void vfunc_130()` |
| 131 | own | `vfunc_131` | - | `virtual void vfunc_131()` |
| 132 | own | `vfunc_132` | - | `virtual void vfunc_132()` |
| 133 | own | `vfunc_133` | - | `virtual void vfunc_133()` |
| 134 | own | `vfunc_134` | - | `virtual void vfunc_134()` |
| 135 | own | `vfunc_135` | - | `virtual void vfunc_135()` |
| 136 | own | `vfunc_136` | - | `virtual void vfunc_136()` |
| 137 | own | `vfunc_137` | - | `virtual void vfunc_137()` |
| 138 | own | `vfunc_138` | - | `virtual void vfunc_138()` |
| 139 | own | `vfunc_139` | - | `virtual void vfunc_139()` |

## Unk_ModelViewCamera

**class** · size 0x30 (pin) · vftable unknown · source `src/ms2/client/ms2/uimodelview.h:11` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `NiPoint3` | `m_kPosition` |  |
| +0x0c | `NiPoint3` | `m_kTarget` |  |
| +0x18 | `float` | `m_fSpeed` | (distance per second of the zoom<br>animation) |
| +0x1c | `float` | `m_fMinDistance` |  |
| +0x20 | `float` | `m_fMaxDistance` |  |
| +0x24 | `float` | `m_fStep` |  |
| +0x28 | `int` | `m_nSteps` |  |
| +0x2c | `int` | `m_nStepsDone` |  |

## Unk_ModelViewVt

**struct** · size unknown · vftable `0x142e51298` · source `src/ms2/client/ms2/clonecube.cpp:57` · status partial

18 recovered slots · flags: placeholder-name, unit-local-view, size-unknown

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
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12(const ATL::`<br>`CAtlArray<NiNode*>& arr, NiNodePtr`<br>`spRoot)` |

## Unk_MomPlayer

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uimasteryobjectmark.cpp:76` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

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
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13()` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | - | `virtual Vector3 vfunc_18()` |

## Unk_MorphApp

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/itemcustomizecontroller_3.cpp:57` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[8]` |  |
| - | `char` | `m_manager[1]` |  |

## Unk_MorphConfigFloat

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/itemcustomizecontroller_3.cpp:53` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x58]` |  |

## Unk_MorphListener

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/itemcustomizecontroller_3.cpp:68` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2(`<br>`CItemCustomizeController* pController,`<br>`float fValue, int nIndex)` |

## Unk_MotionData

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/motioncontroller.h:18` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x5c]` |  |
| +0x5c | `Vector3` | `m_kStart` |  |
| +0x68 | `Vector3` | `m_kDir` | base direction (euler degrees for type<br>10 actors) |
| +0x74 | `float` | `m_fSpeedScale` |  |
| +0x78 | `float` | `m_fDuration` |  |
| +0x7c | `float` | `m_fPad7c` |  |
| +0x80 | `float` | `m_fDistance` |  |

## Unk_MotionTilt

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/motioncontroller.h:34` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0xb4]` |  |
| +0xb4 | `float` | `m_fAngle` | degrees |
| +0xb8 | `float` | `m_fSpeed` |  |

## Unk_MouseRay

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/mouseinteract.h:18` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `Unk_Vec3` | `vOrigin` | ray start |
| +0x0c | `Unk_Vec3` | `vEnd` | ray end |
| +0x18 | `Unk_Vec3` | `vPick` | position of the picked object |
| - | `int` | `m_pad_24` |  |
| +0x28 | `CStringW` | `strCursor` | cursor / hint string id of the picked object |

## Unk_MouseRayInit

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/mouseinteract.cpp:709` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `efd::Point3` | `vOrigin` |  |
| +0x0c | `efd::Point3` | `vEnd` |  |
| +0x18 | `efd::Point3` | `vPick` |  |
| - | `int` | `m_pad_24` |  |
| +0x28 | `CStringW` | `strCursor` |  |

## Unk_MouseTarget

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/windowservice.cpp:62` · status partial

flags: placeholder-name, assumed-names, unit-local-view, size-unknown, no-fields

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
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13(UINT, int, int,`<br>`unsigned, unsigned, int)` |

## Unk_MpAchieve

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uimainplayerinfo.cpp:284` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x18]` |  |
| +0x18 | `float` | `m_18` | last notified percentage |

## Unk_MPageArray

**class** · size unknown · bases `ASArray` (source) · vftable unknown · source `src/ms2/client/ms2/uimasterydialog.cpp:295` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MpCamData

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uimainplayerinfo.cpp:193` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `NiPoint3` | `m_eye` |  |
| - | `NiPoint3` | `m_target` |  |
| - | `float m_18, m_1c, m_20,` | `m_24` | the ctor zeroes +0x18..+0x24 |
| - | `int` | `m_28` | 1 |
| - | `int` | `m_2c` | 0 |

## Unk_MpCamera

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uimainplayerinfo.cpp:202` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `s0` | - | `virtual void s0()` |
| 1 | own | `s1` | - | `virtual void s1()` |
| 2 | own | `s2` | - | `virtual void s2()` |
| 3 | own | `s3` | - | `virtual void s3()` |
| 4 | own | `s4` | - | `virtual void s4()` |
| 5 | own | `s5` | - | `virtual void s5()` |
| 6 | own | `s6` | - | `virtual void s6()` |
| 7 | own | `s7` | - | `virtual void s7()` |
| 8 | own | `s8` | - | `virtual void s8()` |
| 9 | own | `s9` | - | `virtual void s9()` |
| 10 | own | `s10` | - | `virtual void s10()` |
| 11 | own | `s11` | - | `virtual void s11()` |
| 12 | own | `s12` | - | `virtual void s12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13(const`<br>`Unk_MpCamData& data)` |

## Unk_MpCfgData

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uimainplayerinfo.cpp:162` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `bool` | `m_bExpand` |  |
| - | `bool` | `m_bShowSkillName` |  |

## Unk_MpInfoClip

**class** · size unknown · bases `ASUIComponent` (source) · vftable unknown · source `src/ms2/client/ms2/uimainplayerinfo.cpp:84` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `s16` | - | `virtual void s16()` |
| 1 | own | `s17` | - | `virtual void s17()` |
| 2 | own | `s18` | - | `virtual void s18()` |
| 3 | own | `s19` | - | `virtual void s19()` |
| 4 | own | `s20` | - | `virtual void s20()` |
| 5 | own | `s21` | - | `virtual void s21()` |
| 6 | own | `s22` | - | `virtual void s22()` |
| 7 | own | `s23` | - | `virtual void s23()` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24(bool bShow)` |

## Unk_MpKeyTable

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uimainplayerinfo.cpp:146` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x1a0]` |  |
| +0x1a0 | `Unk_MpKeyPages` | `m_1a0` | the pages |

## Unk_MPoints

**class** · size unknown · bases `CMasteryManager` (source) · vftable unknown · source `src/ms2/client/ms2/uimasterydialog.cpp:156` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MpPC

**class** · size unknown · bases `MyPC` (source) · vftable unknown · source `src/ms2/client/ms2/uimainplayerinfo.cpp:267` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MpRideeCtl

**class** · size unknown · bases `Unk_PCCubeCraft` (source) · vftable unknown · source `src/ms2/client/ms2/uimainplayerinfo.cpp:236` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MpRideePtr

**class** · size 0x10 (pin) · vftable unknown · source `src/ms2/client/ms2/uimainplayerinfo.h:38` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_0` |  |
| - | `UIAvatarRidee*` | `m_p` |  |

## Unk_MpScript

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uimainplayerinfo.cpp:72` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MpSlot

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uimainplayerinfo.cpp:99` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `s0` | - | `virtual void s0()` |
| 1 | own | `s1` | - | `virtual void s1()` |
| 2 | own | `s2` | - | `virtual void s2()` |
| 3 | own | `s3` | - | `virtual void s3()` |
| 4 | own | `s4` | - | `virtual void s4()` |
| 5 | own | `s5` | - | `virtual void s5()` |
| 6 | own | `s6` | - | `virtual void s6()` |
| 7 | own | `s7` | - | `virtual void s7()` |
| 8 | own | `s8` | - | `virtual void s8()` |
| 9 | own | `s9` | - | `virtual void s9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |

## Unk_MpSlotBar

**class** · size unknown · bases `SkillSlotBag` (source) · vftable unknown · source `src/ms2/client/ms2/uimainplayerinfo.cpp:107` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MpSlotBox

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uimainplayerinfo.cpp:111` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `s0` | - | `virtual void s0()` |
| 1 | own | `s1` | - | `virtual void s1()` |
| 2 | own | `s2` | - | `virtual void s2()` |
| 3 | own | `s3` | - | `virtual void s3()` |
| 4 | own | `s4` | - | `virtual void s4()` |
| 5 | own | `s5` | - | `virtual void s5()` |
| 6 | own | `s6` | - | `virtual void s6()` |
| 7 | own | `s7` | - | `virtual void s7()` |
| 8 | own | `s8` | - | `virtual void s8()` |
| 9 | own | `s9` | - | `virtual void s9()` |
| 10 | own | `s10` | - | `virtual void s10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11(void* p)` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12(void* p)` |

## Unk_MpWeaponRow

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uimainplayerinfo.cpp:239` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x18]` |  |
| - | `__int64` | `m_18` |  |

## Unk_MpWorld

**class** · size unknown · bases `WorldService` (source) · vftable unknown · source `src/ms2/client/ms2/uimainplayerinfo.cpp:271` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MRawPtr

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uimasterydialog.cpp:1988` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_vt` |  |
| - | `void*` | `m_p` |  |

## Unk_MrdConfig

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uimeratmarketregisterdialog.cpp:84` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_p` |  |

## Unk_MrdKeys

**class** · size unknown · bases `CInputKeyHandler` (source) · vftable unknown · source `src/ms2/client/ms2/uimeratmarketregisterdialog.cpp:174` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MrdMarket

**class** · size unknown · bases `CMeratMarketMan` (source) · vftable unknown · source `src/ms2/client/ms2/uimeratmarketregisterdialog.cpp:78` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MrdValueI64

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uimeratmarketregisterdialog.cpp:86` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_p` |  |

## Unk_MrdValueInt

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uimeratmarketregisterdialog.cpp:85` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_p` |  |

## Unk_MrdValueMoney

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uimeratmarketregisterdialog.cpp:87` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_p` |  |

## Unk_MrInvenSlot

**class** · size unknown · bases `InvenSlot` (source) · vftable unknown · source `src/ms2/client/ms2/uiitemmergerevertdialog.cpp:65` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MsgASArray

**class** · size unknown · bases `ASArray` (source) · vftable unknown · source `src/ms2/client/ms2/uimessageboxdata.cpp:94` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MsgBoxBuff

**struct** · size 0x18 (pin) · vftable unknown · source `src/ms2/client/ms2/uimessageboxdata.h:87` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nId` |  |
| +0x04 | `short` | `m_nLevel` |  |
| +0x08 | `CStringW` | `m_strDesc` |  |
| +0x10 | `CStringW` | `m_strExtra` |  |

## Unk_MsgBoxChecks

**struct** · size 0x18 (pin) · vftable unknown · source `src/ms2/client/ms2/uimessageboxdata.h:116` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CStringW` | `m_strLabel0` |  |
| +0x08 | `CStringW` | `m_strLabel1` |  |
| +0x10 | `bool` | `m_bEnabled0` |  |
| +0x11 | `bool` | `m_bEnabled1` |  |
| +0x12 | `bool` | `m_bSelected0` |  |
| +0x13 | `bool` | `m_bSelected1` |  |
| +0x14 | `bool` | `m_bMust` |  |

## Unk_MsgBoxChoices

**struct** · size 0x38 (pin) · vftable unknown · source `src/ms2/client/ms2/uimessageboxdata.h:132` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CStringW` | `m_strDefault` |  |
| +0x08 | `ATL::CAtlList<CStringW>` | `m_list` |  |

## Unk_MsgBoxInput

**struct** · size 0x30 (pin) · vftable unknown · source `src/ms2/client/ms2/uimessageboxdata.h:100` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nType` | text type (FUN_141a06e80) |
| +0x04 | `int` | `m_nMaxChars` | 20 |
| +0x08 | `int` | `m_nMaxLine` |  |
| +0x10 | `CStringW` | `m_strDefault` |  |
| +0x18 | `int` | `m_nShowLimit` |  |
| +0x20 | `CStringW` | `m_strMaxLineMsg` |  |
| +0x28 | `CStringW` | `m_strCountMsg` |  |

## Unk_MsgBoxItems

**struct** · size 0x40 (pin) · vftable unknown · source `src/ms2/client/ms2/uimessageboxdata.h:143` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `ATL::CAtlArray<ItemEntity>` | `m_items` |  |
| +0x20 | `ATL::CAtlArray<CString>` | `m_binds` |  |

## Unk_MsgBoxTimer

**struct** · size 0x58 (pin) · vftable unknown · source `src/ms2/client/ms2/uimessageboxdata.h:71` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nSec` | seconds left (-1: none) |
| +0x04 | `int` | `m_nMs` |  |
| +0x08 | `int` | `m_nShowFormat` | non-zero: send the "timer" text |
| +0x10 | `CStringW` | `m_strFormat` |  |
| +0x18 | `int` | `m_nButton` | the pressed button |
| +0x1c | `int` | `m_nArmed` | 1 until the timer is armed |
| +0x20 | `Timer` | `m_timer` |  |

*Other unit-local views:* `src/ms2/client/ms2/uibannereventlistener.cpp:135`

## Unk_MsgCommunityFlags

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uimessenger.cpp:576` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `bool m_b0, m_b1, m_b2, m_b3, m_b4, m_b5, m_b6,` | `m_b7` |  |

## Unk_MsgField

**class** · size unknown · bases `CUIService` (source) · vftable unknown · source `src/ms2/client/ms2/uimessenger.cpp:476` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MsgFiles

**class** · size unknown · bases `CFileSystem` (source) · vftable unknown · source `src/ms2/client/ms2/uimessenger.cpp:486` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MsgGlobals

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uimessageboxdata.cpp:84` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0[0xdf30]` |  |
| - | `Unk_MsgOption` | `m_dfOption30` |  |
| - | `Unk_MsgOption` | `m_dfOption88` |  |

## Unk_MsgHistory

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uimessenger.h:44` · status partial

flags: placeholder-name, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CStringW` | `m_strText` |  |
| +0x08 | `ATL::CAtlArray<CStringW>` | `m_keys` |  |

## Unk_MsgKeys

**class** · size unknown · bases `CInputKeyHandler` (source) · vftable unknown · source `src/ms2/client/ms2/uimessenger.cpp:469` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MsgPoint2

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uimessageboxdata.h:33` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float` | `x` |  |
| - | `float` | `y` |  |

## Unk_MsgPopup

**class** · size unknown · bases `ASUIComponent` (source) · vftable unknown · source `src/ms2/client/ms2/uimessenger.cpp:4094` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | - | `virtual void vfunc_18()` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20()` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22()` |
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23()` |
| 24 | own | `vfunc_24` | `0x1422c80c0` | `virtual void vfunc_24(bool`<br>`bRefresh)` |

*Other unit-local views:* `src/ms2/client/ms2/uimessageboxdata.cpp:77`

## Unk_MsgState

**class** · size unknown · bases `Unk_MdNames` (source) · vftable unknown · source `src/ms2/client/ms2/uimessenger.cpp:535` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x38]` |  |
| +0x38 | `int` | `m_nNewTabMode` | why the new tab dialog<br>opened (1 menu, 2 button) |
| +0x40 | `UIMessenger*` | `m_pNewTabWindow` | the window asking for a<br>new tab |
| +0x48 | `UIMessengerBrowser*` | `m_pBrowser` |  |

## Unk_MsgUser

**class** · size unknown · bases `CMyCharacter` (source) · vftable unknown · source `src/ms2/client/ms2/uimessenger.cpp:518` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MSink

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uimasterydialog.cpp:1991` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `s0` | - | `virtual void s0()` |
| 1 | own | `s1` | - | `virtual void s1()` |
| 2 | own | `s2` | - | `virtual void s2()` |
| 3 | own | `s3` | - | `virtual void s3()` |
| 4 | own | `s4` | - | `virtual void s4()` |
| 5 | own | `s5` | - | `virtual void s5()` |
| 6 | own | `s6` | - | `virtual void s6()` |
| 7 | own | `s7` | - | `virtual void s7()` |
| 8 | own | `s8` | - | `virtual void s8()` |
| 9 | own | `s9` | - | `virtual void s9()` |
| 10 | own | `s10` | - | `virtual void s10()` |
| 11 | own | `s11` | - | `virtual void s11()` |
| 12 | own | `s12` | - | `virtual void s12(void* a, int b, void* c)` |

## Unk_MSinkRef

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uimasterydialog.cpp:1998` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_MSink*` | `m_pObj` |  |
| - | `void*` | `m_p8` |  |
| - | `void*` | `m_pIdx` |  |

## Unk_MvMatrix3

**struct** · size 0x24 (pin) · vftable unknown · source `src/ms2/client/ms2/minimapviewport.h:25` · status full

flags: placeholder-name

## Unk_MvRot3

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/minimapviewport.h:21` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float x, y,` | `z` |  |

## Unk_MvWorld

**class** · size unknown · bases `WorldService` (source) · vftable unknown · source `src/ms2/client/ms2/minimapviewport.cpp:21` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MyPCActionKeys

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/mypc.h:41` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_body[0xa0]` | three CAtlMaps of actions by key |

## Unk_MyPCad4b90

**class** · size unknown · bases `CTriggerService` (source) · vftable unknown · source `src/ms2/client/ms2/mypc.cpp:809` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MyPCBurningDlg

**class** · size unknown · bases `UIBurningEventWidgetDialog` (source) · vftable unknown · source `src/ms2/client/ms2/mypc.cpp:512` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MyPCBurningEvent

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/gameeventcli.cpp:1098` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/mypc.cpp:511`, `src/ms2/client/ms2/uileveluppackagewidgetdialog.cpp:154`

## Unk_MyPCCamera

**class** · size unknown · bases `CameraMgr` (source) · vftable unknown · source `src/ms2/client/ms2/mypc.cpp:689` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MyPCCameraCtl

**class** · size unknown · bases `CTargetCameraMode` (source) · vftable unknown · source `src/ms2/client/ms2/mypc.cpp:683` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MyPCConfig

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/mypc.cpp:731` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_p0` |  |
| - | `CContentShutdown` | `m_8` |  |

## Unk_MyPCDropItem

**class** · size unknown · bases `CDropItem` (source) · vftable unknown · source `src/ms2/client/ms2/mypc.cpp:4564` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MyPCEmotion

**class** · size unknown · bases `CItem` (source) · vftable unknown · source `src/ms2/client/ms2/mypc.cpp:2406` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MyPCEquip

**class** · size unknown · bases `PCGemEquip` (source) · vftable unknown · source `src/ms2/client/ms2/equipment.cpp:224` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/portraitpc.cpp:49`, `src/ms2/client/ms2/scenestategame.cpp:10982`, `src/ms2/client/ms2/uicollectitemgroupeventdialog.cpp:98`, `src/ms2/client/ms2/uidamagetext.cpp:37`, `src/ms2/unnamed/unit_14107ac30_tcreatecharinfo.cpp:66`

## Unk_MyPCEquipSetView

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/mypc.cpp:586` · status partial

flags: placeholder-name, assumed-names, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_pad_000[0x1d8]` |  |
| +0x1d8 | `MS2Ptr<JobSystem>` | `m_spSkillBook` | (PC+0xfb8) |

## Unk_MyPCExpBar

**class** · size unknown · bases `UIDamageEffect` (source) · vftable unknown · source `src/ms2/client/ms2/mypc.cpp:802` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MyPCExpSource

**class** · size unknown · bases `CNpc` (source) · vftable unknown · source `src/ms2/client/ms2/mypc.cpp:415` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MyPCGameBegin

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/mypc.cpp:736` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_body[0x1b0]` |  |
| +0x1b0 | `__int64` | `m_nMarkTime` |  |
| +0x1b8 | `ATL::CAtlList<__int64>` | `m_listA` |  |
| +0x1e8 | `ATL::CAtlList<__int64>` | `m_listB` |  |

## Unk_MyPCGameClock

**class** · size unknown · bases `CMainSystem` (source) · vftable unknown · source `src/ms2/client/ms2/mypc.cpp:464` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MyPCGuildSummary

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/mypc.cpp:691` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x20]` |  |
| +0x20 | `int` | `m_nRank` |  |
| +0x28 | `__int64` | `m_nGuildId` |  |
| +0x30 | `__int64` | `m_nEmblem` |  |
| - | `char` | `m_pad_38[0x40]` |  |
| +0x78 | `CStringW` | `m_strName` |  |
| - | `char` | `m_pad_80[0x48]` |  |
| +0xc8 | `CStringW` | `m_strEmblemPath` |  |

## Unk_MyPCHousingSvc

**class** · size unknown · bases `CubeMapInformationService` (source) · vftable unknown · source `src/ms2/client/ms2/mypc.cpp:214` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MyPCItemCools

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/mypc.cpp:2416` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x18]` |  |
| +0x18 | `CLockCriticalSection` | `m_cs` |  |
| +0x48 | `std::map<unsigned int, int>` | `m_mapCools` |  |

## Unk_MyPCItemEvents

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/mypc.cpp:4868` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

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
| 9 | own | `v9` | - | `virtual void v9()` |
| 10 | own | `v10` | - | `virtual void v10()` |
| 11 | own | `v11` | - | `virtual void v11()` |
| 12 | own | `v12` | - | `virtual void v12()` |
| 13 | own | `v13` | - | `virtual void v13()` |
| 14 | own | `v14` | - | `virtual void v14()` |
| 15 | own | `v15` | - | `virtual void v15()` |
| 16 | own | `v16` | - | `virtual void v16()` |
| 17 | own | `v17` | - | `virtual void v17()` |
| 18 | own | `v18` | - | `virtual void v18()` |
| 19 | own | `v19` | - | `virtual void v19()` |
| 20 | own | `v20` | - | `virtual void v20()` |
| 21 | own | `v21` | - | `virtual void v21()` |
| 22 | own | `v22` | - | `virtual void v22()` |
| 23 | own | `v23` | - | `virtual void v23()` |
| 24 | own | `v24` | - | `virtual void v24()` |
| 25 | own | `vfunc_25` | - | `virtual void vfunc_25(int nSlot)` |

## Unk_MyPCOptionData

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/mypc.cpp:376` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0xa]` |  |
| +0x0a | `bool` | `m_bShowHpBar` |  |
| +0x0b | `bool` | `m_bShowShieldBar` |  |

## Unk_MyPCOwnerGauge

**class** · size unknown · bases `UIObject` (source) · vftable unknown · source `src/ms2/client/ms2/mypc.cpp:1311` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 52 | own | `vfunc_52` | - | `virtual void vfunc_52()` |
| 53 | own | `vfunc_53` | - | `virtual void vfunc_53()` |
| 54 | own | `vfunc_54` | - | `virtual void vfunc_54(int bShow)` |

## Unk_MyPCPetMgr

**class** · size unknown · bases `CPartyManager` (source) · vftable unknown · source `src/ms2/client/ms2/mypc.cpp:659` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MyPCPlot

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/mypc.cpp:746` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_pad0[0x18]` |  |
| +0x18 | `__int64` | `m_nOwnerId` |  |
| - | `unsigned char` | `m_pad20[0x30]` |  |
| +0x50 | `int` | `m_n50` |  |
| +0x54 | `int` | `m_n54` |  |

## Unk_MyPCPlotPC

**class** · size unknown · bases `PC` (source) · vftable unknown · source `src/ms2/client/ms2/mypc.cpp:761` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MyPCPlotSvc

**class** · size unknown · bases `CubeMapInformationService` (source) · vftable unknown · source `src/ms2/client/ms2/mypc.cpp:755` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MyPCPortalKey

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/mypc.cpp:346` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned` | `m_nWorld` |  |
| - | `int` | `m_nA` |  |
| - | `int` | `m_nB` |  |
| - | `unsigned __int64` | `m_nC` |  |

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:4547`

## Unk_MyPCPortalLock

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:4539` · status partial

RTTI `UGCMapEnterBlockInfo` · flags: placeholder-name, unit-local-view, size-unknown

> // A password portal lock (RTTI UGCMapEnterBlockInfo, 0x28; ctor 0x1408b3e20 in ?\ugcmapoptions.cpp).

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_nUntil` | the portal cannot be retried before this |
| +0x20 | `int` | `m_nTries` | wrong passwords |

*Other unit-local views:* `src/ms2/client/ms2/mypc.cpp:339`

## Unk_MyPCPortalMove

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/mypc.h:51` · status partial

flags: placeholder-name, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nPortalId` |  |
| +0x04 | `int` | `m_nA` |  |
| +0x08 | `int` | `m_nB` |  |
| +0x10 | `__int64` | `m_nC` |  |
| +0x18 | `int` | `m_nD` |  |
| +0x1c | `int` | `m_bWithPwd` |  |

## Unk_MyPCRideAlongReq

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/mypc.cpp:4614` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_nRideeId` |  |
| - | `__int64` | `m_nItemUid` |  |

## Unk_MyPCRideOpt

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/mypc.cpp:385` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_pad_0[2]` |  |
| - | `bool` | `m_b2` |  |

## Unk_MyPCSkillMotion

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/mypc.cpp:2392` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x18]` |  |
| +0x18 | `CStringA` | `m_strSeq` | the sequence name |
| - | `char` | `m_pad_20[0xb8 - 0x20]` |  |
| +0xb8 | `float` | `m_fB8` | the cast move distance |
| - | `char` | `m_pad_bc[0xc8 - 0xbc]` |  |
| +0xc8 | `int` | `m_nLoops` |  |

## Unk_MyPCSkillSlots

**class** · size unknown · bases `CSkillSystem` (source) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:901` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MyPCSkillUse

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/mypc.cpp:4934` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_pad0[0x38]` |  |
| +0x38 | `int` | `m_nKind` | (1, 2: always usable) |
| - | `unsigned char` | `m_pad3c[0x4c]` |  |
| +0x88 | `int` | `m_n88` |  |

## Unk_MyPCState20

**class** · size unknown · bases `StateHold` (source) · vftable unknown · source `src/ms2/client/ms2/mypc.cpp:676` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MyPCStateCtl

**class** · size unknown · bases `StateLocalController` (source) · vftable unknown · source `src/ms2/client/ms2/mypc.h:29` · status partial

flags: placeholder-name, size-unknown, no-fields

## Unk_MyPCStatPoints

**class** · size unknown · bases `CStatPointManager` (source) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:903` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MyPCSurvival

**class** · size unknown · bases `UITalkManager` (source) · vftable unknown · source `src/ms2/client/ms2/uienchantselectdialog.cpp:42` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MyPCUIMgr

**class** · size unknown · bases `CUIService` (source) · vftable unknown · source `src/ms2/client/ms2/mypc.cpp:401` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MyPCWidgets

**class** · size unknown · bases `CGuideManager` (source) · vftable unknown · source `src/ms2/client/ms2/mypc.cpp:408` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MyPCWorld

**class** · size unknown · bases `WorldService` (source) · vftable unknown · source `src/ms2/client/ms2/mypc.cpp:311` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_NcActor

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uinpccreatedialog.cpp:80` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `Unk_Slot0` | - | `virtual void Unk_Slot0()` |
| 1 | own | `Unk_Slot1` | - | `virtual void Unk_Slot1()` |
| 2 | own | `Unk_Slot2` | - | `virtual void Unk_Slot2()` |
| 3 | own | `Unk_Slot3` | - | `virtual void Unk_Slot3()` |
| 4 | own | `Unk_Slot4` | - | `virtual void Unk_Slot4()` |
| 5 | own | `Unk_Slot5` | - | `virtual void Unk_Slot5()` |
| 6 | own | `vfunc_6` | - | `virtual const efd::ClassInfo* vfunc_6(`<br>`)` |

## Unk_NcPlayer

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uinpccreatedialog.cpp:66` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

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
| 18 | own | `vfunc_18` | - | `virtual Vector3 vfunc_18()` |
| 19 | own | `Unk_Slot19` | - | `virtual void Unk_Slot19()` |
| 20 | own | `vfunc_20` | - | `virtual Vector3 vfunc_20()` |

## Unk_NcWorld

**class** · size unknown · bases `WorldService` (source) · vftable unknown · source `src/ms2/client/ms2/uinpccreatedialog.cpp:84` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_NdBrowserMgr

**class** · size unknown · bases `CWebBrowserService` (source) · vftable unknown · source `src/ms2/client/ms2/uinoticedialog.cpp:45` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_NdFlag

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uinoticedialog.cpp:53` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual bool vfunc_1()` |

## Unk_NdScript

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uinpcduelhpbardialog.cpp:47` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_NetworkAuth

**struct** · size 0x20 (pin) · vftable unknown · source `src/ms2/client/ms2/networkservice.cpp:284` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `account` | 16-byte machine id (exe copies it<br>with a 0x10 rep movsb, and the frame<br>carries a GS cookie) |
| - | `unsigned char` | `machineId[16]` | 16-byte machine id (exe copies it<br>with a 0x10 rep movsb, and the frame<br>carries a GS cookie) |

## Unk_NetworkCallbacks

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/networkservice.h:12` · status partial

flags: placeholder-name, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 1 | own | `vfunc_2` | - | `virtual int vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13()` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | - | `virtual void vfunc_18()` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20()` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21(__int64)` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22(int,const char*,`<br>`...)` |
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23(int,const char*,`<br>`...)` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24()` |
| 25 | own | `vfunc_25` | - | `virtual void vfunc_25(CInPacket&)` |
| 26 | own | `vfunc_26` | - | `virtual void vfunc_26(CInPacket&)` |
| 27 | own | `vfunc_27` | - | `virtual void vfunc_27()` |
| 28 | own | `vfunc_28` | - | `virtual void vfunc_28()` |
| 29 | own | `vfunc_29` | - | `virtual void vfunc_29()` |
| 30 | own | `vfunc_30` | - | `virtual void vfunc_30()` |
| 31 | own | `vfunc_31` | - | `virtual void vfunc_31()` |
| 32 | own | `vfunc_32` | - | `virtual void vfunc_32(CInPacket&)` |
| 33 | own | `vfunc_33` | - | `virtual void vfunc_33()` |
| 34 | own | `vfunc_34` | - | `virtual void vfunc_34()` |
| 35 | own | `vfunc_35` | - | `virtual void vfunc_35()` |
| 36 | own | `vfunc_36` | - | `virtual void vfunc_36()` |
| 37 | own | `vfunc_37` | - | `virtual void vfunc_37()` |
| 38 | own | `vfunc_38` | - | `virtual void vfunc_38(CInPacket&)` |
| 39 | own | `vfunc_39` | - | `virtual void vfunc_39()` |
| 40 | own | `vfunc_40` | - | `virtual bool vfunc_40(__int64`<br>`nCharacterId)` |
| 41 | own | `vfunc_41` | - | `virtual bool vfunc_41(__int64`<br>`nCharacterId)` |
| 42 | own | `vfunc_42` | - | `virtual void vfunc_42(CInPacket&)` |
| 43 | own | `vfunc_43` | - | `virtual void vfunc_43(int nA, int nB,`<br>`int nC)` |
| 44 | own | `vfunc_44` | - | `virtual void vfunc_44()` |
| 45 | own | `vfunc_45` | - | `virtual void vfunc_45()` |
| 46 | own | `vfunc_46` | - | `virtual void vfunc_46()` |
| 47 | own | `vfunc_47` | - | `virtual void vfunc_47()` |
| 48 | own | `vfunc_48` | - | `virtual void vfunc_48(MS2Ptr<`<br>`CUserReportData> spReport)` |
| 49 | own | `vfunc_49` | - | `virtual void vfunc_49()` |
| 50 | own | `vfunc_50` | - | `virtual void vfunc_50()` |
| 51 | own | `vfunc_51` | - | `virtual void vfunc_51()` |
| 52 | own | `vfunc_52` | - | `virtual void vfunc_52()` |
| 53 | own | `vfunc_53` | - | `virtual void vfunc_53()` |
| 54 | own | `vfunc_54` | - | `virtual void vfunc_54()` |
| 55 | own | `vfunc_55` | - | `virtual void vfunc_55(float fHpPercent)` |
| 56 | own | `vfunc_56` | - | `virtual void vfunc_56(int nMode)` |
| 57 | own | `vfunc_57` | - | `virtual void vfunc_57()` |
| 58 | own | `vfunc_58` | - | `virtual void vfunc_58(int,int)` |
| 59 | own | `vfunc_59` | - | `virtual void vfunc_59(int)` |
| 60 | own | `vfunc_60` | - | `virtual void vfunc_60(int)` |
| 61 | own | `vfunc_61` | - | `virtual void vfunc_61()` |
| 62 | own | `vfunc_62` | - | `virtual void vfunc_62()` |
| 63 | own | `vfunc_63` | - | `virtual void vfunc_63(bool,int,int)` |
| 64 | own | `vfunc_64` | - | `virtual void vfunc_64(int nValue)` |
| 65 | own | `vfunc_65` | - | `virtual void vfunc_65()` |
| 66 | own | `vfunc_66` | - | `virtual void vfunc_66()` |
| 67 | own | `vfunc_67` | - | `virtual void vfunc_67()` |
| 68 | own | `vfunc_68` | - | `virtual void vfunc_68()` |
| 69 | own | `vfunc_69` | - | `virtual void vfunc_69()` |
| 70 | own | `vfunc_70` | - | `virtual void vfunc_70()` |
| 71 | own | `vfunc_71` | - | `virtual void vfunc_71()` |
| 72 | own | `vfunc_72` | - | `virtual void vfunc_72()` |
| 73 | own | `vfunc_73` | - | `virtual void vfunc_73()` |
| 74 | own | `vfunc_74` | - | `virtual void vfunc_74()` |
| 75 | own | `vfunc_75` | - | `virtual CStringA vfunc_75()` |

## Unk_NetworkClientInfo

**class** · size unknown · bases `CMainSystem` (source) · vftable unknown · source `src/ms2/client/ms2/networkservice.cpp:209` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_NetworkHandshake

**struct** · size 0x14 (pin) · vftable unknown · source `src/ms2/client/ms2/networkservice.cpp:289` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `patch` |  |

## Unk_NetworkHello

**struct** · size 0xc (pin) · vftable unknown · source `src/ms2/client/ms2/networkservice.cpp:104` · status full

flags: placeholder-name, unit-local-view

## Unk_NetworkLatency

**struct** · size 0xa0 (pin) · vftable unknown · source `src/ms2/client/ms2/networkservice.h:93` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CLockCriticalSection` | `lock` |  |

## Unk_NetworkLoadingPtr

**struct** · size 0x8 (pin) · vftable unknown · source `src/ms2/client/ms2/networkservice.cpp:414` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CSceneStateBase*` | `p` |  |

## Unk_NetworkLoginResult

**struct** · size 0x58 (pin) · vftable unknown · source `src/ms2/client/ms2/networkservice.cpp:353` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `id` |  |
| - | `CStringW` | `message` |  |
| - | `__int64` | `a18` |  |
| - | `bool` | `flag` |  |
| - | `__int64` | `a50` |  |

*Other unit-local views:* `src/ms2/client/ms2/uiserverlistdialog.cpp:180`

## Unk_NetworkNamedId

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/client/ms2/networkservice.cpp:300` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `id` |  |
| - | `CStringW` | `name` |  |

## Unk_NetworkPlayer

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/networkservice.cpp:120` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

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
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13()` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | - | `virtual void vfunc_18()` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20()` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22()` |
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23()` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24()` |
| 25 | own | `vfunc_25` | - | `virtual void vfunc_25()` |
| 26 | own | `vfunc_26` | - | `virtual void vfunc_26()` |
| 27 | own | `vfunc_27` | - | `virtual void vfunc_27()` |
| 28 | own | `vfunc_28` | - | `virtual void vfunc_28()` |
| 29 | own | `vfunc_29` | - | `virtual void vfunc_29()` |
| 30 | own | `vfunc_30` | - | `virtual void vfunc_30()` |
| 31 | own | `vfunc_31` | - | `virtual void vfunc_31()` |
| 32 | own | `vfunc_32` | - | `virtual void vfunc_32()` |
| 33 | own | `vfunc_33` | - | `virtual void vfunc_33()` |
| 34 | own | `vfunc_34` | - | `virtual void vfunc_34()` |
| 35 | own | `vfunc_35` | - | `virtual void vfunc_35()` |
| 36 | own | `vfunc_36` | - | `virtual void vfunc_36()` |
| 37 | own | `vfunc_37` | - | `virtual void vfunc_37()` |
| 38 | own | `vfunc_38` | - | `virtual void vfunc_38()` |
| 39 | own | `vfunc_39` | - | `virtual void vfunc_39()` |
| 40 | own | `vfunc_40` | - | `virtual void vfunc_40()` |
| 41 | own | `vfunc_41` | - | `virtual void vfunc_41()` |
| 42 | own | `vfunc_42` | - | `virtual void vfunc_42()` |
| 43 | own | `vfunc_43` | - | `virtual void vfunc_43()` |
| 44 | own | `vfunc_44` | - | `virtual void vfunc_44()` |
| 45 | own | `vfunc_45` | - | `virtual void vfunc_45()` |
| 46 | own | `vfunc_46` | - | `virtual void vfunc_46()` |
| 47 | own | `vfunc_47` | - | `virtual void vfunc_47()` |
| 48 | own | `vfunc_48` | - | `virtual void vfunc_48()` |
| 49 | own | `vfunc_49` | - | `virtual void vfunc_49()` |
| 50 | own | `vfunc_50` | - | `virtual void vfunc_50()` |
| 51 | own | `vfunc_51` | - | `virtual void vfunc_51()` |
| 52 | own | `vfunc_52` | - | `virtual void vfunc_52()` |
| 53 | own | `vfunc_53` | - | `virtual void vfunc_53()` |
| 54 | own | `vfunc_54` | - | `virtual void vfunc_54()` |
| 55 | own | `vfunc_55` | - | `virtual void vfunc_55()` |
| 56 | own | `vfunc_56` | - | `virtual void vfunc_56()` |
| 57 | own | `vfunc_57` | - | `virtual void vfunc_57()` |
| 58 | own | `vfunc_58` | - | `virtual void vfunc_58()` |
| 59 | own | `vfunc_59` | - | `virtual void vfunc_59(int,int,int,`<br>`int)` |
| 60 | own | `vfunc_60` | - | `virtual void vfunc_60()` |
| 61 | own | `vfunc_61` | - | `virtual void vfunc_61()` |
| 62 | own | `vfunc_62` | - | `virtual void vfunc_62()` |
| 63 | own | `vfunc_63` | - | `virtual void vfunc_63()` |
| 64 | own | `vfunc_64` | - | `virtual void vfunc_64()` |
| 65 | own | `vfunc_65` | - | `virtual void vfunc_65()` |
| 66 | own | `vfunc_66` | - | `virtual void vfunc_66()` |
| 67 | own | `vfunc_67` | - | `virtual void vfunc_67()` |
| 68 | own | `vfunc_68` | - | `virtual void vfunc_68()` |
| 69 | own | `vfunc_69` | - | `virtual void vfunc_69()` |
| 70 | own | `vfunc_70` | - | `virtual void vfunc_70()` |
| 71 | own | `vfunc_71` | - | `virtual void vfunc_71()` |
| 72 | own | `vfunc_72` | - | `virtual void vfunc_72()` |
| 73 | own | `vfunc_73` | - | `virtual void vfunc_73()` |
| 74 | own | `vfunc_74` | - | `virtual void vfunc_74()` |
| 75 | own | `vfunc_75` | - | `virtual void vfunc_75()` |
| 76 | own | `vfunc_76` | - | `virtual void vfunc_76()` |
| 77 | own | `vfunc_77` | - | `virtual CStringW vfunc_77()` |

## Unk_NetworkPong

**struct** · size 0x8 (pin) · vftable unknown · source `src/ms2/client/ms2/networkservice.cpp:215` · status full

flags: placeholder-name, unit-local-view

## Unk_NetworkRefresh

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/networkservice.cpp:312` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |

## Unk_NetworkSyncReply

**struct** · size 0x8 (pin) · vftable unknown · source `src/ms2/client/ms2/networkservice.cpp:219` · status full

flags: placeholder-name, unit-local-view

## Unk_NetworkSyncRequest

**struct** · size 0x4 (pin) · vftable unknown · source `src/ms2/client/ms2/networkservice.cpp:223` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `sequence` |  |

## Unk_NetworkTransfer

**struct** · size 0x30 (pin) · vftable unknown · source `src/ms2/client/ms2/networkservice.cpp:347` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `result` |  |
| - | `__int64` | `character` |  |
| - | `unsigned` | `ip` |  |
| - | `unsigned short` | `port` |  |
| - | `CStringW` | `message` |  |

## Unk_NetworkWorld

**class** · size unknown · bases `WorldService` (source) · vftable unknown · source `src/ms2/client/ms2/networkservice.cpp:199` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_NexonAnalytics

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/ms2clientplatformbase.h:180` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_p` |  |

## Unk_NifCounts

**struct** · size 0x18 (pin) · vftable unknown · source `src/ms2/client/ms2/nifeffectparam.h:370` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `nNotCache` |  |
| - | `int` | `nForceKeep` |  |
| - | `int` | `nMySkill` |  |
| - | `int` | `nOtherSkill` |  |
| - | `int` | `nNPC` |  |
| - | `int` | `nDependTime` |  |

## Unk_NifDepSix

**struct** · size unknown · bases `efd::ISystemService` (source) · vftable unknown · source `src/ms2/client/ms2/nifeffectparam.cpp:1598` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const efd::ClassID` | `CLASS_ID` |  |

## Unk_NifEquipSet

**class** · size unknown · bases `CEquipment` (source) · vftable unknown · source `src/ms2/client/ms2/nifeffectparam.cpp:615` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_NifStrCell

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/nifeffectparam.cpp:556` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `NiString` | `m_s` |  |

## Unk_NifStrCell2

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/nifeffectparam.cpp:2643` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `NiString` | `m_s` |  |

## Unk_NifTarget

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/nifeffectparam.cpp:490` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x10]` |  |
| +0x10 | `NiAVObjectPtr` | `m_hNode` | handle of the owner's scene<br>node |
| +0x18 | `const NiTransform*` | `m_pPre` | transform before the<br>animation |
| +0x20 | `const NiTransform*` | `m_pPost` | transform after the animation |
| - | `char` | `m_pad_28[8]` |  |
| +0x30 | `bool` | `m_bNoCull` |  |
| - | `char` | `m_pad_31` |  |
| +0x32 | `bool` | `m_bTagLod` | tag the loaded model with the<br>Eff_LOD extra data |

## Unk_NifTexKey

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/client/ms2/nifeffectparam.h:335` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CString` | `m_strPath` |  |
| - | `unsigned` | `m_nPrefs` | bytes: layout, alpha format, mip-mapped, pad |

## Unk_NifTexRdView

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/nifeffectparam.cpp:2672` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x40]` |  |
| - | `NiTexture::RendererData*` | `m_pRendererData` |  |

## Unk_NiNodeChildren

**struct** · size unknown · bases `NiNode` (source) · vftable unknown · source `src/ms2/client/ms2/meshinstancing.cpp:269` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_NiStreamLayout

**struct** · size 0x4c8 (comment) · vftable unknown · source `src/ms2/client/ms2/nifeffectparam.cpp:1325` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `pad0[0x238]` |  |
| +0x238 | `NiSearchPath*` | `m_pkSearchPath` |  |
| - | `char` | `pad240[0x280 - 0x240]` |  |
| +0x280 | `NiTLargeArray<NiObjectPtr,`<br>`NiTNewInterface<NiObjectPtr> >` | `m_kTopObjects` |  |

## Unk_NodeQueue

**class** · size 0x30 (comment) · vftable unknown · source `src/ms2/client/ms2/alphacomponent.cpp:35` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_p0` |  |
| - | `void*` | `m_p1` |  |
| - | `void*` | `m_p2` |  |
| - | `void*` | `m_p3` |  |
| - | `void*` | `m_p4` |  |
| - | `void*` | `m_p5` |  |

*Other unit-local views:* `src/ms2/client/ms2/alphaanimation.cpp:178`, `src/ms2/client/ms2/applyeffect.cpp:223`, `src/ms2/client/ms2/bgtransparencymgr.cpp:163`, `src/ms2/client/ms2/camera.cpp:287`, `src/ms2/client/ms2/caprotationcontroller.cpp:134`, `src/ms2/client/ms2/charactermeshmerger.cpp:658`, `src/ms2/client/ms2/clonecube.cpp:41`, `src/ms2/client/ms2/cubecraft_1.cpp:127`, `src/ms2/client/ms2/cubecraft_3.cpp:61`, `src/ms2/client/ms2/cubemapinformationservice_3.cpp:3951`, `src/ms2/client/ms2/cubemotionmanager.cpp:79`, `src/ms2/client/ms2/decoeditservice.cpp:99`

## Unk_NodeWalker

**class** · size 0x30 (pin) · vftable unknown · source `src/ms2/client/ms2/uichaoslightdialog.h:23` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `ATL::CAtlList<NiAVObject*>` | `m_list` |  |

*Other unit-local views:* `src/ms2/client/ms2/textureoverrideeffectparam.cpp:32`, `src/ms2/unnamed/unit_141567000.cpp:57`

## Unk_NpcConstant

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/npcdatacli.cpp:80` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[8]` |  |
| +0x08 | `bool` | `m_bSet` |  |
| - | `char` | `m_pad_09[0x47]` |  |
| +0x50 | `T` | `m_value` |  |

## Unk_NpcConstants

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/npcdatacli.cpp:94` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0xae70]` |  |
| +0xae70 | `Unk_NpcConstant<unsigned>` | `m_friendly` |  |
| +0xaec8 | `Unk_NpcConstant<unsigned>` | `m_class1` |  |
| +0xaf20 | `Unk_NpcConstant<unsigned>` | `m_unknownaf20` |  |
| +0xaf78 | `Unk_NpcConstant<unsigned>` | `m_class3or7` |  |
| +0xafd0 | `Unk_NpcConstant<unsigned>` | `m_class4or6` |  |

## Unk_NpcData

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/tableexporter.cpp:240` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x18]` |  |
| - | `int` | `m_nId` |  |

## Unk_NpcEntry

**struct** · size 0x18 (pin) · vftable unknown · source `src/ms2/client/ms2/uinpccreatedialog.h:24` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CStringW` | `m_strId` |  |
| - | `CStringW` | `m_strSearch` |  |
| - | `CStringW` | `m_strLine` |  |

## Unk_NpcFileList

**class** · size 0x18 (pin) · vftable unknown · source `src/ms2/client/ms2/uinpccreatedialog.h:33` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `std::vector<CStringW>` | `m_v` |  |

## Unk_NpcFileSystem

**class** · size unknown · bases `CFileSystem` (source) · vftable unknown · source `src/ms2/client/ms2/npcdatacli.cpp:65` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_NpcNode

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/mouseinteract.cpp:95` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x18]` |  |
| - | `Unk_NpcNode*` | `m_pLeft` |  |
| - | `Unk_NpcNode*` | `m_pRight` |  |
| - | `Unk_NpcNode*` | `m_pParent` |  |

## Unk_NpColor3

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/npsman.cpp:22` · status partial

flags: placeholder-name, assumed-names, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float r, g,` | `b` |  |

## Unk_NpcRow

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/tableexporter.cpp:241` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x50]` |  |
| - | `CString` | `m_strModel` |  |

## Unk_NpcTree

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/mouseinteract.cpp:109` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_NpcNode*` | `m_pRoot` |  |
| - | `char` | `m_pad_08[0x20]` |  |
| - | `Unk_NpcNode*` | `m_pNil` |  |

## Unk_NpRow

**struct** · size 0x20 (pin) · vftable unknown · source `src/ms2/client/ms2/uinpcpreviewdialog.h:27` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `unsigned char` | `m_kind` |  |
| +0x08 | `CStringW` | `m_text` |  |
| +0x10 | `int` | `m_a` |  |
| +0x14 | `int` | `m_b` |  |
| +0x18 | `int` | `m_c` |  |

## Unk_NpWorld

**class** · size unknown · bases `WorldService` (source) · vftable unknown · source `src/ms2/client/ms2/uinpcpreviewdialog.cpp:84` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_NtCfg

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uinametag.cpp:83` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0000[8]` |  |
| - | `unsigned char` | `m_8` |  |
| - | `char` | `m_pad_0009[0x2c8 - 9]` |  |
| - | `Unk_NtCfgFloat` | `m_2c8` |  |
| - | `Unk_NtCfgFloat` | `m_848` |  |

## Unk_NtCfgFloat

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uinametag.cpp:82` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x58]` |  |

## Unk_NtClip

**class** · size unknown · bases `ASGameEntity` (source) · vftable unknown · source `src/ms2/client/ms2/uinametag.cpp:71` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_NtFlags

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uinametag.cpp:94` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `bool` | `m_0` |  |
| - | `bool` | `m_1` |  |
| - | `bool` | `m_2` |  |
| - | `bool` | `m_3` |  |
| - | `bool` | `m_4` |  |
| - | `bool` | `m_5` |  |

## Unk_NtHandle

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uinametagsymbolsettingdialog.cpp:39` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_0` |  |
| - | `void*` | `m_8` |  |

## Unk_NtMgr

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uinametagsymbolsettingdialog.cpp:49` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x40]` |  |
| +0x40 | `char` | `m_ids[1]` | the id list |

## Unk_NtNpc

**class** · size unknown · bases `CNpc` (source) · vftable unknown · source `src/ms2/client/ms2/uinametag.cpp:125` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_NtNpcData

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uinametag.cpp:118` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x7c]` |  |
| - | `int` | `m_7c` | rank |
| - | `char` | `m_pad_80[0xd8 - 0x80]` |  |
| - | `__int64` | `m_d8[0x1b]` | stats (index = stat id) |

## Unk_NtPC

**class** · size unknown · bases `PC` (source) · vftable unknown · source `src/ms2/client/ms2/uinametag.cpp:136` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_NtPet

**class** · size unknown · bases `CPet` (source) · vftable unknown · source `src/ms2/client/ms2/uinametag.cpp:129` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_NtPos

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uinametag.h:8` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float` | `x` |  |
| - | `float` | `y` |  |

## Unk_NtStrings

**class** · size unknown · bases `CStringTable` (source) · vftable unknown · source `src/ms2/client/ms2/uinametagsymbolsettingdialog.cpp:70` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_NtSymbolRec

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uinametag.cpp:108` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x18]` |  |
| - | `CStringW` | `m_18` |  |
| - | `CStringW` | `m_20` |  |

## Unk_NullableFloat

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubecraft_1.cpp:264` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `bool` | `m_bSet` |  |
| - | `float` | `m_fValue` |  |

## Unk_NullableInt

**struct** · size 0x8 (pin) · vftable unknown · source `src/ms2/client/ms2/achievemanager.h:19` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `unsigned char` | `m_bSet` |  |
| +0x04 | `int` | `m_nValue` |  |

*Other unit-local views:* `src/ms2/unnamed/unit_1413a9df0.cpp:53`

## Unk_NuPos

**class** · size 0xc (comment) · vftable unknown · source `src/ms2/client/ms2/statenurturing.cpp:38` · status partial

flags: placeholder-name, unit-local-view, no-fields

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
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13()` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | - | `virtual Vector3 vfunc_18()` |

## Unk_NuSlots

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/statenurturing.cpp:104` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 20 | own | `MS2_NU_SLOTS` | - | `#define MS2_NU_SLOTS(a, b, c, d, e)`<br>`virtual void vfunc_##a(); virtual`<br>`void vfunc_##b(); virtual void`<br>`vfunc_##c(); \ virtual void`<br>`vfunc_##d(); virtual void`<br>`vfunc_##e(); MS2_NU_SLOTS` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22(Vector3`<br>`kPos)` |

## Unk_NvClockInfo

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/nvidiagpu.cpp:13` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned int` | `m_nVersion` |  |
| - | `int` | `m_aValue[5]` |  |

## Unk_NvDisplay

**struct** · size 0x88 (comment) · vftable unknown · source `src/ms2/client/ms2/gpumanager.h:69` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nHandle` |  |
| +0x04 | `int` | `m_nValue` |  |
| +0x08 | `char` | `m_szName[0x80]` |  |

## Unk_NvDisplayInfo

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/nvidiagpu.cpp:15` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned int` | `m_nVersion` |  |
| - | `int` | `m_aValue[0x120]` |  |

## Unk_NvGpu

**struct** · size 0x230 (pin) · vftable unknown · source `src/ms2/client/ms2/gpumanager.h:75` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nHandle` |  |
| +0x04 | `int` | `m_nDisplays` |  |
| +0x08 | `int` | `m_n8` |  |
| +0x0c | `int` | `m_nC` |  |
| +0x10 | `Unk_NvDisplay` | `m_aDisplay[4]` |  |

## Unk_NvGpuMemory

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/nvidiagpu.cpp:16` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_nCount` |  |
| - | `int` | `m_aHandle[4]` |  |
| - | `unsigned int` | `m_nTotal` |  |
| - | `int` | `m_nFree` |  |

## Unk_NvMemEntry

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/nvidiagpu.cpp:11` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_nValue` |  |
| - | `int` | `m_nPad` |  |

## Unk_NvMemInfo

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/nvidiagpu.cpp:12` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned int` | `m_nVersion` |  |
| - | `int` | `m_nPad[2]` |  |
| - | `Unk_NvMemEntry` | `m_aEntry[8]` |  |

## Unk_NvPStateInfo

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/nvidiagpu.cpp:14` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned int` | `m_nVersion` |  |
| - | `int` | `m_aValue[0x22]` |  |

## Unk_NxEvent

**struct** · size 0xe8 (pin) · vftable unknown · source `src/ms2/client/ms2/ms2clientplatformbase.h:167` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_nType` |  |
| +0x08 | `Unk_NxString` | `m_strSerial` |  |
| +0x40 | `Unk_NxNumber` | `m_num40` |  |
| +0x78 | `Unk_NxNumber` | `m_numId` |  |
| +0xb0 | `Unk_NxString` | `m_strSession` |  |

## Unk_NxNumber

**struct** · size unknown · bases `Unk_NxValue` (source) · vftable unknown · source `src/ms2/client/ms2/ms2clientplatformbase.h:154` · status partial

flags: placeholder-name, size-unknown

## Unk_NxPlatform

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/nxman.cpp:55` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 22 | own | `NX_V` | - | `#define NX_V(n) virtual void vfunc_##n(`<br>`); NX_V(0) NX_V(1) NX_V(2) NX_V(3) NX_V(`<br>`4) NX_V(5) NX_V(6) NX_V(7) NX_V(8) NX_V(`<br>`9) NX_V(10) NX_V(11) NX_V(12) NX_V(13)`<br>`NX_V(14) NX_V(15) NX_V` |

## Unk_NxString

**struct** · size unknown · bases `Unk_NxValue` (source) · vftable unknown · source `src/ms2/client/ms2/ms2clientplatformbase.h:144` · status partial

flags: placeholder-name, size-unknown

## Unk_NxValue

**struct** · size 0x38 (pin) · vftable unknown · source `src/ms2/client/ms2/ms2clientplatformbase.h:132` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned short` | `m_nKind` |  |
| - | `unsigned short` | `m_nFlags` |  |
| - | `unsigned` | `m_nSize` |  |
| - | `unsigned __int64` | `m_n8` |  |
| - | `unsigned __int64` | `m_n10` |  |
| - | `unsigned __int64` | `m_an18[4]` |  |

## Unk_ObsKillView

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/stateobserver.cpp:95` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x18]` |  |
| +0x18 | `CStringW` | `m_strKiller` |  |
| +0x20 | `CStringW` | `m_strVictim` |  |

## Unk_OcInputState

**class** · size unknown · bases `CInputKeyHandler` (source) · vftable unknown · source `src/ms2/client/ms2/uiitemoptioncreatedialog.cpp:81` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_OlpList

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/ms2outlinepreprocessor.cpp:78` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_OlpNode*` | `m_pHead` |  |
| - | `Unk_OlpNode*` | `m_pTail` |  |

## Unk_OlpNode

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/ms2outlinepreprocessor.cpp:77` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_OlpNode*` | `m_pNext` |  |
| - | `Unk_OlpNode*` | `m_pPrev` |  |
| - | `void*` | `m_element` |  |

## Unk_OpOwner

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiotherpetsystemdialog.cpp:27` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 77 | own | `OP_V` | - | `#define OP_V(n) virtual void vfunc_##n(`<br>`); OP_V(0) OP_V(1) OP_V(2) OP_V(3) OP_V(`<br>`4) OP_V(5) OP_V(6) OP_V(7) OP_V(8) OP_V(`<br>`9) OP_V(10) OP_V(11) OP_V(12) OP_V(13)`<br>`OP_V(14) OP_V(15) OP_V` |

## Unk_OptionProfile

**struct** · size 0x14 (pin) · vftable unknown · source `src/ms2/client/ms2/ms2clientplatformbase.h:196` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_nMode` |  |
| - | `int m_n04, m_n08, m_n0c,` | `m_n10` |  |

## Unk_OptOptions

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/optimizer.cpp:66` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_pad_0[0x36d8]` |  |
| - | `Common::Constants::Value<int>` | `m_frameLimit` |  |

## Unk_OptOsInfo

**class** · size unknown · bases `COSInfo` (source) · vftable unknown · source `src/ms2/client/ms2/optimizer.cpp:69` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_OptSettings

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/optimizer.cpp:100` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_pad_0[0x10]` |  |
| - | `unsigned char` | `m_bOptimize` |  |

## Unk_OverdrawState

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/ms2overdrawprocessor.cpp:26` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `NiAVObject*` | `m_pObj` |  |
| - | `const NiMaterial*` | `m_pMaterial` |  |
| - | `NiPropertyPtr` | `m_spZBuffer` |  |
| - | `NiPropertyPtr` | `m_spAlpha` |  |

## Unk_PackedKey

**union** · size unknown · vftable unknown · source `src/ms2/client/ms2/ms2inputservice.cpp:496` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `n` |  |

## Unk_PadCursorCfg

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/ms2inputservice.cpp:69` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_0` |  |
| - | `float` | `fSpeedX` |  |
| - | `float` | `fSpeedY` |  |

## Unk_PadOption

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/vibrateeffectparam.cpp:37` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_unk_00[2]` |  |
| +0x02 | `bool` | `m_bVibration` |  |

## Unk_PartAttach

**struct** · size 0x38 (pin) · vftable unknown · source `src/ms2/client/ms2/equipmodel.cpp:286` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[8]` |  |
| +0x08 | `CString` | `m_strName` | prefix the target mesh name must start with |
| +0x10 | `CString` | `m_strMask` | visible-part name that suppresses the attach |
| +0x18 | `float` | `m_afRot[3]` | degrees |
| +0x24 | `float` | `m_afPos[3]` |  |
| +0x30 | `float` | `m_fScale` |  |
| +0x34 | `bool` | `m_bFollow` |  |
| +0x35 | `bool` | `m_bFlag` |  |
| - | `char` | `m_pad_36[2]` |  |

## Unk_PartInfo

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/equipmodel.cpp:257` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x10]` |  |
| +0x10 | `CString` | `m_strName` |  |
| - | `char` | `m_pad_18[8]` |  |
| +0x20 | `int` | `m_n20` | 0 for a model without a bound entity |
| +0x24 | `int` | `m_n24` |  |
| - | `char` | `m_pad_28[4]` |  |
| +0x2c | `int` | `m_n2c` | 1 for the mannequin / preview model |
| - | `char` | `m_pad_30[0x18]` |  |
| +0x48 | `int` | `m_nSlot` | index into the entity's per-slot attach<br>points |
| - | `char` | `m_pad_4c[0xdc]` |  |
| +0x128 | `char` | `m_aLists[1]` | std::vector<Unk_PartAttach>[] (0x18<br>bytes each) |

## Unk_PartyConsts

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/partyvotecli.cpp:60` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0[0xe608]` |  |
| +0xe608 | `int` | `m_nReadySeconds` |  |

## Unk_PartyInviteName

**struct** · size 0x8 (pin) · vftable unknown · source `src/ms2/client/ms2/partymanager.cpp:358` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CStringW` | `name` |  |

## Unk_PartyJoinRequest

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/client/ms2/partymanager.cpp:363` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CStringW` | `name` |  |
| - | `int value,` | `kind` |  |

## Unk_PartyOptionPrefix

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/partymanager.cpp:394` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `bool` | `flags[3]` |  |
| - | `bool` | `refuseParty` |  |

## Unk_PartyRecruitInvite

**struct** · size 0x18 (pin) · vftable unknown · source `src/ms2/client/ms2/partymanager.cpp:369` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `recruitId` |  |
| - | `int` | `fieldId` |  |
| - | `CStringW` | `ownerName` |  |

## Unk_PatchTextOwner

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/onlinepatchmanagercli.cpp:64` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_pad_8` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~Unk_PatchTextOwner` | - | `virtual ~Unk_PatchTextOwner(`<br>`)` |

## Unk_PayloadNames

**struct** · size 0x20 (pin) · vftable unknown · source `src/ms2/client/ms2/mypc.cpp:829` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int a, b, c,` | `d` | map id, portal id, portal coordinates |
| +0x10 | `CStringW name,` | `other` | password, +0x18 |

*Other unit-local views:* `src/ms2/unnamed/unit_1401f9eb0_packetpayloadserializers.cpp:250`

## Unk_PbConfig

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/paybackmanagerclient.cpp:59` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_p00` |  |
| +0x08 | `Unk_PbFlagSet` | `m_flags` |  |

## Unk_PbQuestView

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiquestpostboxdialog.cpp:34` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad_00` |  |
| - | `void*` | `m_pad_08` |  |
| - | `void*` | `m_pad_10` |  |
| - | `void*` | `m_vftable_common` |  |

## Unk_PCActionTimer

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/pc.cpp:598` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1(void* p, int nMode)` |

*Other unit-local views:* `src/ms2/client/ms2/avatarpc.cpp:127`

## Unk_PcActor

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/tabcontentspetcollect.cpp:137` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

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
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13()` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | - | `virtual NiPoint3 vfunc_18()` |

## Unk_PCArg125

**class** · size 0x558 (pin) · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/mypc.cpp:442` · status full

RTTI `PCInfo` · flags: placeholder-name, unit-local-view, offsets-incomplete

> // The pc record handed to vfunc_125 (RTTI PCInfo, 0x558; the character the pc mirrors; avatarpc.cpp names +0x30

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_18[0x28]` |  |
| +0x40 | `ATL::CAtlArray<unsigned int>` | `m_aIds` |  |
| - | `char` | `m_pad_60[0x360]` |  |
| +0x3c0 | `int` | `m_bLocal` |  |
| - | `char` | `m_pad_3c4[4]` |  |
| +0x3c8 | `int` | `m_n3c8` |  |
| - | `char` | `m_pad_3cc[0x168]` |  |
| +0x534 | `int` | `m_nGuildRank` |  |
| +0x538 | `CStringW` | `m_strGuildName` |  |
| +0x540 | `CStringW` | `m_strGuildEmblemPath` |  |
| +0x548 | `__int64` | `m_nGuildId` |  |
| +0x550 | `__int64` | `m_nGuildEmblem` |  |

*Other unit-local views:* `src/ms2/client/ms2/avatarpc.cpp:129`, `src/ms2/client/ms2/pc.cpp:4091`, `src/ms2/client/ms2/uiavatarbase.cpp:870`, `src/ms2/unnamed/unit_14107ac30_tcreatecharinfo.cpp:48`

## Unk_PcAvatarView

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/tabcontentspetcollect.cpp:155` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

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
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13()` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | - | `virtual void vfunc_18()` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20()` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22()` |
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23()` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24()` |
| 25 | own | `vfunc_25` | - | `virtual void vfunc_25()` |
| 26 | own | `vfunc_26` | - | `virtual void vfunc_26()` |
| 27 | own | `vfunc_27` | - | `virtual void vfunc_27()` |
| 28 | own | `vfunc_28` | - | `virtual void vfunc_28(void*, TPtr<`<br>`Unk_UISwfEntity_25>, void*, void*)` |

## Unk_PcBangTimer

**struct** · size 0x8 (pin) · vftable unknown · source `src/ms2/client/ms2/uipcbangdialog.h:40` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nInterval` |  |
| +0x04 | `unsigned` | `m_nLast` |  |

## Unk_PCBaseActions

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/pcbase.cpp:604` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4(int n)` |
| 5 | own | `vfunc_5` | - | `virtual CString vfunc_5(int n)` |
| 6 | own | `vfunc_6` | - | `virtual CString vfunc_6(int a, int b)` |
| 7 | own | `vfunc_7` | - | `virtual std::vector<CString>*`<br>`vfunc_7(int nKey)` |

## Unk_PCBaseBody

**class** · size unknown · bases `GameObjectController` (source) · vftable unknown · source `src/ms2/client/ms2/pc.cpp:353` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/pcbase.cpp:286`

## Unk_PCBaseBuffList

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/pcbase.h:89` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x1a0]` |  |

## Unk_PCBaseBuffs

**class** · size unknown · bases `AdditionalCliList` (source) · vftable unknown · source `src/ms2/client/ms2/basecollision.cpp:67` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/dpsmetersystem.cpp:151`, `src/ms2/client/ms2/equipment.cpp:167`, `src/ms2/client/ms2/mypc.cpp:657`, `src/ms2/client/ms2/pc.cpp:366`, `src/ms2/client/ms2/pcbase.cpp:306`, `src/ms2/client/ms2/ridee.cpp:261`, `src/ms2/client/ms2/smartpush.cpp:149`, `src/ms2/client/ms2/statestun.cpp:35`, `src/ms2/client/ms2/uirankpvpdialog.cpp:53`, `src/ms2/client/ms2/uirevivaldialog.cpp:48`, `src/ms2/client/ms2/uisystemshopdialog.cpp:114`, `src/ms2/unnamed/unit_140b0f4c0_petactor.cpp:90`

## Unk_PCBaseBuffTracker

**class** · size 0x70 (pin) · vftable unknown · source `src/ms2/client/ms2/pcbase.h:70` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_p00` | = 0 |
| - | `Timer` | `m_timer08` |  |
| - | `efd::Point3` | `m_pos40` | = ZERO |
| - | `int` | `m_n4c` |  |
| - | `int` | `m_n50` | = 0 |
| - | `efd::Point3` | `m_pos54` |  |
| - | `efd::Point3` | `m_pos60` |  |

## Unk_PCBaseCameraMgr

**class** · size unknown · bases `CameraMgr` (source) · vftable unknown · source `src/ms2/client/ms2/pcbase.cpp:750` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PCBaseComp_a58

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/clonepc.cpp:50` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/fittingdollslot_1.cpp:35`, `src/ms2/client/ms2/mypc.cpp:148`, `src/ms2/client/ms2/pc.cpp:499`, `src/ms2/client/ms2/pcbase.cpp:134`, `src/ms2/unnamed/unit_14108e1e0_npcactorandvibrate.cpp:141`

## Unk_PCBaseComp_a68

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/additionalcli_1.cpp:49` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/additionalcli_2.cpp:78`, `src/ms2/client/ms2/mypc.cpp:149`, `src/ms2/client/ms2/pc.cpp:482`, `src/ms2/client/ms2/pcbase.cpp:135`

## Unk_PCBaseComp_a78

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/pc.cpp:483` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |

*Other unit-local views:* `src/ms2/client/ms2/clonepc.cpp:51`, `src/ms2/client/ms2/fittingdollslot_1.cpp:36`, `src/ms2/client/ms2/pcbase.cpp:136`, `src/ms2/client/ms2/petmanager.cpp:78`, `src/ms2/client/ms2/scenestategame.cpp:1055`, `src/ms2/client/ms2/stateobserver.cpp:89`, `src/ms2/commonfiles/itemgem.cpp:82`, `src/ms2/unnamed/unit_14108e1e0_npcactorandvibrate.cpp:142`

## Unk_PCBaseComp_a88

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/statemicrogame.cpp:84` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |

*Other unit-local views:* `src/ms2/client/ms2/clonepc.cpp:52`, `src/ms2/client/ms2/fittingdollslot_1.cpp:37`, `src/ms2/client/ms2/mypc.cpp:150`, `src/ms2/client/ms2/pc.cpp:489`, `src/ms2/client/ms2/pcbase.cpp:137`, `src/ms2/client/ms2/uitalkcinematic.cpp:772`, `src/ms2/unnamed/unit_14108e1e0_npcactorandvibrate.cpp:143`

## Unk_PCBaseComp_a98

**class** · size unknown · bases `UIBuffBalloon::Entity` (source) · vftable unknown · source `src/ms2/client/ms2/additionalcli_2.cpp:79` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/pc.cpp:490`, `src/ms2/client/ms2/pcbase.cpp:138`, `src/ms2/unnamed/unit_14108e1e0_npcactorandvibrate.cpp:144`

## Unk_PCBaseComp_aa8

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/cubespawnobject.cpp:49` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual int vfunc_8(int n)` |

*Other unit-local views:* `src/ms2/client/ms2/clonepc.cpp:53`, `src/ms2/client/ms2/fittingdollslot_1.cpp:38`, `src/ms2/client/ms2/pc.cpp:491`, `src/ms2/client/ms2/pcbase.cpp:139`, `src/ms2/client/ms2/stateidle.cpp:109`, `src/ms2/client/ms2/statesummon.cpp:59`, `src/ms2/client/ms2/statetalk.cpp:80`, `src/ms2/client/ms2/uicutscenecinematic.cpp:66`, `src/ms2/client/ms2/uitalkcinematic.cpp:774`, `src/ms2/commonfiles/itemgem.cpp:83`, `src/ms2/unnamed/unit_140b0f4c0_petactor.cpp:189`, `src/ms2/unnamed/unit_14108e1e0_npcactorandvibrate.cpp:145`

## Unk_PCBaseComp_ab8

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/pc.cpp:492` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |

*Other unit-local views:* `src/ms2/client/ms2/clonepc.cpp:54`, `src/ms2/client/ms2/fittingdollslot_1.cpp:39`, `src/ms2/client/ms2/mypc.cpp:151`, `src/ms2/client/ms2/pcbase.cpp:140`

## Unk_PCBaseComp_ac8

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/actionkeyobject.cpp:377` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/clonepc.cpp:55`, `src/ms2/client/ms2/fittingdollslot_1.cpp:40`, `src/ms2/client/ms2/pc.cpp:498`, `src/ms2/client/ms2/pcbase.cpp:141`, `src/ms2/client/ms2/uicoupledanceeventdialog.cpp:63`, `src/ms2/client/ms2/uirpseventdialog.cpp:59`

## Unk_PCBaseComp_b18

**class** · size 0x1c0 (pin) · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:767` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `__int64` | `m_nSkillUid` |  |
| - | `char` | `m_pad_30[0x68 - 0x30]` |  |
| +0x68 | `Vector3` | `m_kRot` | the cast rotation |
| +0x74 | `float` | `m_fSpeed` | the caster's speed<br>scale |
| - | `char` | `m_pad_78[0x8c - 0x78]` |  |
| +0x8c | `unsigned int` | `m_nMotion` | the motion index of<br>the cast |
| - | `char` | `m_pad_90[0x94 - 0x90]` |  |
| +0x94 | `unsigned int` | `m_n94` | (packet 0x75) |
| - | `char` | `m_pad_98[0xa0 - 0x98]` |  |
| +0xa0 | `int` | `m_nA0` | nonzero: the cast is<br>finished (no new<br>projectiles) |
| - | `char` | `m_pad_a4[0xb0 - 0xa4]` |  |
| +0xb0 | `int` | `m_nExtra` | option 0xae: the extra<br>id of the cast |
| +0xb8 | `CString` | `m_strExtra` | option 0xae: its name |
| - | `char` | `m_pad_c0[0x108 -`<br>`0xc0]` |  |
| +0x108 | `ATL::CAtlList<`<br>`Unk_SocketPtr<`<br>`CMagicModel> >` | `m_listModels` | the projectiles<br>started by this cast |

*Other unit-local views:* `src/ms2/client/ms2/actionkeyobject.cpp:216`, `src/ms2/client/ms2/mypc.cpp:199`, `src/ms2/client/ms2/pcbase.cpp:143`, `src/ms2/client/ms2/ridee.cpp:150`, `src/ms2/client/ms2/skillslot.cpp:1682`, `src/ms2/client/ms2/statefall.cpp:71`, `src/ms2/client/ms2/statemanager.cpp:159`, `src/ms2/client/ms2/stateskill.cpp:97`, `src/ms2/client/ms2/stateusefurnituredata.cpp:52`, `src/ms2/client/ms2/ugcmanager_4.cpp:302`

## Unk_PCBaseConstants

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/pcbase.cpp:431` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x8350]` |  |
| +0x8350 | `Unk_PCBaseConstStr` | `m_8350` | the miss effect name |

## Unk_PCBaseEmoAnim

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/pcbase.cpp:201` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PCBaseEmoPlayer

**class** · size 0x88 (pin) · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/pcbase.cpp:226` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad_18[14]` |  |

## Unk_PCBaseEntity

**class** · size unknown · bases `egf::Entity` (source) · vftable unknown · source `src/ms2/client/ms2/pcbase.cpp:263` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PCBaseFallDamage

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/pcbase.cpp:271` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float` | `m_fHeight` |  |

## Unk_PCBaseFlags

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/pcbase.h:109` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_bits[2]` |  |

*Other unit-local views:* `src/ms2/unnamed/unit_140d74b20_termsagreementmessagebox.cpp:44`

## Unk_PCBaseFxQuery

**class** · size 0x70 (pin) · vftable unknown · source `src/ms2/client/ms2/pcbase.cpp:335` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CString` | `m_strName` |  |
| +0x08 | `int` | `m_nPlayer` | = 9 |
| - | `int` | `m_n0c` |  |
| +0x10 | `void*` | `m_p10` | node pointer (0x14097eba0) |
| - | `void*` | `m_p18` |  |
| - | `void*` | `m_p20` |  |
| - | `void*` | `m_p28` |  |
| - | `bool` | `m_b30` |  |
| - | `bool` | `m_b31` |  |
| - | `bool` | `m_b32` |  |
| +0x33 | `bool` | `m_bEmotion` |  |
| - | `bool` | `m_b34` | = 1 |
| - | `void*` | `m_p38` |  |
| - | `void*` | `m_p40` | (0x140a53660) |
| - | `int` | `m_n48` | = 6 |
| - | `int` | `m_n4c` |  |
| - | `int` | `m_n50` |  |
| - | `int` | `m_n54` |  |
| - | `void*` | `m_p58` |  |
| - | `int` | `m_n60` |  |
| - | `void*` | `m_p68` |  |

## Unk_PCBaseFxSet

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/pcbase.cpp:203` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad_18[3]` |  |
| +0x30 | `MS2Ptr<Unk_PCBaseEmoAnim>` | `m_sp30` |  |
| +0x40 | `CAtlArray<CString>` | `m_arrEffects` | effect names |

*Other unit-local views:* `src/ms2/client/ms2/pc.cpp:539`

## Unk_PCBaseFxSource

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/pcbase.cpp:212` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | - | `virtual CString vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual MS2Ptr<Unk_PCBaseFxSet>`<br>`vfunc_2(void* pKey)` |

## Unk_PCBasePhysX

**class** · size unknown · bases `CPhysXHelper` (source) · vftable unknown · source `src/ms2/client/ms2/pcbase.cpp:280` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PCBaseSkillCast

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/pcbase.cpp:496` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0xb4]` |  |
| +0xb4 | `efd::Point3` | `m_kOffset` | the detect centre, in the<br>caster's frame |
| +0xc0 | `float` | `m_fRaise` |  |
| - | `char` | `m_pad_c4[0xcc - 0xc4]` |  |
| +0xcc | `int` | `m_nTargetKind` |  |

## Unk_PCBaseSkillLevel

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/pcbase.cpp:376` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x168]` |  |
| +0x168 | `Unk_PCBaseSkillFlag` | `m_168` | nonzero: shows damage<br>numbers |
| - | `char` | `m_pad_169[0x1cc -`<br>`0x169]` |  |
| +0x1cc | `float` | `m_fPushDistance` |  |
| +0x1d0 | `float` | `m_fPush1d0` |  |
| - | `char` | `m_pad_1d4[4]` |  |
| +0x1d8 | `int` | `m_nPushCurve` |  |
| - | `char` | `m_pad_1dc[4]` |  |
| +0x1e0 | `float` | `m_fPush1e0` |  |
| - | `char` | `m_pad_1e4[4]` |  |
| +0x1e8 | `int` | `m_nPush1e8` |  |
| +0x1ec | `int` | `m_nPushPriority` |  |

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:595`

## Unk_PCBaseSkillRow

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/pcbase.cpp:477` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x34]` |  |
| +0x34 | `bool` | `m_b34` | keeps the running skill's aim |
| - | `char` | `m_pad_35[0x74 - 0x35]` |  |
| +0x74 | `int` | `m_n74` | nonzero: vfunc_101 auto-targets the<br>cast |
| +0x78 | `int` | `m_n78` | the target pick (0/3 cone by angle,<br>1/2 by distance) |
| - | `char` | `m_pad_7c[0x88 - 0x7c]` |  |
| +0x88 | `int` | `m_n88` | the aim mode (0, or 2 with option<br>0xca) |
| - | `char` | `m_pad_8c[0x160 - 0x8c]` |  |
| +0x160 | `float` | `m_f160` | the target cone angle |
| +0x164 | `float` | `m_f164` | the detect radius (0: from the<br>level row) |
| +0x168 | `float` | `m_f168` | the detect height (0: 150) |
| +0x16c | `int` | `m_n16c` | nonzero: store the target distance |

## Unk_PCBaseSkillState

**class** · size unknown · bases `StateSkill` (source) · vftable unknown · source `src/ms2/client/ms2/pcbase.cpp:528` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PCBaseState0b

**class** · size unknown · bases `State` (source) · vftable unknown · source `src/ms2/client/ms2/pcbase.cpp:233` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad_40[2]` |  |
| +0x50 | `CString` | `m_strAnim` |  |

## Unk_PCBaseState0d

**class** · size unknown · bases `StateHit` (source) · vftable unknown · source `src/ms2/client/ms2/pcbase.cpp:241` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PCBaseState0f

**class** · size unknown · bases `StateEmotionIdle` (source) · vftable unknown · source `src/ms2/client/ms2/pcbase.cpp:244` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PCBaseWorldObj

**class** · size unknown · bases `GameObject` (source) · vftable unknown · source `src/ms2/client/ms2/pcbase.cpp:623` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PcBattleSpawn

**class** · size unknown · bases `CGameEventValueBattlePetSpawn` (source) · vftable unknown · source `src/ms2/client/ms2/tabcontentspetcollect.cpp:123` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PcCamera

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/tabcontentspetcollect.cpp:146` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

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
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13(const`<br>`Unk_PetBoxCameraData&)` |

## Unk_PcComp

**class** · size unknown · bases `ASUIComponent` (source) · vftable unknown · source `src/ms2/client/ms2/tabcontentspetcollect.cpp:90` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PCConfig

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/pc.cpp:549` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0[0x268]` |  |
| +0x268 | `CString` | `m_strInvincibleEffect` |  |

## Unk_PCCubeCraft

**class** · size 0x1a8 (pin) · vftable unknown · source `src/ms2/client/ms2/cubecraft_2.h:25` · status full

flags: placeholder-name, assumed-names, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `PC*` | `m_pOwner` | the local player |
| +0x08 | `float` | `m_fScale` | (1.0) |
| - | `int` | `m_pad_0c` |  |
| +0x10 | `MS2Ptr<CCubeGuideWrapper>` | `m_spGuide` |  |
| +0x20 | `MS2Ptr<CCubeGuideWrapper>` | `m_spGuide2` |  |
| +0x30 | `float` | `m_fLift` |  |
| - | `int` | `m_pad_34` |  |
| +0x38 | `MS2Ptr<CubeItemInfo>` | `m_spItem` |  |
| +0x48 | `MS2Ptr<CubeItemInfo>` | `m_spItem2` |  |
| +0x58 | `Vector3` | `m_ptLast` |  |
| +0x64 | `Vector3` | `m_ptCell` |  |
| +0x70 | `Timer` | `m_tPulse` |  |
| +0xa8 | `Timer` | `m_tSlide` |  |
| +0xe0 | `Timer` | `m_tRotate` |  |
| +0x118 | `float` | `m_fRotFrom` |  |
| +0x11c | `float` | `m_fRotTo` |  |
| +0x120 | `float` | `m_fYaw` |  |
| - | `int` | `m_pad_124` |  |
| +0x128 | `MS2Ptr<CItem>` | `m_spEffectA` |  |
| +0x138 | `MS2Ptr<CItem>` | `m_spEffectB` |  |
| +0x148 | `MS2Ptr<CItem>` | `m_spEffectC` |  |
| +0x158 | `efd::SmartPointer<NiNode>` | `m_spNode` |  |
| +0x160 | `int` | `m_nHud` | (1 shown) |
| +0x164 | `int` | `m_nMode` |  |
| +0x168 | `efd::SmartPointer<`<br>`Unk_Service6100017>` | `m_svc` |  |
| +0x170 | `MS2Ptr<CGodModeInfo>` | `m_spGod` |  |
| +0x180 | `bool` | `m_bFirstMove` |  |
| +0x184 | `int` | `m_nCheck` | the validator result |
| +0x188 | `MS2Ptr<CCubeGuideWrapper>` | `m_spGuide3` |  |
| +0x198 | `Vector3` | `m_ptOffset` |  |
| +0x1a4 | `bool` | `m_bVisible` |  |
| +0x1a5 | `bool` | `m_bPending` |  |
| - | `short` | `m_pad_1a6` |  |

## Unk_PCD88

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/clonepc.cpp:56` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/heademotionaction.cpp:18`, `src/ms2/client/ms2/pc.cpp:587`, `src/ms2/client/ms2/stateidle.cpp:71`

## Unk_PCDialog4e8a

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/pc.cpp:447` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `unknown0[0x178]` |  |
| - | `CStringW` | `m_str178` |  |

## Unk_PCEntListPtr

**struct** · size 0x10 (comment) · vftable unknown · source `src/ms2/client/ms2/pc.cpp:277` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_00` |  |
| - | `Unk_PCEntList*` | `m_p` |  |

*Other unit-local views:* `src/ms2/client/ms2/fieldpropertycli.cpp:42`, `src/ms2/client/ms2/worldservice_1.cpp:1125`

## Unk_PcFieldTable

**class** · size unknown · bases `WorldMapManager` (source) · vftable unknown · source `src/ms2/client/ms2/tabcontentspetcollect.cpp:118` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PCFxMgr

**class** · size unknown · bases `CEffectService` (source) · vftable unknown · source `src/ms2/client/ms2/pc.cpp:349` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PciAvatarSlots

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uipcinfodialog.cpp:125` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 28 | own | `PCI_V` | - | `#define PCI_V(n) virtual void vfunc_##n(`<br>`); PCI_V(0) PCI_V(1) PCI_V(2) PCI_V(3)`<br>`PCI_V(4) PCI_V(5) PCI_V(6) PCI_V(7)`<br>`PCI_V(8) PCI_V(9) PCI_V(10) PCI_V(11)`<br>`PCI_V(12) PCI_V(13) PCI_V(1` |

## Unk_PciComboSlots

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uipcinfodialog.cpp:114` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 24 | own | `PCI_V` | - | `#define PCI_V(n) virtual void vfunc_##n(`<br>`); PCI_V(0) PCI_V(1) PCI_V(2) PCI_V(3)`<br>`PCI_V(4) PCI_V(5) PCI_V(6) PCI_V(7)`<br>`PCI_V(8) PCI_V(9) PCI_V(10) PCI_V(11)`<br>`PCI_V(12) PCI_V(13) PCI_V(1` |

## Unk_PciComp

**class** · size unknown · bases `ASButton` (source) · vftable unknown · source `src/ms2/client/ms2/uipcinfodialog.cpp:102` · status partial

flags: placeholder-name, assumed-names, unit-local-view, size-unknown, no-fields

## Unk_PciConstants

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uipcinfodialog.cpp:161` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0[0x9298]` |  |
| +0x9298 | `Unk_PciCfgU16` | `m_9298` | the adventure level of<br>the reason text |
| - | `char` | `m_pad_9299[0xae10 -`<br>`0x9299]` |  |
| +0xae10 | `Unk_PciCfgFloat` | `m_ae10` | the doubled ring divisor |

## Unk_PciFieldInfo

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/uipcinfodialog.cpp:140` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_18` |  |
| - | `__int64` | `m_20` |  |
| - | `__int64` | `m_28` |  |
| - | `__int64` | `m_30` |  |
| - | `__int64` | `m_38` |  |
| - | `__int64` | `m_40` |  |
| - | `int` | `m_48` |  |
| +0x4c | `int` | `m_4c` | the field's level |

## Unk_PciMyPC

**class** · size unknown · bases `PC` (source) · vftable unknown · source `src/ms2/client/ms2/uipcinfodialog.cpp:139` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PciRange

**struct** · size 0x8 (comment) · vftable unknown · source `src/ms2/client/ms2/uipcinfodialog.cpp:177` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_nMin` |  |
| - | `int` | `m_nMax` |  |

## Unk_PciStatBlock

**struct** · size 0x118 (comment) · vftable unknown · source `src/ms2/client/ms2/uipcinfodialog.cpp:185` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_a[0x23]` |  |

## Unk_PCLinkFD8

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/pc.cpp:590` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |

## Unk_PCLocalPlayer

**class** · size unknown · bases `MyPC` (source) · vftable unknown · source `src/ms2/client/ms2/pc.cpp:306` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PcMapData

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/tabcontentspetcollect.cpp:110` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_pad_00[0x9c]` |  |
| +0x9c | `bool` | `m_b9c` |  |

## Unk_PCOption

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/pc.cpp:511` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0xc]` |  |
| +0x0c | `bool` | `m_bShowHpBar` |  |
| +0x0d | `bool` | `m_bShowPartyHp` |  |

## Unk_PCPosActor

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/pc.cpp:329` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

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
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13()` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | - | `virtual efd::Point3 vfunc_18()` |

## Unk_PCRandomTargetView

**class** · size unknown · bases `CRandomTargetEffect` (source) · vftable unknown · source `src/ms2/client/ms2/pc.cpp:4422` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PCSkillMotion

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/pc.cpp:522` · status partial

flags: placeholder-name, assumed-names, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_18[0x38]` |  |
| +0x50 | `CString` | `m_strWeaponSequenceName` |  |

## Unk_PCSkillRecord

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/pc.cpp:528` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PCSkillTree

**class** · size unknown · bases `CSkillTierOptionManager` (source) · vftable unknown · source `src/ms2/client/ms2/astooltip_local.h:327` · status partial

flags: placeholder-name, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/jobsystemcli.cpp:33`, `src/ms2/client/ms2/scenestategame.cpp:7423`, `src/ms2/client/ms2/uiskillbookautodistributedialog.cpp:372`

## Unk_PCWaterGunInfo

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/pc.cpp:566` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:1226`

## Unk_PCWorld

**class** · size unknown · bases `WorldService` (source) · vftable unknown · source `src/ms2/client/ms2/pc.cpp:310` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PdClubManager

**class** · size unknown · bases `CClubClientManager` (source) · vftable unknown · source `src/ms2/client/ms2/uipartydialog.cpp:237` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PdCursor

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uipartydialog.cpp:3553` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `efd::Point3` | `m_pt` |  |

## Unk_PdMainSystem

**class** · size unknown · bases `CMainSystem` (source) · vftable unknown · source `src/ms2/client/ms2/uipartydialog.cpp:271` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PdNametagFlags

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uipartydialog.cpp:239` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_00[0x30]` |  |
| - | `bool` | `m_30` |  |

## Unk_PdScript

**struct** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uipartydialog.cpp:277` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_PdWorld

**class** · size unknown · bases `WorldService` (source) · vftable unknown · source `src/ms2/client/ms2/uipartydialog.cpp:226` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PeEffectSet

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/pendingeffect.h:21` · status partial

flags: placeholder-name, size-unknown, no-fields

## Unk_PeEntity

**class** · size unknown · bases `ASGameEntity` (source) · vftable unknown · source `src/ms2/client/ms2/uiportalemoticon.cpp:43` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `Unk_Slot6` | - | `virtual void Unk_Slot6()` |
| 1 | own | `Unk_Slot7` | - | `virtual void Unk_Slot7()` |
| 2 | own | `Unk_Slot8` | - | `virtual void Unk_Slot8()` |
| 3 | own | `Unk_Slot9` | - | `virtual void Unk_Slot9()` |
| 4 | own | `Unk_Slot10` | - | `virtual void Unk_Slot10()` |
| 5 | own | `Unk_Slot11` | - | `virtual void Unk_Slot11()` |
| 6 | own | `Unk_Slot12` | - | `virtual void Unk_Slot12()` |
| 7 | own | `Unk_Slot13` | - | `virtual void Unk_Slot13()` |
| 8 | own | `Unk_Slot14` | - | `virtual void Unk_Slot14()` |
| 9 | own | `Unk_Slot15` | - | `virtual void Unk_Slot15()` |
| 10 | own | `Unk_Slot16` | - | `virtual void Unk_Slot16()` |
| 11 | own | `Unk_Slot17` | - | `virtual void Unk_Slot17()` |
| 12 | own | `Unk_Slot18` | - | `virtual void Unk_Slot18()` |
| 13 | own | `Unk_Slot19` | - | `virtual void Unk_Slot19()` |
| 14 | own | `Unk_Slot20` | - | `virtual void Unk_Slot20()` |
| 15 | own | `Unk_Slot21` | - | `virtual void Unk_Slot21()` |
| 16 | own | `Unk_Slot22` | - | `virtual void Unk_Slot22()` |
| 17 | own | `Unk_Slot23` | - | `virtual void Unk_Slot23()` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24(bool b)` |

## Unk_PeOwner

**struct** · size unknown · bases `Unk_PopupOwner` (source) · vftable unknown · source `src/ms2/client/ms2/uipartydialog.cpp:1487` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_PetBoxActor

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/tabcontentspetinfo.cpp:237` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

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
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13()` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | - | `virtual NiPoint3 vfunc_18()` |

*Other unit-local views:* `src/ms2/client/ms2/uiitempetboxdialog.cpp:92`

## Unk_PetBoxAttr

**class** · size unknown · bases `CXmlData` (source) · vftable unknown · source `src/ms2/client/ms2/uiitempetboxdialog.cpp:72` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PetBoxAvatar

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/uiitempetboxdialog.cpp:114` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1(`<br>`IUIAvatarEventListener*)` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13()` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | - | `virtual void vfunc_18()` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20()` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22()` |
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23()` |
| 24 | own | `vfunc_24` | - | `virtual Unk_PetBoxActor* vfunc_24()` |
| 25 | own | `vfunc_25` | - | `virtual void vfunc_25()` |
| 26 | own | `vfunc_26` | - | `virtual void vfunc_26()` |
| 27 | own | `vfunc_27` | - | `virtual void vfunc_27()` |
| 28 | own | `vfunc_28` | - | `virtual void vfunc_28(void*, TPtr<`<br>`Unk_UISwfEntity_25>, void*, void*)` |

## Unk_PetBoxCamera

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/tabcontentspetinfo.cpp:246` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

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
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13(const`<br>`Unk_PetBoxCameraData&)` |

*Other unit-local views:* `src/ms2/client/ms2/uiitempetboxdialog.cpp:101`

## Unk_PetBoxCameraData

**struct** · size 0x30 (pin) · vftable unknown · source `src/ms2/client/ms2/uiitempetboxdialog.cpp:84` · status full

RTTI `UIAvatarPet` · flags: placeholder-name, unit-local-view, offsets-incomplete

> // avatar of a pet (0xc8 bytes, RTTI UIAvatarPet : UIAvatarBase), rendered into an AS clip

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `NiPoint3 eye,` | `target` |  |
| - | `float f18, f1c,` | `f20` |  |
| - | `int n24, n28,` | `n2c` |  |

*Other unit-local views:* `src/ms2/client/ms2/tabcontentspetcollect.cpp:126`, `src/ms2/client/ms2/tabcontentspetinfo.cpp:229`, `src/ms2/client/ms2/uidungeonclosingphotodialog.cpp:48`, `src/ms2/client/ms2/uidungeonrewarddialog.cpp:85`

## Unk_PetBoxCard

**struct** · size 0x20 (pin) · vftable unknown · source `src/ms2/client/ms2/uiitempetboxdialog.h:20` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `MS2Ptr<UIAvatarPet>` | `m_avatar` |  |
| +0x10 | `MS2Ptr<ASMovieClip>` | `m_clip` |  |

## Unk_PetBoxClip

**class** · size unknown · bases `ASMovieClip` (source) · vftable unknown · source `src/ms2/client/ms2/uiitempetboxdialog.cpp:61` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PetBoxData

**class** · size unknown · bases `CItemData` (source) · vftable unknown · source `src/ms2/client/ms2/uiitempetboxdialog.cpp:75` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PetBoxSelf

**class** · size unknown · bases `PC` (source) · vftable unknown · source `src/ms2/client/ms2/uiitempetboxdialog.cpp:78` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PetConfig

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/tabcontentspetinfo.cpp:164` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_pad[0x84c0]` |  |
| - | `Unk_PetUIntSlot` | `m_petClass` |  |
| - | `unsigned char` | `m_pad_84c1[0x9d08 - 0x84c1]` |  |
| - | `Unk_PetIntSlot` | `m_nameLimit` |  |

*Other unit-local views:* `src/ms2/client/ms2/tabcontentspetcompose.cpp:156`, `src/ms2/client/ms2/tabcontentspetevolution.cpp:130`, `src/ms2/unnamed/unit_140b0f4c0_petactor.cpp:85`

## Unk_PetDialog

**class** · size unknown · bases `UIDialog` (source) · vftable unknown · source `src/ms2/client/ms2/tabcontentspetinfo.cpp:152` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 84 | own | `vfunc_84` | - | `virtual void vfunc_84()` |
| 85 | own | `vfunc_85` | - | `virtual MS2Ptr<CItem> vfunc_85()` |

*Other unit-local views:* `src/ms2/unnamed/unit_14129cfa0_itemremakeoptiondialog.cpp:135`

## Unk_PeTick

**struct** · size 0x8 (pin) · vftable unknown · source `src/ms2/client/ms2/pendingeffect.h:32` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned` | `m_nInterval` |  |
| - | `unsigned` | `m_nLastTick` |  |

## Unk_PetItemInfo

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/tabcontentspetevolution.cpp:86` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `MS2Ptr<CItemOption>` | `m_pet` |  |

## Unk_PetPlayer

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/tabcontentspetcompose.cpp:121` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 77 | own | `PP_V` | - | `#define PP_V(n) virtual void vfunc_##n(`<br>`); PP_V(0) PP_V(1) PP_V(2) PP_V(3) PP_V(`<br>`4) PP_V(5) PP_V(6) PP_V(7) PP_V(8) PP_V(`<br>`9) PP_V(10) PP_V(11) PP_V(12) PP_V(13)`<br>`PP_V(14) PP_V(15) PP_V` |

*Other unit-local views:* `src/ms2/client/ms2/tabcontentspetevolution.cpp:95`, `src/ms2/client/ms2/tabcontentspetinfo.cpp:131`, `src/ms2/client/ms2/tabcontentspetremakeoption.cpp:110`

## Unk_PetPreviewAvatar

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/tabcontentspetinfo.cpp:256` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 28 | own | `NV` | - | `#define NV(n) virtual void vfunc_##n();`<br>`NV(0) NV(1) NV(2) NV(3) NV(4) NV(5)`<br>`NV(6) NV(7) NV(8) NV(9) NV(10) NV(11)`<br>`NV(12) NV(13) NV(14) NV(15) NV(16) NV(`<br>`17) NV(18) NV(19) NV(20) NV(` |

## Unk_PetRecipe

**class** · size unknown · bases `CLua` (source) · vftable unknown · source `src/ms2/client/ms2/tabcontentspetcompose.cpp:143` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/tabcontentspetevolution.cpp:117`

## Unk_PgtConfig

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/pcbase.cpp:756` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x2b0]` |  |
| - | `CString` | `m_str2b0` |  |
| - | `CString` | `m_str2b8` | the ride-off effect name |

*Other unit-local views:* `src/ms2/client/ms2/uipvpguildteamdialog.cpp:82`

## Unk_PgtGuildSvc

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uipvpguildteamdialog.cpp:75` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad_00` |  |
| - | `CGuildInfo` | `m_info` |  |

## Unk_PgtrConfig

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uipvpguildteamresultdialog.cpp:48` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0xa0]` |  |
| +0xa0 | `CString` | `m_strMarkServer` | passed to the guild mark URL builder |

## Unk_PgtrGuild

**struct** · size 0x38 (pin) · vftable unknown · source `src/ms2/client/ms2/uipvpguildteamresultdialog.h:14` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `__int64` | `m_nGuildId` |  |
| +0x08 | `int` | `m_nScore` |  |
| +0x0c | `int` | `m_nMin` |  |
| +0x10 | `int` | `m_nSec` |  |
| +0x18 | `CStringW` | `m_strName` |  |
| +0x20 | `CStringW` | `m_strMark` | the guild mark file |
| +0x28 | `CStringW` | `m_strResult` | "win" / "lose" / "draw" |
| +0x30 | `CStringW` | `m_strTime` | the time text |

## Unk_PgtrGuildSvc

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uipvpguildteamresultdialog.cpp:41` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad_00` |  |
| - | `CGuildInfo` | `m_info` |  |

## Unk_PgtrItemData

**class** · size unknown · bases `CItemData` (source) · vftable unknown · source `src/ms2/client/ms2/uipvpguildteamresultdialog.cpp:57` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PhysAppHost

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/physxhelper.cpp:82` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[8]` |  |
| - | `char` | `m_manager[1]` |  |

## Unk_PhysPropPtr

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/physxhelper.cpp:95` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_PhysPropObj*` | `m_p` |  |

## Unk_PhysWorldSvc

**class** · size unknown · bases `efd::ISystemService` (source) · vftable unknown · source `src/ms2/client/ms2/physxhelper.cpp:76` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const efd::ClassID` | `CLASS_ID` |  |

## Unk_PhysXApp

**class** · size unknown · bases `efd::ISystemService` (source) · vftable unknown · source `src/ms2/client/ms2/physxhelper.cpp:67` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const efd::ClassID` | `CLASS_ID` |  |

## Unk_PhysXLockOwner

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/physxhelper.cpp:86` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0xf8]` |  |
| - | `char` | `m_lock[8]` |  |

## Unk_PhysXSceneHandle

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/ms2visualtrackermanager.cpp:138` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x70]` |  |
| - | `NxScene*` | `m_pScene` |  |

## Unk_PhysXSceneView

**class** · size unknown · bases `egfPhysX::SceneService` (source) · vftable unknown · source `src/ms2/client/ms2/entityworldmanager.h:59` · status partial

flags: placeholder-name, size-unknown, no-fields

## Unk_PiAgreeState

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/gameoptionpersonalinfoagreement.h:8` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `bool` | `m_bAgree` |  |
| - | `char` | `m_pad[7]` |  |

## Unk_PickApp

**struct** · size unknown · bases `CWindowService` (source) · vftable unknown · source `src/ms2/client/ms2/itemcustomizecontroller_4.cpp:41` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_PickMeshPtr

**struct** · size 0x8 (pin) · vftable unknown · source `src/ms2/client/ms2/itempickinghelper.h:44` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `NiAVObject*` | `m_p` |  |

## Unk_PickPartInfo

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/itempickinghelper.h:28` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[8]` |  |
| +0x08 | `CString` | `m_str08` | name of the part's attach node |
| - | `char` | `m_pad_10[0x10]` |  |
| +0x20 | `int` | `m_n20` | nonzero: the part's node lives in its<br>loaded meshes only (unit_1411673f0) |
| - | `char` | `m_pad_24[8]` |  |
| - | `int` | `m_nKind` |  |

## Unk_PickPartName

**struct** · size unknown · bases `CString` (source) · vftable unknown · source `src/ms2/client/ms2/itemcustomizecontroller_4.cpp:75` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_PickRenderer

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/itemcustomizecontroller_4.cpp:43` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x850]` |  |
| +0x850 | `bool` | `m_bFlag` |  |

## Unk_PickTargetView

**struct** · size unknown · bases `CEquipModel` (source) · vftable unknown · source `src/ms2/client/ms2/itemcustomizecontroller_1.cpp:32` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_PickXY

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/decoeditservice.cpp:140` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float x,` | `y` |  |

*Other unit-local views:* `src/ms2/client/ms2/itemcustomizecontroller_4.cpp:28`

## Unk_PiComp

**class** · size unknown · bases `ASUIComponent` (source) · vftable unknown · source `src/ms2/client/ms2/tabcontentspetinfo.cpp:114` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PiCounter

**class** · size unknown · bases `CInstrumentManager` (source) · vftable unknown · source `src/ms2/client/ms2/stateplayinstrumentdata.cpp:108` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PiDialog

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/gameoptionpersonalinfoagreement.cpp:59` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x28]` |  |
| +0x28 | `int` | `m_nDialogId` | , handed to each check box |
| - | `char` | `m_pad2c[4]` |  |
| - | `MS2Ptr<AScript>` | `m_root` |  |

## Unk_PiInstrData

**class** · size unknown · bases `CInstrumentData` (source) · vftable unknown · source `src/ms2/client/ms2/uiplayinstrumentdialog.cpp:370` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PiMgr

**class** · size unknown · bases `CInstrumentManager` (source) · vftable unknown · source `src/ms2/client/ms2/uiplayinstrumentdialog.cpp:295` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PiNetwork

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/tabcontentspetinfo.cpp:202` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 43 | own | `NV` | - | `#define NV(n) virtual void vfunc_##n();`<br>`NV(0) NV(1) NV(2) NV(3) NV(4) NV(5)`<br>`NV(6) NV(7) NV(8) NV(9) NV(10) NV(11)`<br>`NV(12) NV(13) NV(14) NV(15) NV(16) NV(`<br>`17) NV(18) NV(19) NV(20) NV(` |

## Unk_PiPane

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiplayinstrumentdialog.cpp:313` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 55 | own | `PI_V` | - | `#define PI_V(n) virtual void vfunc_##n(`<br>`); PI_V(0) PI_V(1) PI_V(2) PI_V(3) PI_V(`<br>`4) PI_V(5) PI_V(6) PI_V(7) PI_V(8) PI_V(`<br>`9) PI_V(10) PI_V(11) PI_V(12) PI_V(13)`<br>`PI_V(14) PI_V(15) PI_V` |

## Unk_PiPC

**class** · size unknown · bases `PCBase` (source) · vftable unknown · source `src/ms2/client/ms2/stateplayinstrumentdata.cpp:56` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 124 | own | `vfunc_124` | - | `virtual void vfunc_124()` |
| 125 | own | `vfunc_125` | - | `virtual void vfunc_125()` |
| 126 | own | `vfunc_126` | - | `virtual void vfunc_126()` |
| 127 | own | `vfunc_127` | - | `virtual void vfunc_127(CItem* pItem,`<br>`int n)` |
| 128 | own | `vfunc_128` | - | `virtual void vfunc_128(CItem* pItem,`<br>`int n)` |

## Unk_PiPetData

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/tabcontentspetinfo.cpp:178` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_pad_00[0x18]` |  |
| +0x18 | `CStringW` | `m_strName` |  |
| - | `unsigned char` | `m_pad_20[0x14]` |  |
| +0x34 | `unsigned int` | `m_nState` | 0 = the pet is out |

## Unk_PiPlayer

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiplayinstrumentdialog.cpp:279` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 59 | own | `PI_V` | - | `#define PI_V(n) virtual void vfunc_##n(`<br>`); PI_V(0) PI_V(1) PI_V(2) PI_V(3) PI_V(`<br>`4) PI_V(5) PI_V(6) PI_V(7) PI_V(8) PI_V(`<br>`9) PI_V(10) PI_V(11) PI_V(12) PI_V(13)`<br>`PI_V(14) PI_V(15) PI_V` |

## Unk_PiState

**class** · size unknown · bases `Unk_PiAgreeState` (source) · vftable unknown · source `src/ms2/client/ms2/gameoptionpersonalinfoagreement.cpp:28` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PiStrings

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/stateplayinstrumentdata.cpp:68` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x518]` |  |
| +0x518 | `CString` | `m_str518` | sub state 0x7e |
| +0x520 | `CString` | `m_str520` | sub state 0x7f |
| +0x528 | `CString` | `m_str528` | sub state 0x80 |
| +0x530 | `CString` | `m_str530` | sub state 0x81 |
| +0x538 | `CString` | `m_str538` | sub state 0x7e (with a guild / group) |
| +0x540 | `CString` | `m_str540` | sub state 0x7f (with a guild / group) |
| +0x548 | `CString` | `m_str548` | sub state 0x81 (with a guild / group) |
| +0x550 | `CString` | `m_str550` | sub state 0x7e (expensive instrument) |
| +0x558 | `CString` | `m_str558` | sub state 0x7f (expensive) |
| +0x560 | `CString` | `m_str560` | sub state 0x80 (expensive) |
| +0x568 | `CString` | `m_str568` | sub state 0x81 (expensive) |
| +0x570 | `CString` | `m_str570` | sub state 0x7e (expensive, with a<br>group) |
| +0x578 | `CString` | `m_str578` | sub state 0x7f (expensive, with a<br>group) |
| +0x580 | `CString` | `m_str580` | sub state 0x81 (expensive, with a<br>group) |
| +0x588 | `CString` | `m_str588` | leave effect of the ready state (cheap) |
| +0x590 | `CString` | `m_str590` | leave effect of the ready state<br>(expensive) |

## Unk_PiText

**class** · size unknown · bases `ASTextField` (source) · vftable unknown · source `src/ms2/client/ms2/tabcontentspetinfo.cpp:123` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PiUiSvc

**class** · size unknown · bases `CUIService` (source) · vftable unknown · source `src/ms2/client/ms2/uiplayinstrumentdialog.cpp:308` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PixelRGBA

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/textureutil.cpp:119` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char r, g, b,` | `a` |  |

## Unk_PmCommunity

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uipartydialog.cpp:1745` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `s0` | - | `virtual void s0()` |

## Unk_PmConfig

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/petmanager.cpp:111` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0[0x328]` |  |
| - | `CString` | `m_strLevelUpEffect` |  |

## Unk_PmCubeMap

**class** · size unknown · bases `CubeMapInformationService` (source) · vftable unknown · source `src/ms2/client/ms2/uipartydialog.cpp:1730` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PmFixedItem

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/petmanager.cpp:138` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_pad_0[5]` |  |
| - | `__int64` | `m_nUid` |  |

## Unk_PmMdState

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uipartydialog.cpp:1743` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_00[0x48]` |  |
| - | `void*` | `m_48` |  |
| - | `void*` | `m_50` |  |

## Unk_PmPlayer

**class** · size unknown · bases `PC` (source) · vftable unknown · source `src/ms2/client/ms2/petmanager.cpp:102` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PmSkills

**class** · size unknown · bases `CSkillSystem` (source) · vftable unknown · source `src/ms2/client/ms2/petmanager.cpp:96` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PmTarget

**struct** · size 0x40 (pin) · vftable unknown · source `src/ms2/client/ms2/uipartydialog.h:209` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `efd::Point3` | `m_pos` | world (or screen) position (assigned<br>through efd::Point3::operator=<br>0x140194470) |
| +0x0c | `unsigned` | `m_nLevel` | "level" |
| +0x10 | `__int64` | `m_nCharId` |  |
| +0x18 | `int` | `m_bOnline` |  |
| +0x1c | `int` | `m_nTrophy` | "trophy" |
| +0x20 | `int` | `m_n20` |  |
| +0x24 | `int` | `m_nJobCode` | "jobcode" |
| +0x28 | `CString` | `m_strImage` | "imgpath" |
| +0x30 | `CStringW` | `m_strName` | "name" |
| +0x38 | `bool` | `m_b38` |  |

## Unk_PmUserEntry

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/uipartydialog.cpp:1754` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_UserProxy` | `m_user` |  |

## Unk_PnContentPtr

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uipopupnpctalkdialog.cpp:41` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_00` |  |
| - | `void*` | `m_p` |  |

## Unk_PngColor

**struct** · size 0x3 (pin) · vftable unknown · source `src/ms2/client/ms2/ms2pngreader.cpp:26` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_ucRed` |  |
| - | `unsigned char` | `m_ucGreen` |  |
| - | `unsigned char` | `m_ucBlue` |  |

## Unk_PngInfo

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/ms2pngreader.cpp:34` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `unsigned int` | `m_uiWidth` |  |
| +0x04 | `unsigned int` | `m_uiHeight` |  |
| +0x08 | `unsigned int` | `m_uiValid` |  |
| +0x10 | `unsigned __int64` | `m_nRowBytes` |  |
| +0x18 | `Unk_PngColor*` | `m_pPalette` |  |
| +0x20 | `unsigned short` | `m_usNumPalette` |  |
| +0x22 | `unsigned short` | `m_usNumTrans` |  |
| - | `char` | `m_pad24[0xb8 - 0x24]` |  |
| +0xb8 | `unsigned char*` | `m_pTransAlpha` |  |
| - | `char` | `m_padc0[0x150 - 0xc0]` |  |
| +0x150 | `unsigned char**` | `m_ppRowPointers` |  |

## Unk_PnRoot

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uipopupnpctalkdialog.cpp:63` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PnTalkScript

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uipopupnpctalkdialog.cpp:48` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x68]` |  |
| +0x68 | `Unk_PnContentArray` | `m_contents` |  |

## Unk_PoCameraUI

**class** · size unknown · bases `UIDamageText` (source) · vftable unknown · source `src/ms2/client/ms2/uipvpobserverdialog.cpp:56` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PoConfig

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uipvpobserverdialog.cpp:49` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x2f0]` |  |
| +0x2f0 | `CString` | `m_strCountdownEffect` |  |

## Unk_PoEffectSvc

**class** · size unknown · bases `CEffectService` (source) · vftable unknown · source `src/ms2/client/ms2/uipvpobserverdialog.cpp:34` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_Point2

**struct** · size 0x8 (pin) · vftable unknown · source `src/ms2/client/ms2/targetlookcentercameramode.h:10` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float x,` | `y` |  |

*Other unit-local views:* `src/ms2/client/ms2/frustumcollision.cpp:29`, `src/ms2/unnamed/unit_141274d10_uihelpers.cpp:626`

## Unk_PoMe

**class** · size unknown · bases `MyPC` (source) · vftable unknown · source `src/ms2/client/ms2/uipvpobserverdialog.cpp:39` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PonyApp

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/ponytailphysxhelper.cpp:93` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[8]` |  |
| - | `char` | `m_manager[1]` |  |

## Unk_PonyJoint

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/ponytailphysxhelper.cpp:161` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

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
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13()` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | - | `virtual void vfunc_18()` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20()` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22()` |
| 23 | own | `vfunc_23` | - | `virtual const char* vfunc_23()` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24()` |
| 25 | own | `vfunc_25` | - | `virtual void vfunc_25(const`<br>`NxD6JointDesc& kDesc)` |
| 26 | own | `vfunc_26` | - | `virtual void vfunc_26(NxD6JointDesc&`<br>`kDesc)` |

## Unk_PonyJointEntry

**struct** · size 0x18 (pin) · vftable unknown · source `src/ms2/client/ms2/ponytailphysxhelper.cpp:177` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CString` | `m_strName` |  |
| - | `float` | `m_fLimit` |  |
| - | `float m_fEulerX, m_fEulerY,` | `m_fEulerZ` |  |

## Unk_PonyListener

**class** · size unknown · bases `Unk_ItemCustomizeListener` (source) · vftable unknown · source `src/ms2/client/ms2/ponytailphysxhelper.h:39` · status partial

flags: placeholder-name, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1(`<br>`CItemCustomizeController* pController)`<br>`= 0` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2(`<br>`CItemCustomizeController* pController,`<br>`float fValue, int nIndex) = 0` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3() = 0` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4() = 0` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5(`<br>`CItemCustomizeController* pController,`<br>`CEquipModel* pPart) = 0` |

## Unk_PonyModelSlots

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/ponytailphysxhelper.cpp:191` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 20 | own | `MS2_PONY_SLOTS` | - | `#define MS2_PONY_SLOTS(a,`<br>`b, c, d, e) virtual void`<br>`vfunc_##a(); virtual void`<br>`vfunc_##b(); virtual void`<br>`vfunc_##c(); \ virtual`<br>`void vfunc_##d(); virtual`<br>`void vfunc_##e();`<br>`MS2_PONY_S` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22()` |
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23()` |
| 24 | own | `vfunc_24` | `0x141200040` | `virtual void vfunc_24(`<br>`NiPoint3 p)` |
| 25 | own | `vfunc_25` | - | `virtual void vfunc_25()` |
| 26 | own | `vfunc_26` | `0x1412000a0` | `virtual void vfunc_26(`<br>`NiPoint3 p)` |

## Unk_PonyPart

**struct** · size 0xc0 (pin) · vftable unknown · source `src/ms2/client/ms2/ponytailphysxhelper.h:20` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `float` | `m_fValue` | angle of the part (180 for the<br>first, 0 for the second) |
| +0x04 | `NiPoint3` | `m_kAnchor` | last anchor point of the drag |
| +0x10 | `NiTransform` | `m_kRest` | rest transform of the model |
| +0x44 | `NiTransform` | `m_kStart` | transform at the start of the<br>drag |
| +0x78 | `NiTransform` | `m_kPose` | transform pushed to the PhysX<br>joint (rotation |
| +0xb0 | `MS2Ptr<CEquipModel>` | `m_spModel` | the hair part model (a<br>CEquipModel) |

## Unk_PonyPlayer

**class** · size unknown · bases `PC` (source) · vftable unknown · source `src/ms2/client/ms2/ponytailphysxhelper.cpp:86` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PoolEntry

**struct** · size 0x70 (pin) · vftable unknown · source `src/ms2/client/ms2/ms2visualtrackermanager.cpp:139` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad0[8]` |  |
| - | `__int64` | `m_nCount` |  |
| - | `char` | `m_pad1[0x18]` |  |
| - | `__int64` | `m_nSize` |  |
| - | `char` | `m_pad2[0x40]` |  |

## Unk_PopupActor

**class** · size unknown · bases `PC` (source) · vftable unknown · source `src/ms2/client/ms2/uipopupprofileimage.cpp:41` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PopupEntity

**class** · size unknown · bases `ASGameEntity` (source) · vftable unknown · source `src/ms2/client/ms2/uipopupprofileimage.cpp:24` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PopupMenu

**class** · size unknown · bases `UIPopUpMenu` (source) · vftable unknown · source `src/ms2/client/ms2/uimentoringmenteepage.cpp:65` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PopupMenuInfo

**class** · size 0x80 (pin) · vftable unknown · source `src/ms2/client/ms2/uiminimapentity.cpp:2567` · status full

RTTI `and` · flags: placeholder-name, unit-local-view, offsets-incomplete

> // The popup menu (uipartydialog.h has the full class; this unit only needs its RTTI and one entry point).

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float m_x,` | `m_y` | the members are opaque here<br>(no array: /GS) |
| - | `int m_a, m_b,` | `m_c` |  |
| +0x18 | `void*` | `m_str` | CString |
| - | `void*` | `m_p` |  |
| +0x28 | `__int64 m_28, m_30, m_38,`<br>`m_40,` | `m_48` | info A |
| +0x50 | `__int64 m_50, m_58, m_60,`<br>`m_68, m_70,` | `m_78` | info B |

*Other unit-local views:* `src/ms2/client/ms2/uibuddyeventlistener.cpp:186`, `src/ms2/client/ms2/uigroupmessenger.cpp:176`, `src/ms2/client/ms2/uiinvitementoringdialog.cpp:76`, `src/ms2/client/ms2/uimaillistdialog.cpp:95`, `src/ms2/client/ms2/uimentoringmenteepage.cpp:55`, `src/ms2/client/ms2/uipartydialog.h:173`, `src/ms2/client/ms2/uipartysearchdialog.cpp:85`, `src/ms2/client/ms2/uipvpguildteamdialog.cpp:100`, `src/ms2/placeholder/uipopupmenu.h:19`

## Unk_PopupPtr

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uicommunitypopup.h:12` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_00` |  |
| - | `T*` | `m_p` |  |

## Unk_PopupTarget

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/uiepprogress.cpp:29` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PortalBox

**struct** · size 0xb4 (pin) · vftable unknown · source `src/ms2/client/ms2/portal.h:23` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `NxBounds3` | `m_bounds` | local box |
| +0x18 | `NxBox` | `m_obb` | the box in world space |
| +0x54 | `Unk_CtbMat34` | `m_pose` |  |
| +0x84 | `Unk_CtbMat34` | `m_inverse` |  |

## Unk_PortalTipSlots

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/portal.cpp:89` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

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
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8(int bShown)` |

## Unk_Pos

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uibannereventlistener.cpp:41` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float` | `m_0` |  |
| - | `float` | `m_4` |  |
| - | `float` | `m_8` |  |

*Other unit-local views:* `src/ms2/client/ms2/uicoupledanceeventdialog.cpp:62`

## Unk_PosBuf

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/getexp.cpp:75` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float x, y,` | `z` |  |

## Unk_PosObject

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/proxygameobject.cpp:56` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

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
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13()` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | - | `virtual Vector3 vfunc_18()` |

## Unk_PostEffectMgr

**class** · size unknown · bases `ApplyEffect` (source) · vftable unknown · source `src/ms2/client/ms2/uiupperhuddialog.cpp:1330` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PostProcessSvc

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/statuseffectparam.cpp:63` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad_00` |  |
| - | `void*` | `m_pad_08` |  |
| - | `void*` | `m_pad_10` |  |
| - | `void*` | `m_pad_18` |  |
| - | `void*` | `m_pad_20` |  |
| - | `void*` | `m_pad_28` |  |
| - | `void*` | `m_pad_30` |  |
| - | `void*` | `m_pad_38` |  |
| - | `void*` | `m_pad_40` |  |
| - | `void*` | `m_pad_48` |  |
| - | `void*` | `m_pad_50` |  |
| - | `void*` | `m_pad_58` |  |
| - | `void*` | `m_pad_60` |  |
| +0x68 | `Unk_NodeIntMap` | `m_mapKind` |  |
| +0x78 | `Unk_NodeIntMap` | `m_mapCount` |  |

*Other unit-local views:* `src/ms2/client/ms2/gaussianblureffectparam.cpp:18`, `src/ms2/client/ms2/uiupperhuddialog.cpp:1320`, `src/ms2/client/ms2/postprocessing/postshimmerrenderstep.cpp:40`

## Unk_PpConst

**struct** · size 0x58 (pin) · vftable unknown · source `src/ms2/client/ms2/popupprofileimagedata.cpp:28` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_p[11]` |  |

## Unk_PpConstants

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/popupprofileimagedata.cpp:30` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0xb60]` |  |
| +0xb60 | `Unk_PpConst` | `m_expire` | ticks a popup stays |
| +0xbb8 | `Unk_PpConst` | `m_maxCount` | how many characters are kept |
| +0xc10 | `Unk_PpConst` | `m_expireA` | extra delay |
| +0xc68 | `Unk_PpConst` | `m_expireB` | extra delay (state 1) |

## Unk_PPEffectServiceDep

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/postprocessing/postprocessingservice.cpp:1305` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const efd::ClassID` | `CLASS_ID` |  |

## Unk_PpEntity

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/popupprofileimagedata.cpp:59` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~Unk_PpEntity` | - | `virtual ~Unk_PpEntity()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13()` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | - | `virtual void vfunc_18()` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20()` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22()` |
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23()` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24()` |
| 25 | own | `vfunc_25` | - | `virtual void vfunc_25()` |
| 26 | own | `vfunc_26` | - | `virtual void vfunc_26()` |
| 27 | own | `vfunc_27` | - | `virtual void vfunc_27()` |
| 28 | own | `vfunc_28` | - | `virtual void vfunc_28()` |
| 29 | own | `vfunc_29` | - | `virtual void vfunc_29()` |
| 30 | own | `vfunc_30` | - | `virtual void vfunc_30()` |
| 31 | own | `vfunc_31` | - | `virtual void vfunc_31()` |
| 32 | own | `vfunc_32` | - | `virtual void vfunc_32()` |
| 33 | own | `vfunc_33` | - | `virtual void vfunc_33()` |
| 34 | own | `vfunc_34` | - | `virtual void vfunc_34()` |
| 35 | own | `vfunc_35` | - | `virtual void vfunc_35()` |
| 36 | own | `vfunc_36` | - | `virtual void vfunc_36()` |
| 37 | own | `vfunc_37` | - | `virtual void vfunc_37()` |
| 38 | own | `vfunc_38` | - | `virtual void vfunc_38()` |
| 39 | own | `vfunc_39` | - | `virtual void vfunc_39()` |
| 40 | own | `vfunc_40` | - | `virtual void vfunc_40()` |
| 41 | own | `vfunc_41` | - | `virtual void vfunc_41()` |
| 42 | own | `vfunc_42` | - | `virtual void vfunc_42()` |
| 43 | own | `vfunc_43` | - | `virtual void vfunc_43()` |
| 44 | own | `vfunc_44` | - | `virtual void vfunc_44()` |
| 45 | own | `vfunc_45` | - | `virtual void vfunc_45()` |
| 46 | own | `vfunc_46` | - | `virtual void vfunc_46()` |
| 47 | own | `vfunc_47` | - | `virtual void vfunc_47()` |
| 48 | own | `vfunc_48` | - | `virtual void vfunc_48()` |
| 49 | own | `vfunc_49` | - | `virtual void vfunc_49()` |
| 50 | own | `vfunc_50` | - | `virtual void vfunc_50()` |
| 51 | own | `vfunc_51` | - | `virtual void vfunc_51()` |
| 52 | own | `vfunc_52` | - | `virtual void vfunc_52()` |
| 53 | own | `vfunc_53` | - | `virtual void vfunc_53()` |
| 54 | own | `vfunc_54` | - | `virtual void vfunc_54()` |
| 55 | own | `vfunc_55` | - | `virtual void vfunc_55()` |
| 56 | own | `vfunc_56` | - | `virtual void vfunc_56()` |
| 57 | own | `vfunc_57` | - | `virtual void vfunc_57()` |
| 58 | own | `vfunc_58` | - | `virtual void vfunc_58()` |
| 59 | own | `vfunc_59` | - | `virtual void vfunc_59()` |
| 60 | own | `vfunc_60` | - | `virtual void vfunc_60()` |
| 61 | own | `vfunc_61` | - | `virtual void vfunc_61()` |
| 62 | own | `vfunc_62` | - | `virtual void vfunc_62()` |
| 63 | own | `vfunc_63` | - | `virtual void vfunc_63()` |
| 64 | own | `vfunc_64` | - | `virtual void vfunc_64()` |
| 65 | own | `vfunc_65` | - | `virtual void vfunc_65()` |
| 66 | own | `vfunc_66` | - | `virtual void vfunc_66()` |
| 67 | own | `vfunc_67` | - | `virtual void vfunc_67()` |
| 68 | own | `vfunc_68` | - | `virtual void vfunc_68()` |
| 69 | own | `vfunc_69` | - | `virtual void vfunc_69()` |
| 70 | own | `vfunc_70` | - | `virtual void vfunc_70()` |
| 71 | own | `vfunc_71` | - | `virtual void vfunc_71()` |
| 72 | own | `vfunc_72` | - | `virtual void vfunc_72()` |
| 73 | own | `vfunc_73` | - | `virtual void vfunc_73()` |
| 74 | own | `vfunc_74` | - | `virtual void vfunc_74()` |
| 75 | own | `vfunc_75` | - | `virtual void vfunc_75()` |
| 76 | own | `vfunc_76` | - | `virtual void vfunc_76()` |
| 77 | own | `vfunc_77` | - | `virtual void vfunc_77()` |
| 78 | own | `vfunc_78` | - | `virtual void vfunc_78()` |
| 79 | own | `vfunc_79` | - | `virtual void vfunc_79()` |
| 80 | own | `vfunc_80` | - | `virtual void vfunc_80()` |
| 81 | own | `vfunc_81` | - | `virtual void vfunc_81()` |
| 82 | own | `vfunc_82` | - | `virtual void vfunc_82()` |
| 83 | own | `vfunc_83` | - | `virtual void vfunc_83()` |
| 84 | own | `vfunc_84` | - | `virtual void vfunc_84()` |
| 85 | own | `vfunc_85` | - | `virtual void vfunc_85()` |
| 86 | own | `vfunc_86` | - | `virtual Unk_PpHandle vfunc_86()` |

## Unk_PPGraphicsOptions

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/postprocessing/postprocessingservice.cpp:1242` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0[0x1b]` |  |
| +0x1b | `bool` | `m_b1b` |  |
| +0x1c | `bool` | `m_bOuterBlur` |  |
| - | `char` | `m_pad_1d[2]` |  |
| +0x1f | `bool` | `m_bReflection` |  |

## Unk_PpHandle

**class** · size 0x10 (pin) · vftable unknown · source `src/ms2/client/ms2/popupprofileimagedata.cpp:49` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_p` |  |
| - | `void*` | `m_pad_08` |  |

## Unk_PpInteract

**struct** · size unknown · bases `CInteractObjectData` (source) · vftable unknown · source `src/ms2/client/ms2/uipartydialog.cpp:3562` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_PPPostEffectMgr

**class** · size unknown · bases `ApplyEffect` (source) · vftable unknown · source `src/ms2/client/ms2/postprocessing/postprocessingservice.cpp:1261` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PPSecondView

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/softparticlesmanager.cpp:32` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x10]` |  |
| +0x10 | `NiViewRenderClickPtr` | `m_spClick` |  |
| +0x18 | `Ni3DRenderViewPtr` | `m_spView` |  |
| +0x20 | `NiMaterialPtr` | `m_spMaterial` |  |

## Unk_PpTarget

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/popupprofileimagedata.cpp:48` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |

## Unk_PPTargets

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/postprocessing/postprocessingservice.h:187` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_0` |  |
| - | `efd::SmartPointer<NiRenderedTexture>` | `m_8` |  |
| - | `efd::SmartPointer<NiRenderedTexture>` | `m_10` |  |

## Unk_PrdItemData

**class** · size unknown · bases `CItemData` (source) · vftable unknown · source `src/ms2/client/ms2/uipvprankduelresultdialog.cpp:51` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PrdResult

**struct** · size 0x48 (pin) · vftable unknown · source `src/ms2/client/ms2/uipvprankduelresultdialog.h:13` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CStringW` | `m_strNameL` |  |
| +0x08 | `CStringW` | `m_strNameR` |  |
| +0x10 | `int` | `m_nScoreL` |  |
| +0x14 | `int` | `m_nScoreR` |  |
| +0x18 | `int` | `m_nMinL` |  |
| +0x1c | `int` | `m_nMinR` |  |
| +0x20 | `int` | `m_nSecL` |  |
| +0x24 | `int` | `m_nSecR` |  |
| +0x28 | `__int64` | `m_nCharIdL` |  |
| +0x30 | `__int64` | `m_nCharIdR` |  |
| +0x38 | `__int64` | `m_nWinnerId` | the character id of the winner |
| +0x40 | `int` | `m_nRewardL` |  |
| +0x44 | `int` | `m_nRewardR` |  |

## Unk_PrdScript

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uipvprankduelresultdialog.cpp:55` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PreloadId

**struct** · size 0xc (pin) · vftable unknown · source `src/ms2/client/ms2/filepreload_1.h:18` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_PreloadKey` | `key` |  |

## Unk_PreloadPath

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/client/ms2/filepreload_1.h:25` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CString` | `path` |  |

## Unk_PremiumOptionLess

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/asbilldata.cpp:82` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `bool` | `m_bDay` |  |

## Unk_PrItemData

**class** · size unknown · bases `CItemData` (source) · vftable unknown · source `src/ms2/client/ms2/uipvpresultdialog.cpp:69` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PrizeDialogAS

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiprizemoneydialog.cpp:30` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x30]` |  |
| - | `MS2Ptr<AScript>` | `m_30` |  |

---
[Class Atlas](Class-Atlas) · [Class Atlas - client-ms2](Class-Atlas---client-ms2)

