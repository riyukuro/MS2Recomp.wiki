# Client gameplay (src/ms2/client/ms2) (U - U)

[Class Atlas](Class-Atlas) · [Class Atlas - client-ms2](Class-Atlas---client-ms2) · 528 classes.

The vftable tables are the exe RTTI slot tables, one per subobject offset. `In source` is yes when the target VA is an explicit source slot address or the symbol names a virtual declared by the source class. Source virtual declarations are kept on their own table; inherited slots are not repeated.

## Unk_FallDmgSlots

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/statefalldamage.cpp:28` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 20 | own | `MS2_FD_SLOTS` | - | `#define MS2_FD_SLOTS(a, b, c,`<br>`d, e) virtual void vfunc_##a(`<br>`); virtual void vfunc_##b();`<br>`virtual void vfunc_##c(); \`<br>`virtual void vfunc_##d();`<br>`virtual void vfunc_##e();`<br>`MS2_FD_SLOTS` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | `0x14123c3a0` | `virtual void vfunc_22(efd::`<br>`Point3 kPos)` |

## Unk_FallPointSlots

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/statefall.cpp:58` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 20 | own | `MS2_FALL_SLOTS` | - | `#define MS2_FALL_SLOTS(a,`<br>`b, c, d, e) virtual void`<br>`vfunc_##a(); virtual void`<br>`vfunc_##b(); virtual void`<br>`vfunc_##c(); \ virtual`<br>`void vfunc_##d(); virtual`<br>`void vfunc_##e();`<br>`MS2_FALL_S` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | `0x14123c3a0` | `virtual void vfunc_22(efd:`<br>`:Point3 kPos)` |

## Unk_FallRow

**class** · size unknown · bases `SkillData` (source) · vftable unknown · source `src/ms2/client/ms2/statefall.cpp:70` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_FbCtl

**class** · size unknown · bases `ASCoreList` (source) · vftable unknown · source `src/ms2/client/ms2/uifishingbookdialog.cpp:57` · status partial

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
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24(bool b)` |

## Unk_FbItemArray

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uifishingbookdialog.cpp:78` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `MS2Ptr<CFish>*` | `m_pData` |  |
| - | `unsigned __int64` | `m_nSize` |  |
| - | `unsigned __int64` | `m_nMaxSize` |  |
| - | `int` | `m_nGrowBy` |  |

## Unk_FcActor

**class** · size unknown · bases `PCBase` (source) · vftable unknown · source `src/ms2/client/ms2/functioncubeobject.cpp:1101` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_FcAnimRow

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/functioncubeobject.cpp:1429` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x50]` |  |
| +0x50 | `CString` | `m_strName` | animation / model name |
| +0x58 | `void*` | `m_pFx` |  |
| - | `char` | `m_pad_60[4]` |  |
| +0x64 | `Vector3` | `m_vOffset` |  |

## Unk_FcAnimSvc

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/functioncubeobject.cpp:251` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x120]` |  |
| +0x120 | `efd::Category` | `m_catAnim` |  |

## Unk_FcArea

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/functioncubeobject.h:454` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_n18` | (read by the tick check) |
| - | `char` | `m_pad_1c[0x24]` |  |

*Other unit-local views:* `src/ms2/client/ms2/worldservice_1.cpp:188`

## Unk_FcBoxView

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/functioncubeobject.cpp:504` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x140ada620` | `virtual void vfunc_3(Unk_FcVec3`<br>`ptPos, Unk_FcVec3 ptDir, float`<br>`fScale)` |

## Unk_FcCellFloat

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/functioncubeobject.cpp:283` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x58]` |  |

## Unk_FcCellInt

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/functioncubeobject.cpp:281` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x58]` |  |

## Unk_FcCellStr

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/functioncubeobject.cpp:282` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x58]` |  |

## Unk_FcConstF

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/functioncubeobject.cpp:285` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[8]` |  |

## Unk_FcConstTable

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/functioncubeobject.cpp:286` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x13f8]` |  |
| +0x13f8 | `Unk_FcConstF` | `m_range` |  |
| - | `char` | `m_pad_1400[0x93f8 -`<br>`0x1400]` |  |
| +0x93f8 | `Unk_FcCellInt` | `m_eat` | feedings per day |
| +0x9450 | `Unk_FcCellInt` | `m_play` | plays per day |
| +0x94a8 | `Unk_FcCellStr` | `m_owner` |  |
| - | `char` | `m_pad_9500[0xdfe0 -`<br>`0x9500]` |  |
| +0xdfe0 | `Unk_FcCellFloat` | `m_near` | distance of the pet<br>notice |

## Unk_FcEquipData

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/functioncubeobject.cpp:2267` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x10c]` |  |
| - | `int` | `m_n10c` |  |

## Unk_FcEquipSet

**class** · size unknown · bases `CEquipment` (source) · vftable unknown · source `src/ms2/client/ms2/functioncubeobject.cpp:2268` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_FcFxMgr

**class** · size 0x78 (comment) · vftable unknown · source `src/ms2/client/ms2/functioncubeobject.cpp:223` · status full

flags: placeholder-name, unit-local-view, no-fields

## Unk_FcHmInfo

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/functioncubeobject.cpp:1150` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0xf8]` |  |
| +0xf8 | `int` | `m_nF8` |  |
| +0xfc | `int` | `m_nFC` |  |
| +0x100 | `int` | `m_nItemId` |  |

## Unk_FcItemRow

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/functioncubeobject.cpp:182` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_18` | (the store id<br>OpenObjectStore resets) |
| - | `char` | `m_pad_20[0xe0]` |  |
| +0x100 | `MS2Ptr<Unk_FcItemText>` | `m_spText` |  |

## Unk_FcItemSvc

**class** · size unknown · bases `Unk_FcRefObj` (source) · vftable unknown · source `src/ms2/client/ms2/functioncubeobject.cpp:200` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_FcItemSvcPtr

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/functioncubeobject.cpp:204` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_FcItemSvc*` | `m_p` |  |

## Unk_FcItemText

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/functioncubeobject.cpp:176` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_18[0x28]` |  |

## Unk_FcMasteryRow

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/functioncubeobject.cpp:1142` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x1c]` |  |
| +0x1c | `int` | `m_n1c` |  |
| - | `char` | `m_pad_20[4]` |  |
| +0x24 | `unsigned` | `m_nLevel` |  |
| +0x28 | `__int64` | `m_nPrice` |  |

## Unk_FcMsg

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/functioncubeobject.h:200` · status partial

flags: placeholder-name, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `void*` | `m_unk0` |  |
| +0x08 | `Unk_FcStateSrc` | `m_src` |  |

## Unk_FcNotice

**struct** · size 0x8 (pin) · vftable unknown · source `src/ms2/client/ms2/functioncubeobject.h:54` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CStringW` | `m_strType` |  |

## Unk_FcPoint3

**struct** · size 0xc (pin) · vftable unknown · source `src/ms2/client/ms2/frustumcollision.h:12` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float x, y,` | `z` |  |

## Unk_FcRefObj

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/functioncubeobject.cpp:167` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~Unk_FcRefObj` | - | `virtual ~Unk_FcRefObj()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |

## Unk_FcRow

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/functioncubeobject.h:114` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_n0` |  |
| +0x04 | `int` | `m_nCubeId` |  |
| +0x08 | `int` | `m_nSub` |  |
| +0x0c | `int` | `m_nState` | initial state |
| +0x10 | `int` | `m_nKind` |  |
| +0x14 | `int` | `m_nSubKind` |  |
| +0x18 | `int` | `m_nEffect` |  |
| +0x1c | `int` | `m_nE8` |  |
| +0x20 | `int` | `m_nEC` |  |
| +0x24 | `int` | `m_nF0` |  |
| +0x28 | `int` | `m_nF4` |  |
| +0x2c | `int` | `m_nF8` |  |
| +0x30 | `int` | `m_n30` |  |
| +0x34 | `int` | `m_n84` |  |
| - | `char` | `m_pad_38[8]` |  |
| +0x40 | `Unk_FcStrList` | `m_anims` | one animation name per<br>state |
| +0x60 | `Unk_FcStrList` | `m_sounds` | one sound name per<br>state |
| +0x80 | `int` | `m_aAnim[3]` |  |
| - | `char` | `m_pad_8c[0xa4 - 0x8c]` |  |
| +0xa4 | `int` | `m_nA4` | animation table id<br>(breeding) |
| - | `char` | `m_pad_a8[0x108 -`<br>`0xa8]` |  |
| +0x108 | `int` | `m_n108` |  |
| - | `char` | `m_pad_10c[4]` |  |
| +0x110 | `CString` | `m_strModel` |  |
| +0x118 | `int` | `m_n118` |  |
| +0x120 | `CString` | `m_strStr98` |  |
| +0x128 | `Vector3` | `m_vA0` |  |
| +0x134 | `Vector3` | `m_vAC` |  |
| +0x140 | `CString` | `m_strB8` |  |
| +0x148 | `CString` | `m_strC0` |  |
| +0x150 | `CString` | `m_strC8` |  |
| +0x158 | `CObjectData::`<br>`AdditionalEffect` | `m_opt` |  |
| +0x170 | `int` | `m_n170` |  |
| - | `char` | `m_pad_174[4]` |  |
| +0x178 | `CString` | `m_str178` |  |
| +0x180 | `CObjectData::`<br>`Nurturing` | `m_objData` |  |
| - | `char` | `m_pad_278[8]` |  |
| +0x280 | `Unk_FcSkillText` | `m_skill` |  |
| +0x298 | `Unk_FcNotice` | `m_notice` |  |

## Unk_FcSkillText

**struct** · size 0x18 (pin) · vftable unknown · source `src/ms2/client/ms2/functioncubeobject.h:43` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CString` | `m_strA` |  |
| +0x08 | `CString` | `m_strB` |  |
| +0x10 | `int` | `m_nValue` |  |

## Unk_FcSoundReq

**struct** · size 0x18 (comment) · vftable unknown · source `src/ms2/client/ms2/functioncubeobject.h:216` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CString` | `m_strName` |  |
| +0x08 | `int` | `m_nType` |  |
| +0x0c | `int` | `m_nPad0c` |  |
| +0x10 | `char` | `m_unk[0x68]` | (constructed by FUN_1409fabf0) |

## Unk_FcSoundReqL

**struct** · size 0x70 (comment) · vftable unknown · source `src/ms2/client/ms2/functioncubeobject.cpp:229` · status full

flags: placeholder-name, unit-local-view

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CString` | `m_strName` |  |
| +0x08 | `int` | `m_nType` |  |
| +0x0c | `int` | `m_nPad0c` |  |

## Unk_FcSp16

**struct** · size 0x18 (comment) · vftable unknown · source `src/ms2/client/ms2/functioncubeobject.cpp:1134` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[16]` |  |

## Unk_FcSp24

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/functioncubeobject.cpp:1136` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad_00` |  |
| +0x08 | `Unk_FcHmInfo*` | `m_pInfo` |  |
| - | `void*` | `m_pad_10` |  |

## Unk_FcStateMsg

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/functioncubeobject.h:207` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_18[0x20]` |  |
| +0x38 | `int` | `m_nState` |  |

## Unk_FcStateSrc

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/functioncubeobject.h:191` · status partial

flags: placeholder-name, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual unsigned short vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual int vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual __int64 vfunc_4()` |

## Unk_FcTag

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/functioncubeobject.h:448` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_18[0x14]` |  |
| +0x2c | `int` | `m_nOwner` |  |

*Other unit-local views:* `src/ms2/client/ms2/worldservice_1.cpp:182`

## Unk_FcUseInfo

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/client/ms2/mypc.cpp:658` · status full

flags: placeholder-name, unit-local-view

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CStringA` | `m_strKey` |  |
| +0x08 | `int` | `m_nFlag` | (written as a byte) |

*Other unit-local views:* `src/ms2/client/ms2/functioncubeobject.cpp:270`, `src/ms2/client/ms2/statenurturing.cpp:89`

## Unk_FcVec3

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/functioncubeobject.cpp:503` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float x, y,` | `z` |  |

## Unk_FdCube

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/fittingdollslot_2.cpp:74` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_000[0x50]` |  |
| +0x50 | `int` | `m_n50` |  |
| +0x54 | `int` | `m_n54` |  |

## Unk_FdCubeSvc

**class** · size unknown · bases `CubeMapInformationService` (source) · vftable unknown · source `src/ms2/client/ms2/fittingdollslot_2.cpp:84` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_FdInventory

**class** · size unknown · bases `UIDialog` (source) · vftable unknown · source `src/ms2/client/ms2/uifittingdolldialog.cpp:52` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_FdPlot

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uifittingdolldialog.cpp:94` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0[0x50]` |  |
| +0x50 | `int` | `m_nKeyA` |  |
| +0x54 | `int` | `m_nKeyB` |  |

## Unk_FdTexConfig

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/fittingdollslot_1.cpp:73` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_000[0x108]` |  |
| +0x108 | `CString` | `m_strBaseFrom` |  |
| +0x110 | `CString` | `m_strGlossFrom` |  |
| +0x118 | `CString` | `m_strBaseTo` |  |
| +0x120 | `CString` | `m_strGlossTo` |  |

## Unk_FieldMgr

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/scenestatemulti.cpp:82` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0xb8]` |  |
| +0xb8 | `Unk_LobbyActorMap` | `m_actors` |  |

## Unk_FileSearchEntry

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/client/ms2/filepreload_2.h:16` · status full

flags: placeholder-name

## Unk_FileSys

**class** · size unknown · bases `CFileSystem` (source) · vftable unknown · source `src/ms2/client/ms2/ms2animationservice.cpp:78` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_FillTargetCtx

**struct** · size 0x88 (pin) · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/magicdata.cpp:1169` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `Unk_MagicEntity*` | `m_pOwner` | the caster |
| +0x20 | `Vector3` | `m_ptOwner` | the caster's position |
| - | `char` | `m_pad2c[4]` |  |
| +0x30 | `char` | `m_aHits[0x20]` | CAtlArray<Unk_MagicHitRef> of<br>the picked entities |
| +0x50 | `Unk_MagicSrcPtr` | `m_spSrc` | the skill source |
| - | `int` | `m_n60` |  |
| +0x64 | `int` | `m_nSrcLevel` |  |
| +0x68 | `int` | `m_nSrcIndex` |  |
| - | `char` | `m_pad6c[4]` |  |
| +0x70 | `Unk_MagicValPtr` | `m_spVal` |  |
| +0x80 | `int` | `m_n80` |  |
| +0x84 | `int` | `m_n84` |  |

## Unk_FishCatch

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubecraft_1.cpp:188` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x18]` |  |
| - | `int` | `m_nCount` |  |
| - | `int` | `m_nFishId` |  |
| - | `int` | `m_nSize` |  |

## Unk_FishLine

**class** · size 0xa8 (pin) · vftable unknown · source `src/ms2/client/ms2/cubecraft_1.h:147` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pOwner` | +0 (0x1410a77c0) |
| - | `char` | `m_pad_08[0xa0]` |  |

## Unk_FishLineBody

**class** · size 0xa8 (pin) · vftable unknown · source `src/ms2/client/ms2/fishingmanager.cpp:218` · status full

flags: placeholder-name, unit-local-view

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CFishingGuideObject*` | `m_pOwner` |  |
| +0x08 | `CCubeGuideWrapper*` | `m_pGuide` | the line model |
| +0x10 | `int` | `m_nKind` | 0 = water, 1 = spot |
| +0x18 | `Timer` | `m_flyTimer` | the throw flight |
| +0x50 | `efd::Point3` | `m_kTarget` |  |
| +0x5c | `efd::Point3` | `m_kLanding` |  |
| +0x68 | `unsigned` | `m_nEffect` | the splash effect |
| +0x70 | `Timer` | `m_waitTimer` |  |

## Unk_FishPacket

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/uifishingfloatdialog.cpp:86` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_18` |  |
| +0x1c | `int` | `m_1c` | the fish id |
| +0x20 | `int` | `m_20` | rank key |
| - | `int` | `m_24` |  |
| +0x28 | `int` | `m_28` | fish size |

## Unk_FloatOwner

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/statefloat.cpp:35` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 20 | own | `MS2_SF_SLOTS` | - | `#define MS2_SF_SLOTS(a, b, c,`<br>`d, e) virtual void vfunc_##a(`<br>`); virtual void vfunc_##b();`<br>`virtual void vfunc_##c(); \`<br>`virtual void vfunc_##d();`<br>`virtual void vfunc_##e();`<br>`MS2_SF_SLOTS` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | `0x14123c3a0` | `virtual void vfunc_22(Vector3`<br>`kPos)` |
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23()` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24()` |
| 65 | own | `MS2_SF_SLOTS` | - | `MS2_SF_SLOTS(25, 26, 27, 28,`<br>`29) MS2_SF_SLOTS(30, 31, 32,`<br>`33, 34) MS2_SF_SLOTS(35, 36,`<br>`37, 38, 39) MS2_SF_SLOTS(40,`<br>`41, 42, 43, 44) MS2_SF_SLOTS(`<br>`45, 46, 47, 48, 49)`<br>`MS2_SF_SLOTS(50` |
| 66 | own | `vfunc_66` | - | `virtual void vfunc_66()` |
| 67 | own | `vfunc_67` | - | `virtual void vfunc_67()` |
| 68 | own | `vfunc_68` | `0x14166e100` | `virtual bool vfunc_68(Vector3`<br>`kMove, double fTime, int b,`<br>`unsigned c, int d)` |

*Other unit-local views:* `src/ms2/client/ms2/stateskillmagiccontrol.cpp:31`

## Unk_FlyByCameraData

**struct** · size 0x80 (pin) · vftable unknown · source `src/ms2/client/ms2/cameramode.h:118` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nKind` |  |
| +0x04 | `float` | `m_fDuration` |  |
| +0x08 | `Unk_CameraSetting` | `m_from` |  |
| +0x30 | `Unk_CameraSetting` | `m_to` |  |
| +0x58 | `float m_r58, m_r5c, m_r60,`<br>`m_r64,` | `m_r68` | the return<br>Unk_CameraSetting, not<br>constructed |
| - | `float m_r6c, m_r70, m_r74,`<br>`m_r78,` | `m_r7c` |  |

## Unk_FmBase

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/ms2flatmodelmanager.cpp:125` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `TypeCast` | - | `virtual bool TypeCast(unsigned id,`<br>`void** ppValue)` |

## Unk_FmCastingBar

**class** · size unknown · bases `UICastingBar` (source) · vftable unknown · source `src/ms2/client/ms2/fishingmanager.cpp:175` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_FmHead

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/ms2flatmodelmanager.cpp:253` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_0` |  |

## Unk_FmNames

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/fishingmanager.cpp:117` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x3f8]` |  |
| +0x3f8 | `CString` | `m_strLineGuide1` | the line guide model (mode 1) |
| +0x400 | `CString` | `m_strLineGuide0` | the line guide model (mode 0) |
| +0x408 | `CString` | `m_strSplashEffect` |  |
| - | `char` | `m_pad_410[0x10]` |  |
| +0x420 | `CString` | `m_strCubeMarkEffect` |  |
| - | `char` | `m_pad_428[0x20]` |  |
| +0x448 | `CString` | `m_aStrSizeEffect[4]` | the effect of a caught size class |

## Unk_FmNode

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/ms2flatmodelmanager.cpp:218` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_FmNode*` | `m_pLeft` |  |
| - | `Unk_FmNode*` | `m_pParent` |  |
| - | `Unk_FmNode*` | `m_pRight` |  |
| - | `char` | `m_Color` |  |
| - | `char` | `m_Isnil` |  |

## Unk_FmPC

**class** · size unknown · bases `MyPC` (source) · vftable unknown · source `src/ms2/client/ms2/fishingmanager.cpp:151` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_FmServiceManager

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/ms2flatmodelmanager.cpp:130` · status partial

flags: placeholder-name, unit-local-view, size-unknown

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
| 14 | own | `GetSystemService` | - | `virtual Unk_FmBase*`<br>`GetSystemService(unsigned id)` |

## Unk_FmWorld

**class** · size unknown · bases `WorldService` (source) · vftable unknown · source `src/ms2/client/ms2/fishingmanager.cpp:155` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_FOVInterpolator

**class** · size unknown · bases `NiFOVInterpolator` (source) · vftable unknown · source `src/ms2/client/ms2/camera.h:45` · status partial

flags: placeholder-name, size-unknown, no-fields

## Unk_FpScript

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uifamepointboarddialog.cpp:34` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_FreeCamInput

**class** · size unknown · bases `CInputKeyHandler` (source) · vftable unknown · source `src/ms2/client/ms2/editcameramode.cpp:21` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_FreeCamOption

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/editcameramode.cpp:29` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_000[0x1f4]` |  |
| - | `float` | `m_1f4` |  |

*Other unit-local views:* `src/ms2/client/ms2/freecameramode.cpp:27`

## Unk_FreeCamOptionPtr

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/editcameramode.cpp:36` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad_00` |  |
| - | `Unk_FreeCamOption*` | `m_p` |  |

## Unk_FsCell

**struct** · size 0xc (pin) · vftable unknown · source `src/ms2/client/ms2/statefishingdata.h:23` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int x, y,` | `z` |  |

## Unk_FsEffectMgr

**class** · size unknown · bases `CEffectService` (source) · vftable unknown · source `src/ms2/client/ms2/statefishingdata.cpp:116` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_FsFishMgr

**class** · size unknown · bases `CFishingManager` (source) · vftable unknown · source `src/ms2/client/ms2/statefishingdata.cpp:111` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_FsOwnerSlots

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/statefishingdata.cpp:91` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 15 | own | `MS2_FS_SLOTS` | - | `#define MS2_FS_SLOTS(a, b, c,`<br>`d, e) virtual void vfunc_##a(`<br>`); virtual void vfunc_##b();`<br>`virtual void vfunc_##c(); \`<br>`virtual void vfunc_##d();`<br>`virtual void vfunc_##e();`<br>`MS2_FS_SLOTS` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | - | `virtual efd::Point3 vfunc_18(`<br>`)` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20()` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | `0x14123c3a0` | `virtual void vfunc_22(efd::`<br>`Point3 kPos)` |
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23()` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24()` |
| 65 | own | `MS2_FS_SLOTS` | - | `MS2_FS_SLOTS(25, 26, 27, 28,`<br>`29) MS2_FS_SLOTS(30, 31, 32,`<br>`33, 34) MS2_FS_SLOTS(35, 36,`<br>`37, 38, 39) MS2_FS_SLOTS(40,`<br>`41, 42, 43, 44) MS2_FS_SLOTS(`<br>`45, 46, 47, 48, 49)`<br>`MS2_FS_SLOTS(50` |
| 66 | own | `vfunc_66` | - | `virtual void vfunc_66()` |
| 67 | own | `vfunc_67` | - | `virtual void vfunc_67()` |
| 68 | own | `vfunc_68` | `0x14166e100` | `#undef MS2_FS_SLOTS virtual`<br>`bool vfunc_68(efd::Point3`<br>`kMove, double fTime, int b,`<br>`unsigned c, int d)` |

## Unk_FsPC

**class** · size unknown · bases `PCBase` (source) · vftable unknown · source `src/ms2/client/ms2/statefishingdata.cpp:76` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 124 | own | `vfunc_124` | - | `virtual void vfunc_124()` |
| 125 | own | `vfunc_125` | - | `virtual void vfunc_125()` |
| 126 | own | `vfunc_126` | - | `virtual void vfunc_126()` |
| 127 | own | `vfunc_127` | - | `virtual void vfunc_127(CItem* pItem,`<br>`int n)` |
| 128 | own | `vfunc_128` | - | `virtual void vfunc_128(CItem* pItem,`<br>`int n)` |

## Unk_FsSpeed

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/statefishingdata.cpp:73` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float` | `m_f0` |  |
| - | `float` | `m_f4` |  |
| - | `float` | `m_f8` |  |

## Unk_FtEntity

**class** · size unknown · bases `ASGameEntity` (source) · vftable unknown · source `src/ms2/client/ms2/uiguildflagtooltip.cpp:53` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_FtSeasonEntry

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiguildflagtooltip.cpp:31` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x18]` |  |
| - | `int` | `m_nValue` |  |

## Unk_g1_EffectReq

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/usercommandcli.cpp:383` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_name` |  |
| - | `int` | `m_value` |  |
| - | `int` | `m_pad` |  |

## Unk_g1_Iter16

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/usercommandcli.cpp:380` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_00` |  |
| - | `void*` | `m_08` |  |

## Unk_g1_KeyBinding

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/usercommandcli.cpp:405` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_0[0x18]` |  |
| +0x20 | `int` | `m_20` |  |

## Unk_g1_List48

**struct** · size 0x30 (pin) · vftable unknown · source `src/ms2/client/ms2/usercommandcli.cpp:381` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_00` |  |
| - | `void*` | `m_08` |  |
| - | `void*` | `m_10` |  |
| - | `void*` | `m_18` |  |
| - | `void*` | `m_20` |  |
| - | `void*` | `m_28` |  |

## Unk_g2_Pair16

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/client/ms2/usercommandcli.cpp:486` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `a` |  |
| - | `void*` | `b` |  |

## Unk_g2_Row

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/usercommandcli.cpp:488` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_0[0x4c]` |  |
| +0x4c | `int` | `m_4c` |  |
| +0x50 | `int` | `m_50` |  |

## Unk_g3_Ref16

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/client/ms2/usercommandcli.cpp:519` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_00` |  |
| - | `void*` | `m_08` |  |

## Unk_GachaClient

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiitemgachaboxdialog.cpp:76` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0xe858]` |  |
| - | `Unk_StringOptionEntry` | `m_url` |  |

## Unk_GachaClip

**class** · size unknown · bases `ASMovieClip` (source) · vftable unknown · source `src/ms2/client/ms2/uiitemgachaboxdialog.cpp:90` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GachaData

**class** · size unknown · bases `CItemData` (source) · vftable unknown · source `src/ms2/client/ms2/uiitemgachaboxdialog.cpp:66` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GachaItem

**class** · size unknown · bases `CItem` (source) · vftable unknown · source `src/ms2/client/ms2/uiitemgachaboxdialog.cpp:69` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GachaSelf

**class** · size unknown · bases `PC` (source) · vftable unknown · source `src/ms2/client/ms2/uiitemgachaboxdialog.cpp:70` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GachaText

**class** · size 0x88 (pin) · bases `ASLabel` (source) · vftable unknown · source `src/ms2/client/ms2/uiitemgachaboxdialog.cpp:96` · status full

flags: placeholder-name, unit-local-view, no-fields

## Unk_GalleryAS

**class** · size 0x40 (pin) · vftable unknown · source `src/ms2/client/ms2/uigalleryeventdialog.cpp:40` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_0` |  |
| - | `void*` | `m_8` |  |
| - | `void*` | `m_10` |  |
| - | `void*` | `m_18` |  |
| - | `void*` | `m_20` |  |
| - | `void*` | `m_28` |  |
| - | `void*` | `m_30` |  |
| - | `void*` | `m_38` |  |

*Other unit-local views:* `src/ms2/client/ms2/uiguildhouseupgradedialog.cpp:67`

## Unk_GalleryInput

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uigalleryeventdialog.cpp:109` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual unsigned char vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual unsigned short vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual int vfunc_3()` |

## Unk_GalleryPacket

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uigalleryeventdialog.cpp:117` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_0` |  |
| - | `void*` | `stream` |  |

## Unk_GalleryPtr

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uigalleryeventdialog.h:7` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_0` |  |
| - | `T*` | `m_p` |  |

## Unk_GalleryQuest

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uigalleryeventdialog.cpp:101` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_0` |  |
| - | `void*` | `m_8` |  |
| - | `void*` | `m_10` |  |
| +0x18 | `void*` | `data` | polymorphic subobject |

## Unk_GalleryQuestGlobal

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uigalleryeventdialog.cpp:87` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_0` |  |
| - | `void*` | `m_8` |  |
| - | `Unk_GalleryQuestState` | `state` |  |

## Unk_GalleryQuestView

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uigalleryeventdialog.cpp:100` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual MS2Ptr<CQuestData> vfunc_0()` |

## Unk_GameClock

**class** · size unknown · bases `CMainSystem` (source) · vftable unknown · source `src/ms2/client/ms2/afterimageitem.cpp:111` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/soundeventmgr.cpp:178`

## Unk_GameContext

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/camera.cpp:139` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_0` |  |
| +0x08 | `efd::ServiceManager*` | `m_pServiceManager` |  |

*Other unit-local views:* `src/ms2/client/ms2/homecameramode.cpp:52`, `src/ms2/client/ms2/targetcameramode.cpp:62`, `src/ms2/client/ms2/toolcameramode.cpp:38`

## Unk_GameCore

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/windowservice.cpp:122` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad_00` |  |
| - | `Unk_Holder` | `m_holder` | +8 |

## Unk_GameOptionA

**class** · size unknown · bases `CGameOption` (source) · vftable unknown · source `src/ms2/client/ms2/scenestatemulti.cpp:200` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GaSidePopupView

**struct** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/guideaction.cpp:111` · status partial

flags: placeholder-name, assumed-names, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nKind` | the ui type |
| +0x20 | `std::vector<unsigned>` | `m_scriptIds` |  |
| +0x38 | `CStringW` | `m_strText` |  |
| +0x40 | `CStringA` | `m_strIllust` |  |
| +0x48 | `CStringA` | `m_strUsm` |  |
| +0x50 | `unsigned` | `m_nDuration` |  |
| - | `int` | `m_pad_54` |  |
| +0x58 | `CStringA` | `m_strVoice` |  |
| +0x60 | `CStringA` | `m_strSound` |  |

## Unk_GbItems

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uigambledialog.cpp:33` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_data` |  |
| - | `size_t` | `m_count` |  |
| - | `size_t` | `m_max` |  |
| - | `size_t` | `m_grow` |  |

## Unk_GbReward

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uigambledialog.cpp:39` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_0` |  |
| - | `void*` | `m_8` |  |
| - | `void*` | `m_10` |  |
| +0x18 | `Unk_GbItems` | `m_items` |  |

## Unk_GdConfig

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiguilddialog.cpp:229` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[8]` |  |
| - | `CContentShutdown` | `m_flags` |  |

## Unk_GdDungeonDialog

**class** · size unknown · bases `UIDungeonRoomDialog` (source) · vftable unknown · source `src/ms2/client/ms2/uiguilddialog.cpp:227` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GdMemberPtr

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiguilddialog.cpp:242` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_vfptr` |  |
| - | `CGuildMember*` | `m_p` |  |

## Unk_GdScript

**struct** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uigamedictionarydialog.cpp:105` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_GdWorld

**class** · size unknown · bases `WorldService` (source) · vftable unknown · source `src/ms2/client/ms2/uiguilddialog.cpp:170` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GeIter

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/guideentity_9.cpp:87` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_GeNode*` | `m_pNode` |  |

## Unk_GemNode

**class** · size unknown · bases `ASDisplayObjectContainer` (source) · vftable unknown · source `src/ms2/client/ms2/gemstoneslot.cpp:47` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GemText

**class** · size unknown · bases `ASTextField` (source) · vftable unknown · source `src/ms2/client/ms2/gemstoneslot.cpp:46` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GeNode

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/guideentity_9.cpp:81` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_GeNode*` | `m_pLeft` |  |
| - | `Unk_GeNode*` | `m_pParent` |  |
| - | `Unk_GeNode*` | `m_pRight` |  |
| - | `char` | `m_cColor` |  |
| - | `char` | `m_bNil` |  |
| - | `int` | `m_nKey` |  |
| - | `int` | `m_nValue` |  |

## Unk_GESub

**struct** · size unknown · bases `Unk_GameEventValue408` (source) · vftable unknown · source `src/ms2/client/ms2/uicameraeditdialog.cpp:1140` · status partial

flags: placeholder-name, unit-local-view, size-unknown

*Other unit-local views:* `src/ms2/commonfiles/gameeventlobbymap.cpp:24`

## Unk_GeTreeHead

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/guideentity_9.cpp:86` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_GeNode*` | `m_pHead` |  |
| - | `unsigned __int64` | `m_nSize` |  |

## Unk_GfxImageSizeView

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/asyncimageloader.cpp:343` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `GetSize` | - | `virtual Unk_ImgSize GetSize()` |

## Unk_GlCell

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/stateglide.cpp:77` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int x, y,` | `z` |  |

## Unk_GlideHit

**class** · size unknown · bases `GameObjectControllerHitReport` (source) · vftable unknown · source `src/ms2/client/ms2/stateglide.cpp:38` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GlOwnerSlots

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/stateglide.cpp:41` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 15 | own | `MS2_GL_SLOTS` | - | `#define MS2_GL_SLOTS(a, b, c,`<br>`d, e) virtual void vfunc_##a(`<br>`); virtual void vfunc_##b();`<br>`virtual void vfunc_##c(); \`<br>`virtual void vfunc_##d();`<br>`virtual void vfunc_##e();`<br>`MS2_GL_SLOTS` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | - | `virtual efd::Point3 vfunc_18(`<br>`)` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20()` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22(efd::`<br>`Point3 kDir)` |
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23()` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24()` |
| 65 | own | `MS2_GL_SLOTS` | - | `MS2_GL_SLOTS(25, 26, 27, 28,`<br>`29) MS2_GL_SLOTS(30, 31, 32,`<br>`33, 34) MS2_GL_SLOTS(35, 36,`<br>`37, 38, 39) MS2_GL_SLOTS(40,`<br>`41, 42, 43, 44) MS2_GL_SLOTS(`<br>`45, 46, 47, 48, 49)`<br>`MS2_GL_SLOTS(50` |
| 66 | own | `vfunc_66` | - | `virtual void vfunc_66()` |
| 67 | own | `vfunc_67` | - | `virtual void vfunc_67()` |
| 68 | own | `vfunc_68` | `0x14166e100` | `#undef MS2_GL_SLOTS virtual`<br>`bool vfunc_68(efd::Point3`<br>`kMove, double fTime, int b,`<br>`unsigned c, int d)` |

## Unk_GlueNode

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/reactor.cpp:798` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x18]` |  |
| - | `Unk_GlueNode*` | `left` |  |
| - | `Unk_GlueNode*` | `right` |  |
| - | `Unk_GlueNode*` | `parent` |  |

## Unk_GluePair

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/reactor.cpp:795` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `first` |  |
| - | `void*` | `second` |  |

## Unk_GlueVec

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/reactor.cpp:794` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_Int3*` | `first` |  |
| - | `Unk_Int3*` | `last` |  |
| - | `Unk_Int3*` | `end` |  |

## Unk_GmAction

**class** · size unknown · bases `TFunctor<void, EmptyParam>` (source) · vftable unknown · source `src/ms2/client/ms2/uigamemenudialog.cpp:256` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GmActor

**class** · size unknown · bases `PC` (source) · vftable unknown · source `src/ms2/client/ms2/gemslot_2.cpp:36` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GmApp

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/guideentity_1b.cpp:148` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x48]` |  |
| - | `void*` | `m_pActiveWnd` |  |

*Other unit-local views:* `src/ms2/client/ms2/uigamemenudialog.cpp:213`

## Unk_GmBreakFlags

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uigamemenudialog.cpp:237` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0[8]` |  |
| - | `Unk_GmBreakFlag` | `m_8` |  |

## Unk_GmClip

**class** · size unknown · bases `ASMovieClip` (source) · vftable unknown · source `src/ms2/client/ms2/uigamemenudialog.cpp:311` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GmConstInt

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uigamemenudialog.cpp:211` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_value` |  |

## Unk_GmConstLevel

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uigamemenudialog.cpp:212` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned int` | `m_value` |  |

## Unk_GmField

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uigamemenudialog.cpp:319` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0() = 0` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1() = 0` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2() = 0` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3() = 0` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4() = 0` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5() = 0` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6() = 0` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7() = 0` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8() = 0` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9() = 0` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10() = 0` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11() = 0` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12() = 0` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13() = 0` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14() = 0` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15() = 0` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16() = 0` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17() = 0` |
| 18 | own | `vfunc_18` | - | `virtual void vfunc_18() = 0` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19() = 0` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20() = 0` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21() = 0` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22() = 0` |
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23() = 0` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24() = 0` |
| 25 | own | `vfunc_25` | - | `virtual void vfunc_25() = 0` |
| 26 | own | `vfunc_26` | - | `virtual void vfunc_26() = 0` |
| 27 | own | `vfunc_27` | - | `virtual void vfunc_27() = 0` |
| 28 | own | `vfunc_28` | - | `virtual void vfunc_28() = 0` |
| 29 | own | `vfunc_29` | - | `virtual void vfunc_29() = 0` |
| 30 | own | `vfunc_30` | - | `virtual void vfunc_30() = 0` |
| 31 | own | `vfunc_31` | - | `virtual void vfunc_31() = 0` |
| 32 | own | `vfunc_32` | - | `virtual void vfunc_32() = 0` |
| 33 | own | `vfunc_33` | - | `virtual void vfunc_33() = 0` |
| 34 | own | `vfunc_34` | - | `virtual void vfunc_34() = 0` |
| 35 | own | `vfunc_35` | - | `virtual void vfunc_35() = 0` |
| 36 | own | `vfunc_36` | - | `virtual void vfunc_36() = 0` |
| 37 | own | `vfunc_37` | - | `virtual void vfunc_37() = 0` |
| 38 | own | `vfunc_38` | - | `virtual void vfunc_38() = 0` |
| 39 | own | `vfunc_39` | - | `virtual void vfunc_39() = 0` |
| 40 | own | `vfunc_40` | - | `virtual void vfunc_40() = 0` |
| 41 | own | `vfunc_41` | - | `virtual void vfunc_41() = 0` |
| 42 | own | `vfunc_42` | - | `virtual void vfunc_42() = 0` |
| 43 | own | `vfunc_43` | - | `virtual void vfunc_43() = 0` |
| 44 | own | `vfunc_44` | - | `virtual void vfunc_44() = 0` |
| 45 | own | `vfunc_45` | - | `virtual void vfunc_45() = 0` |
| 46 | own | `vfunc_46` | - | `virtual void vfunc_46() = 0` |
| 47 | own | `vfunc_47` | - | `virtual void vfunc_47() = 0` |
| 48 | own | `vfunc_48` | - | `virtual void vfunc_48() = 0` |
| 49 | own | `vfunc_49` | - | `virtual void vfunc_49() = 0` |
| 50 | own | `vfunc_50` | - | `virtual void vfunc_50() = 0` |
| 51 | own | `vfunc_51` | - | `virtual void vfunc_51() = 0` |
| 52 | own | `vfunc_52` | - | `virtual void vfunc_52() = 0` |
| 53 | own | `vfunc_53` | - | `virtual void vfunc_53() = 0` |
| 54 | own | `vfunc_54` | - | `virtual void vfunc_54() = 0` |
| 55 | own | `vfunc_55` | - | `virtual void vfunc_55() = 0` |
| 56 | own | `vfunc_56` | - | `virtual void vfunc_56() = 0` |
| 57 | own | `vfunc_57` | - | `virtual void vfunc_57() = 0` |
| 58 | own | `vfunc_58` | - | `virtual void vfunc_58() = 0` |
| 59 | own | `vfunc_59` | - | `virtual void vfunc_59() = 0` |
| 60 | own | `vfunc_60` | - | `virtual void vfunc_60() = 0` |
| 61 | own | `vfunc_61` | - | `virtual void vfunc_61() = 0` |
| 62 | own | `vfunc_62` | - | `virtual void vfunc_62() = 0` |
| 63 | own | `vfunc_63` | - | `virtual void vfunc_63() = 0` |
| 64 | own | `vfunc_64` | - | `virtual void vfunc_64() = 0` |
| 65 | own | `vfunc_65` | - | `virtual void vfunc_65() = 0` |
| 66 | own | `vfunc_66` | - | `virtual void vfunc_66() = 0` |
| 67 | own | `vfunc_67` | - | `virtual void vfunc_67() = 0` |
| 68 | own | `vfunc_68` | - | `virtual void vfunc_68() = 0` |
| 69 | own | `vfunc_69` | - | `virtual void vfunc_69() = 0` |
| 70 | own | `vfunc_70` | - | `virtual void vfunc_70() = 0` |
| 71 | own | `vfunc_71` | - | `virtual void vfunc_71() = 0` |
| 72 | own | `vfunc_72` | - | `virtual void vfunc_72() = 0` |
| 73 | own | `vfunc_73` | - | `virtual void vfunc_73() = 0` |
| 74 | own | `vfunc_74` | - | `virtual void vfunc_74() = 0` |
| 75 | own | `vfunc_75` | - | `virtual void vfunc_75() = 0` |
| 76 | own | `vfunc_76` | - | `virtual void vfunc_76() = 0` |
| 77 | own | `vfunc_77` | - | `virtual void vfunc_77() = 0` |
| 78 | own | `vfunc_78` | - | `virtual void vfunc_78() = 0` |
| 79 | own | `vfunc_79` | - | `virtual void vfunc_79() = 0` |
| 80 | own | `vfunc_80` | - | `virtual void vfunc_80() = 0` |
| 81 | own | `vfunc_81` | - | `virtual void vfunc_81() = 0` |
| 82 | own | `vfunc_82` | - | `virtual void vfunc_82() = 0` |
| 83 | own | `vfunc_83` | - | `virtual void vfunc_83() = 0` |
| 84 | own | `vfunc_84` | - | `virtual void vfunc_84() = 0` |
| 85 | own | `vfunc_85` | - | `virtual void vfunc_85() = 0` |
| 86 | own | `vfunc_86` | - | `virtual void vfunc_86() = 0` |
| 87 | own | `vfunc_87` | - | `virtual void vfunc_87() = 0` |
| 88 | own | `vfunc_88` | - | `virtual void vfunc_88() = 0` |
| 89 | own | `vfunc_89` | - | `virtual void vfunc_89() = 0` |
| 90 | own | `vfunc_90` | - | `virtual void vfunc_90() = 0` |
| 91 | own | `vfunc_91` | - | `virtual void vfunc_91() = 0` |
| 92 | own | `vfunc_92` | - | `virtual void vfunc_92() = 0` |
| 93 | own | `vfunc_93` | - | `virtual void vfunc_93() = 0` |
| 94 | own | `vfunc_94` | - | `virtual void vfunc_94() = 0` |
| 95 | own | `vfunc_95` | - | `virtual void vfunc_95() = 0` |
| 96 | own | `vfunc_96` | - | `virtual void vfunc_96() = 0` |
| 97 | own | `vfunc_97` | - | `virtual void vfunc_97() = 0` |
| 98 | own | `vfunc_98` | - | `virtual void vfunc_98() = 0` |
| 99 | own | `vfunc_99` | - | `virtual void vfunc_99() = 0` |
| 100 | own | `vfunc_100` | - | `virtual void vfunc_100() = 0` |
| 101 | own | `vfunc_101` | - | `virtual void vfunc_101() = 0` |
| 102 | own | `vfunc_102` | - | `virtual void vfunc_102() = 0` |
| 103 | own | `vfunc_103` | - | `virtual void vfunc_103() = 0` |
| 104 | own | `vfunc_104` | - | `virtual void vfunc_104() = 0` |
| 105 | own | `vfunc_105` | - | `virtual void vfunc_105() = 0` |
| 106 | own | `vfunc_106` | - | `virtual void vfunc_106() = 0` |
| 107 | own | `vfunc_107` | - | `virtual void vfunc_107() = 0` |
| 108 | own | `vfunc_108` | - | `virtual void vfunc_108() = 0` |
| 109 | own | `vfunc_109` | - | `virtual void vfunc_109() = 0` |
| 110 | own | `vfunc_110` | - | `virtual void vfunc_110() = 0` |
| 111 | own | `vfunc_111` | - | `virtual void vfunc_111() = 0` |
| 112 | own | `vfunc_112` | - | `virtual void vfunc_112() = 0` |
| 113 | own | `vfunc_113` | - | `virtual void vfunc_113() = 0` |
| 114 | own | `vfunc_114` | - | `virtual void vfunc_114() = 0` |
| 115 | own | `vfunc_115` | - | `virtual void vfunc_115() = 0` |
| 116 | own | `vfunc_116` | - | `virtual void vfunc_116() = 0` |
| 117 | own | `vfunc_117` | - | `virtual void vfunc_117() = 0` |
| 118 | own | `vfunc_118` | - | `virtual void vfunc_118() = 0` |
| 119 | own | `vfunc_119` | - | `virtual void vfunc_119() = 0` |
| 120 | own | `vfunc_120` | - | `virtual void vfunc_120() = 0` |
| 121 | own | `vfunc_121` | - | `virtual void vfunc_121() = 0` |
| 122 | own | `vfunc_122` | - | `virtual void vfunc_122() = 0` |
| 123 | own | `vfunc_123` | - | `virtual void vfunc_123() = 0` |
| 124 | own | `vfunc_124` | - | `virtual void vfunc_124() = 0` |
| 125 | own | `vfunc_125` | - | `virtual void vfunc_125() = 0` |
| 126 | own | `vfunc_126` | - | `virtual void vfunc_126() = 0` |
| 127 | own | `vfunc_127` | - | `virtual void vfunc_127() = 0` |
| 128 | own | `vfunc_128` | - | `virtual void vfunc_128() = 0` |
| 129 | own | `vfunc_129` | - | `virtual void vfunc_129() = 0` |
| 130 | own | `vfunc_130` | - | `virtual void vfunc_130() = 0` |
| 131 | own | `vfunc_131` | - | `virtual void vfunc_131() = 0` |
| 132 | own | `vfunc_132` | - | `virtual void vfunc_132() = 0` |
| 133 | own | `vfunc_133` | - | `virtual void vfunc_133() = 0` |
| 134 | own | `vfunc_134` | - | `virtual void vfunc_134() = 0` |
| 135 | own | `vfunc_135` | - | `virtual void vfunc_135() = 0` |
| 136 | own | `vfunc_136` | - | `virtual void vfunc_136() = 0` |
| 137 | own | `vfunc_137` | - | `virtual void vfunc_137() = 0` |
| 138 | own | `vfunc_138` | - | `virtual void vfunc_138() = 0` |
| 139 | own | `vfunc_139` | - | `virtual void vfunc_139() = 0` |
| 140 | own | `vfunc_140` | - | `virtual void vfunc_140() = 0` |
| 141 | own | `vfunc_141` | - | `virtual void vfunc_141() = 0` |
| 142 | own | `vfunc_142` | - | `virtual void vfunc_142() = 0` |
| 143 | own | `vfunc_143` | - | `virtual void vfunc_143() = 0` |
| 144 | own | `vfunc_144` | - | `virtual void vfunc_144() = 0` |
| 145 | own | `vfunc_145` | - | `virtual void vfunc_145() = 0` |
| 146 | own | `vfunc_146` | - | `virtual void vfunc_146() = 0` |
| 147 | own | `vfunc_147` | - | `virtual void vfunc_147(Unk_GmSlot* p)`<br>`= 0` |

## Unk_GmFileSystem

**class** · size unknown · bases `CFileSystem` (source) · vftable unknown · source `src/ms2/client/ms2/guideentity_1b.cpp:137` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GmGalleryEvent

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/uigamemenudialog.cpp:133` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GmGlobals

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uigamemodeselectdialog.cpp:30` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0000[0xe548]` |  |
| - | `CStringW` | `m_e548` | rpg movie path |
| - | `CStringW` | `m_e550` | royale movie path |

## Unk_GmItem

**class** · size unknown · bases `ASMovieClip` (source) · vftable unknown · source `src/ms2/client/ms2/uigamemenudialog.cpp:310` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GmKeys

**class** · size unknown · bases `CInputKeyHandler` (source) · vftable unknown · source `src/ms2/client/ms2/uiblackmarketdialog.cpp:76` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/unnamed/unit_1412c3ac0_uiiguide-moviedialog.cpp:27`

## Unk_GmMenuEntry

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uigamemenudialog.cpp:259` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `char` | `m_pad_00[0x18]` | CPtred header (vtable,<br>reference count) |
| +0x18 | `int` | `m_18` | the menu id |
| - | `char` | `m_pad_1c[0x20 - 0x1c]` |  |
| +0x20 | `CString` | `m_strName` | the menu name (also the<br>flash layer name) |
| +0x28 | `int` | `m_28` | big flag |
| - | `char` | `m_pad_2c[0x30 - 0x2c]` |  |
| +0x30 | `Unk_GmAction` | `m_action` |  |
| +0x38 | `Unk_GmMenuRange` | `m_eventPeriod` | active: the name gets the<br>"_event" suffix<br>(0x14193ae90) |
| +0x40 | `Unk_GmMenuRange` | `m_period` | the event period<br>(0x14193a7b0) |
| +0x48 | `CStringW` | `m_strTip` |  |
| +0x50 | `CStringW` | `m_strTipOff` |  |
| +0x58 | `int` | `m_58` | tooltip id |
| - | `char` | `m_pad_5c[0x60 - 0x5c]` |  |
| +0x60 | `CString` | `m_strCaption` | the "$s_..." caption key<br>(0x14193a7b0 looks it up) |
| +0x68 | `int` | `m_nOpenUi` | dialog opened by the<br>entry |

## Unk_GmMenuRange

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uigamemenudialog.cpp:251` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x8]` |  |

## Unk_GmMenuTable

**class** · size unknown · bases `CGameMenuTable` (source) · vftable unknown · source `src/ms2/client/ms2/uigamemenudialog.cpp:290` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GmNet

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uigamemenudialog.cpp:135` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0() = 0` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1() = 0` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2() = 0` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3() = 0` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4() = 0` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5() = 0` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6() = 0` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7() = 0` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8() = 0` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9() = 0` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10() = 0` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11() = 0` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12() = 0` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13() = 0` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14() = 0` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15() = 0` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16() = 0` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17() = 0` |
| 18 | own | `vfunc_18` | - | `virtual void vfunc_18() = 0` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19() = 0` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20() = 0` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21() = 0` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22() = 0` |
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23() = 0` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24() = 0` |
| 25 | own | `vfunc_25` | - | `virtual void vfunc_25() = 0` |
| 26 | own | `vfunc_26` | - | `virtual void vfunc_26() = 0` |
| 27 | own | `vfunc_27` | - | `virtual void vfunc_27() = 0` |
| 28 | own | `vfunc_28` | - | `virtual void vfunc_28() = 0` |
| 29 | own | `vfunc_29` | - | `virtual void vfunc_29() = 0` |
| 30 | own | `vfunc_30` | - | `virtual void vfunc_30() = 0` |
| 31 | own | `vfunc_31` | - | `virtual void vfunc_31() = 0` |
| 32 | own | `vfunc_32` | - | `virtual void vfunc_32() = 0` |
| 33 | own | `vfunc_33` | - | `virtual void vfunc_33() = 0` |
| 34 | own | `vfunc_34` | - | `virtual void vfunc_34() = 0` |
| 35 | own | `vfunc_35` | - | `virtual void vfunc_35() = 0` |
| 36 | own | `vfunc_36` | - | `virtual void vfunc_36() = 0` |
| 37 | own | `vfunc_37` | - | `virtual void vfunc_37() = 0` |
| 38 | own | `vfunc_38` | - | `virtual void vfunc_38() = 0` |
| 39 | own | `vfunc_39` | - | `virtual void vfunc_39() = 0` |
| 40 | own | `vfunc_40` | - | `virtual void vfunc_40() = 0` |
| 41 | own | `vfunc_41` | - | `virtual void vfunc_41() = 0` |
| 42 | own | `vfunc_42` | - | `virtual void vfunc_42() = 0` |
| 43 | own | `vfunc_43` | - | `virtual void vfunc_43() = 0` |
| 44 | own | `vfunc_44` | - | `virtual void vfunc_44() = 0` |
| 45 | own | `vfunc_45` | - | `virtual void vfunc_45() = 0` |
| 46 | own | `vfunc_46` | - | `virtual void vfunc_46() = 0` |
| 47 | own | `vfunc_47` | - | `virtual void vfunc_47() = 0` |
| 48 | own | `vfunc_48` | - | `virtual void vfunc_48() = 0` |
| 49 | own | `vfunc_49` | - | `virtual void vfunc_49() = 0` |
| 50 | own | `vfunc_50` | - | `virtual void vfunc_50() = 0` |
| 51 | own | `vfunc_51` | - | `virtual void vfunc_51() = 0` |
| 52 | own | `vfunc_52` | - | `virtual void vfunc_52() = 0` |
| 53 | own | `vfunc_53` | - | `virtual void vfunc_53() = 0` |
| 54 | own | `vfunc_54` | - | `virtual void vfunc_54() = 0` |
| 55 | own | `vfunc_55` | - | `virtual void vfunc_55() = 0` |
| 56 | own | `vfunc_56` | - | `virtual void vfunc_56() = 0` |
| 57 | own | `vfunc_57` | - | `virtual void vfunc_57() = 0` |
| 58 | own | `vfunc_58` | - | `virtual void vfunc_58() = 0` |
| 59 | own | `vfunc_59` | - | `virtual void vfunc_59() = 0` |
| 60 | own | `vfunc_60` | - | `virtual void vfunc_60() = 0` |
| 61 | own | `vfunc_61` | - | `virtual void vfunc_61() = 0` |
| 62 | own | `vfunc_62` | - | `virtual void vfunc_62() = 0` |
| 63 | own | `vfunc_63` | - | `virtual void vfunc_63() = 0` |
| 64 | own | `vfunc_64` | - | `virtual void vfunc_64() = 0` |
| 65 | own | `vfunc_65` | - | `virtual void vfunc_65() = 0` |
| 66 | own | `vfunc_66` | - | `virtual void vfunc_66() = 0` |

## Unk_GmNodeRef

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uigamemenudialog.cpp:284` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_0` |  |
| - | `void*` | `m_8` |  |

## Unk_GmNotify

**class** · size unknown · bases `NotifyObject` (source) · vftable unknown · source `src/ms2/client/ms2/uigamemenudialog.cpp:206` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_18[8]` |  |
| - | `CStringW` | `m_20` |  |

## Unk_GmPane

**class** · size unknown · bases `UISwfEntity` (source) · vftable unknown · source `src/ms2/client/ms2/guideentity_1b.cpp:145` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GmPlayerFlags

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/guideentity_1b.cpp:150` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_a` |  |
| - | `unsigned char` | `m_b` |  |
| - | `unsigned char` | `m_nMode` |  |

## Unk_GmPoint

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uigamemenudialog.cpp:316` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `x` |  |
| - | `int` | `y` |  |

## Unk_GmQuest

**class** · size unknown · bases `CPtred`, `Unk_GmQuestIface` (source) · vftable unknown · source `src/ms2/client/ms2/uigamemenudialog.cpp:307` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GmQuestHolder

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uigamemenudialog.cpp:239` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0[0x10]` |  |
| - | `Unk_GmQuestState` | `state` |  |

## Unk_GmQuestIface

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uigamemenudialog.cpp:306` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual int vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual int vfunc_3()` |

## Unk_GmSlot

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/uigamemenudialog.cpp:318` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x20]` |  |

## Unk_GmStartButton

**class** · size unknown · bases `ASButton` (source) · vftable unknown · source `src/ms2/client/ms2/uigamemodeselectdialog.cpp:24` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GmTable

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uigamemenudialog.cpp:218` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0[0x61f8]` |  |
| - | `Unk_GmConstInt` | `m_61f8` |  |
| - | `char` | `m_pad_61fc[0x62a8 - 0x61fc]` |  |
| - | `Unk_GmConstInt` | `m_62a8` |  |
| - | `char` | `m_pad_62ac[0x6358 - 0x62ac]` |  |
| - | `Unk_GmConstInt` | `m_6358` |  |
| - | `char` | `m_pad_635c[0x6dd0 - 0x635c]` |  |
| - | `Unk_GmConstInt` | `m_6dd0` |  |
| - | `char` | `m_pad_6dd4[0x8c10 - 0x6dd4]` |  |
| - | `Unk_GmConstLevel` | `m_8c10` |  |
| - | `char` | `m_pad_8c14[0x8c68 - 0x8c14]` |  |
| - | `Unk_GmConstLevel` | `m_8c68` |  |
| - | `char` | `m_pad_8c6c[0x8de0 - 0x8c6c]` |  |
| - | `Unk_GmConstInt` | `m_8de0` |  |

## Unk_GmTarget

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uigamemenudialog.cpp:299` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_pad_0[7]` |  |
| - | `int` | `m_1c` |  |
| - | `int` | `m_20` |  |
| - | `int` | `m_24` |  |

## Unk_GmTargetRef

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uigamemenudialog.cpp:300` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_0` |  |
| - | `void*` | `m_8` |  |

## Unk_GmTimeRunEvent

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/uigamemenudialog.cpp:132` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GoAnchor

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:3916` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |

## Unk_GoAnchorPtr

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/gameobject.cpp:133` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad[2]` |  |

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:7762`

## Unk_GoAttachment

**class** · size 0x10 (comment) · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:3915` · status partial

flags: placeholder-name, unit-local-view, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |

*Other unit-local views:* `src/ms2/client/ms2/dropitem.cpp:121`, `src/ms2/client/ms2/gameobject.cpp:92`, `src/ms2/client/ms2/pcbase.cpp:294`, `src/ms2/unnamed/unit_14108e1e0_npcactorandvibrate.cpp:293`

## Unk_GoAutoCfg

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiitemgetoptiondialog.cpp:51` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0[0xb0]` |  |
| +0xb0 | `int` | `m_nMeso` |  |
| +0xb4 | `int` | `m_nMerat` |  |
| +0xb8 | `int` | `m_nEtc` |  |
| +0xbc | `int` | `m_nToken` |  |
| +0xc0 | `int` | `m_nEquip` |  |
| +0xc4 | `int` | `m_nConsume` |  |
| +0xc8 | `int` | `m_nGemstone` |  |
| +0xcc | `int` | `m_nPet` |  |
| +0xd0 | `int` | `m_nOther` |  |
| +0xd4 | `int` | `m_nGrade` |  |

## Unk_GoButton

**class** · size unknown · bases `ASMovieClip` (source) · vftable unknown · source `src/ms2/client/ms2/uigameoptiondialog.cpp:45` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GoCamEvent

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/gameobject.cpp:122` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x28]` |  |
| +0x28 | `int` | `m_nTarget` |  |
| +0x2c | `int` | `m_nOwner` |  |

## Unk_GoCamMode

**class** · size unknown · bases `CPVPCameraMode` (source) · vftable unknown · source `src/ms2/client/ms2/gameobject.cpp:121` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GoCfgValue

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/gameoption.cpp:467` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x58]` |  |

## Unk_GoCheck

**class** · size 0x88 (comment) · bases `ASButton` (source) · vftable unknown · source `src/ms2/client/ms2/gameoption.cpp:122` · status full

flags: placeholder-name, unit-local-view, no-fields

*Other unit-local views:* `src/ms2/client/ms2/uigraphicoptiondialog.cpp:30`, `src/ms2/client/ms2/uiitemgetoptiondialog.cpp:23`

## Unk_GoConfig

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/gameobject.cpp:62` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0xa58]` |  |
| +0xa58 | `Unk_GoCfgValue` | `m_kUpdateRate` | mesh update passes per second |
| +0xab0 | `Unk_GoCfgValue` | `m_kUpdateDuration` |  |

*Other unit-local views:* `src/ms2/client/ms2/gameoption.cpp:472`

## Unk_GoDeviceInfo

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/gameoption.cpp:840` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad0[8]` |  |
| +0x08 | `int` | `m_nVendor` |  |
| - | `char` | `m_pad1[0xc]` |  |
| +0x18 | `CStringW` | `m_strName` |  |
| - | `char` | `m_pad2[0x38 - 0x20]` |  |
| +0x38 | `unsigned __int64` | `m_nBandwidth` |  |

## Unk_GoDialog

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/gameoption.cpp:127` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x28]` |  |
| +0x28 | `int` | `m_nId` | the option id |
| - | `int` | `m_pad2` |  |
| +0x30 | `MS2Ptr<AScript>` | `m_root` | the AS root |

## Unk_GoEntity

**class** · size unknown · bases `UIDialog` (source) · vftable unknown · source `src/ms2/client/ms2/uiitemgetoptiondialog.cpp:27` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GoField

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/gameobject.cpp:72` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned __int64` | `m_nFieldId` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual int vfunc_2(NiPoint3 kPos)` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual NiPoint3 vfunc_4(const`<br>`NiPoint3& kPos)` |

*Other unit-local views:* `src/ms2/client/ms2/worldservice_1.cpp:172`, `src/ms2/client/ms2/worldservice_3.cpp:417`, `src/ms2/client/ms2/worldservice_4.cpp:212`

## Unk_GoFloat3

**struct** · size 0x10 (comment) · vftable unknown · source `src/ms2/client/ms2/gameobject.cpp:130` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float x, y,` | `z` |  |

## Unk_GoGfxDevice

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/gameoption.cpp:889` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x728]` |  |
| +0x728 | `Unk_GoModeSource*` | `m_pModes` |  |

## Unk_GoGpuMgr

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/gameoption.cpp:1591` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x28]` |  |
| +0x28 | `unsigned __int64` | `m_nVideoMem` |  |

## Unk_GoGraphics

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uigraphicoptiondialog.cpp:36` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x19]` |  |
| +0x19 | `bool` | `m_bHdr` |  |
| - | `char` | `m_pad_1a[2]` |  |
| +0x1c | `bool` | `m_bShimmer` |  |
| - | `char` | `m_pad_1d[2]` |  |
| +0x1f | `bool` | `m_bMirror` |  |
| +0x20 | `int` | `m_nShadow` |  |

## Unk_GoModeArray

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/gameoption.cpp:873` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad0[8]` |  |
| +0x08 | `Unk_GoRawMode**` | `m_ppData` |  |
| - | `short` | `m_s10` |  |
| +0x12 | `unsigned short` | `m_nCount` |  |

## Unk_GoModelKey

**struct** · size 0x10 (comment) · vftable unknown · source `src/ms2/client/ms2/gameobject.h:52` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad_00` |  |
| - | `void*` | `m_pad_08` |  |

## Unk_GoModeSource

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/gameoption.cpp:882` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x458]` |  |
| +0x458 | `Unk_GoModeArray` | `m_modes` |  |

## Unk_GoMovieMgr

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uigraphicoptiondialog.cpp:53` · status partial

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

## Unk_GoOpt

**class** · size 0x10 (pin) · vftable unknown · source `src/ms2/client/ms2/uiitemgetoptiondialog.h:11` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `bool` | `m_bEquip` |  |
| +0x01 | `bool` | `m_bConsume` |  |
| +0x02 | `bool` | `m_bEtc` |  |
| +0x03 | `bool` | `m_bMeso` |  |
| +0x04 | `bool` | `m_bMerat` |  |
| +0x05 | `bool` | `m_bToken` |  |
| +0x06 | `bool` | `m_bOther` |  |
| +0x07 | `bool` | `m_bGemstone` |  |
| +0x08 | `bool` | `m_bPet` |  |
| +0x0c | `int` | `m_nGrade` | lowest equip grade (1..6) |

## Unk_GoPacket

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiitemgetoptiondialog.cpp:34` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned int` | `m_nMeso` |  |
| - | `unsigned int` | `m_nMerat` |  |
| - | `unsigned int` | `m_nEtc` |  |
| - | `unsigned int` | `m_nToken` |  |
| - | `unsigned int` | `m_nEquip` |  |
| - | `unsigned int` | `m_nConsume` |  |
| - | `unsigned int` | `m_nGemstone` |  |
| - | `unsigned int` | `m_nPet` |  |
| - | `unsigned int` | `m_nOther` |  |
| - | `int` | `m_nGrade` |  |

## Unk_GoPicker

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/gameobject.cpp:144` · status partial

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
| 16 | own | `vfunc_16` | - | `virtual ecr::PickService::`<br>`PickRecord* vfunc_16(const efd::`<br>`Point3& kOrigin, const efd::Point3&`<br>`kDir, NiAVObject* pRoot, bool b, bool b2,`<br>`bool b3)` |

## Unk_GoRadio

**class** · size unknown · bases `ASButton` (source) · vftable unknown · source `src/ms2/client/ms2/gameoption.cpp:123` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GoRawMode

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/gameoption.cpp:867` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_nWidth` |  |
| - | `int` | `m_nHeight` |  |
| - | `int` | `m_nFormat` |  |

*Other unit-local views:* `src/ms2/client/ms2/gameoptionstruct.cpp:1841`

## Unk_GoResMode

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/gameoption.cpp:928` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_nIndex` |  |
| - | `std::pair<int, int>` | `m_size` |  |

## Unk_GoSlider

**class** · size unknown · bases `ASSlider` (source) · vftable unknown · source `src/ms2/client/ms2/gameoption.cpp:124` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GoTipPaths

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uigameoptiondialog.cpp:51` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0xe0]` |  |
| +0xe0 | `CString` | `m_strHdr` |  |
| +0xe8 | `CString` | `m_strShimmer` |  |

## Unk_GoWorld

**class** · size unknown · bases `WorldService` (source) · vftable unknown · source `src/ms2/client/ms2/gameobject.cpp:84` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GpAS

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uibuddyeventlistener.cpp:108` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/uigamepadmenudialog.cpp:122`, `src/ms2/client/ms2/uiguildhouseupgradedialog.cpp:63`

## Unk_GpButton

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uigamepadmenudialog.cpp:111` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/uiglobalportaldialog.cpp:28`

## Unk_GpClip

**class** · size unknown · bases `ASMovieClip` (source) · vftable unknown · source `src/ms2/client/ms2/uigamepadmenudialog.cpp:115` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GpCondObj

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uigamepadmenudialog.cpp:75` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual int vfunc_2()` |

## Unk_GpCondRef

**class** · size 0x8 (pin) · vftable unknown · source `src/ms2/client/ms2/uigamepadmenudialog.cpp:81` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_GpCondObj*` | `m_p` |  |

## Unk_GpDb

**class** · size unknown · bases `CGameMenuTable` (source) · vftable unknown · source `src/ms2/client/ms2/uigamepadmenudialog.cpp:104` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GpDialog

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/gameoptiongamepad.cpp:47` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x28]` |  |
| - | `int` | `m_nId` |  |
| - | `int` | `m_pad2` |  |
| - | `MS2Ptr<AScript>` | `m_root` |  |

## Unk_GpInputView

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/gameoptiongamepad.cpp:56` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x124]` |  |
| - | `int` | `m_nCursorMode` |  |

## Unk_GpNode

**class** · size 0x50 (pin) · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/uigamepadmenudialog.cpp:92` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nId` |  |
| - | `int` | `m_pad_1c` |  |
| +0x20 | `ATL::CAtlArray<MS2Ptr<Unk_GpNode> >` | `m_children` |  |
| +0x40 | `int` | `m_nRow` |  |
| +0x44 | `int` | `m_nCol` |  |
| - | `int` | `m_pad_48[2]` |  |

## Unk_GpParams

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiglobalportaldialog.cpp:39` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x30]` |  |
| - | `void*` | `m_pButton` |  |

## Unk_GpSettings

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/gameoptiongamepad.cpp:28` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x1a0]` |  |
| - | `Unk_GpState` | `m_gamepad` |  |
| - | `char` | `m_pad2[0x230 - 0x1b0]` |  |
| +0x230 | `char` | `m_defaults` | the default block |

## Unk_GpState

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/client/ms2/gameoptiongamepad.h:11` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `bool` | `m_bUse` | use the gamepad |
| +0x01 | `bool` | `m_bShowSkillName` |  |
| +0x02 | `bool` | `m_bVibration` |  |
| +0x04 | `float` | `m_fSensitivityH` | 0.01..  (shown x100) |
| +0x08 | `float` | `m_fSensitivityV` |  |
| +0x0c | `int` | `m_nLStickSensitivity` |  |

## Unk_GraphicsOptions

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/mainsystem.cpp:113` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64 m_00, m_08, m_10,` | `m_18` |  |
| +0x20 | `int` | `m_iFrameLimit` |  |

## Unk_GraphicState

**struct** · size 0x30 (pin) · vftable unknown · source `src/ms2/client/ms2/gameoptiongraphicdefault.h:7` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nQuality` | (default 3) |
| +0x04 | `int` | `m_nResIdx` | (default 0) the resolution row |
| +0x08 | `int` | `m_nScreenMode` | (default 1) 1 window, 2 full window |
| +0x0c | `int` | `m_n0c` | (default 1) |
| +0x10 | `int` | `m_nEffectStep` | (default 3) |
| +0x14 | `bool` | `m_bShowFrameRate` | (default 0) |
| +0x15 | `bool` | `m_b15` | (default 0) |
| +0x16 | `bool` | `m_bVsync` | (default 1) |
| +0x17 | `bool` | `m_bEnchantEffect` | (default 1) |
| +0x18 | `bool` | `m_b18` | (default 1) |
| +0x19 | `bool` | `m_bHdr` | (default 0) |
| +0x1a | `bool` | `m_b1a` | (default 0) |
| +0x1b | `bool` | `m_b1b` | (default 0) |
| +0x1c | `bool` | `m_bShimmer` | (default 0) |
| +0x1d | `bool` | `m_b1d` | (default 1) |
| +0x1e | `bool` | `m_b1e` | (default 1) |
| +0x1f | `bool` | `m_b1f` | (default 1); see ctor 0x14125d8c0 |
| +0x20 | `int` | `m_nShadow` | (default 2) |
| +0x24 | `int` | `m_nWidth` | (default 0x400) |
| +0x28 | `int` | `m_nHeight` | (default 0x300) |
| +0x2c | `int` | `m_nMultisampling` | (default 0) |

## Unk_GraphicState2

**struct** · size 0x14 (pin) · vftable unknown · source `src/ms2/client/ms2/gameoptiongraphicdefault.h:33` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nOptimalHide` | (default 0) |
| +0x04 | `bool` | `m_bHideAlways` | (default 1) |
| +0x05 | `bool` | `m_bHideBossBattle` | (default 0) |
| +0x06 | `bool` | `m_bShowGuild` | (default 0) |
| +0x07 | `bool` | `m_bShowParty` | (default 0) |
| +0x08 | `bool` | `m_bShowCustom` | (default 0) |
| +0x0c | `int` | `m_nCustomInput` | (default 0) |
| +0x10 | `bool` | `m_b10` | (default 1) |
| +0x11 | `bool` | `m_bShowPhysx` | (default 0) |

## Unk_GrConfig

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/gamerankingcli.cpp:45` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[8]` |  |
| - | `Unk_GrBanFlags` | `m_8` |  |

## Unk_GrGuildManager

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/gamerankingcli.cpp:59` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[8]` |  |
| - | `CGuildInfo` | `m_8` |  |

## Unk_GrmControl

**class** · size unknown · bases `ASUIComponent` (source) · vftable unknown · source `src/ms2/client/ms2/uigroupmessenger.cpp:115` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 24 | own | `GRM_V` | - | `#define GRM_V(n) virtual void vfunc_##n(`<br>`); GRM_V(16) GRM_V(17) GRM_V(18) GRM_V(`<br>`19) GRM_V(20) GRM_V(21) GRM_V(22) GRM_V(`<br>`23) #undef GRM_V virtual void vfunc_24(`<br>`bool b)` |

## Unk_GrmKeys

**class** · size unknown · bases `CInputKeyHandler` (source) · vftable unknown · source `src/ms2/client/ms2/uigroupmessenger.cpp:163` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GroundFiles

**class** · size unknown · bases `CFileSystem` (source) · vftable unknown · source `src/ms2/client/ms2/groundeffectdata.cpp:64` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GroundOwner

**class** · size unknown · bases `PCBase` (source) · vftable unknown · source `src/ms2/client/ms2/groundeffectdata.cpp:75` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GsApp

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/gameoptionstruct.cpp:1858` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0xd0]` |  |
| +0xd0 | `bool` | `m_bd0` |  |

## Unk_GsAutoLoot

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/gameoptionstruct.cpp:2416` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `bool` | `m_bEquip` |  |
| +0x01 | `bool` | `m_bConsume` |  |
| +0x02 | `bool` | `m_bEtc` |  |
| +0x03 | `bool` | `m_bMeso` |  |
| +0x04 | `bool` | `m_bMerat` |  |
| +0x05 | `bool` | `m_bToken` |  |
| +0x06 | `bool` | `m_bOther` |  |
| +0x07 | `bool` | `m_bGemStone` |  |
| +0x08 | `bool` | `m_bPet` |  |
| +0x0c | `int` | `m_nEquipGrade` |  |

## Unk_GsCamArg

**class** · size 0x28 (pin) · vftable unknown · source `src/ms2/client/ms2/uiscenegame.cpp:108` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int m_0, m_4, m_8, m_c, m_10, m_14, m_18, m_1c, m_20,` | `m_24` |  |

## Unk_GsCheck

**class** · size unknown · bases `ASButton` (source) · vftable unknown · source `src/ms2/client/ms2/uigemsettingdialog.cpp:24` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GsCineMgr

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiscenegame.cpp:720` · status partial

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
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10(int n)` |

## Unk_GsCommunityB

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/gameoptionstruct.cpp:1104` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `bool` | `m_b[0xb]` |  |

## Unk_GsConnect

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/gameoptionstruct.cpp:2398` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CStringW` | `m_strRegion` |  |
| +0x08 | `CStringW` | `m_strWorldName` |  |
| +0x10 | `CString` | `m_strChannel` |  |
| +0x18 | `CString` | `m_strUserName` |  |
| +0x20 | `CStringW` | `m_strCharName` |  |
| +0x28 | `unsigned __int64` | `m_nCharSN` |  |
| +0x30 | `bool` | `m_bSaveUserName` |  |
| +0x31 | `bool` | `m_bLoginByLocaleName` |  |
| - | `char` | `m_pad32[6]` |  |
| +0x38 | `Unk_GsIdArray` | `m_charList` | (CAtlArray, 0x20 bytes) |

## Unk_GsDbgLog

**class** · size unknown · bases `CDebugConsole` (source) · vftable unknown · source `src/ms2/client/ms2/uiscenegame.cpp:939` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GsDialog

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/gameoptionstruct.cpp:100` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x28]` |  |
| +0x28 | `int` | `m_nId` | the option id |
| - | `int` | `m_pad2` |  |
| +0x30 | `MS2Ptr<AScript>` | `m_root` | the AS root |

## Unk_GsDlg3

**class** · size unknown · bases `UIClosetDialog` (source) · vftable unknown · source `src/ms2/client/ms2/uiscenegame.cpp:138` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GsDlgA

**class** · size unknown · bases `UIDialog` (source) · vftable unknown · source `src/ms2/client/ms2/uiscenegame.cpp:937` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GsEntity

**class** · size unknown · bases `UIDialog` (source) · vftable unknown · source `src/ms2/client/ms2/uigemsettingdialog.cpp:26` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GsEquip

**class** · size unknown · bases `PCGemEquip` (source) · vftable unknown · source `src/ms2/client/ms2/uigemsettingdialog.cpp:29` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GsEtc

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/gameoptionstruct.cpp:2431` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `bool` | `m_bInformGuildArenaMatching` |  |
| +0x01 | `bool` | `m_bInformRankDuelMatchingObserve` |  |
| +0x08 | `__int64` | `m_nLastCheckDontAskCubeBuy` |  |
| +0x10 | `__int64` | `m_nLastCheckDontAskOpenBoxMessage` |  |
| +0x18 | `__int64` | `m_nLastCheckDontAskCurrencyOverflow` |  |
| +0x20 | `bool` | `m_bDisplayEpicQuest` |  |
| +0x21 | `bool` | `m_bDisplayWorldQuestV2` |  |
| +0x22 | `bool` | `m_bDisplayRepeatQuest` |  |
| +0x24 | `int` | `m_nAutoFishingLastPackageIndex` |  |
| +0x28 | `int` | `m_nAutoPlayInstrumentLastPackageIndex` |  |
| +0x2c | `int` | `m_nAutoFishingLastExtendMoneyType` |  |
| +0x30 | `unsigned` | `m_nTracingQuestID` |  |

## Unk_GsFieldFlags

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/gameoptionstruct.cpp:1824` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad0[0x1fc]` |  |
| +0x1fc | `bool` | `m_b1fc` |  |
| +0x1fd | `bool` | `m_b1fd` |  |
| - | `char` | `m_pad1fe[0x220 - 0x1fe]` |  |
| +0x220 | `bool` | `m_b220` | hdr allowed |

## Unk_GsFound

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiweddingguestdialog.cpp:78` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_unk_00` |  |
| +0x08 | `void*` | `m_info` | the info sub-object (an Unk_GsFoundInfo; its<br>vfptr) |

## Unk_GsFoundInfo

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiweddingguestdialog.cpp:70` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0() = 0` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1() = 0` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2() = 0` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3() = 0` |
| 4 | own | `vfunc_4` | - | `virtual __int64 vfunc_4() = 0` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5() = 0` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6() = 0` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7() = 0` |
| 8 | own | `vfunc_8` | - | `virtual CStringW vfunc_8() = 0` |

## Unk_GsGround

**class** · size unknown · bases `CubeMapInformationService` (source) · vftable unknown · source `src/ms2/client/ms2/uiscenegame.cpp:381` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GsHudInfo

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiscenegame.cpp:946` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[8]` |  |
| - | `float` | `m_8` |  |

## Unk_GsInputSvc

**class** · size unknown · bases `CInstrumentManager` (source) · vftable unknown · source `src/ms2/client/ms2/gameoptionstruct.cpp:129` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GsLogin

**class** · size unknown · bases `CInputKeyHandler` (source) · vftable unknown · source `src/ms2/client/ms2/uiscenegame.cpp:107` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GsMatrix3

**struct** · size 0x24 (pin) · vftable unknown · source `src/ms2/client/ms2/uiscenegame.cpp:393` · status full

flags: placeholder-name, unit-local-view

## Unk_GsMode

**class** · size unknown · bases `Unk_ActionKeyManager` (source) · vftable unknown · source `src/ms2/client/ms2/uiscenegame.cpp:353` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GsMyPC

**class** · size unknown · bases `MyPC` (source) · vftable unknown · source `src/ms2/client/ms2/gameoptionstruct.cpp:1090` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GsNetCallbacks

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/gameoptionstruct.cpp:1870` · status partial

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
| 59 | own | `vfunc_59` | - | `virtual void vfunc_59()` |
| 60 | own | `vfunc_60` | - | `virtual void vfunc_60()` |
| 61 | own | `vfunc_61` | - | `virtual void vfunc_61()` |
| 62 | own | `vfunc_62` | - | `virtual void vfunc_62()` |
| 63 | own | `vfunc_63` | - | `virtual void vfunc_63()` |
| 64 | own | `vfunc_64` | - | `virtual void vfunc_64()` |
| 65 | own | `vfunc_65` | - | `virtual void vfunc_65(int nOptimalHide)` |

## Unk_GsNpcMgr

**class** · size unknown · bases `CGameEventValuePublicTest` (source) · vftable unknown · source `src/ms2/client/ms2/uiscenegame.cpp:105` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GsPlayer

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiscenegame.cpp:355` · status partial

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
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19(Vector3 kPos)` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20()` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22(Vector3 kDir)` |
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
| 59 | own | `vfunc_59` | - | `virtual void vfunc_59(int a, int b, int`<br>`c, int d)` |
| 60 | own | `vfunc_60` | - | `virtual void vfunc_60()` |
| 61 | own | `vfunc_61` | - | `virtual void vfunc_61()` |
| 62 | own | `vfunc_62` | - | `virtual void vfunc_62()` |
| 63 | own | `vfunc_63` | - | `virtual int vfunc_63()` |

## Unk_GsPostEffectMgr

**class** · size unknown · bases `ApplyEffect` (source) · vftable unknown · source `src/ms2/client/ms2/gameoptionstruct.cpp:1833` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GsServerDlg

**class** · size unknown · bases `UIDialog` (source) · vftable unknown · source `src/ms2/client/ms2/uiscenegame.cpp:113` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GsSetting

**struct** · size 0x2c (pin) · vftable unknown · source `src/ms2/client/ms2/uigemsettingdialog.cpp:32` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_nType` |  |
| - | `int` | `m_aHidden[10]` |  |

## Unk_GsSettings

**class** · size unknown · bases `CItemDataTable` (source) · vftable unknown · source `src/ms2/client/ms2/uiscenegame.cpp:103` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GsTalkTarget

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiscenegame.cpp:728` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x48]` |  |
| - | `void*` | `m_48` |  |

## Unk_GsTexReload

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiscenegame.cpp:929` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0xcc]` |  |
| - | `int` | `m_cc` |  |

## Unk_GsTutMgr

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiscenegame.cpp:734` · status partial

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

## Unk_GsUI

**class** · size unknown · bases `CUIService` (source) · vftable unknown · source `src/ms2/client/ms2/uiscenegame.cpp:97` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GsUiAgreeIcon

**class** · size unknown · bases `UIGameMenuDialog` (source) · vftable unknown · source `src/ms2/client/ms2/gameoptionstruct.cpp:3327` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GuideApp

**class** · size unknown · bases `CMainSystem` (source) · vftable unknown · source `src/ms2/client/ms2/cubecraft_1.cpp:296` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GuideCamera

**class** · size unknown · bases `CameraMgr` (source) · vftable unknown · source `src/ms2/client/ms2/cubecraft_1.cpp:300` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GuideConfig

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubecraft_1.cpp:307` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_000[0x1e0]` |  |
| +0x1e0 | `CString` | `m_strGuideModel` | (CConstructionGuideObject<br>ctor) |
| - | `CString` | `m_str1e8` |  |
| - | `CString` | `m_str1f0` |  |
| - | `CString` | `m_str1f8` |  |
| - | `char` | `m_pad_200[0x2a0 - 0x200]` |  |
| +0x2a0 | `CString` | `m_strLiftEffect` |  |
| - | `char` | `m_pad_2a8[0x410 - 0x2a8]` |  |
| +0x410 | `CString` | `m_strFishEffectB` |  |
| +0x418 | `CString` | `m_strFishEffectA` |  |
| - | `char` | `m_pad_420[0x468 - 0x420]` |  |
| +0x468 | `CString` | `m_astrFishing[0x16]` |  |

## Unk_GuideDO

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uiguideeventarrow.cpp:212` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GuideEntity

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/cubecraft_1.cpp:194` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x40]` |  |

## Unk_GuideInventory

**class** · size unknown · bases `UISwfEntity` (source) · vftable unknown · source `src/ms2/client/ms2/uiguideeventarrow.cpp:220` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GuideItem

**class** · size unknown · bases `CItem` (source) · vftable unknown · source `src/ms2/client/ms2/uiguideeventarrow.cpp:226` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GuideMarker

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/uiguideeventarrow.cpp:230` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `MS2Ptr<ASMovieClip>` | `m_18` |  |

## Unk_GuideMinimap

**class** · size unknown · bases `UISwfEntity` (source) · vftable unknown · source `src/ms2/client/ms2/uiguideeventarrow.cpp:231` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GuidePlayer

**class** · size unknown · bases `AvatarPC` (source) · vftable unknown · source `src/ms2/client/ms2/cubecraft_1.cpp:182` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GuidePortal

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/uiguideeventarrow.cpp:234` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_18[0x134]` |  |
| - | `unsigned` | `m_14c` |  |

## Unk_GuideRecord

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/cubecraft_1.cpp:257` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nType` |  |
| +0x1c | `int` | `m_nObjId` |  |
| - | `efd::Point3` | `m_pos20` |  |
| - | `efd::Point3` | `m_pos2c` |  |
| - | `char` | `m_pad_38[4]` |  |
| - | `efd::Point3` | `m_pos3c` |  |
| - | `efd::Point3` | `m_pos48` |  |
| - | `int` | `m_n54` |  |
| +0x58 | `float` | `m_f58` |  |
| - | `char` | `m_pad_5c[0xa4 - 0x5c]` |  |
| +0xa4 | `float` | `m_fa4` |  |
| - | `int` | `m_na8` |  |
| - | `int` | `m_nac` |  |

*Other unit-local views:* `src/ms2/client/ms2/state.cpp:193`

## Unk_GuideSceneMgr

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiguideeventarrow.cpp:245` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual CString vfunc_1()` |

## Unk_GuideWorld

**class** · size unknown · bases `WorldService` (source) · vftable unknown · source `src/ms2/client/ms2/uiguideeventarrow.cpp:233` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GuildBattleOptions

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/guildmanager.cpp:166` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `bool` | `m_promptArenaJoin` |  |

## Unk_GuildClientOptions

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/guildmanager.cpp:159` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `bool` | `m_flags[5]` |  |
| - | `bool` | `m_refuseGuildInvite` |  |

## Unk_GuildConstInt

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/store.cpp:45` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_b[0x58]` |  |

## Unk_GuildGameEventMgr

**class** · size unknown · bases `CGameEventValueManager` (source) · vftable unknown · source `src/ms2/client/ms2/guildmanager.cpp:107` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_GuildTarget

**class** · size unknown · bases `Unk_GuildTargetBase`, `Unk_GuildTargetInfo` (source) · vftable unknown · source `src/ms2/client/ms2/guildmanager.h:34` · status partial

flags: placeholder-name, size-unknown, no-fields

## Unk_GuildTargetBase

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/guildmanager.h:33` · status partial

flags: placeholder-name, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |

## Unk_GuildTargetInfo

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/guildmanager.h:21` · status partial

flags: placeholder-name, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual __int64 vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual CStringW vfunc_8()` |

## Unk_Handle

**struct** · size 0x10 (comment) · vftable unknown · source `src/ms2/client/ms2/fieldpropertycli.cpp:39` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_a` |  |
| - | `void*` | `m_p` |  |

## Unk_Handle1401cd100

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/avatarpc_statics.h:5` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_p` |  |

*Other unit-local views:* `src/ms2/client/ms2/cinematiccomponent_statics.h:5`, `src/ms2/client/ms2/cubecraft_1_statics.h:5`, `src/ms2/client/ms2/cubecraft_2.cpp:147`, `src/ms2/client/ms2/effectservice.cpp:1182`, `src/ms2/client/ms2/reactor_statics.h:5`, `src/ms2/client/ms2/ribboneffectparam.cpp:110`, `src/ms2/client/ms2/scenestategame.cpp:1179`, `src/ms2/client/ms2/ugccubepalette_statics.h:6`, `src/ms2/client/ms2/uiachievedialog.cpp:142`, `src/ms2/client/ms2/uigamemenudialog_statics.h:6`, `src/ms2/client/ms2/uihidesettingdialog_statics.h:5`, `src/ms2/client/ms2/uiitembillboarddialog_statics.h:6`

## Unk_HcCastInfo

**struct** · size 0x38 (pin) · vftable unknown · source `src/ms2/client/ms2/statehomeconvenient.cpp:45` · status full

flags: placeholder-name, unit-local-view

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nDuration` |  |
| +0x04 | `bool` | `m_b4` |  |
| +0x05 | `bool` | `m_b5` |  |
| +0x08 | `float` | `m_f8` |  |
| +0x0c | `float` | `m_fC` | (1.0) |
| +0x10 | `int` | `m_n10` |  |
| +0x18 | `CStringW` | `m_str18` | "show" |
| +0x20 | `CStringW` | `m_str20` | "yellow" |
| +0x28 | `CStringW` | `m_str28` | label |
| +0x30 | `CStringW` | `m_str30` |  |

## Unk_HcNpcScript

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/statehomeconvenient.cpp:81` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_18[0x40]` |  |

## Unk_HcSlots

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/statehomeconvenient.cpp:96` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 20 | own | `MS2_HC_SLOTS` | - | `#define MS2_HC_SLOTS(a, b, c,`<br>`d, e) virtual void vfunc_##a(`<br>`); virtual void vfunc_##b();`<br>`virtual void vfunc_##c(); \`<br>`virtual void vfunc_##d();`<br>`virtual void vfunc_##e();`<br>`MS2_HC_SLOTS` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | `0x14123c3a0` | `virtual void vfunc_22(efd::`<br>`Point3 kPos)` |
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23()` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24()` |
| 65 | own | `MS2_HC_SLOTS` | - | `MS2_HC_SLOTS(25, 26, 27, 28,`<br>`29) MS2_HC_SLOTS(30, 31, 32,`<br>`33, 34) MS2_HC_SLOTS(35, 36,`<br>`37, 38, 39) MS2_HC_SLOTS(40,`<br>`41, 42, 43, 44) MS2_HC_SLOTS(`<br>`45, 46, 47, 48, 49)`<br>`MS2_HC_SLOTS(50` |
| 66 | own | `vfunc_66` | - | `virtual void vfunc_66()` |
| 67 | own | `vfunc_67` | - | `virtual void vfunc_67()` |
| 68 | own | `vfunc_68` | `0x14166e100` | `virtual bool vfunc_68(efd::`<br>`Point3 kMove, double fTime, int`<br>`b, unsigned c, int d)` |

## Unk_HiButton

**class** · size unknown · bases `Unk_HiScript` (source) · vftable unknown · source `src/ms2/client/ms2/uihomeinfodialog.cpp:66` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_HiConstTable

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uihomeinfodialog.cpp:144` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x66d0]` |  |
| +0x66d0 | `Unk_HiConstUInt` | `m_bank` |  |
| +0x67e0 | `Unk_HiConstUInt` | `m_doctor` |  |

## Unk_HiConstUInt

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uihomeinfodialog.cpp:143` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x58]` |  |

## Unk_HiList

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uihomeinfodialog.cpp:69` · status partial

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
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24(bool bRefresh)` |

## Unk_HioButton

**class** · size unknown · bases `ASMovieClip` (source) · vftable unknown · source `src/ms2/client/ms2/uihomeinsideoptiondialog.cpp:63` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_HioCombo

**class** · size unknown · bases `ASDisplayObject` (source) · vftable unknown · source `src/ms2/client/ms2/uihomeinsideoptiondialog.cpp:38` · status partial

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
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24(bool bEnable)` |

## Unk_HiPanelB

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uihomeinfodialog.cpp:82` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_HiPc

**class** · size unknown · bases `MyPC` (source) · vftable unknown · source `src/ms2/client/ms2/uihomeinfodialog.cpp:131` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_HiScript

**class** · size unknown · bases `ASDisplayObject` (source) · vftable unknown · source `src/ms2/client/ms2/uihomeinfodialog.cpp:55` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_HitSoundKey

**struct** · size 0x8 (pin) · vftable unknown · source `src/ms2/client/ms2/soundproperty.h:27` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_nAttack` |  |
| - | `int` | `m_nDefence` |  |

## Unk_HlArr

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uihighlightgamemenu.cpp:366` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_pData` |  |
| - | `unsigned __int64` | `m_nSize` |  |

## Unk_HlAS

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uihighlightgamemenu.cpp:90` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_HlBitRef

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uihighlightgamemenu.h:25` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_HlBits*` | `m_pBits` |  |
| - | `int` | `m_nPos` |  |

## Unk_HlBits

**struct** · size 0x1 (pin) · vftable unknown · source `src/ms2/client/ms2/uihighlightgamemenu.h:32` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_a[1]` |  |

## Unk_HlMenu

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uihighlightgamemenu.cpp:213` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x30]` |  |
| +0x30 | `char` | `m_tail[8]` |  |
| - | `char` | `m_pad_38[0x30]` |  |
| +0x68 | `int` | `m_nUiId` |  |

## Unk_HlMenuRef

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uihighlightgamemenu.cpp:221` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_unk_00` |  |
| - | `Unk_HlMenu*` | `m_p` |  |

## Unk_HlPc

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uihighlightgamemenu.cpp:123` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_08[0x1120 - 8]` |  |
| +0x1120 | `Unk_HlRef` | `m_statRef` |  |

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
| 77 | own | `vfunc_77` | - | `virtual void vfunc_77()` |
| 78 | own | `vfunc_78` | - | `virtual unsigned short vfunc_78()` |

## Unk_HlRef

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uigamemenudialog.cpp:624` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_p0` |  |
| - | `void*` | `m_p1` |  |

*Other unit-local views:* `src/ms2/client/ms2/uihighlightgamemenu.cpp:111`

## Unk_HmCastInfo

**struct** · size 0x38 (pin) · vftable unknown · source `src/ms2/client/ms2/statehomemade.cpp:69` · status full

flags: placeholder-name, unit-local-view

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nDuration` |  |
| +0x04 | `bool` | `m_b4` |  |
| +0x05 | `bool` | `m_b5` | (set) |
| +0x08 | `float` | `m_f8` |  |
| +0x0c | `float` | `m_fC` | (1.0) |
| +0x10 | `int` | `m_n10` |  |
| +0x18 | `CStringW` | `m_str18` | "show" |
| +0x20 | `CStringW` | `m_str20` | "yellow" |
| +0x28 | `CStringW` | `m_str28` | label |
| +0x30 | `CStringW` | `m_str30` |  |

## Unk_HmCursorMgr

**class** · size unknown · bases `CGameEventValueMasteryReduce` (source) · vftable unknown · source `src/ms2/client/ms2/statehomemade.cpp:112` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_HmEquip

**class** · size unknown · bases `PCGemEquip` (source) · vftable unknown · source `src/ms2/client/ms2/statehomemade.cpp:119` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_HmGatherMgr

**class** · size unknown · bases `CMasteryTable` (source) · vftable unknown · source `src/ms2/client/ms2/statehomemade.cpp:115` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_HmInput

**class** · size unknown · bases `ASDisplayObject` (source) · vftable unknown · source `src/ms2/client/ms2/uihomeinfoeditdialog.cpp:30` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_HmMovieEntity

**class** · size unknown · bases `UIDialog` (source) · vftable unknown · source `src/ms2/client/ms2/uihomemenudialog.cpp:196` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_HmNameRef

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uihomeinfoeditdialog.cpp:41` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_0` |  |
| - | `void*` | `m_8` |  |

## Unk_HmNet

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uihomemenudialog.cpp:127` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0() = 0` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1() = 0` |
| 2 | own | `vfunc_2` | - | `virtual int vfunc_2() = 0` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3() = 0` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4() = 0` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5() = 0` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6() = 0` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7() = 0` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8() = 0` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9() = 0` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10() = 0` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11() = 0` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12() = 0` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13() = 0` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14() = 0` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15() = 0` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16() = 0` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17() = 0` |
| 18 | own | `vfunc_18` | - | `virtual void vfunc_18() = 0` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19() = 0` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20() = 0` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21() = 0` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22() = 0` |
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23() = 0` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24() = 0` |
| 25 | own | `vfunc_25` | - | `virtual void vfunc_25() = 0` |
| 26 | own | `vfunc_26` | - | `virtual void vfunc_26() = 0` |
| 27 | own | `vfunc_27` | - | `virtual void vfunc_27() = 0` |
| 28 | own | `vfunc_28` | - | `virtual void vfunc_28() = 0` |
| 29 | own | `vfunc_29` | - | `virtual void vfunc_29() = 0` |
| 30 | own | `vfunc_30` | - | `virtual void vfunc_30() = 0` |
| 31 | own | `vfunc_31` | - | `virtual void vfunc_31() = 0` |
| 32 | own | `vfunc_32` | - | `virtual void vfunc_32() = 0` |
| 33 | own | `vfunc_33` | - | `virtual void vfunc_33() = 0` |
| 34 | own | `vfunc_34` | - | `virtual void vfunc_34() = 0` |
| 35 | own | `vfunc_35` | - | `virtual void vfunc_35() = 0` |
| 36 | own | `vfunc_36` | - | `virtual void vfunc_36() = 0` |
| 37 | own | `vfunc_37` | - | `virtual void vfunc_37() = 0` |
| 38 | own | `vfunc_38` | - | `virtual void vfunc_38() = 0` |
| 39 | own | `vfunc_39` | - | `virtual void vfunc_39() = 0` |
| 40 | own | `vfunc_40` | - | `virtual void vfunc_40() = 0` |
| 41 | own | `vfunc_41` | - | `virtual void vfunc_41() = 0` |
| 42 | own | `vfunc_42` | - | `virtual void vfunc_42() = 0` |
| 43 | own | `vfunc_43` | - | `virtual void vfunc_43() = 0` |
| 44 | own | `vfunc_44` | - | `virtual void vfunc_44() = 0` |
| 45 | own | `vfunc_45` | - | `virtual void vfunc_45() = 0` |
| 46 | own | `vfunc_46` | - | `virtual void vfunc_46() = 0` |
| 47 | own | `vfunc_47` | - | `virtual void vfunc_47() = 0` |
| 48 | own | `vfunc_48` | - | `virtual void vfunc_48() = 0` |
| 49 | own | `vfunc_49` | - | `virtual void vfunc_49() = 0` |
| 50 | own | `vfunc_50` | - | `virtual void vfunc_50() = 0` |
| 51 | own | `vfunc_51` | - | `virtual void vfunc_51() = 0` |
| 52 | own | `vfunc_52` | - | `virtual void vfunc_52() = 0` |
| 53 | own | `vfunc_53` | - | `virtual void vfunc_53() = 0` |
| 54 | own | `vfunc_54` | - | `virtual int vfunc_54(CStringW`<br>`strOwner, CStringW strName, int nType,`<br>`CStringW strUrl) = 0` |

## Unk_HmPc

**class** · size unknown · bases `MyPC` (source) · vftable unknown · source `src/ms2/client/ms2/uihomemenudialog.cpp:100` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_HmPos

**class** · size 0xc (comment) · vftable unknown · source `src/ms2/client/ms2/statehomemade.cpp:44` · status partial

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

## Unk_HmPtrView

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uihomeinfoeditdialog.cpp:40` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_0` |  |
| - | `void*` | `m_8` |  |

## Unk_HmSlots

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/statehomemade.cpp:124` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 20 | own | `MS2_HM_SLOTS` | - | `#define MS2_HM_SLOTS(a, b, c, d, e)`<br>`virtual void vfunc_##a(); virtual`<br>`void vfunc_##b(); virtual void`<br>`vfunc_##c(); \ virtual void`<br>`vfunc_##d(); virtual void`<br>`vfunc_##e(); MS2_HM_SLOTS` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22(Vector3`<br>`kPos)` |

## Unk_HmUseInfo

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/statehomemade.cpp:101` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CString` | `m_strId` |  |
| +0x08 | `int` | `m_nCount` |  |
| - | `int` | `m_nPad0c` |  |

## Unk_HoldCamera

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/stateholddata.cpp:68` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[8]` |  |

## Unk_HoldConsts

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/stateholddata.cpp:61` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x9a94]` |  |
| +0x9a94 | `int` | `m_nHoldSkill` |  |

## Unk_Holder

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/windowservice.cpp:118` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad_00` |  |
| - | `void*` | `m_pObj` |  |

## Unk_HoldHandle

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/equipmodel.cpp:302` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_p0` |  |
| - | `void*` | `m_p8` |  |

## Unk_HoldTarget

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/equipmodel.cpp:349` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x5c]` |  |
| - | `float` | `m_fScale` |  |

## Unk_HomeCameraPose

**struct** · size 0x18 (pin) · vftable unknown · source `src/ms2/client/ms2/homecameramode.h:22` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Vector3` | `m_rot` |  |
| - | `Vector3` | `m_pos` |  |

## Unk_HomeFrustum

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/homecameramode.cpp:72` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float m_0, m_4, m_8, m_c,` | `m_10` | left, right, top, bottom, near |

## Unk_HomeNiPoint3

**struct** · size 0xc (pin) · bases `Vector3` (source) · vftable unknown · source `src/ms2/client/ms2/homecameramode.h:13` · status full

flags: placeholder-name

## Unk_HomeNotifications

**class** · size 0x8 (pin) · vftable unknown · source `src/ms2/client/ms2/homeblockmanager.cpp:33` · status partial

flags: placeholder-name, unit-local-view, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `slot0` | - | `virtual void slot0()` |
| 1 | own | `slot1` | - | `virtual void slot1(__int64)` |
| 2 | own | `slot2` | - | `virtual void slot2(__int64)` |
| 3 | own | `slot3` | - | `virtual void slot3(__int64)` |
| 4 | own | `slot4` | - | `virtual void slot4(__int64,int)` |
| 5 | own | `slot5` | - | `virtual void slot5(__int64)` |
| 6 | own | `slot6` | - | `virtual void slot6(__int64)` |
| 7 | own | `slot7` | - | `virtual void slot7(__int64)` |
| 8 | own | `slot8` | - | `virtual void slot8(__int64)` |
| 9 | own | `slot9` | - | `virtual void slot9(__int64)` |
| 10 | own | `slot10` | - | `virtual void slot10(__int64,int)` |
| 11 | own | `slot11` | - | `virtual void slot11(__int64)` |
| 12 | own | `slot12` | - | `virtual void slot12(__int64)` |
| 13 | own | `slot13` | - | `virtual void slot13(__int64)` |
| 14 | own | `slot14` | - | `virtual void slot14()` |

## Unk_HoService

**class** · size unknown · bases `efd::ISystemService` (source) · vftable unknown · source `src/ms2/client/ms2/uiconstructhelpdialog.cpp:35` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const efd::ClassID` | `CLASS_ID` |  |

*Other unit-local views:* `src/ms2/client/ms2/gameoptionstruct.cpp:3344`, `src/ms2/client/ms2/uihomeoptiondialog.cpp:41`, `src/ms2/client/ms2/uirealestatedialog.cpp:88`

## Unk_HoServicePtr

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/gameoptionstruct.cpp:3351` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_HoService*` | `m_p` |  |

*Other unit-local views:* `src/ms2/client/ms2/uihomeoptiondialog.cpp:55`

## Unk_HouseMarkCfg

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uihousemark.cpp:101` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0000[0x1240]` |  |
| - | `Unk_HouseMarkCfgInt` | `m_1240` | the view distance |
| - | `char` | `m_pad_1298[0x8]` |  |
| +0x1298 | `Unk_HouseMarkCfgFloat` | `m_1298` | the height below the<br>player |
| +0x12f0 | `Unk_HouseMarkCfgFloat` | `m_12f0` | the height above the<br>player |
| - | `char` | `m_pad_1348[0x4180 -`<br>`0x1348]` |  |
| +0x4180 | `Unk_HouseMarkCfgValue` | `m_4180` | the waiting time |
| - | `char` | `m_pad_41d8[0x4390 -`<br>`0x41d8]` |  |
| +0x4390 | `Unk_HouseMarkCfgInt` | `m_4390` | the popup time |

## Unk_HouseMarkCfgFloat

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uihousemark.cpp:99` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x58]` |  |

## Unk_HouseMarkCfgInt

**struct** · size 0x58 (comment) · vftable unknown · source `src/ms2/client/ms2/uihousemark.cpp:98` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x50]` |  |

## Unk_HouseMarkCfgValue

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uihousemark.cpp:100` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x58]` |  |

## Unk_HouseMarkInfo

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uihousemark.h:25` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0000[0x18]` |  |
| +0x18 | `int` | `m_nId` | the salable house group |
| +0x1c | `NiPoint3` | `m_pos` | the world position of the mark |
| - | `char` | `m_pad_0028[0x8]` |  |
| +0x30 | `bool` | `m_b30` |  |

## Unk_HpActor

**class** · size unknown · bases `PC` (source) · vftable unknown · source `src/ms2/client/ms2/uihpbar.cpp:75` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_HpBarFx

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/cubespawnobject.cpp:69` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_HpCfg

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uihpbar.cpp:49` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0000[0x2c8]` |  |
| - | `Unk_HpCfgFloat` | `m_2c8` |  |

## Unk_HpCfgData

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uihpbar.cpp:79` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0xa]` |  |
| - | `bool` | `m_a` |  |
| - | `char` | `m_b` |  |
| - | `bool` | `m_c` |  |
| - | `char` | `m_d` |  |
| - | `bool` | `m_e` |  |

## Unk_HpCfgFloat

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uihpbar.cpp:48` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x58]` |  |

## Unk_HpClip

**class** · size unknown · bases `ASGameEntity` (source) · vftable unknown · source `src/ms2/client/ms2/uihpbar.cpp:36` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_HpMovie

**class** · size unknown · bases `ASMovieClip` (source) · vftable unknown · source `src/ms2/client/ms2/uihpbar.cpp:26` · status partial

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
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15(const CString&`<br>`strLabel)` |

## Unk_HpNpc

**class** · size unknown · bases `PCBase` (source) · vftable unknown · source `src/ms2/client/ms2/uihpbar.cpp:66` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_HpPet

**class** · size unknown · bases `CPet` (source) · vftable unknown · source `src/ms2/client/ms2/uihpbar.cpp:70` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_HpxEquipSet

**class** · size unknown · bases `CEquipment` (source) · vftable unknown · source `src/ms2/client/ms2/uihairphysxdialog.cpp:96` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_HpxHairData

**class** · size unknown · bases `Unk_UserProxyItemData` (source) · vftable unknown · source `src/ms2/client/ms2/uihairphysxdialog.cpp:78` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_18[0x40]` |  |
| +0x58 | `float` | `m_afScale[2]` |  |
| +0x60 | `efd::Point3` | `m_akPos[2]` |  |
| +0x78 | `efd::Point3` | `m_akRot[2]` | euler degrees |

## Unk_HpxModel

**class** · size unknown · bases `CKfmModel` (source) · vftable unknown · source `src/ms2/client/ms2/uihairphysxdialog.h:48` · status partial

flags: placeholder-name, size-unknown, no-fields

## Unk_HpxModelConfig

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uihairphysxdialog.h:34` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x48]` |  |
| +0x48 | `int` | `m_nIndex` |  |
| - | `char` | `m_pad_4c[0xc]` |  |
| +0x58 | `std::vector<MS2Ptr<`<br>`ItemCustom> >` | `m_customs` | the per-row <custom><br>nodes |
| - | `char` | `m_pad_70[0x48]` |  |
| +0xb8 | `Unk_KfmPonyTail` | `m_aJoints[4]` | name, soft, axis x/y/z |

## Unk_HpxRadio

**class** · size unknown · bases `ASButton` (source) · vftable unknown · source `src/ms2/client/ms2/uihairphysxdialog.cpp:62` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_HrConfig

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uihomeresizedialog.cpp:43` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[8]` |  |
| - | `Unk_HrBlockFlags` | `m_flags` |  |

## Unk_HsInfo

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/pc.cpp:558` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:5205`, `src/ms2/client/ms2/skillslot.cpp:2259`, `src/ms2/client/ms2/statejump.cpp:63`, `src/ms2/client/ms2/uihideandseekresultdialog.cpp:33`, `src/ms2/client/ms2/uiminimapentity.cpp:3096`, `src/ms2/client/ms2/uiwatchagamedialog.cpp:42`, `src/ms2/client/ms2/usercommandcli.cpp:567`

## Unk_HsPC

**class** · size unknown · bases `PC` (source) · vftable unknown · source `src/ms2/client/ms2/uihideandseekresultdialog.cpp:37` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_HudActor

**class** · size unknown · bases `PCBase` (source) · vftable unknown · source `src/ms2/client/ms2/uihudentity.cpp:31` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_HudBrowserMgr

**class** · size unknown · bases `CWebBrowserService` (source) · vftable unknown · source `src/ms2/client/ms2/uiupperhuddialog.cpp:1183` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_HudButton

**class** · size unknown · bases `ASButton` (source) · vftable unknown · source `src/ms2/client/ms2/uiupperhuddialog.cpp:138` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_HudClientData

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiupperhuddialog.cpp:1204` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0000[0x7478]` |  |
| +0x7478 | `Unk_HudUrlCfg` | `m_url` |  |

## Unk_HudColor3

**struct** · size 0xc (comment) · vftable unknown · source `src/ms2/client/ms2/uiupperhuddialog.cpp:1431` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float r, g,` | `b` |  |

## Unk_HudEnvData

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiupperhuddialog.cpp:1438` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x17c]` |  |
| +0x17c | `Unk_HudColor3` | `m_glowColor` |  |
| - | `char` | `m_pad_188[0x74]` |  |
| +0x1fc | `char` | `m_bGlow` |  |

## Unk_HudEventMgr

**class** · size unknown · bases `CGameRule` (source) · vftable unknown · source `src/ms2/client/ms2/uiupperhuddialog.cpp:169` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_HudFlags

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uihudentity.cpp:35` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[8]` |  |
| - | `Unk_HudSub` | `m_sub` |  |

## Unk_HudHome

**class** · size unknown · bases `CubeMapInformationService` (source) · vftable unknown · source `src/ms2/client/ms2/uiupperhuddialog.cpp:1195` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_HudInput

**class** · size unknown · bases `ASDisplayObject` (source) · vftable unknown · source `src/ms2/client/ms2/uiupperhuddialog.cpp:142` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `s6` | - | `virtual void s6()` |
| 1 | own | `s7` | - | `virtual void s7()` |
| 2 | own | `s8` | - | `virtual void s8()` |
| 3 | own | `s9` | - | `virtual void s9()` |
| 4 | own | `s10` | - | `virtual void s10()` |
| 5 | own | `s11` | - | `virtual void s11()` |
| 6 | own | `s12` | - | `virtual void s12()` |
| 7 | own | `s13` | - | `virtual void s13()` |
| 8 | own | `s14` | - | `virtual void s14()` |
| 9 | own | `s15` | - | `virtual void s15()` |
| 10 | own | `s16` | - | `virtual void s16()` |
| 11 | own | `s17` | - | `virtual void s17()` |
| 12 | own | `s18` | - | `virtual void s18()` |
| 13 | own | `s19` | - | `virtual void s19()` |
| 14 | own | `s20` | - | `virtual void s20()` |
| 15 | own | `s21` | - | `virtual void s21()` |
| 16 | own | `s22` | - | `virtual void s22()` |
| 17 | own | `s23` | - | `virtual void s23()` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24(bool bFocus)` |

## Unk_HudKeys

**class** · size unknown · bases `CInputKeyHandler` (source) · vftable unknown · source `src/ms2/client/ms2/uiupperhuddialog.cpp:178` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_HudMotionBlur

**class** · size unknown · bases `NiObject` (source) · vftable unknown · source `src/ms2/client/ms2/uiupperhuddialog.cpp:1402` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_10[0x10]` |  |
| +0x20 | `int` | `m_nMode` |  |

## Unk_HudMotionBlurPtr

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiupperhuddialog.cpp:1411` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_HudMotionBlur*` | `m_p` |  |

## Unk_HudNotifyFlag

**class** · size 0x18 (comment) · bases `NotifyObject` (source) · vftable unknown · source `src/ms2/client/ms2/uiupperhuddialog.cpp:164` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_bFlag` |  |

## Unk_HudNotifyMoney

**class** · size unknown · bases `NotifyObject` (source) · vftable unknown · source `src/ms2/client/ms2/uiupperhuddialog.cpp:165` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_18[0x10]` |  |
| - | `__int64` | `m_nAmount` |  |

## Unk_HudRenderOpt

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiupperhuddialog.cpp:1332` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x1e]` |  |
| - | `bool` | `m_bOutGlow` |  |

## Unk_HudSlider

**class** · size unknown · bases `ASDisplayObject` (source) · vftable unknown · source `src/ms2/client/ms2/uiupperhuddialog.cpp:1323` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `s6` | - | `virtual void s6()` |
| 1 | own | `s7` | - | `virtual void s7()` |
| 2 | own | `s8` | - | `virtual void s8()` |
| 3 | own | `s9` | - | `virtual void s9()` |
| 4 | own | `s10` | - | `virtual void s10()` |
| 5 | own | `s11` | - | `virtual void s11()` |
| 6 | own | `s12` | - | `virtual void s12()` |
| 7 | own | `s13` | - | `virtual void s13()` |
| 8 | own | `s14` | - | `virtual void s14()` |
| 9 | own | `s15` | - | `virtual void s15()` |
| 10 | own | `s16` | - | `virtual void s16()` |
| 11 | own | `s17` | - | `virtual void s17()` |
| 12 | own | `s18` | - | `virtual void s18()` |
| 13 | own | `s19` | - | `virtual void s19()` |
| 14 | own | `s20` | - | `virtual void s20()` |
| 15 | own | `s21` | - | `virtual void s21()` |
| 16 | own | `s22` | - | `virtual void s22()` |
| 17 | own | `s23` | - | `virtual void s23()` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24(bool b)` |

*Other unit-local views:* `src/ms2/client/ms2/uigroupmessenger.cpp:137`, `src/ms2/client/ms2/uihairphysxdialog.cpp:65`, `src/ms2/client/ms2/uiminimapeditdialog.cpp:41`, `src/ms2/client/ms2/uitalkpanelsettingdialog.cpp:37`, `src/ms2/client/ms2/uiugccubenoticedialog.cpp:29`

## Unk_HudSound

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiupperhuddialog.cpp:1025` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_bMuted` |  |

## Unk_HudSub

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uihudentity.cpp:34` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[8]` |  |

## Unk_HudXyz

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiupperhuddialog.h:30` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float x, y,` | `z` |  |

## Unk_HwiCachedEntity

**class** · size unknown · bases `egf::Entity` (source) · vftable unknown · source `src/ms2/client/ms2/hardwareinstancingservice.h:96` · status partial

flags: placeholder-name, assumed-names, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xc8 | `bool` | `m_bCaching` |  |
| +0xd0 | `efd::map<unsigned,`<br>`Unk_PropertyCacheEntry>` | `m_mapCache` |  |
| +0xe0 | `efd::map<unsigned, efd::map<efd::`<br>`utf8string, Unk_PropertyCacheEntry> >` | `m_mapKeyedCache` |  |

## Unk_HwiCreated

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/client/ms2/hardwareinstancingservice.h:55` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `egf::Entity*` | `m_pEntity` | +0 |
| - | `EntityInstancing*` | `m_pInstancing` | +8 |

## Unk_HwiMapData

**struct** · size 0x60 (pin) · vftable unknown · source `src/ms2/client/ms2/hardwareinstancingservice.h:65` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `bool` | `m_bLoaded` | +0 |
| - | `int` | `m_nCellSize` | +4 |
| - | `size_t` | `m_nVisited` | +8 entries of<br>m_mapExcluded marked<br>visited |
| +0x10 | `std::list<`<br>`Unk_HwiNearby>` | `m_listNearby` |  |
| +0x20 | `std::map<egf::`<br>`EntityID, int>` | `m_mapExcluded` | entities kept out of<br>the instancing |
| +0x30 | `std::list<`<br>`MeshInstancing*>` | `m_listInstancings` | owned |
| +0x40 | `std::map<efd::`<br>`UInt64,`<br>`MeshInstancing*>` | `m_mapByValue` | entity id value -><br>instancing |
| +0x50 | `std::map<egf::`<br>`EntityID,`<br>`MeshInstancing*>` | `m_mapDynamic` | entity id -><br>DynamicInstancing |

## Unk_HwiNearby

**struct** · size 0x18 (pin) · vftable unknown · source `src/ms2/client/ms2/hardwareinstancingservice.h:35` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `egf::Entity*` | `m_pEntity` | +0 |
| - | `float` | `m_fRadius` | +8 property 0x4871503b |
| +0x0c | `efd::Point3` | `m_kPos` | property 0xfd95ca52 |

## Unk_HwiPending

**struct** · size 0x18 (pin) · vftable unknown · source `src/ms2/client/ms2/hardwareinstancingservice.h:45` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `egf::EntityID` | `m_id` | +0 |
| - | `NiTransform*` | `m_pTransform` | +8 EE_ALLOC'd by the requester,<br>EE_FREE'd here |
| +0x10 | `int` | `m_nArg10` |  |
| +0x14 | `int` | `m_nArg14` |  |

## Unk_HwService

**class** · size unknown · bases `efd::ISystemService` (source) · vftable unknown · source `src/ms2/client/ms2/alphaanimation.cpp:107` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const efd::ClassID` | `CLASS_ID` |  |

*Other unit-local views:* `src/ms2/client/ms2/uiscenegame.cpp:1664`, `src/ms2/unnamed/unit_1413f9810.cpp:56`

## Unk_IaNames

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/individualarenadata.cpp:39` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_names` |  |

## Unk_IbDropControlsThunk

**struct** · size unknown · bases `UIItemBreakBase` (source) · vftable unknown · source `src/ms2/client/ms2/uiinventorydialog.cpp:2382` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_IbDropdown

**class** · size unknown · bases `ASDropdownMenu` (source) · vftable unknown · source `src/ms2/client/ms2/uiinventorydialog.cpp:2285` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 24 | own | `INV_V` | - | `INV_V(16) INV_V(17) INV_V(18) INV_V(19)`<br>`INV_V(20) INV_V(21) INV_V(22) INV_V(23)`<br>`virtual void vfunc_24(bool bRefresh)` |

## Unk_IbHome

**class** · size unknown · bases `CubeMapInformationService` (source) · vftable unknown · source `src/ms2/client/ms2/uiinteriorbuilddialog.cpp:60` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_ICCApp

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/itemcustomizecontroller_1.cpp:124` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[8]` |  |
| - | `char` | `m_manager[1]` |  |

## Unk_ICCConfig

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/itemcustomizecontroller_1.cpp:115` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0000[0x2ce0]` |  |
| - | `Unk_ICCConfigFloat` | `m_2ce0` | highlight scale of the<br>hair mesh "HR1:1" |
| - | `Unk_ICCConfigFloat` | `m_2d38` | highlight scale of the<br>other meshes |

## Unk_ICCConfigFloat

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/itemcustomizecontroller_1.cpp:111` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x58]` |  |

## Unk_ICCCursor

**struct** · size unknown · bases `CWindowService` (source) · vftable unknown · source `src/ms2/client/ms2/itemcustomizecontroller_1.cpp:93` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_IcCheck

**class** · size unknown · bases `ASCheckBox` (source) · vftable unknown · source `src/ms2/client/ms2/uiitemcreatedialog.cpp:124` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_IcCombo

**class** · size unknown · bases `Unk_IcControl` (source) · vftable unknown · source `src/ms2/client/ms2/uiitemcreatedialog.cpp:116` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_IcControl

**class** · size unknown · bases `ASUIComponent` (source) · vftable unknown · source `src/ms2/client/ms2/uiitemcreatedialog.cpp:104` · status partial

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
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24(bool bRefresh)` |

## Unk_ICCPlayer

**struct** · size unknown · bases `PC` (source) · vftable unknown · source `src/ms2/client/ms2/itemcustomizecontroller_1.cpp:74` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_IcCustomizeListener

**class** · size unknown · bases `IItemCustomizeEventListener` (source) · vftable unknown · source `src/ms2/client/ms2/uiitemcoloringdialog.cpp:240` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_IcDataProvider

**class** · size unknown · bases `ASArray` (source) · vftable unknown · source `src/ms2/client/ms2/uiitemcreatedialog.cpp:111` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_IcEffectPaths

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiitemcoloringdialog.cpp:181` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0[0x2e0]` |  |
| - | `CString` | `m_hairApply` |  |

## Unk_IcField

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiitemcoloringdialog.cpp:116` · status partial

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
| 140 | own | `vfunc_140` | - | `virtual void vfunc_140()` |
| 141 | own | `vfunc_141` | - | `virtual void vfunc_141()` |
| 142 | own | `vfunc_142` | - | `virtual void vfunc_142()` |
| 143 | own | `vfunc_143` | - | `virtual void vfunc_143()` |
| 144 | own | `vfunc_144` | - | `virtual void vfunc_144()` |
| 145 | own | `vfunc_145` | - | `virtual void vfunc_145()` |
| 146 | own | `vfunc_146` | - | `virtual void vfunc_146()` |
| 147 | own | `vfunc_147` | - | `virtual void vfunc_147()` |
| 148 | own | `vfunc_148` | - | `virtual void vfunc_148()` |
| 149 | own | `vfunc_149` | - | `virtual void vfunc_149()` |

## Unk_IcInput

**class** · size unknown · bases `Unk_IcControl` (source) · vftable unknown · source `src/ms2/client/ms2/uiitemcreatedialog.cpp:121` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_IcPlatform

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiitemcoloringdialog.cpp:148` · status partial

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
| 43 | own | `vfunc_43` | - | `virtual void vfunc_43(int nEvent, int`<br>`a2, int nDelay)` |

## Unk_IcPlayer

**class** · size unknown · bases `PC` (source) · vftable unknown · source `src/ms2/client/ms2/uiitemcoloringdialog.cpp:110` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_IdleChance

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/stateemotionidle.cpp:111` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_c` |  |

*Other unit-local views:* `src/ms2/commonfiles/itemgem.cpp:86`

## Unk_IdleConsts

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/stateemotionidle.cpp:113` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad0[0xa00]` |  |
| - | `Unk_IdleDelay` | `m_delay` |  |
| - | `char` | `m_pad1[0x29c8 - 0xa01]` |  |
| - | `Unk_IdleChance` | `m_chance` |  |

## Unk_IdleDelay

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/stateemotionidle.cpp:110` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_c` |  |

## Unk_IEConstants

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiitemeditdialog.cpp:101` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0[0xcc50]` |  |
| +0xcc50 | `Unk_AvTextCfg` | `m_cc50` | the item edit guide |

## Unk_IEEffectPaths

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiitemeditdialog.cpp:91` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0[0x2e0]` |  |
| - | `CString` | `m_hairApply` |  |

## Unk_IEEffectRequest

**struct** · size 0x70 (pin) · vftable unknown · source `src/ms2/client/ms2/uiitemeditdialog.cpp:73` · status full

flags: placeholder-name, unit-local-view

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CString` | `m_strName` | effect xml |
| +0x08 | `int` | `m_n08` |  |
| +0x0c | `int` | `m_n0c` |  |

## Unk_IEField

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiitemeditdialog.cpp:137` · status partial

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
| 140 | own | `vfunc_140` | - | `virtual void vfunc_140()` |
| 141 | own | `vfunc_141` | - | `virtual void vfunc_141()` |
| 142 | own | `vfunc_142` | - | `virtual void vfunc_142()` |
| 143 | own | `vfunc_143` | - | `virtual void vfunc_143()` |
| 144 | own | `vfunc_144` | - | `virtual void vfunc_144()` |
| 145 | own | `vfunc_145` | - | `virtual void vfunc_145()` |
| 146 | own | `vfunc_146` | - | `virtual void vfunc_146()` |
| 147 | own | `vfunc_147` | - | `virtual void vfunc_147()` |
| 148 | own | `vfunc_148` | - | `virtual void vfunc_148()` |
| 149 | own | `vfunc_149` | - | `virtual void vfunc_149()` |

## Unk_IEPlayer

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiitemeditdialog.cpp:119` · status partial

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
| 59 | own | `vfunc_59` | - | `virtual void vfunc_59(int nState, int`<br>`a2, int a3, int a4)` |

## Unk_IesChild

**class** · size unknown · bases `ASMovieClip` (source) · vftable unknown · source `src/ms2/client/ms2/uiitemexchangescrolldialog.cpp:90` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_IesEntity

**class** · size unknown · bases `UIDialog` (source) · vftable unknown · source `src/ms2/client/ms2/uiitemexchangescrolldialog.cpp:77` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_IesInventory

**class** · size unknown · bases `Unk_Inventory` (source) · vftable unknown · source `src/ms2/client/ms2/uiitemexchangescrolldialog.cpp:59` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_IesParams

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiitemexchangescrolldialog.cpp:93` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad_00[4]` |  |
| +0x20 | `Scaleform::GFx::Value*` | `m_pArgs` |  |
| +0x28 | `unsigned` | `m_nArgs` |  |

## Unk_ImActor

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/instrumentmanager.cpp:111` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 18 | own | `IM_V` | - | `#define IM_V(n) virtual void vfunc_##n(`<br>`); IM_V(0) IM_V(1) IM_V(2) IM_V(3) IM_V(`<br>`4) IM_V(5) IM_V(6) IM_V(7) IM_V(8) IM_V(`<br>`9) IM_V(10) IM_V(11) IM_V(12) IM_V(13)`<br>`IM_V(14) IM_V(15) IM_V` |

## Unk_ImAutoPlayPane

**class** · size unknown · bases `UISystemShopDialog` (source) · vftable unknown · source `src/ms2/client/ms2/instrumentmanager.cpp:136` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_ImBuffs

**class** · size unknown · bases `AdditionalCliList` (source) · vftable unknown · source `src/ms2/client/ms2/instrumentmanager.cpp:95` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_ImFiles

**class** · size unknown · bases `CFileSystem` (source) · vftable unknown · source `src/ms2/client/ms2/instrumentmanager.cpp:183` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_ImgReq

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/asyncimageloader.cpp:334` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_pad_00[2]` |  |
| +0x08 | `CString` | `m_name` |  |
| - | `char` | `m_pad_10[0x10]` |  |
| +0x20 | `int` | `m_kind` | 5 = emoticon id |

## Unk_ImItemEvents

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/instrumentmanager.cpp:159` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3(CItem* pItem, int`<br>`n)` |

## Unk_ImNullableInt

**struct** · size 0x8 (pin) · vftable unknown · source `src/ms2/client/ms2/instrumentmanager.h:24` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `bool` | `m_isValueSet` |  |
| +0x04 | `int` | `m_value` |  |

*Other unit-local views:* `src/ms2/unnamed/unit_1413a9df0.cpp:61`

## Unk_ImPlatform

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/instrumentmanager.cpp:142` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 52 | own | `IM_V` | - | `#define IM_V(n) virtual void vfunc_##n(`<br>`); IM_V(0) IM_V(1) IM_V(2) IM_V(3)`<br>`IM_V(4) IM_V(5) IM_V(6) IM_V(7) IM_V(`<br>`8) IM_V(9) IM_V(10) IM_V(11) IM_V(12)`<br>`IM_V(13) IM_V(14) IM_V(15) IM_V` |
| 53 | own | `vfunc_53` | - | `virtual void vfunc_53(__int64`<br>`nScoreUid, int bRemote)` |

## Unk_ImResource

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/instrumentmanager.cpp:173` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x598]` |  |
| +0x598 | `CString` | `m_strEnsembleEffect` |  |

## Unk_ImWorld

**class** · size unknown · bases `WorldService` (source) · vftable unknown · source `src/ms2/client/ms2/instrumentmanager.cpp:122` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_IndAS

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uiindividualdpsdialog.cpp:44` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_IndexPool

**class** · size 0x18 (pin) · vftable unknown · source `src/ms2/client/ms2/groundeffectdata.h:19` · status full

flags: placeholder-name, assumed-names, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `std::vector<int>` | `m_indices` | each index repeated by its weight |

## Unk_IndOpt

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiindividualdpsdialog.cpp:21` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[3]` |  |
| - | `char` | `m_bFlag` | +3 cleared when the dialog is closed |

## Unk_IndSettings

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiindividualdpsdialog.cpp:27` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x18]` |  |
| +0x18 | `Unk_IndOpt` | `m_opt` |  |

## Unk_Info140e09150

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uidialog.cpp:138` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_pad_00` |  |
| - | `float` | `m_fValue` |  |

*Other unit-local views:* `src/ms2/unnamed/unit_141274d10_uihelpers.cpp:677`

## Unk_InputSvc

**class** · size unknown · bases `GFxManager` (source) · vftable unknown · source `src/ms2/client/ms2/uiugccubepalettedialog.cpp:256` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_InstanceEvent

**class** · size 0x30 (pin) · vftable unknown · source `src/ms2/client/ms2/ms2.cpp:417` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `HANDLE` | `m_hEvent` |  |
| - | `int` | `m_nIndex` |  |
| - | `efd::utf8string` | `m_strName` |  |

## Unk_InstanceTracker

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/alphaanimation.cpp:88` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x2a]` |  |
| +0x2a | `bool` | `m_visible` |  |

## Unk_InteractCursor

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/interactobject.h:32` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nCursor` | the row's cursor type |
| - | `int` | `m_pad_04[9]` |  |
| +0x28 | `CStringW` | `m_strHint` |  |

## Unk_InteractMsg

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/interactobject.cpp:315` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad_00` |  |
| +0x08 | `Unk_IoStream` | `m_stream` |  |

## Unk_InteractPropPtr

**class** · size 0x8 (pin) · vftable unknown · source `src/ms2/client/ms2/interactobject.h:40` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_PhysPropObj*` | `m_p` |  |

## Unk_InterfaceFlag

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/gameoptioninterface.h:23` · status partial

flags: placeholder-name, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `bool` | `m_b` | (default 0) |

## Unk_InterfaceState

**struct** · size 0x18 (pin) · vftable unknown · source `src/ms2/client/ms2/gameoptioninterface.h:8` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `bool` | `m_b00` | (default 0) |
| +0x01 | `bool` | `m_b01` | (default 1) |
| +0x02 | `bool` | `m_b02` | (default 1) |
| +0x03 | `bool` | `m_b03` |  |
| +0x04 | `bool` | `m_b04` |  |
| +0x08 | `float` | `m_f08` | (default 1.0) |
| +0x0c | `int` | `m_n0c` | (default 100) |
| +0x10 | `int` | `m_n10` | (default 100) |
| +0x14 | `bool` | `m_b14` | (default 1) |
| +0x15 | `bool` | `m_b15` | (default 1) |

## Unk_InterpEase1

**struct** · size unknown · bases `Unk_EaseOut` (source) · vftable unknown · source `src/ms2/client/ms2/transitioneffectparam.cpp:33` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_InterpEase2

**struct** · size unknown · bases `Unk_C2Ease` (source) · vftable unknown · source `src/ms2/client/ms2/transitioneffectparam.cpp:36` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_IntroFiles

**class** · size unknown · bases `CFileSystem` (source) · vftable unknown · source `src/ms2/client/ms2/uiintromovie.cpp:46` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_IntroWindow

**class** · size unknown · bases `CWindowService` (source) · vftable unknown · source `src/ms2/client/ms2/uiintromovie.cpp:44` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_InvChat

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiinvitementoringdialog.cpp:67` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_pad_0[0x48]` |  |
| - | `class UIMessengerBrowser*` | `m_48` |  |

## Unk_InvChatUI

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiinventorydialog.cpp:1938` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x50]` |  |
| +0x50 | `Unk_InvGroupBrowser*` | `m_pBrowser` |  |

## Unk_InvDropControlsThunk

**struct** · size unknown · bases `UIInventoryDialog` (source) · vftable unknown · source `src/ms2/client/ms2/uiinventorydialog.cpp:773` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_InvenSlot

**class** · size unknown · bases `InvenSlot` (source) · vftable unknown · source `src/ms2/client/ms2/itemexchangeslot.cpp:27` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/trademanagerex_2.cpp:25`

## Unk_Inventory

**class** · size 0x2e8 (pin) · vftable unknown · source `src/ms2/client/ms2/inventory.h:11` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CLockCriticalSection` | `lock` |  |
| +0x30 | `ItemMap` | `items` |  |
| +0x60 | `ItemArray` | `slots[15]` |  |
| +0x240 | `int` | `extraSlots[15]` |  |
| +0x27c | `int` | `autoEquipEnabled` |  |
| +0x280 | `__int64` | `pendingItem` |  |
| +0x288 | `ATL::CAtlList<ItemPtr>` | `autoEquipQueue` |  |
| +0x2b8 | `ATL::CAtlList<__int64>` | `excludedItems` |  |

## Unk_InventoryAccount

**struct** · size 0xa9d (pin) · vftable unknown · source `src/ms2/client/ms2/inventory.cpp:366` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `prefix[0xa9c]` |  |
| +0xa9c | `bool` | `flag` |  |

*Other unit-local views:* `src/ms2/client/ms2/storeslot.cpp:91`

## Unk_InventoryArraySetting

**struct** · size 0x80 (pin) · vftable unknown · source `src/ms2/client/ms2/inventory.cpp:286` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `unknown0` |  |
| - | `bool` | `initialized` |  |
| - | `unsigned char` | `unknown9[0x47]` |  |
| +0x50 | `std::vector<int>` | `values` |  |
| - | `void*` | `unknown68` |  |
| - | `void*` | `unknown70` |  |
| - | `void*` | `unknown78` |  |

## Unk_InventoryConstants

**struct** · size 0xe770 (pin) · vftable unknown · source `src/ms2/client/ms2/inventory.cpp:296` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `unknown0[0x6ee8]` |  |
| - | `Unk_InventoryIntSetting` | `value6ee8` |  |
| - | `unsigned char` | `unknown6f40[0x598]` |  |
| +0x74d8 | `Unk_InventoryArraySetting` | `bagLimit0` |  |
| - | `Unk_InventoryArraySetting` | `bagLimit1` |  |
| - | `Unk_InventoryArraySetting` | `bagLimit2` |  |
| - | `Unk_InventoryArraySetting` | `bagLimit3` |  |
| - | `Unk_InventoryArraySetting` | `bagLimit4` |  |
| - | `Unk_InventoryArraySetting` | `bagLimit5` |  |
| - | `Unk_InventoryArraySetting` | `bagLimit6` |  |
| - | `Unk_InventoryArraySetting` | `bagLimit7` |  |
| - | `Unk_InventoryArraySetting` | `bagLimit8` |  |
| - | `Unk_InventoryArraySetting` | `bagLimit9` |  |
| - | `Unk_InventoryArraySetting` | `bagLimit10` |  |
| - | `Unk_InventoryArraySetting` | `bagLimit11` |  |
| - | `Unk_InventoryArraySetting` | `bagLimit12` |  |
| - | `Unk_InventoryArraySetting` | `bagLimit13` |  |
| - | `Unk_InventoryArraySetting` | `bagLimit14` |  |
| - | `Unk_InventoryArraySetting` | `bagLimit15` |  |
| - | `unsigned char` | `unknown7cd8[0x69e8]` |  |
| +0xe6c0 | `Unk_InventoryIntSetting` | `autoEquipMinLevel` |  |
| +0xe718 | `Unk_InventoryIntSetting` | `autoEquipMaxLevel` |  |

## Unk_InventoryEnchant

**class** · size unknown · bases `CItemSocket` (source) · vftable unknown · source `src/ms2/client/ms2/inventory.cpp:365` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_InventoryEquipment

**class** · size unknown · bases `CEquipItem` (source) · vftable unknown · source `src/ms2/client/ms2/uibeautyshopdialog.cpp:286` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/uibeautyshopstyledialog.cpp:211`

## Unk_InventoryEquipPacket

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/client/ms2/inventory.cpp:348` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `id` |  |
| - | `int slot,` | `mode` |  |

## Unk_InventoryIntSetting

**struct** · size 0x58 (pin) · vftable unknown · source `src/ms2/client/ms2/inventory.cpp:284` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `prefix[0x50]` |  |
| - | `unsigned` | `value` |  |
| - | `unsigned` | `pad` |  |

## Unk_InventoryListener

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/inventory.cpp:233` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0() = 0` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1() = 0` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2(CItem*, int) = 0` |

## Unk_InventoryPlayer

**class** · size unknown · bases `MyPC` (source) · vftable unknown · source `src/ms2/client/ms2/inventory.cpp:260` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_InventorySkillLevel

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:7706` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_InventorySkillRequest

**struct** · size 0x48 (pin) · vftable unknown · source `src/ms2/client/ms2/avatarpc.cpp:239` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

> // CSkillRecord (RTTI, 0x1c0) and the skill request it is built from (same request as inventory.cpp's view).

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `skill` |  |
| - | `unsigned short` | `level` |  |
| - | `unsigned __int64` | `tick` |  |
| - | `unsigned serial,` | `unknown14` |  |
| +0x18 | `NiPoint3` | `origin` |  |
| +0x24 | `float directionX,`<br>`directionY,` | `directionZ` | (no array: the exe frame<br>has no GS cookie) |
| +0x30 | `float` | `fValue` | (the pc's speed scale) |
| - | `unsigned` | `unknown34` |  |
| - | `bool remap,`<br>`suppressDispatch,` | `itemUse` |  |
| - | `__int64` | `item` |  |

*Other unit-local views:* `src/ms2/client/ms2/inventory.cpp:244`, `src/ms2/client/ms2/mypc.cpp:551`, `src/ms2/client/ms2/pcbase.cpp:462`, `src/ms2/client/ms2/petmanager.cpp:80`, `src/ms2/client/ms2/scenestategame.cpp:756`, `src/ms2/client/ms2/skillrecord.h:30`, `src/ms2/client/ms2/stateholddata.cpp:72`, `src/ms2/client/ms2/statewaitingselect.cpp:28`, `src/ms2/client/ms2/uimessagebox.cpp:300`

## Unk_InventoryStackIdentity

**struct** · size 0x38 (pin) · vftable unknown · source `src/ms2/client/ms2/inventory.cpp:276` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `unknown[6]` |  |
| +0x30 | `__int64` | `owner` |  |

## Unk_InventoryUnequipPacket

**struct** · size 0x8 (pin) · vftable unknown · source `src/ms2/client/ms2/inventory.cpp:343` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `id` |  |

## Unk_InventoryUsePacket

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/client/ms2/inventory.cpp:336` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `id` |  |
| - | `CStringW` | `argument` |  |

*Other unit-local views:* `src/ms2/unnamed/unit_140d1ae30_itemfunctiondispatch.cpp:257`

## Unk_InvExpandLabel

**class** · size unknown · bases `ASUIComponent` (source) · vftable unknown · source `src/ms2/client/ms2/uiinventorydialog.cpp:279` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 24 | own | `INV_V` | - | `INV_V(16) INV_V(17) INV_V(18) INV_V(19)`<br>`INV_V(20) INV_V(21) INV_V(22) INV_V(23)`<br>`virtual void vfunc_24(bool bRefresh)` |

## Unk_InvGroupEntry

**struct** · size 0x28 (pin) · vftable unknown · source `src/ms2/client/ms2/uiinventorydialog.cpp:1913` · status full

flags: placeholder-name, unit-local-view

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `unsigned` | `m_nKind` |  |
| +0x08 | `__int64` | `m_nId` |  |
| +0x10 | `CStringW` | `m_strImage` |  |
| +0x18 | `CStringW` | `m_strName` |  |
| +0x20 | `CStringW` | `m_strInfo` |  |

## Unk_InvGroupWindow

**class** · size unknown · bases `UIGroupMessenger` (source) · vftable unknown · source `src/ms2/client/ms2/uiinventorydialog.cpp:1936` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_InvGuildManager

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiinventorydialog.cpp:1946` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_vfptr` | TSingleton<CGuildManager> |
| +0x08 | `CGuildInfo` | `m_info` | the own guild |

## Unk_InvInput

**class** · size unknown · bases `ASTextInput` (source) · vftable unknown · source `src/ms2/client/ms2/uiinventorydialog.cpp:287` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_InvItemBag

**class** · size unknown · bases `ASTileList` (source) · vftable unknown · source `src/ms2/client/ms2/uiinventorydialog.cpp:269` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 24 | own | `INV_V` | - | `#define INV_V(n) virtual void`<br>`vfunc_##n(); INV_V(16) INV_V(17)`<br>`INV_V(18) INV_V(19) INV_V(20) INV_V(`<br>`21) INV_V(22) INV_V(23) virtual void`<br>`vfunc_24(bool bRefresh)` |
| 25 | own | `vfunc_25` | - | `virtual void vfunc_25(const Scaleform:`<br>`:GFx::Value& provider)` |

## Unk_InvItemUsedThunk

**struct** · size unknown · bases `UIItemEventListener` (source) · vftable unknown · source `src/ms2/client/ms2/uiinventorydialog.cpp:706` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_InvKeys

**class** · size unknown · bases `CInputKeyHandler` (source) · vftable unknown · source `src/ms2/client/ms2/uiinventorydialog.cpp:347` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_InvPlatform

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiinventorydialog.cpp:326` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 37 | own | `INV_P` | - | `#define INV_P(n) virtual void vfunc_##n(`<br>`); INV_P(0) INV_P(1) INV_P(2) INV_P(3)`<br>`INV_P(4) INV_P(5) INV_P(6) INV_P(7)`<br>`INV_P(8) INV_P(9) INV_P(10) INV_P(11)`<br>`INV_P(12) INV_P(13) INV_P(1` |
| 40 | own | `INV_P` | - | `INV_P(38) INV_P(39) virtual bool`<br>`vfunc_40(__int64 nPrice)` |
| 43 | own | `INV_P` | - | `INV_P(41) INV_P(42) virtual void`<br>`vfunc_43(int a1, int a2, int a3)` |

## Unk_InvSwfManager

**class** · size unknown · bases `UISwfEntityManager` (source) · vftable unknown · source `src/ms2/client/ms2/uiinventorydialog.cpp:301` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_InvTabBar

**class** · size unknown · bases `ASButtonBar` (source) · vftable unknown · source `src/ms2/client/ms2/uiinventorydialog.cpp:294` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_InvUIService

**class** · size unknown · bases `CUIService` (source) · vftable unknown · source `src/ms2/client/ms2/uiinventorydialog.cpp:372` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_IoCfgHolder

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/interactobject.cpp:215` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[8]` |  |
| - | `Unk_IoCfg` | `m_cfg` |  |

## Unk_IoCursorMgr

**class** · size unknown · bases `CGameEventValueMasteryReduce` (source) · vftable unknown · source `src/ms2/client/ms2/interactobject.cpp:300` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_IoCutData

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/interactobject.cpp:150` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_000[0x1fd]` |  |
| - | `bool` | `m_b1fd` |  |
| - | `char` | `m_pad_1fe[2]` |  |
| - | `int` | `m_n200` |  |
| - | `float` | `m_n204` |  |
| - | `float` | `m_n208` |  |
| - | `bool` | `m_b20c` |  |
| - | `char` | `m_pad_20d[3]` |  |
| - | `unsigned` | `m_n210` |  |
| - | `float` | `m_n214` |  |
| - | `float` | `m_n218` |  |
| - | `float` | `m_n21c` |  |

## Unk_IoGatherChk

**class** · size unknown · bases `CMasteryManager` (source) · vftable unknown · source `src/ms2/client/ms2/interactobject.cpp:298` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_IoPlayer

**class** · size unknown · bases `Unk_IoPlayerBase` (source) · vftable unknown · source `src/ms2/client/ms2/interactobject.cpp:146` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_IoPlayerBase

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/interactobject.cpp:59` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vf00` | - | `virtual void vf00() = 0` |
| 1 | own | `vf01` | - | `virtual void vf01() = 0` |
| 2 | own | `vf02` | - | `virtual void vf02() = 0` |
| 3 | own | `vf03` | - | `virtual void vf03() = 0` |
| 4 | own | `vf04` | - | `virtual void vf04() = 0` |
| 5 | own | `vf05` | - | `virtual void vf05() = 0` |
| 6 | own | `vf06` | - | `virtual void vf06() = 0` |
| 7 | own | `vf07` | - | `virtual void vf07() = 0` |
| 8 | own | `vf08` | - | `virtual void vf08() = 0` |
| 9 | own | `vf09` | - | `virtual void vf09() = 0` |
| 10 | own | `vf10` | - | `virtual void vf10() = 0` |
| 11 | own | `vf11` | - | `virtual void vf11() = 0` |
| 12 | own | `vf12` | - | `virtual void vf12() = 0` |
| 13 | own | `vf13` | - | `virtual void vf13() = 0` |
| 14 | own | `vf14` | - | `virtual void vf14() = 0` |
| 15 | own | `vf15` | - | `virtual void vf15() = 0` |
| 16 | own | `vf16` | - | `virtual void vf16() = 0` |
| 17 | own | `vf17` | - | `virtual void vf17() = 0` |
| 18 | own | `GetPosition` | - | `virtual Vector3 GetPosition() = 0` |
| 19 | own | `vf19` | - | `virtual void vf19() = 0` |
| 20 | own | `vf20` | - | `virtual void vf20() = 0` |
| 21 | own | `vf21` | - | `virtual void vf21() = 0` |
| 22 | own | `vf22` | - | `virtual void vf22() = 0` |
| 23 | own | `vf23` | - | `virtual void vf23() = 0` |
| 24 | own | `vf24` | - | `virtual void vf24() = 0` |
| 25 | own | `vf25` | - | `virtual void vf25() = 0` |
| 26 | own | `vf26` | - | `virtual void vf26() = 0` |
| 27 | own | `vf27` | - | `virtual void vf27() = 0` |
| 28 | own | `vf28` | - | `virtual void vf28() = 0` |
| 29 | own | `vf29` | - | `virtual void vf29() = 0` |
| 30 | own | `vf30` | - | `virtual void vf30() = 0` |
| 31 | own | `vf31` | - | `virtual void vf31() = 0` |
| 32 | own | `vf32` | - | `virtual void vf32() = 0` |
| 33 | own | `vf33` | - | `virtual void vf33() = 0` |
| 34 | own | `vf34` | - | `virtual void vf34() = 0` |
| 35 | own | `vf35` | - | `virtual void vf35() = 0` |
| 36 | own | `vf36` | - | `virtual void vf36() = 0` |
| 37 | own | `vf37` | - | `virtual void vf37() = 0` |
| 38 | own | `vf38` | - | `virtual void vf38() = 0` |
| 39 | own | `vf39` | - | `virtual void vf39() = 0` |
| 40 | own | `vf40` | - | `virtual void vf40() = 0` |
| 41 | own | `vf41` | - | `virtual void vf41() = 0` |
| 42 | own | `vf42` | - | `virtual void vf42() = 0` |
| 43 | own | `vf43` | - | `virtual void vf43() = 0` |
| 44 | own | `vf44` | - | `virtual void vf44() = 0` |
| 45 | own | `vf45` | - | `virtual void vf45() = 0` |
| 46 | own | `vf46` | - | `virtual void vf46() = 0` |
| 47 | own | `vf47` | - | `virtual void vf47() = 0` |
| 48 | own | `vf48` | - | `virtual void vf48() = 0` |
| 49 | own | `vf49` | - | `virtual void vf49() = 0` |
| 50 | own | `vf50` | - | `virtual void vf50() = 0` |
| 51 | own | `vf51` | - | `virtual void vf51() = 0` |
| 52 | own | `vf52` | - | `virtual void vf52() = 0` |
| 53 | own | `vf53` | - | `virtual void vf53() = 0` |
| 54 | own | `vf54` | - | `virtual void vf54() = 0` |
| 55 | own | `vf55` | - | `virtual void vf55() = 0` |
| 56 | own | `vf56` | - | `virtual void vf56() = 0` |
| 57 | own | `vf57` | - | `virtual void vf57() = 0` |
| 58 | own | `vf58` | - | `virtual void vf58() = 0` |
| 59 | own | `SendState` | - | `virtual void SendState(int nKind,`<br>`void* pData, int nMsg, int nZero) = 0` |

## Unk_IoPosterHolder

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/interactobject.cpp:1168` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[8]` |  |
| - | `Unk_IoPosterSvc` | `m_svc` |  |

## Unk_IoQuestEval

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/interactobject.cpp:186` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vf00` | - | `virtual void vf00() = 0` |
| 1 | own | `vf01` | - | `virtual void vf01() = 0` |
| 2 | own | `vf02` | - | `virtual void vf02() = 0` |
| 3 | own | `vf03` | - | `virtual void vf03() = 0` |
| 4 | own | `vf04` | - | `virtual void vf04() = 0` |
| 5 | own | `vf05` | - | `virtual void vf05() = 0` |
| 6 | own | `vf06` | - | `virtual void vf06() = 0` |
| 7 | own | `vf07` | - | `virtual void vf07() = 0` |
| 8 | own | `vf08` | - | `virtual void vf08() = 0` |
| 9 | own | `vf09` | - | `virtual void vf09() = 0` |
| 10 | own | `vf10` | - | `virtual void vf10() = 0` |
| 11 | own | `vf11` | - | `virtual void vf11() = 0` |
| 12 | own | `vf12` | - | `virtual void vf12() = 0` |
| 13 | own | `vf13` | - | `virtual void vf13() = 0` |
| 14 | own | `vf14` | - | `virtual void vf14() = 0` |
| 15 | own | `vf15` | - | `virtual void vf15() = 0` |
| 16 | own | `vf16` | - | `virtual void vf16() = 0` |
| 17 | own | `vf17` | - | `virtual void vf17() = 0` |
| 18 | own | `vf18` | - | `virtual void vf18() = 0` |
| 19 | own | `vf19` | - | `virtual void vf19() = 0` |
| 20 | own | `vf20` | - | `virtual void vf20() = 0` |
| 21 | own | `vf21` | - | `virtual void vf21() = 0` |
| 22 | own | `vf22` | - | `virtual void vf22() = 0` |
| 23 | own | `CheckMask` | - | `virtual int CheckMask(const QuestMask*`<br>`pMask) = 0` |

## Unk_IoQuestMgr

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/interactobject.cpp:197` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x10]` |  |
| - | `void*` | `m_pEvalVptr` |  |

## Unk_IoRanking

**struct** · size 0x80 (pin) · vftable unknown · source `src/ms2/client/ms2/interactobject.cpp:165` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nRank` |  |
| - | `int` | `m_pad_04` |  |
| +0x08 | `int` | `m_nScore` |  |
| - | `char` | `m_pad_0c[0x14]` |  |
| +0x20 | `unsigned __int64` | `m_u20` | guild serial |
| - | `char` | `m_pad_28[8]` |  |
| +0x30 | `unsigned __int64` | `m_u30` | character serial |
| +0x38 | `CStringW` | `m_str38` | character name |
| - | `char` | `m_pad_40[8]` |  |
| +0x48 | `CStringW` | `m_str48` | guild name |
| - | `char` | `m_pad_50[0x28]` |  |
| +0x78 | `CStringW` | `m_str78` | image key |

## Unk_IoSession

**class** · size unknown · bases `CFeatureManager` (source) · vftable unknown · source `src/ms2/client/ms2/interactobject.cpp:205` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_IoStream

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/interactobject.cpp:308` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vf0` | - | `virtual void vf0()` |
| 1 | own | `vf1` | - | `virtual void vf1()` |
| 2 | own | `ReadShort` | - | `virtual unsigned short ReadShort()` |
| 3 | own | `ReadInt` | - | `virtual int ReadInt()` |

## Unk_IoTexMgr

**class** · size unknown · bases `CUgcManager` (source) · vftable unknown · source `src/ms2/client/ms2/interactobject.cpp:1171` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_IoWorld

**class** · size unknown · bases `WorldService` (source) · vftable unknown · source `src/ms2/client/ms2/interactobject.cpp:181` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_IpActor

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiitempreviewdialog.cpp:35` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |

## Unk_IpAvatar

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiitempreviewdialog.cpp:36` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 24 | own | `IP_V` | - | `#define IP_V(n) virtual void vfunc_##n(`<br>`); IP_V(0) IP_V(1) IP_V(2) IP_V(3) IP_V(`<br>`4) IP_V(5) IP_V(6) IP_V(7) IP_V(8) IP_V(`<br>`9) IP_V(10) IP_V(11) IP_V(12) IP_V(13)`<br>`IP_V(14) IP_V(15) IP_V` |

## Unk_IpAvatarSlots

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/itempreview.cpp:56` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 28 | own | `IP_V` | - | `#define IP_V(n) virtual void vfunc_##n(`<br>`); IP_V(0) IP_V(1) IP_V(2) IP_V(3) IP_V(`<br>`4) IP_V(5) IP_V(6) IP_V(7) IP_V(8) IP_V(`<br>`9) IP_V(10) IP_V(11) IP_V(12) IP_V(13)`<br>`IP_V(14) IP_V(15) IP_V` |

## Unk_IpPreview

**class** · size unknown · bases `ItemPreviewMgr` (source) · vftable unknown · source `src/ms2/client/ms2/uiitempreviewdialog.cpp:50` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_IsAccountFlags

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/invenslot.cpp:244` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_0` |  |
| +0x08 | `CContentShutdown` | `m_flags` |  |

## Unk_IsKeys

**class** · size unknown · bases `CInputKeyHandler` (source) · vftable unknown · source `src/ms2/client/ms2/invenslot.cpp:176` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_IsrPoint

**struct** · size 0xc (comment) · vftable unknown · source `src/ms2/client/ms2/skillrecord.h:24` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float x, y,` | `z` |  |

## Unk_IsSkillBook

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/invenslot.cpp:122` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual MS2Ptr<SkillLevelData>`<br>`vfunc_1(unsigned nSkillId)` |

## Unk_ItemCustomizeListener

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/itemcustomizecontroller_1.h:54` · status partial

flags: placeholder-name, assumed-names, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0(`<br>`CItemCustomizeController* pController,`<br>`int nValue) = 0` |

## Unk_ItemDataIntView

**struct** · size unknown · bases `CItemData` (source) · vftable unknown · source `src/ms2/client/ms2/astooltip_local.h:298` · status partial

flags: placeholder-name, size-unknown

## Unk_ItemDataMeratView

**struct** · size unknown · bases `CItemData` (source) · vftable unknown · source `src/ms2/client/ms2/astooltip_local.h:244` · status partial

flags: placeholder-name, size-unknown

## Unk_ItemDataX

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/itemcustomizecontroller_2.cpp:39` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x290]` |  |
| - | `CStringW` | `m_strClass` |  |

## Unk_ItemEnchantData

**class** · size unknown · bases `CItemStatus` (source) · vftable unknown · source `src/ms2/client/ms2/astooltip_local.h:193` · status partial

flags: placeholder-name, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/dpsmetersystem.cpp:134`, `src/ms2/client/ms2/fusionslotbag.cpp:46`, `src/ms2/client/ms2/mypc.cpp:1560`, `src/ms2/client/ms2/tabcontentspetremakeoption.cpp:205`, `src/ms2/client/ms2/uiitemenchantdialog.cpp:260`, `src/ms2/commonfiles/item.cpp:71`, `src/ms2/commonfiles/itemremakescrolldata.cpp:85`, `src/ms2/commonfiles/itemsocketsystemutil.cpp:1219`

## Unk_ItemEquipData

**class** · size unknown · bases `CItemData` (source) · vftable unknown · source `src/ms2/client/ms2/astooltip_local.h:402` · status partial

flags: placeholder-name, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/asitemslot.cpp:656`, `src/ms2/client/ms2/customize.cpp:44`, `src/ms2/client/ms2/dpsmetersystem.cpp:136`, `src/ms2/client/ms2/equipitem.cpp:41`, `src/ms2/client/ms2/equipment.cpp:169`, `src/ms2/client/ms2/equipslot.cpp:53`, `src/ms2/client/ms2/fittingdollslot_2.cpp:35`, `src/ms2/client/ms2/gameoptionstruct.cpp:2389`, `src/ms2/client/ms2/gemslot.cpp:74`, `src/ms2/client/ms2/gemslot_2.cpp:33`, `src/ms2/client/ms2/invenslot.cpp:104`, `src/ms2/client/ms2/inventory.cpp:216`

## Unk_ItemEventSystem

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiitemenchantdialog.cpp:305` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_vfptr` |  |
| +0x08 | `ATL::CAtlArray<UIItemEventListener*>` | `m_listeners` |  |

*Other unit-local views:* `src/ms2/unnamed/unit_14129cfa0_itemremakeoptiondialog.cpp:145`

## Unk_ItemOptionSimulator

**class** · size 0xa8 (pin) · vftable unknown · source `src/ms2/client/ms2/uiitemcreatedialog.h:111` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CString` | `m_strFile` |  |
| +0x08 | `TiXmlDocument` | `m_doc` |  |
| +0x78 | `ATL::CRBMultiMap<`<br>`unsigned, MS2Ptr<`<br>`ItemOptionDebug> >` | `m_mapItems` | (item id -> rolls per rank) |

## Unk_ItemOwnerRef

**class** · size unknown · bases `CItemTransfer` (source) · vftable unknown · source `src/ms2/client/ms2/astooltip_local.h:122` · status partial

flags: placeholder-name, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/invenslot.cpp:105`, `src/ms2/client/ms2/lapenshardslot.cpp:36`, `src/ms2/client/ms2/mypc.cpp:1151`, `src/ms2/client/ms2/tabcontentspetremakeoption.cpp:204`, `src/ms2/commonfiles/item.cpp:72`, `src/ms2/commonfiles/itemsocket.cpp:19`, `src/ms2/commonfiles/itemsocketsystemutil.cpp:2300`, `src/ms2/unnamed/unit_140d1ae30_itemfunctiondispatch.cpp:113`

## Unk_ItemPayload

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/itemloadinfo.cpp:50` · status partial

flags: placeholder-name, unit-local-view, size-unknown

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
| 8 | own | `Refresh` | - | `virtual void Refresh()` |

## Unk_ItemPlusInfo

**class** · size unknown · bases `UnlimitedEnchantInfo` (source) · vftable unknown · source `src/ms2/client/ms2/astooltip_local.h:190` · status partial

flags: placeholder-name, size-unknown, no-fields

*Other unit-local views:* `src/ms2/commonfiles/item.cpp:1428`

## Unk_ItemPreview

**class** · size unknown · bases `ItemPreviewMgr` (source) · vftable unknown · source `src/ms2/client/ms2/asitemslot.cpp:295` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/ms2dragslot.cpp:14`

## Unk_ItemSlotSource

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/asitemslot.cpp:278` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual int vfunc_0() const` |
| 1 | own | `vfunc_1` | - | `virtual int vfunc_1() const` |
| 2 | own | `vfunc_2` | - | `virtual int vfunc_2() const` |

## Unk_JcFileSystem

**class** · size unknown · bases `CFileSystem` (source) · vftable unknown · source `src/ms2/client/ms2/uijobchangedialog.cpp:59` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_JcSkillRow

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uijobchangedialog.cpp:67` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x48]` |  |
| - | `CString` | `m_strIcon` |  |

## Unk_JobSoundKeyTraits

**struct** · size unknown · bases `ATL::CElementTraits<int>` (source) · vftable unknown · source `src/ms2/client/ms2/soundproperty.h:44` · status partial

flags: placeholder-name, size-unknown

## Unk_JpConsts

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/statejump.cpp:49` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x48e8]` |  |

## Unk_JscSkillRow

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/jobsystemcli.cpp:26` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_KcEntity

**class** · size unknown · bases `ASGameEntity` (source) · vftable unknown · source `src/ms2/client/ms2/uikillcount.cpp:50` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `s6` | - | `virtual void s6()` |
| 1 | own | `s7` | - | `virtual void s7()` |
| 2 | own | `s8` | - | `virtual void s8()` |
| 3 | own | `s9` | - | `virtual void s9()` |
| 4 | own | `s10` | - | `virtual void s10()` |
| 5 | own | `s11` | - | `virtual void s11()` |
| 6 | own | `s12` | - | `virtual void s12()` |
| 7 | own | `s13` | - | `virtual void s13()` |
| 8 | own | `s14` | - | `virtual void s14()` |
| 9 | own | `s15` | - | `virtual void s15()` |
| 10 | own | `s16` | - | `virtual void s16()` |
| 11 | own | `s17` | - | `virtual void s17()` |
| 12 | own | `s18` | - | `virtual void s18()` |
| 13 | own | `s19` | - | `virtual void s19()` |
| 14 | own | `s20` | - | `virtual void s20()` |
| 15 | own | `s21` | - | `virtual void s21()` |
| 16 | own | `s22` | - | `virtual void s22()` |
| 17 | own | `s23` | - | `virtual void s23()` |
| 18 | own | `s24` | - | `virtual void s24()` |
| 25 | own | `vfunc_25` | - | `virtual void vfunc_25()` |

## Unk_KcGlobals

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uikillcount.cpp:20` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0000[0xc1e0]` |  |
| - | `Unk_KcInt` | `m_c1e0` |  |

## Unk_KcScript

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uikillcount.cpp:43` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_KfmAnimSvc

**class** · size unknown · bases `Unk_AnimSvc` (source) · vftable unknown · source `src/ms2/client/ms2/kfmmodel.cpp:82` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_KFMCacheView

**struct** · size unknown · bases `egmAnimation::KFMCache` (source) · vftable unknown · source `src/ms2/client/ms2/ms2animationservice.cpp:475` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_KfmColor

**struct** · size unknown · bases `efd::Color` (source) · vftable unknown · source `src/ms2/client/ms2/kfmmodel.cpp:477` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_KfmConfig

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/kfmmodel.h:29` · status partial

flags: placeholder-name, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `char` | `m_pad_00[8]` |  |
| +0x08 | `CString` | `m_strNodeSet` | node-set name<br>(FUN_141422110 key) |
| +0x10 | `char` | `m_pad_10[0x14]` |  |
| +0x24 | `int` | `m_bPhysics` | pony-tail physics enabled |
| +0x28 | `char` | `m_pad_28[4]` |  |
| +0x2c | `int` | `m_bHead` | head model (bone-attached<br>nodes) |
| +0x30 | `char` | `m_pad_30[0x14]` |  |
| +0x44 | `float` | `m_fScale` |  |
| +0x48 | `int` | `m_nIndex` | row index in the pos /<br>rot tables |
| +0x4c | `char` | `m_pad_4c[0x54]` |  |
| +0xa0 | `std::vector<CString>` | `m_arrAnimNames` | animation names (index -><br>"0", "1", ... property<br>key) |
| +0xb8 | `Unk_KfmPonyTail` | `m_aPonyTail[4]` |  |

## Unk_KfmEntityAccess

**struct** · size unknown · bases `egf::Entity` (source) · vftable unknown · source `src/ms2/client/ms2/kfmmodel.cpp:1062` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_KfmMatrix3

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/kfmmodel.cpp:762` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float m00, m01, m02, m10, m11, m12, m20, m21,` | `m22` |  |

## Unk_KfmModelSlots

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/kfmmodel.cpp:725` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 20 | own | `MS2_KFM_SLOTS` | - | `#define MS2_KFM_SLOTS(a, b,`<br>`c, d, e) virtual void`<br>`vfunc_##a(); virtual void`<br>`vfunc_##b(); virtual void`<br>`vfunc_##c(); \ virtual void`<br>`vfunc_##d(); virtual void`<br>`vfunc_##e(); MS2_KFM_SLO` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22()` |
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23()` |
| 24 | own | `vfunc_24` | `0x14143f9f0` | `virtual void vfunc_24(`<br>`NiPoint3 p)` |
| 25 | own | `vfunc_25` | - | `virtual void vfunc_25()` |
| 26 | own | `vfunc_26` | `0x14143fa80` | `virtual void vfunc_26(`<br>`NiPoint3 p)` |

## Unk_KfmPhysics

**class** · size unknown · bases `NiRefObject` (source) · vftable unknown · source `src/ms2/client/ms2/kfmmodel.h:50` · status partial

flags: placeholder-name, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 2 | own | `Update` | - | `virtual void Update(double fTime)` |

## Unk_KfmPonyTail

**struct** · size 0x18 (pin) · vftable unknown · source `src/ms2/client/ms2/kfmmodel.h:19` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CString` | `m_strBone` | bone / joint name the pony-tail joint hangs<br>on |
| +0x08 | `float` | `m_fDamping` | (SetPonyTailDamping) |
| +0x0c | `float` | `m_fX` | (SetPonyTailOffset) |
| +0x10 | `float` | `m_fY` |  |
| +0x14 | `float` | `m_fZ` |  |

## Unk_KfmTyped

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/kfmmodel.cpp:194` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `GetClassInfoPtr` | - | `virtual void* GetClassInfoPtr(`<br>`)` |

## Unk_KfmVec3

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/kfmmodel.cpp:225` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float x, y,` | `z` |  |

## Unk_KmPt

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiugccubepalettedialog.cpp:311` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float x, y,` | `z` |  |

## Unk_KsButton

**class** · size unknown · bases `ASButton` (source) · vftable unknown · source `src/ms2/client/ms2/uikeysettingselectdialog.cpp:28` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_KsInputState

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uikeysettingselectdialog.cpp:46` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x30]` |  |
| +0x30 | `char` | `m_mouse[1]` |  |

## Unk_KsParams

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uikeysettingselectdialog.cpp:34` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x30]` |  |
| - | `void*` | `m_pButton` |  |

## Unk_KtLog

**class** · size unknown · bases `CLogString` (source) · vftable unknown · source `src/ms2/client/ms2/keytable.cpp:120` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_KtMainPlayerInfo

**class** · size unknown · bases `UIMainPlayerInfo` (source) · vftable unknown · source `src/ms2/client/ms2/keytable.cpp:144` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_KtPlayer

**class** · size unknown · bases `PC` (source) · vftable unknown · source `src/ms2/client/ms2/keytable.cpp:138` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_KtQuestMgr

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/keytable.cpp:157` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_p08` |  |
| +0x10 | `Unk_KtQuestList` | `m_list` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |

## Unk_KtRules

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/keytable.cpp:173` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_pad[8]` |  |
| - | `CContentShutdown` | `m_flags` |  |

## Unk_LadderMove

**class** · size unknown · bases `Unk_PCMove` (source) · vftable unknown · source `src/ms2/client/ms2/stateladder.cpp:89` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Nested types:* `Unk_PCMove`

## Unk_LadderOwnerSlots

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/stateladder.cpp:71` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 11 | own | `MS2_LADDER_SLOTS` | - | `#define MS2_LADDER_SLOTS(`<br>`a, b, c, d, e, f, g, h, i,`<br>`j, k) virtual void`<br>`vfunc_##a(); virtual`<br>`void vfunc_##b(); \`<br>`virtual void vfunc_##c(`<br>`); virtual void vfunc_##d(`<br>`); virtual void vfu` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13()` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | `0x14123c120` | `virtual efd::Point3`<br>`vfunc_18()` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20()` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | `0x14123c3a0` | `virtual void vfunc_22(`<br>`efd::Point3 kDir)` |

## Unk_LadderStep

**struct** · size 0x60 (pin) · vftable unknown · source `src/ms2/client/ms2/stateladder.h:17` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `Timer` | `m_timer` |  |
| +0x38 | `efd::Point3` | `m_a` |  |
| +0x44 | `efd::Point3` | `m_b` |  |
| +0x50 | `efd::Point3` | `m_c` |  |

## Unk_LandCube

**class** · size unknown · bases `Unk_PCCubeCraft` (source) · vftable unknown · source `src/ms2/client/ms2/stateland.cpp:58` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_LandOwnerSlots

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/stateland.cpp:44` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 22 | own | `MS2_LAND_SLOTS` | `0x14123c3a0` | `#define MS2_LAND_SLOTS(a,`<br>`b, c, d, e, f, g, h, i, j, k)`<br>`virtual void vfunc_##a();`<br>`virtual void vfunc_##b();`<br>`\ virtual void vfunc_##c(`<br>`); virtual void vfunc_##d(`<br>`); virtual void vfunc` |

## Unk_LayerBits

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/equipment.cpp:351` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_bits[1]` |  |

*Nested types:* `reference`

## Unk_LdButton

**class** · size unknown · bases `ASDisplayObject` (source) · vftable unknown · source `src/ms2/client/ms2/uifittingdolldialog.cpp:76` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/uiitemlockdialog.cpp:44`

## Unk_LdLockMgr

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiitemlockdialog.cpp:51` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0[0x48]` |  |
| +0x48 | `int` | `m_nTab` |  |

## Unk_LgActor

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uilevelupguidedialog.cpp:80` · status partial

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

## Unk_LgAS

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uiscenelogin.cpp:33` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_LgCheck

**class** · size unknown · bases `ASButton` (source) · vftable unknown · source `src/ms2/client/ms2/uilevelupguidedialog.cpp:56` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_LgDialog

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/gameoptionlanguage.cpp:28` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x28]` |  |
| - | `int` | `m_nId` |  |
| - | `int` | `m_pad2` |  |
| - | `MS2Ptr<AScript>` | `m_root` |  |

## Unk_LgEvent

**class** · size unknown · bases `ASDisplayObject` (source) · vftable unknown · source `src/ms2/client/ms2/uilevelupguidedialog.cpp:61` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_LgMsgBox

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiscenelogin.cpp:79` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual int vfunc_0()` |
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
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23(int nId, const`<br>`char* szName)` |

## Unk_LgPlayerState

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiscenelogin.cpp:77` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_pad0` |  |
| - | `int` | `m_pad4` |  |
| - | `int` | `m_8` |  |

## Unk_LgPreload

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiscenelogin.cpp:48` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x20]` |  |
| +0x20 | `LgProgressCallback` | `m_callback` |  |

## Unk_LgPtrView

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/gameoptionlanguage.cpp:72` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_0` |  |
| - | `CLocaleLanguageData*` | `m_p` |  |

## Unk_LgRoot

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uilevelupguidedialog.cpp:63` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/uileveluppackagedialog.cpp:37`

## Unk_LgSettings

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/gameoptionlanguage.cpp:38` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0xe8]` |  |
| +0xe8 | `CStringW` | `m_strRegion` |  |
| - | `char` | `m_pad2[0x198 - 0xf0]` |  |
| +0x198 | `Unk_LgState` | `m_state` |  |

## Unk_LgState

**struct** · size 0x8 (pin) · vftable unknown · source `src/ms2/client/ms2/gameoptionlanguage.h:11` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nLanguage` | language enum |
| +0x04 | `int` | `m_nVoice` | voice (language) enum |

## Unk_LiftCube

**class** · size unknown · bases `Cube` (source) · vftable unknown · source `src/ms2/client/ms2/liftableobject.cpp:59` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

---
[Class Atlas](Class-Atlas) · [Class Atlas - client-ms2](Class-Atlas---client-ms2)

