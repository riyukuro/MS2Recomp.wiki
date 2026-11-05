# Client gameplay (src/ms2/client/ms2) (U - U)

[Class Atlas](Class-Atlas) · [Class Atlas - client-ms2](Class-Atlas---client-ms2) · 523 classes.

The vftable tables are the exe RTTI slot tables, one per subobject offset. `In source` is yes when the target VA is an explicit source slot address or the symbol names a virtual declared by the source class. Source virtual declarations are kept on their own table; inherited slots are not repeated.

## Unk_CameraTargetEntity

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/cameramode.h:103` · status partial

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
| 17 | own | `vfunc_17` | - | `virtual Vector3 vfunc_17()` |
| 18 | own | `vfunc_18` | - | `virtual Vector3 vfunc_18()` |

## Unk_CamMoveBits

**class** · size 0x1 (pin) · vftable unknown · source `src/ms2/client/ms2/cameramoveeffectparam.h:10` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_bits[1]` |  |

## Unk_CamNiPoint3

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/camera.cpp:259` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float x, y,` | `z` |  |

*Other unit-local views:* `src/ms2/client/ms2/stateusefurnituredata.cpp:112`

## Unk_CamPoint3

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/camera.cpp:266` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float x, y,` | `z` |  |

## Unk_CapCamera

**struct** · size unknown · bases `CameraMgr` (source) · vftable unknown · source `src/ms2/client/ms2/caprotationcontroller.cpp:118` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_CapCursor

**struct** · size unknown · bases `CWindowService` (source) · vftable unknown · source `src/ms2/client/ms2/caprotationcontroller.cpp:114` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_CapItem

**struct** · size unknown · bases `CItemData` (source) · vftable unknown · source `src/ms2/client/ms2/caprotationcontroller.cpp:65` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_CapListener

**class** · size unknown · bases `Unk_ItemCustomizeListener` (source) · vftable unknown · source `src/ms2/client/ms2/caprotationcontroller.cpp:155` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1(`<br>`CItemCustomizeController* pController)`<br>`= 0` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2() = 0` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3(`<br>`CItemCustomizeController* pController,`<br>`float fValue) = 0` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4() = 0` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5(`<br>`CItemCustomizeController* pController,`<br>`CEquipModel* pPart) = 0` |

## Unk_CapMatrix

**struct** · size unknown · bases `Unk_EfdMatrix3` (source) · vftable unknown · source `src/ms2/client/ms2/caprotationcontroller.cpp:129` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_CapModelData

**struct** · size 0x8c (pin) · vftable unknown · source `src/ms2/client/ms2/caprotationcontroller.cpp:68` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x58]` |  |
| +0x58 | `float` | `m_fScale` | world scale of the cap node |
| - | `char` | `m_pad_5c[0x18]` |  |
| +0x74 | `Vector3` | `m_aOffset[1]` | world offset of the cap node |
| +0x80 | `Vector3` | `m_aEuler[1]` | euler angles (degrees) of the cap |

## Unk_CapPartInfo

**struct** · size 0x88 (pin) · vftable unknown · source `src/ms2/client/ms2/caprotationcontroller.cpp:79` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x70]` |  |
| +0x70 | `Vector3` | `m_kMin` |  |
| +0x7c | `Vector3` | `m_kMax` |  |

## Unk_CapPlayer

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/caprotationcontroller.cpp:97` · status partial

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
| 20 | own | `vfunc_20` | - | `virtual Vector3 vfunc_20()` |

## Unk_CaQuestHolder

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uicharacterabilitydialog.cpp:72` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0[0x10]` |  |
| - | `Unk_CaQuestState` | `m_state` |  |

## Unk_CaQuestRow

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uicharacterabilitydialog.cpp:74` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0[0x1c]` |  |
| +0x1c | `int` | `m_nType` |  |
| - | `char` | `m_pad_20[8]` |  |
| +0x28 | `int` | `m_28` |  |
| - | `char` | `m_pad_2c[0x2c]` |  |
| +0x58 | `unsigned short` | `m_58` |  |

## Unk_CashBannerRecord

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/uicashshopdialog.cpp:185` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_n18` |  |
| - | `int` | `m_n1c` |  |
| +0x20 | `CStringW` | `m_strKey` | "left" / "right" |
| - | `CStringW` | `m_str28` |  |
| +0x30 | `CStringW` | `m_strType` |  |
| +0x38 | `CStringW` | `m_strValue` |  |
| +0x40 | `CStringW` | `m_strImage` |  |

*Other unit-local views:* `src/ms2/client/ms2/uimeratmarketdialog.cpp:257`

## Unk_CashButton

**class** · size unknown · bases `ASMovieClip` (source) · vftable unknown · source `src/ms2/client/ms2/uicashshopdialog.cpp:197` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_CashChildFinder

**class** · size unknown · bases `ASDisplayObjectContainer` (source) · vftable unknown · source `src/ms2/client/ms2/uicashshopdialog.cpp:279` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_CashConstInt

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uitencentcashchargedialog.cpp:30` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_n` |  |
| - | `char` | `m_pad_04[0x54]` |  |

## Unk_CashConsts

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uitencentcashchargedialog.cpp:32` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0000[0xdb60]` |  |
| +0xdb60 | `Unk_StringOptionEntry` | `m_strUrl` |  |
| +0xdbc0 | `Unk_CashConstInt` | `m_nWidth` |  |
| +0xdc18 | `Unk_CashConstInt` | `m_nHeight` |  |

## Unk_CashFnArgs

**class** · size unknown · bases `Unk_CommandArgs` (source) · vftable unknown · source `src/ms2/client/ms2/uicashshopdialog.cpp:203` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_CashLimitRowA

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/cashinventorybag.cpp:119` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0xbc - 0x18]` |  |
| +0xbc | `int` | `m_nLimit` |  |

## Unk_CashLimitRowB

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/cashinventorybag.cpp:127` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x8c - 0x18]` |  |
| +0x8c | `int` | `m_nLimit` |  |
| - | `char` | `m_pad2[0xa8 - 0x90]` |  |
| +0xa8 | `int` | `m_nProductId` |  |

## Unk_CashMsgBox

**class** · size unknown · bases `CMsgBoxData` (source) · vftable unknown · source `src/ms2/client/ms2/uicashshopdialog.cpp:213` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_CashWorld

**class** · size unknown · bases `WorldService` (source) · vftable unknown · source `src/ms2/client/ms2/uicashshopdialog.cpp:207` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_CastInfo

**struct** · size 0x38 (pin) · vftable unknown · source `src/ms2/client/ms2/stateinteractdata.cpp:83` · status full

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

*Other unit-local views:* `src/ms2/client/ms2/statenurturing.cpp:63`, `src/ms2/client/ms2/statereact.cpp:49`

## Unk_CastingListener

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uicastingbar.h:20` · status partial

flags: placeholder-name, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0() = 0` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1() = 0` |

## Unk_CastingParam

**struct** · size 0x38 (pin) · vftable unknown · source `src/ms2/client/ms2/uicastingbar.h:28` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nDuration` | gauge time in ms |
| +0x04 | `bool` | `m_bShowTime` | show the two time lines |
| +0x05 | `bool` | `m_bActive` |  |
| +0x08 | `float` | `m_fStart` |  |
| +0x0c | `float` | `m_fScale` |  |
| +0x10 | `int` | `m_n10` |  |
| +0x18 | `CStringW` | `m_str18` | caption 1 |
| +0x20 | `CStringW` | `m_str20` | caption 2 |
| +0x28 | `CStringW` | `m_str28` |  |
| +0x30 | `CStringW` | `m_str30` | text shown when the cast ends |

## Unk_CbActorMgr

**class** · size unknown · bases `NiActorManager` (source) · vftable unknown · source `src/ms2/client/ms2/animationcallbackmanager.h:68` · status partial

flags: placeholder-name, size-unknown, no-fields

## Unk_CbCfg

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uichatballoon.cpp:58` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0000[0x270]` |  |
| - | `Unk_CbCfgFloat` | `m_270` |  |
| - | `Unk_CbCfgInt` | `m_8a0` |  |

## Unk_CbCfg2

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uichatballoon.cpp:65` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x90]` |  |
| - | `CString` | `m_90` |  |

## Unk_CbCfgFloat

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uichatballoon.cpp:55` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x58]` |  |

## Unk_CbCfgInt

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uichatballoon.cpp:56` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x58]` |  |

## Unk_CbCtl

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uichatballoon.cpp:92` · status partial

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
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24(bool b)` |

## Unk_CbEntity

**class** · size unknown · bases `ASGameEntity` (source) · vftable unknown · source `src/ms2/client/ms2/uichatballoon.cpp:67` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_CbFlags

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uichatballoon.cpp:83` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `bool` | `m_0` |  |
| - | `bool` | `m_1` |  |

## Unk_CbIcons

**class** · size unknown · bases `CommonResource` (source) · vftable unknown · source `src/ms2/client/ms2/uichapterbook.cpp:28` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_000[0x1d0]` |  |
| +0x1d0 | `CString` | `m_strStatIcon` |  |

## Unk_CbUIMgr

**class** · size unknown · bases `CUIService` (source) · vftable unknown · source `src/ms2/client/ms2/uichatballoon.cpp:84` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_CcActorPos

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubecraft_1.cpp:224` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0xbf4]` |  |
| - | `efd::Point3` | `m_posBF4` |  |

## Unk_CcByteReader

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubecraft_1.cpp:477` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `ReadU8` | - | `virtual unsigned char ReadU8()` |

## Unk_CcConstValue

**class** · size unknown · bases `Unk_SSGConstValue` (source) · vftable unknown · source `src/ms2/client/ms2/statecashcalldata.cpp:66` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_CcPlayer

**class** · size unknown · bases `PC` (source) · vftable unknown · source `src/ms2/client/ms2/uicameraeditdialog.cpp:1135` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_CcProxy

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uicameraeditdialog.cpp:1235` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5(COutputStream*`<br>`pOut)` |

## Unk_CcRecordStream

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubecraft_1.cpp:478` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_0` |  |
| - | `Unk_CcByteReader` | `m_reader` |  |

## Unk_CcRot

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/statecashcalldata.cpp:92` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float` | `m_af[9]` |  |

## Unk_CcScript

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uicameraeditdialog.cpp:1232` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_CcSPDE

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uicameraeditdialog.cpp:1191` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned int` | `kind` |  |
| - | `CStringW` | `name` |  |

## Unk_CcStateMgr

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubecraft_1.cpp:311` · status partial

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
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8(double fTime)` |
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
| 22 | own | `vfunc_22` | - | `virtual int vfunc_22(MS2Ptr<`<br>`Unk_GuideRecord> spRecord)` |

## Unk_CcStrings

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/statecashcalldata.cpp:54` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_000[0x3a0]` |  |
| +0x3a0 | `CString` | `m_str3a0` |  |
| +0x3a8 | `CString` | `m_str3a8` |  |
| +0x3b0 | `CString` | `m_str3b0` |  |
| +0x3b8 | `CString` | `m_str3b8` |  |

## Unk_CcSvcCell

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubecraft_1.cpp:163` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `efd::SmartPointer<efd::ServiceManager>` | `m_spManager` |  |

## Unk_CcSvcIf

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubecraft_1.cpp:208` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `AddRef` | - | `virtual void AddRef()` |
| 2 | own | `Release` | - | `virtual void Release()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `Query` | - | `virtual bool Query(int nId, void**`<br>`ppOut)` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13()` |
| 14 | own | `GetService` | - | `virtual Unk_CcSvcIf* GetService(int`<br>`nId)` |

## Unk_CcWorld

**class** · size unknown · bases `WorldService` (source) · vftable unknown · source `src/ms2/client/ms2/cashcallmanager.cpp:29` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_CcXform

**struct** · size 0x34 (pin) · vftable unknown · source `src/ms2/client/ms2/statecashcalldata.cpp:93` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_CcRot` | `m_rotate` |  |
| - | `float` | `m_afTranslate[3]` |  |
| - | `float` | `m_fScale` |  |

## Unk_CdInput

**class** · size 0x10 (comment) · bases `ASDisplayObject` (source) · vftable unknown · source `src/ms2/client/ms2/uicameradialog.cpp:42` · status partial

flags: placeholder-name, unit-local-view, no-fields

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
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24(bool b)` |

## Unk_CdModeRef

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uicameradialog.cpp:28` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad_00` |  |
| - | `CCameraMode*` | `m_p` |  |

## Unk_CdView

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uicameradialog.cpp:33` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x118]` |  |
| +0x118 | `Unk_CdModeRef` | `m_mode` | current camera mode |

## Unk_CeConsts

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/statecoupleemotion.cpp:122` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad0[0x37e0]` |  |
| - | `Unk_CeConstSlot` | `m_maxDist` |  |

## Unk_CeConstSlot

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/statecoupleemotion.cpp:121` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad0[1]` |  |

## Unk_Cfg

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiblackmarketdialog.cpp:73` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x6078]` |  |
| - | `Unk_MesoCfg` | `m_6078` |  |
| - | `char` | `m_pad2[0x6198 - 0x6078 - 1]` |  |
| - | `Unk_AvTextCfg` | `m_6198` |  |

## Unk_ChaosAS

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uichaosdpsdialog.cpp:74` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_ChaosOpt

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uichaosdpsdialog.cpp:44` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[4]` |  |
| - | `char` | `m_bFlag` | +4 |

## Unk_ChaosSettings

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uichaosdpsdialog.cpp:49` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x18]` |  |
| +0x18 | `Unk_ChaosOpt` | `m_opt` |  |

## Unk_CharListEntry

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/ugcmanager_4.cpp:134` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_ChatPictureSink

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/groupchatmanager.cpp:137` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1(__int64`<br>`characterId, CString picture)` |

## Unk_ChatPlayer

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/groupchatmanager.cpp:46` · status partial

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
| 77 | own | `vfunc_77` | - | `virtual CStringW vfunc_77()` |

## Unk_ChatPtr

**class** · size 0x10 (comment) · vftable unknown · source `src/ms2/client/ms2/groupchatmanager.h:18` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_00` |  |
| - | `T*` | `m_p` |  |

## Unk_ChatSettings

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/groupchatmanager.cpp:143` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[6]` |  |
| - | `unsigned char` | `m_refuseInvite` |  |

## Unk_ChatUI

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/groupchatmanager.cpp:130` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad_00[10]` |  |
| +0x50 | `UIGroupMessengerBrowser*` | `m_messenger` |  |

## Unk_CigEquipSet

**struct** · size unknown · bases `Unk_PCEquipSet` (source) · vftable unknown · source `src/ms2/client/ms2/uicollectitemgroupeventdialog.cpp:95` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_CinFramework

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/cinematiccomponent.cpp:115` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_0` |  |

## Unk_CinIcon

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/client/ms2/cinematiccomponent.h:21` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CString` | `m_icon` |  |
| - | `CStringW` | `m_text` |  |

## Unk_CinIconArray

**class** · size 0x20 (pin) · vftable unknown · source `src/ms2/client/ms2/cinematiccomponent.h:33` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_CinIcon*` | `m_pData` |  |
| - | `size_t` | `m_nSize` |  |
| - | `size_t` | `m_nMaxSize` |  |
| - | `int` | `m_nGrowBy` |  |

## Unk_CinNameFilter

**class** · size unknown · bases `CReservedWordTable` (source) · vftable unknown · source `src/ms2/client/ms2/cinematiccomponent.cpp:87` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_CinNpc

**class** · size unknown · bases `PCBase` (source) · vftable unknown · source `src/ms2/client/ms2/cinematiccomponent.cpp:52` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 124 | own | `vfunc_124` | - | `virtual void vfunc_124()` |
| 125 | own | `vfunc_125` | - | `virtual void vfunc_125()` |
| 126 | own | `vfunc_126` | - | `virtual void vfunc_126()` |
| 127 | own | `vfunc_127` | - | `virtual void vfunc_127()` |
| 128 | own | `vfunc_128` | - | `virtual int vfunc_128()` |

*Other unit-local views:* `src/ms2/client/ms2/statetalk.cpp:65`

## Unk_CinNpcId

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cinematiccomponent.cpp:841` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_n` |  |

## Unk_CinQuestGlobal

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/cinematiccomponent.cpp:124` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_0` |  |
| - | `void*` | `m_8` |  |
| - | `Unk_CinQuestState` | `m_state` |  |

## Unk_CinReward

**class** · size unknown · bases `UITalkManager::CTalkRewardData` (source) · vftable unknown · source `src/ms2/client/ms2/cinematiccomponent.cpp:60` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_CInStream

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uishadowexpeditionbossbar.cpp:34` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `ReadByte` | - | `virtual unsigned char ReadByte()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `ReadInt` | - | `virtual int ReadInt()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()` |
| 8 | own | `ReadString` | - | `virtual CStringW ReadString()` |

## Unk_CinSvc

**class** · size unknown · bases `Unk_Service6100017` (source) · vftable unknown · source `src/ms2/client/ms2/cinematiccomponent.cpp:114` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_CinTalk

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/cinematiccomponent.cpp:63` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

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
| - | `void*` | `m_40` |  |
| - | `void*` | `m_48` |  |
| +0x50 | `unsigned char` | `m_flags` |  |
| - | `char` | `m_51` |  |
| - | `short` | `m_52` |  |
| - | `int` | `m_54` |  |
| - | `void*` | `m_58` |  |
| +0x60 | `Unk_CinReward` | `m_reward` |  |

*Other unit-local views:* `src/ms2/client/ms2/statetalk.cpp:58`

## Unk_CjAS

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uichangejobeffect.cpp:35` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x30]` |  |
| - | `MS2Ptr<AScript>` | `m_30` |  |

## Unk_CjPC

**class** · size unknown · bases `PC` (source) · vftable unknown · source `src/ms2/client/ms2/uichangejobeffect.cpp:29` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_ClApplyRec

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiclosetdialog.cpp:165` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_nIndex` |  |
| - | `int` | `m_nLayer` |  |

## Unk_ClBox

**class** · size unknown · bases `CMsgBoxData` (source) · vftable unknown · source `src/ms2/client/ms2/uicharacterlistdialog.cpp:183` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_ClButton

**class** · size unknown · bases `ASButton` (source) · vftable unknown · source `src/ms2/client/ms2/uiclosetdialog.cpp:154` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 24 | own | `CL_V` | `0x1422c80c0` | `#define CL_V(n) virtual void`<br>`vfunc_##n(); CL_V(16) CL_V(17)`<br>`CL_V(18) CL_V(19) CL_V(20) CL_V(`<br>`21) CL_V(22) CL_V(23) #undef CL_V`<br>`virtual void vfunc_24(bool`<br>`bRefresh)` |

*Other unit-local views:* `src/ms2/client/ms2/uicharacterlistdialog.cpp:234`

## Unk_ClCountEvent

**class** · size unknown · bases `Unk_GameEventValue408` (source) · vftable unknown · source `src/ms2/client/ms2/uicharacterlistdialog.cpp:298` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_ClEquipSlotEntry

**struct** · size 0xc (comment) · vftable unknown · source `src/ms2/client/ms2/uiclosetdialog.cpp:177` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_0` |  |
| - | `EquipSlotType` | `m_eGroup` |  |
| - | `int` | `m_8` |  |

## Unk_CliAttendOps

**class** · size unknown · bases `UIAttendGiftDialog` (source) · vftable unknown · source `src/ms2/client/ms2/gameeventcli.cpp:154` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_ClIdSet

**class** · size unknown · bases `ATL::CAtlArray<unsigned __int64>` (source) · vftable unknown · source `src/ms2/client/ms2/uicharacterlistdialog.cpp:134` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_ClientConfig

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/bosstargetcamera.cpp:121` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0000[0x1a80]` |  |
| - | `Unk_ConfigFloat` | `m_1a80` |  |
| - | `Unk_ConfigFloat` | `m_1ad8` |  |
| - | `Unk_ConfigFloat` | `m_1b30` |  |

*Other unit-local views:* `src/ms2/client/ms2/consolecameramode.cpp:68`, `src/ms2/client/ms2/fpscameramode.cpp:43`, `src/ms2/client/ms2/homecameramode.cpp:62`, `src/ms2/client/ms2/itemcustomizecontroller_3.cpp:54`, `src/ms2/client/ms2/localtargetcameramode.cpp:35`, `src/ms2/client/ms2/rpgcameramode.cpp:96`, `src/ms2/client/ms2/target2dcameramode.cpp:49`, `src/ms2/client/ms2/targetcameramode.cpp:74`, `src/ms2/client/ms2/tpscameramode.cpp:68`, `src/ms2/client/ms2/uiitemenchantdialog.cpp:189`, `src/ms2/client/ms2/util.cpp:1318`, `src/ms2/client/ms2/vibrateeffectparam.cpp:51`

## Unk_CliPkt

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/gameeventcli.cpp:1117` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad` |  |
| - | `Unk_CliPktBody` | `m_body` |  |

## Unk_CliPktBody

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/gameeventcli.cpp:1108` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `GetType` | - | `virtual unsigned char GetType()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `GetId` | - | `virtual int GetId()` |

## Unk_CliPlayer

**class** · size unknown · bases `PCBase` (source) · vftable unknown · source `src/ms2/client/ms2/gameeventcli.cpp:178` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_CliStateObj

**class** · size unknown · bases `StateBanner` (source) · vftable unknown · source `src/ms2/client/ms2/gameeventcli.cpp:177` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_ClItem

**struct** · size 0xc (pin) · vftable unknown · source `src/ms2/client/ms2/colorlistctrl.h:13` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `COLORREF` | `m_clr` |  |
| +0x04 | `int` | `m_nId` | row, column or row of the cell |
| +0x08 | `int` | `m_nSub` | column of the cell (cells only) |

## Unk_ClKeyRec

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiclosetdialog.cpp:166` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_nIndex` |  |
| - | `int` | `m_nId` |  |

## Unk_ClMovie

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uicharacterlistdialog.cpp:163` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_ClNet

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uicharacterlistdialog.cpp:253` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual int vfunc_1()` |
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
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22(int nId, const`<br>`char* szName)` |

## Unk_CloneItemRec

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/clonepc.cpp:93` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x248]` |  |
| +0x248 | `IdSet` | `m_kIdSet` |  |

*Nested types:* `IdSet`

## Unk_ClonePart

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/clonepc.cpp:109` · status partial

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
| 20 | own | `vfunc_20` | - | `virtual int vfunc_20()` |

## Unk_CloneTimer

**struct** · size 0x8 (comment) · vftable unknown · source `src/ms2/client/ms2/clonepc.h:29` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_nA` |  |
| - | `int` | `m_nB` |  |

## Unk_ClOptions

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uicharacterlistdialog.cpp:189` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad0[0x55a0]` |  |
| - | `Unk_ClSettingU16` | `m_55a0` | the level up to which a<br>character is deleted at<br>once |
| - | `Unk_ClSettingU32` | `m_55f8` | the seconds a deletion<br>waits |
| - | `char` | `m_pad2[0xe8b8 -`<br>`0x5650]` |  |
| - | `CString` | `m_url` |  |
| - | `char` | `m_pad3[0xe978 -`<br>`0xe8c0]` |  |
| - | `CString` | `m_consult` |  |
| - | `char` | `m_pad4[0xe9d8 -`<br>`0xe980]` |  |
| - | `CString` | `m_privacy` |  |
| - | `char` | `m_pad5[0xea38 -`<br>`0xe9e0]` |  |
| - | `CString` | `m_thirdParty` |  |

## Unk_ClosingActor

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uidungeonclosingphotodialog.cpp:56` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad_08[606]` |  |
| - | `int` | `m_12f8` |  |
| - | `int` | `m_12fc` |  |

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
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12(int)` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13()` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | - | `virtual efd::Point3 vfunc_18()` |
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
| 76 | own | `vfunc_76` | - | `virtual void vfunc_76(CStringW)` |
| 77 | own | `vfunc_77` | - | `virtual CStringW vfunc_77()` |

## Unk_ClosingAvatar

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/uidungeonclosingphotodialog.cpp:122` · status partial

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
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12(int)` |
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
| 24 | own | `vfunc_24` | - | `virtual Unk_ClosingActor* vfunc_24()` |
| 25 | own | `vfunc_25` | - | `virtual void vfunc_25()` |
| 26 | own | `vfunc_26` | - | `virtual void vfunc_26()` |
| 27 | own | `vfunc_27` | - | `virtual int vfunc_27(const char*, const`<br>`Scaleform::GFx::Value*, unsigned int)` |
| 28 | own | `vfunc_28` | - | `virtual void vfunc_28(void*, TPtr<`<br>`Unk_UISwfEntity_25>, void*, void*)` |

## Unk_ClosingCamera

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uidungeonclosingphotodialog.cpp:99` · status partial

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
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12(int)` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13(const`<br>`Unk_PetBoxCameraData&)` |

## Unk_ClosingClip

**class** · size unknown · bases `ASUIComponent` (source) · vftable unknown · source `src/ms2/client/ms2/uidungeonclosingphotodialog.cpp:180` · status partial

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
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24(bool)` |

## Unk_ClosingEntry

**struct** · size 0x38 (pin) · vftable unknown · source `src/ms2/client/ms2/uidungeonclosingphotodialog.h:14` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `__int64` | `m_uid` |  |
| +0x08 | `MS2Ptr<UIAvatarPC>` | `m_avatar` |  |
| +0x18 | `MS2Ptr<ASUIComponent>` | `m_clip` |  |
| +0x28 | `CStringW` | `m_text` |  |
| +0x30 | `int` | `m_rank` |  |

## Unk_ClosingPlayer

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uidungeonclosingphotodialog.cpp:168` · status partial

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
| 77 | own | `vfunc_77` | - | `virtual CStringW vfunc_77()` |

## Unk_ClosingSelf

**class** · size unknown · bases `PCBase` (source) · vftable unknown · source `src/ms2/client/ms2/uidungeonclosingphotodialog.cpp:166` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_ClosingThing

**class** · size unknown · bases `PCGemEquip` (source) · vftable unknown · source `src/ms2/client/ms2/uidungeonclosingphotodialog.cpp:46` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_ClosingWorld

**class** · size unknown · bases `WorldService` (source) · vftable unknown · source `src/ms2/client/ms2/uidungeonclosingphotodialog.cpp:174` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_ClPaths

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uicharacterlistdialog.cpp:166` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x60]` |  |
| - | `CString` | `m_s60` |  |

## Unk_ClPlayer

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uicharacterlistdialog.cpp:209` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `v0` | - | `virtual void v0()` |

## Unk_ClPopupInfo

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uicharacterlistdialog.cpp:221` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `bool` | `m_bEmpty` |  |
| - | `char m_1, m_2, m_3, m_4,`<br>`m_5, m_6,` | `m_7` | the members are opaque here<br>(no array: /GS) |
| - | `__int64 m_8, m_10, m_18,`<br>`m_20,` | `m_28` |  |

## Unk_ClRenameRec

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiclosetdialog.cpp:168` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_nIndex` |  |
| - | `CStringW` | `m_strName` |  |

## Unk_ClReqCancel

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uicharacterlistdialog.cpp:175` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_nId` |  |

## Unk_ClReqDelete

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uicharacterlistdialog.cpp:176` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_nId` |  |

## Unk_ClReqRename

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uicharacterlistdialog.cpp:177` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_nId` |  |
| - | `CStringW` | `m_strName` |  |

## Unk_ClReqSelect

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uicharacterlistdialog.cpp:174` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_nId` |  |

## Unk_ClRewardEntry

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uicharacterlistdialog.cpp:295` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x18]` |  |
| - | `Unk_ClRewardRef` | `m_ref` |  |

## Unk_ClRewardRef

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uicharacterlistdialog.cpp:294` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual int vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual int vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual int vfunc_2()` |

## Unk_ClSaveRec

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiclosetdialog.cpp:167` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_nIndex` |  |
| - | `int` | `m_nLayer` |  |

## Unk_ClSettingU16

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uicharacterlistdialog.cpp:186` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_p[0x58]` |  |

## Unk_ClSettingU32

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uicharacterlistdialog.cpp:187` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_p[0x58]` |  |

## Unk_ClTabIndexRec

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiclosetdialog.cpp:164` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_nIndex` |  |

## Unk_ClubBuffData

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/clubcli.cpp:107` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_ClubConstInt

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiclubdialog.cpp:83` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_n` |  |

## Unk_ClubConsts

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/clubcli.cpp:124` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0[0x9e10]` |  |
| +0x9e10 | `Unk_ClubLimit` | `m_nameMin` |  |
| - | `char` | `m_pad_9e18[0x9e68 - 0x9e18]` |  |
| +0x9e68 | `Unk_ClubLimit` | `m_nameMax` |  |

*Other unit-local views:* `src/ms2/client/ms2/uiclubdialog.cpp:84`

## Unk_ClubLimit

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/clubcli.cpp:120` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad` |  |

## Unk_ClubManager

**class** · size unknown · bases `CClubClientManager` (source) · vftable unknown · source `src/ms2/client/ms2/uiclubdialog.cpp:67` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_ClubState

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiclubdialog.cpp:79` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad_00` |  |
| - | `CContentShutdown` | `m_flags` |  |

## Unk_ClUgc

**class** · size unknown · bases `CUgcManager` (source) · vftable unknown · source `src/ms2/client/ms2/uicharacterlistdialog.cpp:119` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_ClUserInfo

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uicharacterlistdialog.cpp:135` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x20]` |  |
| - | `CStringW` | `m_str20` |  |
| - | `__int64` | `m_n28` |  |
| - | `char` | `m_pad2[8]` |  |
| - | `Unk_ClIdSet` | `m_ids` |  |

## Unk_CmBounce

**class** · size 0x78 (pin) · vftable unknown · source `src/ms2/client/ms2/cubemotionmanager.h:43` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `float` | `m_fFrom` |  |
| +0x04 | `float` | `m_fTo` |  |
| +0x08 | `Timer` | `m_timer` |  |
| +0x40 | `Timer` | `m_timerDown` |  |

## Unk_CmFade

**class** · size 0x68 (pin) · vftable unknown · source `src/ms2/client/ms2/cubemotionmanager.h:55` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `float` | `m_fFrom` |  |
| +0x04 | `float` | `m_fTo` |  |
| +0x08 | `bool` | `m_bHide` |  |
| +0x10 | `Timer` | `m_timer` |  |
| +0x48 | `egf::EntityID` | `m_id` |  |
| +0x50 | `Unk_CmMaterialList` | `m_materials` |  |

## Unk_CMISActorEntry

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:5501` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_CMISEntityRef` | `m_key` |  |
| - | `void*` | `m_pActor` |  |

## Unk_CMISArr16

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_tail14.cpp:452` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_CMISHandle16*` | `m_pData` |  |
| - | `u64` | `m_nSize` |  |
| - | `u64` | `m_nMaxSize` |  |
| - | `int` | `m_nGrowBy` |  |

## Unk_CMISAutoCube

**struct** · size 0x50 (pin) · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:5334` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_hdr[0x18]` | CPtred header |
| +0x18 | `int` | `m_nItemId` |  |
| +0x1c | `Unk_Int3` | `m_offset` |  |
| +0x28 | `float` | `m_fRotation` |  |
| +0x2c | `int` | `m_nWallDir` |  |
| - | `char` | `m_pad30[0x20]` |  |

## Unk_CMISBucket

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:3044` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_head` |  |
| - | `unsigned __int64` | `m_count` |  |

## Unk_CMISBucketIter

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:3045` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_p` |  |

## Unk_CMISBucketPair

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:3103` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_key` |  |
| - | `int` | `m_pad` |  |
| - | `Unk_CMISCubeList` | `m_value` |  |

## Unk_CMISByDistance

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:3332` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_CMISPawn*` | `m_pPawn` |  |

*Other unit-local views:* `src/ms2/client/ms2/cubemapinformationservice_tail10.cpp:162`, `src/ms2/client/ms2/cubemapinformationservice_tail11.cpp:38`, `src/ms2/client/ms2/cubemapinformationservice_tail2.cpp:96`, `src/ms2/client/ms2/cubemapinformationservice_tail7.cpp:111`, `src/ms2/client/ms2/cubemapinformationservice_tail8.cpp:22`, `src/ms2/client/ms2/cubemapinformationservice_tail9.cpp:31`, `src/ms2/unnamed/unit_141121cf0_cubemapinformationserviceconstructorcomdats.cpp:247`

## Unk_CMISCell

**struct** · size 0x38 (pin) · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_tail.h:94` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `efd::utf8string` | `m_name` |  |
| - | `int m_a, m_b, m_c, m_d, m_e,` | `m_f` |  |

*Other unit-local views:* `src/ms2/client/ms2/cubemapinformationservice_3.cpp:71`, `src/ms2/unnamed/unit_141126bd0_containeriteratorcomparisons.cpp:28`

## Unk_CMISCell56

**struct** · size 0x38 (pin) · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:1714` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_aName[32]` | +0 efd::utf8string (copied by 0x1409a0f10) |
| +0x20 | `Vector3` | `m_pos` |  |
| +0x2c | `Vector3` | `m_rot` |  |

*Other unit-local views:* `src/ms2/unnamed/unit_141121cf0_cubemapinformationserviceconstructorcomdats.cpp:228`

## Unk_CMISColEntry

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:5227` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_key` |  |
| - | `int` | `m_pad` |  |
| - | `MS2Ptr<Cube>` | `m_value` |  |

## Unk_CMISConsts

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:2525` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x128]` |  |
| - | `CString` | `m_strCubeFlash0` |  |
| - | `CString` | `m_strCubeFlash1` |  |
| - | `CString` | `m_strCubeFlash2` |  |
| - | `CString` | `m_strCubeFlash3` |  |
| - | `CString` | `m_strCubeFlash4` |  |
| - | `char` | `m_pad_150[0x2a0 - 0x150]` |  |
| - | `CString` | `m_strRemoveEffect` |  |
| - | `CString` | `m_strHouseEffect` |  |
| - | `char` | `m_pad_2b0[0x300 - 0x2b0]` |  |
| - | `CString` | `m_strSaleEffect` |  |
| - | `CString` | `m_strCubeEffect` |  |

## Unk_CMISCountIter

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:2836` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_p` |  |

## Unk_CMISCountMap

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:2835` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_head` |  |
| - | `unsigned __int64` | `m_count` |  |

## Unk_CMISCubeById

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:407` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_CMISEntityRef` | `key` |  |
| - | `MS2Ptr<Cube>` | `second` |  |

## Unk_CMISCubeByKey

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:352` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `first` |  |
| - | `MS2Ptr<Cube>` | `second` |  |

## Unk_CMISCubeList

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:2834` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_a` |  |
| - | `void*` | `m_b` |  |

## Unk_CMISCubeNode

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:3676` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_key` |  |
| - | `int` | `m_pad` |  |
| - | `Unk_CMISCubeTimer` | `m_val` |  |

## Unk_CMISCubeOwner

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:359` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x18]` |  |
| - | `__int64` | `m_nId` |  |

## Unk_CMISCubePtrSet

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:4274` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_a` |  |
| - | `void*` | `m_b` |  |
| - | `void*` | `m_c` |  |

## Unk_CMISCubeTimer

**struct** · size 0x48 (pin) · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_tail.h:102` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Timer` | `m_timer` |  |
| - | `bool m_bFlagA,` | `m_bFlagB` |  |
| - | `egf::EntityID` | `m_id` |  |

*Other unit-local views:* `src/ms2/client/ms2/cubemapinformationservice_3.cpp:87`, `src/ms2/unnamed/unit_141126bd0_containeriteratorcomparisons.cpp:29`

## Unk_CMISDesignInfo

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:2010` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64 m_q0, m_q1,` | `m_q2` |  |
| - | `int` | `m_id` |  |
| - | `int` | `m_pad` |  |
| - | `CStringA` | `m_name` |  |
| - | `__int64` | `m_value` |  |

## Unk_CMISDesignPtr

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:2011` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_a` |  |
| - | `Unk_CMISDesignInfo*` | `m_p` |  |

## Unk_CMISDoll

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:3264` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | `0x1409f2fe0` | `virtual void vfunc_0()` |
| 1 | own | `IncRefCount` | `0x1409f2fe0` | `virtual void IncRefCount()`<br>`const` |
| 2 | own | `DecRefCount` | `0x1409f2fe0` | `virtual void DecRefCount()`<br>`const` |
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
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19(Vector3`<br>`ptPos)` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20()` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21(Vector3`<br>`ptRot)` |

## Unk_CMISEffReq

**struct** · size 0x78 (pin) · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:2512` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CString` | `m_strName` | +0 |
| - | `int` | `m_nOwnerId` | +8 |
| - | `int` | `m_pad_0c` |  |
| +0x10 | `void*` | `m_pSlot10` | (the attach node) |
| - | `char` | `m_pad_18[0x1a]` |  |
| +0x32 | `bool` | `m_bFlag32` |  |
| - | `char` | `m_pad_33[0x45]` |  |

## Unk_CMISElem52

**struct** · size 0x34 (pin) · bases `efd::MemObject` (source) · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_tail.h:126` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_v[13]` |  |

## Unk_CMISEntId

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:1560` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_id` |  |

## Unk_CMISEntityRef

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.h:77` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_p` |  |

## Unk_CMISEntSet

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:1778` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64 m_a, m_b, m_c, m_d,` | `m_e` |  |

## Unk_CMISEntSetIter

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:4943` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_p` |  |

## Unk_CMISFlags3

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.h:68` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `bool a, b,` | `c` |  |

*Other unit-local views:* `src/ms2/client/ms2/uihomeinsideoptiondialog.cpp:68`, `src/ms2/client/ms2/uihomemenudialog.cpp:71`

## Unk_CMISGameObj

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:5232` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `IncRefCount` | - | `virtual void IncRefCount() const` |
| 2 | own | `DecRefCount` | - | `virtual void DecRefCount() const` |

## Unk_CMISHandle16

**struct** · size 0x10 (comment) · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_tail14.cpp:451` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_b[16]` |  |

## Unk_CMISHandle388

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:1576` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_a` |  |
| - | `void*` | `m_p` |  |
| - | `void*` | `m_c` |  |

## Unk_CMISHandle3a8

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:1577` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_a` |  |
| - | `void*` | `m_p` |  |
| - | `void*` | `m_c` |  |

## Unk_CMISHouseInfo

**struct** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:374` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nGroup` |  |
| +0x1c | `Vector3` | `m_pt` |  |
| +0x28 | `CStringW` | `m_strOwner` |  |
| +0x30 | `bool` | `m_bNoSalable` |  |
| +0x34 | `int` | `m_nValue` |  |

## Unk_CMISHouseMark

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:384` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |

## Unk_CMISHouseNode

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:383` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `first` |  |
| - | `Unk_CMISHousePtr` | `second` |  |

## Unk_CMISHousePtr

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:382` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_0` |  |
| - | `void*` | `m_p` |  |

## Unk_CMISHouseRec

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:1846` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64 m_q0, m_q1,` | `m_q2` |  |
| - | `int m_state,` | `m_pad` |  |
| - | `__int64` | `m_value` |  |

## Unk_CMISHouseRef

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:1848` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_0` |  |
| - | `void*` | `m_p` | object at +8 (ctor 0x14111ea00) |

## Unk_CMISIdPtr

**struct** · size 0x18 (comment) · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_tail11.cpp:55` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_id` |  |
| - | `MS2Ptr<Cube>` | `m_p` |  |

*Other unit-local views:* `src/ms2/unnamed/unit_14111acc0_cubemapinformationserviceentitycubemapcomdats.cpp:30`, `src/ms2/unnamed/unit_141121cf0_cubemapinformationserviceconstructorcomdats.cpp:238`

## Unk_CMISInsRes

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:307` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_it` |  |
| - | `bool` | `m_ok` |  |

## Unk_CMISIntIntTable

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_tail15.cpp:356` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_CMISMapIntInt` | `m_table` |  |

## Unk_CMISIntList

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:360` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pHead` |  |
| - | `unsigned __int64` | `m_nSize` |  |

## Unk_CMISIntPair

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:306` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int m_key,` | `m_val` |  |

## Unk_CMISIntVec

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:4112` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pFirst` |  |
| - | `void*` | `m_pLast` |  |
| - | `void*` | `m_pEnd` |  |

## Unk_CMISInvEntry

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:1925` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64 m_q0, m_q1,` | `m_q2` |  |
| - | `unsigned` | `m_count` |  |
| - | `unsigned` | `m_need` |  |

## Unk_CMISInvKey

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:1926` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_item` |  |
| - | `unsigned` | `m_need` |  |

## Unk_CMISInvPtr

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:1927` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_a` |  |
| - | `Unk_CMISInvEntry*` | `m_p` |  |

## Unk_CMISItemData

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:2206` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `pad[0x1c4]` |  |
| - | `int` | `field1c4` |  |

## Unk_CMISItemRef

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:2207` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_unknown` |  |
| - | `void*` | `m_pObject` |  |

## Unk_CMISIter

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:248` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `node` |  |

*Other unit-local views:* `src/ms2/client/ms2/cubemapinformationservice_3.cpp:1573`

## Unk_CMISKeySet

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:1749` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_a` |  |
| - | `void*` | `m_b` |  |
| - | `void*` | `m_c` |  |

*Other unit-local views:* `src/ms2/unnamed/unit_141121cf0_cubemapinformationserviceconstructorcomdats.cpp:286`

## Unk_CMISLimitF

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:2878` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float` | `m_f` |  |

## Unk_CMISLimits

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:2877` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `pad[8]` |  |

## Unk_CMISListEnd

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:369` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_p` |  |

## Unk_CMISListIter

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:367` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_p` |  |

## Unk_CMISMagicCube

**class** · size unknown · bases `CFunctionCubeService` (source) · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:1562` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_CMISMarkEntry

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:5019` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_key` |  |
| - | `int` | `m_pad` |  |
| - | `Unk_CMISMarkRec` | `m_rec` |  |

## Unk_CMISMarkList

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:5487` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_b[0x18]` |  |

## Unk_CMISMarkRec

**struct** · size 0x50 (pin) · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_tail.h:85` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Timer` | `m_timer` |  |
| - | `efd::vector<egf::`<br>`EntityPtr>` | `m_marks` | the dtor (0x141125e70) calls<br>~efd::vector<SmartPointer<Entity>><br>0x141125d00 |

*Other unit-local views:* `src/ms2/unnamed/unit_141126bd0_containeriteratorcomparisons.cpp:27`

## Unk_CMISNearIter

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:3853` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_p` |  |

## Unk_CMISNearMap

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:5017` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_head` |  |
| - | `size_t` | `m_nCount` |  |

## Unk_CMISObj498

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:3375` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual int vfunc_2(void* pCtx, void*`<br>`pRec, int nCell, __int64 nOwner, void*`<br>`pItem)` |

## Unk_CMISObjHandle

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:2583` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_a` |  |
| - | `void*` | `m_b` |  |

## Unk_CMISObjInfo

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:3524` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0xe4]` |  |
| - | `int` | `m_nShown` |  |

## Unk_CMISObjRec

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:2584` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `pad[0x40]` |  |
| - | `int` | `nKind` |  |

## Unk_CMISObjRec30

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:3374` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x30]` |  |
| - | `int` | `m_n30` |  |
| - | `char` | `m_pad34[0xc]` |  |
| - | `void*` | `m_pKind` |  |

## Unk_CMISOuterPair

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:3102` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_key` |  |
| - | `int` | `m_pad` |  |
| - | `Unk_CMISBucket` | `m_value` |  |

## Unk_CMISPair

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:401` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int m_a,` | `m_b` |  |

## Unk_CMISPairRes

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:1565` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int m_a,` | `m_b` |  |

## Unk_CMISParty

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:219` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x20]` |  |
| - | `int` | `m_map` |  |
| - | `int` | `m_key` |  |

## Unk_CMISPartyPtr

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:218` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_p` |  |

## Unk_CMISPawn

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:3140` · status partial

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
| 19 | own | `vfunc_19` | - | `virtual Vector3 vfunc_19()` |
| 20 | own | `vfunc_20` | - | `virtual Vector3 vfunc_20()` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22()` |
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23()` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24()` |

## Unk_CMISPcObj

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:4842` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vf0` | - | `virtual void vf0() = 0` |
| 1 | own | `vf1` | - | `virtual void vf1() = 0` |
| 2 | own | `vf2` | - | `virtual void vf2() = 0` |
| 3 | own | `vf3` | - | `virtual void vf3() = 0` |
| 4 | own | `vf4` | - | `virtual void vf4() = 0` |
| 5 | own | `vf5` | - | `virtual void vf5() = 0` |
| 6 | own | `vf6` | - | `virtual void vf6() = 0` |
| 7 | own | `vf7` | - | `virtual void vf7() = 0` |
| 8 | own | `vf8` | - | `virtual void vf8() = 0` |
| 9 | own | `vf9` | - | `virtual void vf9() = 0` |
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
| 23 | own | `SetState` | - | `virtual void SetState(int n) = 0` |

## Unk_CMISPhysScene

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:328` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vf0` | - | `virtual void vf0() = 0` |
| 1 | own | `vf1` | - | `virtual void vf1() = 0` |
| 2 | own | `vf2` | - | `virtual void vf2() = 0` |
| 3 | own | `vf3` | - | `virtual void vf3() = 0` |
| 4 | own | `vf4` | - | `virtual void vf4() = 0` |
| 5 | own | `vf5` | - | `virtual void vf5() = 0` |
| 6 | own | `vf6` | - | `virtual void vf6() = 0` |
| 7 | own | `vf7` | - | `virtual void vf7() = 0` |
| 8 | own | `RemoveActor` | - | `virtual void RemoveActor(void*`<br>`pActor) = 0` |

## Unk_CMISPieceInfo

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:2819` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `pad[0x18]` |  |
| - | `unsigned` | `nMax` |  |
| - | `CString` | `strModelEffect` |  |
| - | `CString` | `strFullEffect` |  |
| - | `CString` | `strSetName` |  |
| - | `CString` | `strAttachNode` |  |

## Unk_CMISPieceIter

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:2822` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_p` |  |

## Unk_CMISPieceMap

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:2821` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_head` |  |
| - | `unsigned __int64` | `m_count` |  |

## Unk_CMISPiecePair

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:2823` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_key` |  |
| - | `int` | `m_pad` |  |
| - | `Unk_CMISPieceRef` | `m_value` |  |

## Unk_CMISPieceRef

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:2820` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_a` |  |
| - | `void*` | `m_b` |  |

## Unk_CMISPolyNode

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:398` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `first` |  |
| - | `Unk_CMISHousePtr` | `second` |  |

## Unk_CMISPolyObj

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:397` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |

## Unk_CMISPt2

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:294` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float x,` | `y` |  |

## Unk_CMISPt3

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:322` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float x, y,` | `z` |  |

## Unk_CMISQueue

**struct** · size unknown · bases `efd::MemObject`, `Unk_CMISMapUIntInt` (source) · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_tail14.cpp:1003` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `efd::AtomicRefCount` | `m_mem` |  |

*Other unit-local views:* `src/ms2/client/ms2/cubemapinformationservice_tail6.cpp:54`

## Unk_CMISRayHit

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:323` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64 m_q0, m_q1, m_q2, m_q3, m_q4,` | `m_q5` |  |
| - | `egf::Entity*` | `m_pEntity` |  |
| - | `__int64 m_q7, m_q8, m_q9, m_q10, m_q11,` | `m_q12` |  |

## Unk_CMISRec

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:2773` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `pad[0x3c]` |  |
| - | `Unk_CMISInvKey` | `key` |  |
| - | `int` | `nSetId` |  |

## Unk_CMISRecRef

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:2774` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_a` |  |
| - | `void*` | `m_b` |  |

## Unk_CMISRefElem

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:301` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int m_key,` | `m_pad` |  |
| - | `Unk_CMISEntityRef` | `m_ref` |  |

## Unk_CMISRules

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:2879` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `pad[0xf80]` |  |
| - | `Unk_CMISLimitF` | `m_fAtF80` |  |
| - | `char` | `padF84[0xfd8 - 0xf84]` |  |
| - | `Unk_CMISLimitF` | `m_fNear` |  |
| - | `char` | `pad2[0x1138 - 0xfdc]` |  |
| - | `Unk_CMISLimits` | `m_limits1138` |  |
| - | `Unk_CMISLimits` | `m_limits1190` |  |
| - | `Unk_CMISLimits` | `m_limits1348` |  |
| - | `Unk_CMISLimits` | `m_limits5078` |  |
| - | `Unk_CMISLimits` | `m_limits` |  |

## Unk_CMISSetEffNode

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:5506` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_key` |  |
| - | `int` | `m_pad` |  |
| - | `MS2Ptr<SetItemEffectInfo>` | `m_second` |  |

## Unk_CMISSetInfo

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:2824` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `pad[0x20]` |  |
| - | `Unk_CMISPieceMap` | `m_pieces` |  |
| - | `unsigned` | `m_nNeed` |  |

## Unk_CMISSetRef

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:2825` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_a` |  |
| - | `void*` | `m_b` |  |

## Unk_CMISSink

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_tail10.cpp:212` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `FUN_Notify` | - | `virtual void FUN_Notify(unsigned int`<br>`nClassId, int nValue) = 0` |

## Unk_CMISSystem

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:4853` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vf0` | - | `virtual void vf0() = 0` |
| 1 | own | `vf1` | - | `virtual void vf1() = 0` |
| 2 | own | `vf2` | - | `virtual void vf2() = 0` |
| 3 | own | `vf3` | - | `virtual void vf3() = 0` |
| 4 | own | `vf4` | - | `virtual void vf4() = 0` |
| 5 | own | `vf5` | - | `virtual void vf5() = 0` |
| 6 | own | `vf6` | - | `virtual void vf6() = 0` |
| 7 | own | `vf7` | - | `virtual void vf7() = 0` |
| 8 | own | `vf8` | - | `virtual void vf8() = 0` |
| 9 | own | `vf9` | - | `virtual void vf9() = 0` |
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
| 33 | own | `Flush` | - | `virtual void Flush() = 0` |

## Unk_CMISTree

**struct** · size 0x10 (comment) · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.h:59` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `head` |  |
| - | `unsigned __int64` | `count` |  |

*Other unit-local views:* `src/ms2/unnamed/unit_141121cf0_cubemapinformationserviceconstructorcomdats.cpp:105`, `src/ms2/unnamed/unit_141121cf0_cubemapinformationserviceconstructorcomdats.cpp:107`, `src/ms2/unnamed/unit_141121cf0_cubemapinformationserviceconstructorcomdats.cpp:109`, `src/ms2/unnamed/unit_141121cf0_cubemapinformationserviceconstructorcomdats.cpp:111`, `src/ms2/unnamed/unit_141121cf0_cubemapinformationserviceconstructorcomdats.cpp:113`, `src/ms2/unnamed/unit_141121cf0_cubemapinformationserviceconstructorcomdats.cpp:115`, `src/ms2/unnamed/unit_141121cf0_cubemapinformationserviceconstructorcomdats.cpp:117`, `src/ms2/unnamed/unit_141121cf0_cubemapinformationserviceconstructorcomdats.cpp:119`, `src/ms2/unnamed/unit_141121cf0_cubemapinformationserviceconstructorcomdats.cpp:121`, `src/ms2/unnamed/unit_141121cf0_cubemapinformationserviceconstructorcomdats.cpp:123`, `src/ms2/unnamed/unit_141121cf0_cubemapinformationserviceconstructorcomdats.cpp:125`, `src/ms2/unnamed/unit_141121cf0_cubemapinformationserviceconstructorcomdats.cpp:127`

## Unk_CMISUidRecord

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_tail.h:68` · status partial

flags: placeholder-name, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~Unk_CMISUidRecord` | - | `virtual ~Unk_CMISUidRecord(`<br>`)` |

*Other unit-local views:* `src/ms2/client/ms2/cubemapinformationservice_3.cpp:278`

## Unk_CMISVDel0

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_tail14.cpp:802` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~Unk_CMISVDel0` | - | `virtual ~Unk_CMISVDel0()` |

## Unk_CMISVDel8

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_tail14.cpp:803` · status partial

flags: placeholder-name, unit-local-view, size-unknown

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
| 8 | own | `~Unk_CMISVDel8` | - | `virtual ~Unk_CMISVDel8()` |

## Unk_CMISWorld

**class** · size unknown · bases `WorldService` (source) · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:232` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_CMISWorldMgr

**class** · size unknown · bases `EntityWorldManager` (source) · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:2585` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_CMISXformVec

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:5629` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_a` |  |
| - | `void*` | `m_b` |  |
| - | `void*` | `m_c` |  |

*Other unit-local views:* `src/ms2/unnamed/unit_141121cf0_cubemapinformationserviceconstructorcomdats.cpp:287`

## Unk_CMISXmlNode

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:5319` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_raw[0x90]` |  |

## Unk_CmRotate

**class** · size 0x40 (pin) · vftable unknown · source `src/ms2/client/ms2/cubemotionmanager.h:31` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `float` | `m_fFrom` |  |
| +0x04 | `float` | `m_fTo` |  |
| +0x08 | `Timer` | `m_timer` |  |

## Unk_CmScale

**class** · size 0x40 (pin) · vftable unknown · source `src/ms2/client/ms2/cubemotionmanager.h:19` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `float` | `m_fFrom` |  |
| +0x04 | `float` | `m_fTo` |  |
| +0x08 | `Timer` | `m_timer` |  |

## Unk_Colc

**struct** · size unknown · bases `NiColor` (source) · vftable unknown · source `src/ms2/client/ms2/chaoslighttransitiondata.cpp:75` · status partial

flags: placeholder-name, unit-local-view, size-unknown

*Other unit-local views:* `src/ms2/client/ms2/ms2outlinepreprocessor.cpp:22`, `src/ms2/client/ms2/ms2overdrawprocessor.cpp:12`, `src/ms2/client/ms2/util.cpp:121`, `src/ms2/unnamed/unit_141448b90.cpp:23`, `src/ms2/unnamed/unit_14160fb10.cpp:99`

## Unk_ColCfg

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/skillcollisionmanager.cpp:44` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x1a0]` |  |
| - | `int` | `m_n1a0` |  |

## Unk_ColInfo

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/skillcollisionmanager.cpp:31` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nShape` |  |
| - | `int` | `m_pad_04[3]` |  |
| +0x10 | `float` | `m_f10` |  |
| +0x14 | `float` | `m_f14` |  |
| +0x18 | `float` | `m_f18` |  |
| +0x1c | `float` | `m_f1c` |  |
| +0x20 | `Vector3` | `m_ptOffset` |  |

## Unk_Color3

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uirimlightdialog.cpp:22` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float r, g,` | `b` |  |

*Other unit-local views:* `src/ms2/unnamed/unit_14107ac30_tcreatecharinfo.cpp:70`

## Unk_ColorItem

**struct** · size 0x18 (pin) · vftable unknown · source `src/ms2/client/ms2/toolcolorlistbox.h:11` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `COLORREF` | `m_clrBack` | (17000000 = the system window colour) |
| +0x04 | `COLORREF` | `m_clrText` | (17000000 = the system window text colour) |
| +0x08 | `UINT` | `m_nFormat8` | extra DrawText flags |
| +0x0c | `UINT` | `m_nFormatC` | DrawText flags |
| +0x10 | `int` | `m_bNoBlend` | 0: blend the row over the background |
| +0x14 | `int` | `m_n14` |  |

## Unk_CommandActor

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/usercommandcli.cpp:298` · status partial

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
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19(Vector3)` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20()` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22()` |
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23(int)` |

## Unk_CommandItemData

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/usercommandcli.cpp:324` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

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
| - | `void*` | `m_40` |  |
| - | `void*` | `m_48` |  |
| - | `void*` | `m_50` |  |
| - | `void*` | `m_58` |  |
| - | `void*` | `m_60` |  |
| - | `void*` | `m_68` |  |
| - | `void*` | `m_70` |  |
| - | `void*` | `m_78` |  |
| - | `void*` | `m_80` |  |
| - | `void*` | `m_88` |  |
| - | `void*` | `m_90` |  |
| - | `void*` | `m_98` |  |
| - | `void*` | `m_a0` |  |
| - | `void*` | `m_a8` |  |
| - | `void*` | `m_b0` |  |
| - | `void*` | `m_b8` |  |
| - | `void*` | `m_c0` |  |
| - | `void*` | `m_c8` |  |
| - | `void*` | `m_d0` |  |
| - | `void*` | `m_d8` |  |
| - | `void*` | `m_e0` |  |
| - | `void*` | `m_e8` |  |
| - | `void*` | `m_f0` |  |
| - | `void*` | `m_f8` |  |
| - | `void*` | `m_100` |  |
| - | `void*` | `m_108` |  |
| - | `void*` | `m_110` |  |
| - | `void*` | `m_118` |  |
| - | `void*` | `m_120` |  |
| - | `void*` | `m_128` |  |
| - | `void*` | `m_130` |  |
| - | `void*` | `m_138` |  |
| - | `void*` | `m_140` |  |
| - | `void*` | `m_148` |  |
| - | `void*` | `m_150` |  |
| - | `void*` | `m_158` |  |
| - | `void*` | `m_160` |  |
| - | `void*` | `m_168` |  |
| - | `void*` | `m_170` |  |
| - | `void*` | `m_178` |  |
| - | `void*` | `m_180` |  |
| - | `void*` | `m_188` |  |
| +0x190 | `int` | `transferType` |  |

## Unk_CommandToggle

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/usercommandcli.cpp:188` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_00` |  |
| - | `bool` | `enabled` |  |

## Unk_CommandUIRef

**class** · size 0x10 (pin) · vftable unknown · source `src/ms2/client/ms2/usercommandcli.cpp:283` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `unknown` |  |
| - | `UIObject*` | `object` |  |

## Unk_CommunityStateA

**struct** · size 0x3 (pin) · vftable unknown · source `src/ms2/client/ms2/gameoptioncommunity.h:7` · status full

flags: placeholder-name

## Unk_CommunityStateB

**struct** · size 0xc (pin) · vftable unknown · source `src/ms2/client/ms2/gameoptioncommunity.h:22` · status full

flags: placeholder-name

## Unk_ComObj

**class** · size unknown · bases `IUnknown` (source) · vftable unknown · source `src/ms2/client/ms2/windowservice.cpp:101` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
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

## Unk_ComposeItemView

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/tabcontentspetcompose.cpp:113` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_pad_18[0x298]` |  |
| +0x2b0 | `Unk_CommandArgs` | `m_args` |  |

## Unk_ConfigFloat

**struct** · size 0x58 (pin) · vftable unknown · source `src/ms2/client/ms2/bosstargetcamera.cpp:116` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x58]` |  |

*Other unit-local views:* `src/ms2/client/ms2/consolecameramode.cpp:63`, `src/ms2/client/ms2/fpscameramode.cpp:38`, `src/ms2/client/ms2/homecameramode.cpp:57`, `src/ms2/client/ms2/localtargetcameramode.cpp:30`, `src/ms2/client/ms2/rpgcameramode.cpp:91`, `src/ms2/client/ms2/target2dcameramode.cpp:44`, `src/ms2/client/ms2/targetcameramode.cpp:69`, `src/ms2/client/ms2/tpscameramode.cpp:63`, `src/ms2/unnamed/unit_1416c4de0.cpp:37`

## Unk_ConfigPaths

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uimeratmarketdialog.cpp:287` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0xb8]` |  |
| +0xb8 | `CStringA` | `m_strUgcIcon` | the icon of a UGC item whose<br>image is still loading |
| - | `char` | `m_pad_c0[0xc8 - 0xc0]` |  |
| +0xc8 | `CStringA` | `m_strDefaultImage` |  |
| - | `char` | `m_pad_d0[0x5a8 - 0xd0]` |  |
| +0x5a8 | `CString` | `m_strSampleScore` | the sample score of the<br>instrument preview |

*Other unit-local views:* `src/ms2/client/ms2/uiblueprintmarketdialog.cpp:132`

## Unk_ConfigPoint

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/getexp.cpp:130` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `bool` | `m_bInit` |  |
| - | `char m_flag9, m_flagA,` | `m_flagB` |  |
| - | `unsigned` | `m_unkC` |  |
| - | `char` | `m_pad_10[0x40]` |  |
| +0x50 | `Vector3` | `m_value` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |

## Unk_CostumeRow

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/costumemanager.h:22` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_18[8]` |  |
| +0x20 | `IdMap` | `m_mapPart1` |  |
| +0x68 | `IdMap` | `m_mapPart2` |  |

## Unk_CostumeTable

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/costumemanager.h:33` · status stub

flags: placeholder-name, size-unknown, no-fields

## Unk_CoupleEvent

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/client/ms2/uimicrogamecoupledance.cpp:868` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_00` |  |
| - | `void*` | `m_data` |  |

## Unk_CoupleEventData

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uimicrogamecoupledance.cpp:866` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual bool vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual int vfunc_3()` |

## Unk_CoupleInput

**class** · size unknown · bases `ASTextInput` (source) · vftable unknown · source `src/ms2/client/ms2/uicoupleactiondialog.cpp:153` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/uidynamicactiondialog.cpp:76`

## Unk_CoupleInputState

**class** · size unknown · bases `CInputKeyHandler` (source) · vftable unknown · source `src/ms2/client/ms2/uicoupleactiondialog.cpp:162` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_CRAS

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uicardreversegamedialog.cpp:42` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_CreateParams

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/loadingdialog.cpp:91` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `pad[6]` | not a char buffer: the exe has no /GS<br>cookie here |
| - | `CLoadingDialog*` | `pThis` |  |

## Unk_CRRawItem

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uicardreversegamedialog.cpp:68` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_data[0x10]` |  |

## Unk_CscEffects

**class** · size unknown · bases `CEffectService` (source) · vftable unknown · source `src/ms2/client/ms2/uicutscenecinematic.cpp:81` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_CscRemoveNotice

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uicutscenecinematic.cpp:63` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_00` |  |
| - | `void*` | `m_08` |  |
| - | `void*` | `m_10` |  |
| - | `int` | `m_nObjectId` |  |

## Unk_CscTextKeys

**class** · size unknown · bases `CServerStringGroup` (source) · vftable unknown · source `src/ms2/client/ms2/uicutscenecinematic.cpp:96` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_CsLoader

**class** · size unknown · bases `CFileSystem` (source) · vftable unknown · source `src/ms2/client/ms2/uicharactercreateselectdialog.cpp:55` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_CsoState

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubespawnobject.cpp:89` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x40]` |  |

## Unk_CtbMat33

**struct** · size 0x24 (pin) · vftable unknown · source `src/ms2/client/ms2/cameratargetboundingbox.h:32` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float m00, m01,` | `m02` | rows |
| - | `float m10, m11,` | `m12` |  |
| - | `float m20, m21,` | `m22` |  |

## Unk_CtbMat34

**struct** · size 0x30 (pin) · vftable unknown · source `src/ms2/client/ms2/cameratargetboundingbox.h:42` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_CtbMat33` | `m_rot` |  |
| - | `Unk_CtbVec3` | `m_pos` |  |

## Unk_CtButton

**class** · size unknown · bases `ASMovieClip` (source) · vftable unknown · source `src/ms2/client/ms2/uicameraeditdialog.cpp:586` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_CtbVec3

**struct** · size 0xc (pin) · vftable unknown · source `src/ms2/client/ms2/cameratargetboundingbox.h:25` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float x, y,` | `z` |  |

## Unk_CtiColor

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/client/ms2/customizedtexinfo.cpp:28` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float r, g, b,` | `a` |  |

## Unk_CtiPixel

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/customizedtexinfo.cpp:41` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char r, g, b,` | `a` |  |

## Unk_CtiTexture

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/customizedtexinfo.cpp:43` · status partial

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
| 18 | own | `vfunc_18` | - | `virtual unsigned vfunc_18()` |
| 19 | own | `vfunc_19` | - | `virtual unsigned vfunc_19()` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20()` |

## Unk_CtlKeys

**class** · size unknown · bases `CInputKeyHandler` (source) · vftable unknown · source `src/ms2/client/ms2/uinpccontroldialog.cpp:78` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_CtlNpc

**class** · size unknown · bases `CNpc` (source) · vftable unknown · source `src/ms2/client/ms2/uinpccontroldialog.cpp:88` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_CtlSkill

**struct** · size 0x8 (pin) · vftable unknown · source `src/ms2/client/ms2/uinpccontroldialog.h:22` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned` | `nId` |  |
| - | `unsigned` | `nLevel` |  |

## Unk_CubeCtl

**class** · size unknown · bases `ASMovieClip` (source) · vftable unknown · source `src/ms2/client/ms2/uiugccubepalettedialog.cpp:218` · status partial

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

## Unk_CubeDisplayLookup

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubecraft_3.cpp:438` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `efd::map<int, int>` | `m_map` |  |

## Unk_CubeFocus

**struct** · size 0xc (pin) · vftable unknown · source `src/ms2/client/ms2/uiugccubepalettedialog.h:90` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `bool` | `m_bActive` |  |
| - | `int` | `m_nIndex` |  |
| - | `int` | `m_nCubeId` |  |

## Unk_CubeGridSvc

**class** · size unknown · bases `CubeMapInformationService` (source) · vftable unknown · source `src/ms2/client/ms2/cubecraft_1.cpp:156` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_CubeHeightIndex

**class** · size 0x10 (pin) · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_1.h:4` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `efd::map<int,int>` | `m_heights` |  |

## Unk_CubeHolder

**class** · size unknown · bases `Unk_PCCubeCraft` (source) · vftable unknown · source `src/ms2/client/ms2/uiugccubepalettedialog.cpp:295` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_CubeKind

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiugccubepalettedialog.cpp:285` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x540]` |  |
| - | `int` | `m_540` |  |

## Unk_CubeMgr

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiugccubepalettedialog.cpp:343` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |

## Unk_CubePlayer

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiugccubepalettedialog.cpp:304` · status partial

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
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19(Vector3 pt)` |
| 20 | own | `vfunc_20` | - | `virtual Unk_KmPt vfunc_20()` |

## Unk_CubeSelection

**class** · size unknown · bases `Unk_PCCubeCraft` (source) · vftable unknown · source `src/ms2/client/ms2/cubecraft_1.cpp:306` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_CubeSpRef

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiugccubepalettedialog.cpp:357` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_CubeMgr*` | `m_p` |  |

## Unk_CubeStock

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/ugcmapitem.h:42` · status partial

flags: placeholder-name, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `Map` | `m_map` |  |

*Other unit-local views:* `src/ms2/unnamed/unit_1400be790_mixedheaderstatics.cpp:34`

## Unk_CubeTimer

**struct** · size 0x40 (pin) · vftable unknown · source `src/ms2/client/ms2/uiugccubepalettedialog.h:105` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `Timer` | `m_timer` |  |
| +0x38 | `int` | `m_nValue` |  |

## Unk_CubeUiData

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiugccubepalettedialog.cpp:592` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_0` |  |
| - | `__int64` | `m_8` |  |

## Unk_CubeUsage

**class** · size 0x90 (pin) · vftable unknown · source `src/ms2/client/ms2/ugccubepalette.cpp:121` · status full

flags: placeholder-name, unit-local-view

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `ATL::CAtlList<`<br>`unsigned int>` | `m_listIds` | the items taken |
| +0x30 | `ATL::CAtlList<`<br>`__int64>` | `m_listInstances` | the item instances taken |
| +0x60 | `ATL::CRBMultiMap<`<br>`unsigned int, __int64>` | `m_mapUgc` | the ugc looks taken, by<br>item |

## Unk_CubeWorld

**class** · size unknown · bases `WorldService` (source) · vftable unknown · source `src/ms2/client/ms2/ugccubepalette.cpp:99` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_Cursor

**class** · size unknown · bases `Unk_McApp` (source) · vftable unknown · source `src/ms2/client/ms2/fpscameramode.cpp:53` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/toolsmoothcameramode.cpp:83`, `src/ms2/unnamed/unit_141127a90_mapiteratorlookupglue.cpp:68`

## Unk_CustomizeColorTable

**class** · size unknown · bases `CItemDataTable` (source) · vftable unknown · source `src/ms2/client/ms2/customize.cpp:66` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_CustomizeRange

**struct** · size 0x28 (pin) · vftable unknown · source `src/ms2/client/ms2/itemcustomizecontroller_1.h:39` · status full

flags: placeholder-name, assumed-names, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `float` | `m_fMax` |  |
| +0x04 | `float` | `m_fMin` |  |
| +0x08 | `int` | `m_n08` |  |
| - | `int` | `m_n0c` |  |
| +0x10 | `void*` | `m_unk_10` | 0x18-byte member (ctor 0x140182f00), opaque |
| - | `void*` | `m_unk_18` |  |
| - | `void*` | `m_unk_20` |  |

## Unk_DaInputState

**class** · size unknown · bases `CInputKeyHandler` (source) · vftable unknown · source `src/ms2/client/ms2/uidynamicactiondialog.cpp:87` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_DamageTest

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/usercommandcli.cpp:525` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_0[0x2c0]` |  |
| +0x2c0 | `bool` | `m_2c0` |  |
| - | `char` | `m_2c1[3]` |  |
| +0x2c4 | `int` | `m_2c4` |  |

## Unk_DaSlot

**class** · size 0xc (pin) · vftable unknown · source `src/ms2/client/ms2/uidynamicactiondialog.h:20` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_0` |  |
| - | `int` | `m_4` |  |
| - | `int` | `m_8` |  |

## Unk_DbgApp

**struct** · size unknown · bases `CWindowService` (source) · vftable unknown · source `src/ms2/client/ms2/uidebuggingdialog.cpp:73` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_DbgConfig

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uidebuggingdialog.cpp:71` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x2e8]` |  |
| - | `CString` | `m_strMarkerEffect` |  |

## Unk_DbgMarker

**struct** · size 0x70 (comment) · vftable unknown · source `src/ms2/client/ms2/uidebuggingdialog.cpp:50` · status full

flags: placeholder-name, assumed-names, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `void*` | `m_pName` | CString |
| +0x08 | `int` | `m_nType` |  |
| - | `int` | `m_nPad` |  |

## Unk_DbgNpc

**class** · size unknown · bases `CNpc` (source) · vftable unknown · source `src/ms2/client/ms2/uidebuggingdialog.cpp:46` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_DcApp

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uidialogcenterdialog.cpp:55` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad` |  |
| - | `char` | `m_svc` |  |

## Unk_DcHost

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uidialogcenterdialog.cpp:70` · status partial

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
| 14 | own | `vfunc_14` | - | `virtual Unk_DcService* vfunc_14(`<br>`unsigned nId)` |

## Unk_DcParty

**class** · size unknown · bases `CPartyManager` (source) · vftable unknown · source `src/ms2/client/ms2/uidungeoncategory.cpp:113` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_DcPlayer

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uidungeoncategory.cpp:84` · status partial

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
| 78 | own | `vfunc_78` | - | `virtual unsigned short vfunc_78()` |

## Unk_DcRoom

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/uidungeoncategory.cpp:132` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nId` |  |
| - | `unsigned char` | `m_pad_1c[0xe8]` |  |
| +0x104 | `unsigned short` | `m_nMinLevel` |  |
| - | `unsigned char` | `m_pad_106[0x42]` |  |
| +0x148 | `CString` | `m_strBanner` |  |
| - | `unsigned char` | `m_pad_150[0x61]` |  |
| +0x1b1 | `bool` | `m_bHidden` |  |
| - | `unsigned char` | `m_pad_1b2[0x3a]` |  |
| +0x1ec | `DWORD` | `m_nGroupId` |  |

## Unk_DcService

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uidialogcenterdialog.cpp:62` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual bool vfunc_5(unsigned nId,`<br>`void* ppOut)` |
| 16 | own | `DC_V` | - | `DC_V(6) DC_V(7) DC_V(8) DC_V(9) DC_V(`<br>`10) DC_V(11) DC_V(12) DC_V(13) DC_V(14)`<br>`DC_V(15) virtual void vfunc_16()` |

## Unk_DeadConsts

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/statedead.cpp:62` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0xd248]` |  |
| +0xd248 | `Unk_DeadConstVal` | `m_reviveAnim` |  |

## Unk_DeadConstVal

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/statedead.cpp:61` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x58]` |  |

## Unk_DeadField

**class** · size unknown · bases `CFieldData` (source) · vftable unknown · source `src/ms2/client/ms2/statedead.cpp:50` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_DeadNpc

**class** · size unknown · bases `CNpc` (source) · vftable unknown · source `src/ms2/client/ms2/statedead.cpp:79` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_DeadNpcData

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/statedead.cpp:77` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x448]` |  |
| - | `CString` | `m_strCorpseEffect` |  |

## Unk_DeadTexts

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/statedead.cpp:67` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x278]` |  |
| +0x278 | `CString` | `m_strReviveEffect` |  |
| +0x280 | `CString` | `m_strDeathEffect` |  |

## Unk_DeBrush

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uidecoeditdialog.cpp:44` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `s0` | - | `virtual void s0()` |
| 1 | own | `s1` | - | `virtual void s1()` |
| 2 | own | `s2` | - | `virtual void s2()` |
| 3 | own | `s3` | - | `virtual void s3()` |
| 4 | own | `s4` | - | `virtual void s4()` |
| 5 | own | `s5` | - | `virtual void s5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6(float fRadius)` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7(float fDensity)` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8(efd::Point2`<br>`vScale)` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9(efd::Point2`<br>`vRotation)` |

## Unk_DebugGuideArg

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/client/ms2/uidebugguidedialog.h:28` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CStringW` | `m_strCmd` | "cmd" |
| +0x08 | `bool` | `m_bUseArg` | "useArg": the input box text is appended |

## Unk_DebugGuideCommand

**struct** · size 0x28 (pin) · vftable unknown · source `src/ms2/client/ms2/uidebugguidedialog.h:42` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CStringW` | `m_strName` | "name" |
| +0x08 | `CStringW` | `m_strDesc` | "desc" |
| +0x10 | `std::vector<Unk_DebugGuideArg>` | `m_args` |  |

## Unk_DebugGuideCtl

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uidebugguidedialog.cpp:85` · status partial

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
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24(bool bShow)` |

## Unk_DebugGuideGroup

**struct** · size 0x28 (pin) · vftable unknown · source `src/ms2/client/ms2/uidebugguidedialog.h:57` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CStringW` | `m_strName` | "name" |
| +0x08 | `CStringW` | `m_strCharOnly` | "charOnlyName": shown only<br>to this character |
| +0x10 | `std::vector<`<br>`Unk_DebugGuideCommand>` | `m_commands` |  |

## Unk_DecoAnimHandle

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/decoeditservice.cpp:78` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x40]` |  |

## Unk_DecoAnimRec

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/decoeditservice.cpp:79` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad0[8]` |  |
| - | `Unk_DecoAnimHandle` | `m_hnd` |  |
| - | `int` | `m_nSeq` |  |

## Unk_DecoAnimSvc

**class** · size unknown · bases `Unk_AnimSvc` (source) · vftable unknown · source `src/ms2/client/ms2/decoeditservice.cpp:82` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_DecoCamera

**struct** · size unknown · bases `CameraMgr` (source) · vftable unknown · source `src/ms2/client/ms2/decoeditservice.cpp:144` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_DecoCursor

**struct** · size unknown · bases `CWindowService` (source) · vftable unknown · source `src/ms2/client/ms2/decoeditservice.cpp:141` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_DecoModelCache

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/decoeditservice.cpp:89` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x10]` |  |

## Unk_DecoPoint3

**struct** · size 0xc (pin) · vftable unknown · source `src/ms2/client/ms2/decoeditservice.h:30` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float x, y,` | `z` |  |

## Unk_DecoSceneSvc

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/decoeditservice.cpp:60` · status partial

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
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19(NiNodePtr`<br>`spNode, egf::EntityID kId)` |

## Unk_DeScript

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uidecoeditdialog.cpp:37` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_DevObj

**struct** · size unknown · bases `efd::IBase` (source) · vftable unknown · source `src/ms2/client/ms2/uidevelopdialog.cpp:61` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const efd::ClassID` | `CLASS_ID` |  |

## Unk_DictCtl

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uigamedictionarydialog.cpp:50` · status partial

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
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24(bool b)` |

## Unk_DictInputState

**class** · size unknown · bases `CInputKeyHandler` (source) · vftable unknown · source `src/ms2/client/ms2/uigamedictionarydialog.cpp:86` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_DictPlatform

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uigamedictionarydialog.cpp:71` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 37 | own | `DC_V` | - | `#define DC_V(n) virtual void vfunc_##n(`<br>`); DC_V(0) DC_V(1) DC_V(2) DC_V(3) DC_V(`<br>`4) DC_V(5) DC_V(6) DC_V(7) DC_V(8) DC_V(`<br>`9) DC_V(10) DC_V(11) DC_V(12) DC_V(13)`<br>`DC_V(14) DC_V(15) DC_V` |

*Other unit-local views:* `src/ms2/client/ms2/uistatuseventlistener.cpp:138`

## Unk_DiLoader

**class** · size unknown · bases `CFileSystem` (source) · vftable unknown · source `src/ms2/client/ms2/dropitemdata.cpp:32` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_DkKey

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_tail5.cpp:44` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `v[N + 1]` |  |

*Other unit-local views:* `src/ms2/unnamed/unit_14112ab60_mapiteratordecrementglue.cpp:21`

## Unk_DkPoint

**struct** · size unknown · bases `Unk_Int3` (source) · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.cpp:405` · status partial

flags: placeholder-name, unit-local-view, size-unknown

*Other unit-local views:* `src/ms2/unnamed/unit_14112ab60_mapiteratordecrementglue.cpp:152`

## Unk_DmActor

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uidailymissiondialog.cpp:77` · status partial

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

## Unk_DmgCfgInfo

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uidamageeffect.cpp:41` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0xc]` |  |
| - | `int` | `m_0c` |  |

## Unk_DmgEntity

**class** · size unknown · bases `ASGameEntity` (source) · vftable unknown · source `src/ms2/client/ms2/uidamageeffect.cpp:53` · status partial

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

## Unk_DmgGlobals

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uidamageeffect.cpp:29` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0000[0xc818]` |  |
| - | `Unk_DmgFloatVar` | `m_c818` |  |
| - | `char` | `m_pad_c819[0xc870 - 0xc819]` |  |
| - | `Unk_DmgFloatVar` | `m_c870` |  |

## Unk_DmgPlayer

**class** · size unknown · bases `PCBase` (source) · vftable unknown · source `src/ms2/client/ms2/uidamageeffect.cpp:22` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_DmgScript

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uidamageeffect.cpp:48` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_DmgSwfEntityManagerSlots

**class** · size unknown · vftable `0x143112518` · source `src/ms2/client/ms2/gfxmoviedamage.cpp:58` · status partial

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
| 7 | own | `vfunc_7` | `0x1422d2870` | `virtual void vfunc_7(CString`<br>`strKey, Scaleform::GFx::Value`<br>`vRoot)` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8(CString`<br>`strKey, Scaleform::GFx::Value`<br>`vRoot)` |
| 9 | own | `vfunc_9` | `0x1422d2a30` | `virtual void vfunc_9(CString`<br>`strKey, Scaleform::GFx::Value`<br>`vRoot, float fTime)` |

## Unk_DOFW

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/depthoffieldmanager.cpp:38` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_0` |  |

## Unk_DpRange

**struct** · size 0x8 (pin) · vftable unknown · source `src/ms2/client/ms2/uidebugpacketdialog.h:24` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_nMin` |  |
| - | `int` | `m_nMax` |  |

## Unk_DpsKeys

**class** · size unknown · bases `CInputKeyHandler` (source) · vftable unknown · source `src/ms2/client/ms2/uidpsdialog.cpp:38` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_DpsPC

**class** · size unknown · bases `PC` (source) · vftable unknown · source `src/ms2/client/ms2/dpsmetersystem.cpp:129` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_DpsSummon

**class** · size unknown · bases `CNpc` (source) · vftable unknown · source `src/ms2/client/ms2/dpsmetersystem.cpp:139` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_DpsWorld

**class** · size unknown · bases `WorldService` (source) · vftable unknown · source `src/ms2/client/ms2/dpsmetersystem.cpp:143` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_DropEntry

**class** · size unknown · bases `Unk_DropRef` (source) · vftable unknown · source `src/ms2/client/ms2/uiitemdropinfodialog.cpp:97` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_10` |  |
| - | `void*` | `m_18` |  |
| - | `int` | `m_20` |  |
| +0x24 | `int` | `m_min` |  |
| +0x28 | `int` | `m_max` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual int vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual int vfunc_1()` |

## Unk_DropGuideMgr

**class** · size unknown · bases `CGuideManager` (source) · vftable unknown · source `src/ms2/client/ms2/dropitem.cpp:90` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_DropHandle

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiitemdropinfodialog.h:12` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_unused` |  |
| - | `T*` | `m_p` |  |

## Unk_DropKeyTraits

**struct** · size unknown · bases `ATL::CElementTraits<int>` (source) · vftable unknown · source `src/ms2/client/ms2/dropitemdata.cpp:41` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_DropList

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiitemdropinfodialog.cpp:53` · status partial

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
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24(bool)` |
| 25 | own | `vfunc_25` | - | `virtual void vfunc_25(const Scaleform::`<br>`GFx::Value&)` |

## Unk_DropRef

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiitemdropinfodialog.cpp:96` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_08` |  |

## Unk_DropScript

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/uiitemdropinfodialog.cpp:37` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_id` |  |

## Unk_DropShadow

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/dropitemdata.h:13` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float` | `m_fScale` |  |
| - | `float` | `m_fBias` |  |

## Unk_DsActor

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uidungeonsearchdialog.cpp:179` · status partial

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
| 78 | own | `vfunc_78` | - | `virtual short vfunc_78()` |

## Unk_DsButton

**class** · size unknown · bases `ASDisplayObject` (source) · vftable unknown · source `src/ms2/client/ms2/uidungeonroomdialog.cpp:213` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/uidungeonsearchdialog.cpp:131`

## Unk_DsHelperDialog

**class** · size unknown · bases `UIDungeonRoomDialog` (source) · vftable unknown · source `src/ms2/client/ms2/uidungeonsearchdialog.cpp:269` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_DsLabel

**class** · size unknown · bases `ASDisplayObject` (source) · vftable unknown · source `src/ms2/client/ms2/uidungeonroomdialog.cpp:212` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/uidungeonsearchdialog.cpp:135`

## Unk_DsNode

**class** · size unknown · bases `ASDisplayObjectContainer` (source) · vftable unknown · source `src/ms2/client/ms2/uidungeonsearchdialog.cpp:304` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_DsRoom

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/uidungeonsearchdialog.cpp:138` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_pad_18[0x199]` |  |
| +0x1b1 | `unsigned char` | `m_bHidden` |  |

## Unk_DsStream

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uidungeonsearchdialog.cpp:112` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~Unk_DsStream` | - | `virtual ~Unk_DsStream()` |
| 1 | own | `ReadByte` | - | `virtual unsigned char ReadByte()` |

## Unk_DtClip

**class** · size unknown · bases `ASMovieClip` (source) · vftable unknown · source `src/ms2/client/ms2/uidamagetext.cpp:42` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_DTEntry

**class** · size unknown · bases `GameEventAttendGiftCli` (source) · vftable unknown · source `src/ms2/client/ms2/uidtattendpopup.cpp:34` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_DTInput

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uidtattendpopup.cpp:40` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual bool vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual unsigned char vfunc_1()` |

## Unk_DTInputPrefix

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uidtattendpopup.cpp:41` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p0` |  |
| - | `Unk_DTInput` | `stream` |  |

## Unk_DTMovie

**class** · size unknown · bases `ASMovieClip` (source) · vftable unknown · source `src/ms2/client/ms2/uidteventdialog.cpp:51` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_DTNoticePrefix

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uidtattendpopup.cpp:42` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p0` |  |
| - | `void*` | `p8` |  |
| - | `void*` | `p10` |  |
| - | `int` | `kind` |  |

## Unk_DtNpc

**class** · size unknown · bases `CNpc` (source) · vftable unknown · source `src/ms2/client/ms2/uidamagetext.cpp:40` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_DTPlayer

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uidteventdialog.cpp:97` · status partial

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
| 78 | own | `vfunc_78` | - | `virtual unsigned short vfunc_78()` |

## Unk_DTPtr

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uidtattendpopup.h:11` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_0` |  |
| - | `T*` | `p` |  |

*Other unit-local views:* `src/ms2/client/ms2/uidteventdialog.h:25`

## Unk_DTSound

**class** · size unknown · bases `UIAlignWidgetManager` (source) · vftable unknown · source `src/ms2/client/ms2/uidteventdialog.cpp:120` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_DungeonPopupStream

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uidungeonpopuprewarddialog.cpp:15` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~Unk_DungeonPopupStream` | - | `virtual`<br>`~Unk_DungeonPopupStream(`<br>`)` |
| 1 | own | `ReadByte` | - | `virtual unsigned char`<br>`ReadByte()` |

## Unk_DvCell

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uidevelopdialog.cpp:90` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_00` |  |

## Unk_DxHost

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uidungeonexpenserewarddialog.cpp:35` · status partial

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
| 13 | own | `s13` | - | `virtual void s13()` |
| 14 | own | `s14` | - | `virtual void s14()` |
| 15 | own | `s15` | - | `virtual void s15()` |
| 16 | own | `s16` | - | `virtual void s16()` |
| 17 | own | `s17` | - | `virtual void s17()` |
| 18 | own | `s18` | - | `virtual void s18()` |
| 19 | own | `s19` | - | `virtual void s19()` |
| 20 | own | `s20` | - | `virtual void s20()` |
| 21 | own | `s21` | - | `virtual void s21()` |
| 22 | own | `s22` | - | `virtual void s22()` |
| 23 | own | `s23` | - | `virtual void s23()` |
| 24 | own | `s24` | - | `virtual void s24()` |
| 25 | own | `s25` | - | `virtual void s25()` |
| 26 | own | `s26` | - | `virtual void s26()` |
| 27 | own | `s27` | - | `virtual void s27()` |
| 28 | own | `s28` | - | `virtual void s28()` |
| 29 | own | `s29` | - | `virtual void s29()` |
| 30 | own | `s30` | - | `virtual void s30()` |
| 31 | own | `s31` | - | `virtual void s31()` |
| 32 | own | `s32` | - | `virtual void s32()` |
| 33 | own | `s33` | - | `virtual void s33()` |
| 34 | own | `s34` | - | `virtual void s34()` |
| 35 | own | `s35` | - | `virtual void s35()` |
| 36 | own | `s36` | - | `virtual void s36()` |
| 37 | own | `s37` | - | `virtual void s37()` |
| 38 | own | `s38` | - | `virtual void s38()` |
| 39 | own | `s39` | - | `virtual void s39()` |
| 40 | own | `s40` | - | `virtual void s40()` |
| 41 | own | `s41` | - | `virtual void s41()` |
| 42 | own | `s42` | - | `virtual void s42()` |
| 43 | own | `vfunc_43` | - | `virtual void vfunc_43(int a, int b, int`<br>`c)` |

## Unk_EdChat

**class** · size unknown · bases `Unk_MdNames` (source) · vftable unknown · source `src/ms2/client/ms2/uichatemoticondialog.cpp:90` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_EdIter

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uichatemoticondialog.cpp:519` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_EdNode*` | `m_pNode` |  |

## Unk_EdListVal

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uichatemoticondialog.cpp:518` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_EdNode*` | `m_pHead` |  |
| - | `size_t` | `m_nSize` |  |

## Unk_EdMapPair

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uichatemoticondialog.cpp:522` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_nKey` |  |
| - | `Unk_EdListVal` | `m_list` |  |

## Unk_EdNode

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uichatemoticondialog.cpp:517` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_EdNode*` | `m_pNext` |  |
| - | `Unk_EdNode*` | `m_pPrev` |  |

## Unk_EdOff18

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uichatemoticondialog.cpp:524` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x18]` |  |
| - | `int` | `m_val` |  |

## Unk_EdOff28

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uichatemoticondialog.cpp:525` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x28]` |  |
| - | `int` | `m_val` |  |

## Unk_EdPairHolder

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uichatemoticondialog.cpp:516` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_EdAlc` | `m_pair` |  |

## Unk_EdRef

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uichatemoticondialog.cpp:523` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_unk_00` |  |
| - | `CPtred*` | `m_p` |  |

## Unk_EdTreeIter

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uichatemoticondialog.cpp:521` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_EdTreeNode*` | `m_pNode` |  |

## Unk_EdTreeNode

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uichatemoticondialog.cpp:520` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_EdTreeNode*` | `m_pLeft` |  |
| - | `Unk_EdTreeNode*` | `m_pParent` |  |
| - | `Unk_EdTreeNode*` | `m_pRight` |  |
| - | `char` | `m_nColor` |  |
| - | `char` | `m_bNil` |  |

## Unk_EffDesc

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/effectobject.cpp:39` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_pad_00[34]` |  |
| +0x88 | `int` | `m_nKind` |  |

## Unk_EffectMgr

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/swoosheffectparam.cpp:165` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_08[0x128]` |  |
| +0x128 | `int` | `m_nTrailMode` |  |

*Other unit-local views:* `src/ms2/client/ms2/uichaoslightdialog.cpp:141`

## Unk_EffectNode

**class** · size 0x190 (pin) · bases `NiNode` (source) · vftable unknown · source `src/ms2/client/ms2/beameffect.cpp:189` · status full

flags: placeholder-name, unit-local-view, no-fields

## Unk_EffectNodeView

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uichaoslightdialog.cpp:102` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x17c]` |  |
| - | `int` | `m_nMode` |  |

## Unk_EffectTarget

**class** · size 0x70 (pin) · vftable unknown · source `src/ms2/client/ms2/effectparam.h:28` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CString` | `m_strName` | the effect file name |
| +0x08 | `int` | `m_nKind` | (CPostEffectParam::vfunc_7:<br>3 passes; copied to<br>CEffect +0x18) |
| - | `int` | `m_unk_0c` |  |
| +0x10 | `NiPointer<NiAVObject>` | `m_spObject` | the node the effect is<br>attached to<br>(effectservice: skip<br>position) |
| +0x18 | `NiTransform*` | `m_pXform` | world transform when<br>there is no node (caller<br>owned) |
| - | `void*` | `m_unk_20` |  |
| - | `void*` | `m_unk_28` |  |
| +0x30 | `bool` | `m_b30` | effectservice:<br>Unk_SkipCheck::m_n14 |
| +0x31 | `bool` | `m_b31` |  |
| - | `bool` | `m_b32` |  |
| - | `bool` | `m_b33` |  |
| +0x34 | `bool` | `m_b34` | copied to CEffect::m_b2f |
| - | `bool` | `m_b35` |  |
| - | `bool` | `m_b36` |  |
| - | `bool` | `m_b37` |  |
| - | `int` | `m_unk_38` |  |
| - | `int` | `m_unk_3c` |  |
| - | `int` | `m_unk_48` |  |
| +0x4c | `unsigned int` | `m_nRandomIndex` | CRandomEffect: forced<br>child index (mod count);<br>0 = weighted random |
| - | `void*` | `m_unk_50` |  |
| - | `void*` | `m_unk_58` |  |
| - | `void*` | `m_unk_60` |  |
| - | `void*` | `m_unk_68` |  |

## Unk_EiEntity

**class** · size unknown · bases `ASGameEntity` (source) · vftable unknown · source `src/ms2/client/ms2/uieventintroduce.cpp:20` · status partial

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

## Unk_ELSBlockInfo

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/ms2entityloaderservice.cpp:24` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `pad[0x18]` |  |
| - | `Unk_ELSIdSet` | `ids` |  |

## Unk_ELSIt

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/ms2entityloaderservice.cpp:35` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_ELSNode*` | `m_ptr` |  |

## Unk_ELSKey

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/ms2entityloaderservice.cpp:177` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `efd::AssetID` | `m_blockAsset` |  |
| - | `efd::UInt32` | `m_instance` |  |

## Unk_ELSNode

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/ms2entityloaderservice.cpp:27` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_ELSNode*` | `m_left` |  |
| - | `Unk_ELSNode*` | `m_parent` |  |
| - | `Unk_ELSNode*` | `m_right` |  |
| - | `char` | `m_color` |  |
| +0x19 | `char` | `m_isnil` |  |

## Unk_ELSTree

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/ms2entityloaderservice.cpp:207` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_0` |  |

## Unk_EmAnimAccess

**struct** · size unknown · bases `egmAnimation::AnimationService` (source) · vftable unknown · source `src/ms2/client/ms2/equipmodel.cpp:202` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_EmEntity

**struct** · size unknown · bases `Unk_EmSlots56` (source) · vftable unknown · source `src/ms2/client/ms2/equipmodel.cpp:237` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 56 | own | `vfunc_56` | - | `virtual void vfunc_56()` |
| 57 | own | `vfunc_57` | - | `virtual void vfunc_57()` |
| 58 | own | `vfunc_58` | - | `virtual int vfunc_58()` |
| 59 | own | `vfunc_59` | - | `virtual void vfunc_59()` |
| 60 | own | `vfunc_60` | - | `virtual void vfunc_60()` |
| 61 | own | `vfunc_61` | - | `virtual void vfunc_61()` |
| 62 | own | `vfunc_62` | - | `virtual void vfunc_62()` |
| 63 | own | `vfunc_63` | - | `virtual void vfunc_63()` |
| 64 | own | `vfunc_64` | - | `virtual void vfunc_64()` |
| 65 | own | `vfunc_65` | - | `virtual int vfunc_65()` |

## Unk_EmoCfg

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiemoticon.cpp:39` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0000[0x218]` |  |
| - | `Unk_EmoCfgFloat` | `m_218` |  |
| - | `Unk_EmoCfgFloat` | `m_638` |  |
| - | `Unk_EmoCfgFloat` | `m_2600` |  |

## Unk_EmoCfgFloat

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiemoticon.cpp:38` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_unknown` |  |

## Unk_EmoClip

**class** · size unknown · bases `ASGameEntity` (source) · vftable unknown · source `src/ms2/client/ms2/uiemoticon.cpp:71` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_EmoClipSlots

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiemoticon.cpp:79` · status partial

6 recovered slots · flags: placeholder-name, unit-local-view, size-unknown, no-fields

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
| 13 | own | `s13` | - | `virtual void s13()` |
| 14 | own | `s14` | - | `virtual void s14()` |
| 15 | own | `s15` | - | `virtual void s15()` |
| 16 | own | `s16` | - | `virtual void s16()` |
| 17 | own | `s17` | - | `virtual void s17()` |
| 18 | own | `s18` | - | `virtual void s18()` |
| 19 | own | `s19` | - | `virtual void s19()` |
| 20 | own | `s20` | - | `virtual void s20()` |
| 21 | own | `s21` | - | `virtual void s21()` |
| 22 | own | `s22` | - | `virtual void s22()` |
| 23 | own | `s23` | - | `virtual void s23()` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24(bool b)` |

## Unk_EmoItemData

**class** · size unknown · bases `CItemData` (source) · vftable unknown · source `src/ms2/client/ms2/chatemoticoncli.cpp:93` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_EmoPlayer

**class** · size unknown · bases `CNpc` (source) · vftable unknown · source `src/ms2/client/ms2/uiemoticon.cpp:49` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_Emotion

**class** · size 0x40 (pin) · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/uicoupleactiondialog.h:24` · status full

flags: placeholder-name, offsets-incomplete

> // CSkillSystem::stEmotion (RTTI): one learned emotion of the player, 0x40 bytes (std::pair<const int, stEmotion> is

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_isNew` | "isNew" |
| +0x1c | `int` | `m_id` | the emotion (item) id |
| +0x20 | `unsigned short` | `m_level` |  |
| +0x28 | `__int64` | `m_28` | expiry time of a timed action (0 =<br>none) |
| - | `void*` | `m_pad_30` |  |
| - | `unsigned char` | `m_pad_38` |  |
| +0x39 | `bool` | `m_favorite` | "isFavorite" |

## Unk_EmQuery

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/equipmodel.cpp:245` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual bool vfunc_5(unsigned nId,`<br>`void** ppOut)` |

## Unk_EmSlots16

**struct** · size unknown · bases `Unk_EmSlots8` (source) · vftable unknown · source `src/ms2/client/ms2/equipmodel.cpp:230` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13()` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |

## Unk_EmSlots24

**struct** · size unknown · bases `Unk_EmSlots16` (source) · vftable unknown · source `src/ms2/client/ms2/equipmodel.cpp:231` · status partial

flags: placeholder-name, unit-local-view, size-unknown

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

## Unk_EmSlots32

**struct** · size unknown · bases `Unk_EmSlots24` (source) · vftable unknown · source `src/ms2/client/ms2/equipmodel.cpp:232` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24()` |
| 25 | own | `vfunc_25` | - | `virtual void vfunc_25()` |
| 26 | own | `vfunc_26` | - | `virtual void vfunc_26()` |
| 27 | own | `vfunc_27` | - | `virtual void vfunc_27()` |
| 28 | own | `vfunc_28` | - | `virtual void vfunc_28()` |
| 29 | own | `vfunc_29` | - | `virtual void vfunc_29()` |
| 30 | own | `vfunc_30` | - | `virtual void vfunc_30()` |
| 31 | own | `vfunc_31` | - | `virtual void vfunc_31()` |

## Unk_EmSlots40

**struct** · size unknown · bases `Unk_EmSlots32` (source) · vftable unknown · source `src/ms2/client/ms2/equipmodel.cpp:233` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 32 | own | `vfunc_32` | - | `virtual void vfunc_32()` |
| 33 | own | `vfunc_33` | - | `virtual void vfunc_33()` |
| 34 | own | `vfunc_34` | - | `virtual void vfunc_34()` |
| 35 | own | `vfunc_35` | - | `virtual void vfunc_35()` |
| 36 | own | `vfunc_36` | - | `virtual void vfunc_36()` |
| 37 | own | `vfunc_37` | - | `virtual void vfunc_37()` |
| 38 | own | `vfunc_38` | - | `virtual void vfunc_38()` |
| 39 | own | `vfunc_39` | - | `virtual void vfunc_39()` |

## Unk_EmSlots48

**struct** · size unknown · bases `Unk_EmSlots40` (source) · vftable unknown · source `src/ms2/client/ms2/equipmodel.cpp:234` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 40 | own | `vfunc_40` | - | `virtual void vfunc_40()` |
| 41 | own | `vfunc_41` | - | `virtual void vfunc_41()` |
| 42 | own | `vfunc_42` | - | `virtual void vfunc_42()` |
| 43 | own | `vfunc_43` | - | `virtual void vfunc_43()` |
| 44 | own | `vfunc_44` | - | `virtual void vfunc_44()` |
| 45 | own | `vfunc_45` | - | `virtual void vfunc_45()` |
| 46 | own | `vfunc_46` | - | `virtual void vfunc_46()` |
| 47 | own | `vfunc_47` | - | `virtual void vfunc_47()` |

## Unk_EmSlots56

**struct** · size unknown · bases `Unk_EmSlots48` (source) · vftable unknown · source `src/ms2/client/ms2/equipmodel.cpp:235` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 48 | own | `vfunc_48` | - | `virtual void vfunc_48()` |
| 49 | own | `vfunc_49` | - | `virtual void vfunc_49()` |
| 50 | own | `vfunc_50` | - | `virtual void vfunc_50()` |
| 51 | own | `vfunc_51` | - | `virtual void vfunc_51()` |
| 52 | own | `vfunc_52` | - | `virtual void vfunc_52()` |
| 53 | own | `vfunc_53` | - | `virtual void vfunc_53()` |
| 54 | own | `vfunc_54` | - | `virtual void vfunc_54()` |
| 55 | own | `vfunc_55` | - | `virtual void vfunc_55()` |

## Unk_EmSlots8

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/equipmodel.cpp:229` · status partial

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

## Unk_EnableFeatureNotify

**class** · size unknown · bases `NotifyChangeEnableFeature` (source) · vftable unknown · source `src/ms2/client/ms2/uimeratmarketdialog.cpp:408` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nFeature` |  |

## Unk_EnCfgInt

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiitemenchantdialog.cpp:188` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_unknown` |  |

## Unk_EnInvDialog

**class** · size unknown · bases `UITalkCinematic` (source) · vftable unknown · source `src/ms2/client/ms2/uiitemenchantdialog.cpp:165` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_EnPC

**class** · size unknown · bases `MyPC` (source) · vftable unknown · source `src/ms2/client/ms2/uiitemenchantdialog.cpp:142` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_EnScript

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uiitemenchantdialog.cpp:157` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/unnamed/unit_14129cfa0_itemremakeoptiondialog.cpp:100`

## Unk_EnScroll

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/uiitemenchantdialog.cpp:239` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x1c - 0x18]` |  |
| - | `int` | `m_1c` |  |

## Unk_EnSlot

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiitemenchantdialog.cpp:170` · status partial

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
| 25 | own | `vfunc_25` | - | `virtual MS2Ptr<CItem> vfunc_25()` |

*Other unit-local views:* `src/ms2/unnamed/unit_14129cfa0_itemremakeoptiondialog.cpp:106`

## Unk_EnSlotArgs

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiitemenchantdialog.cpp:169` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_0` |  |
| - | `unsigned char` | `m_8[1]` |  |

*Other unit-local views:* `src/ms2/unnamed/unit_14129cfa0_itemremakeoptiondialog.cpp:105`

## Unk_EntityAccess

**struct** · size unknown · bases `egf::Entity` (source) · vftable unknown · source `src/ms2/client/ms2/fieldpropertycli.cpp:63` · status partial

flags: placeholder-name, unit-local-view, size-unknown

*Other unit-local views:* `src/ms2/client/ms2/triggeractioncli.cpp:1002`

## Unk_EntityAppFramework

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/actionkeyobject.cpp:210` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `efd::ServiceManagerPtr` | `manager` |  |

*Other unit-local views:* `src/ms2/client/ms2/alphaanimation.cpp:73`, `src/ms2/client/ms2/cubecraft_2.cpp:78`, `src/ms2/client/ms2/manufacturemanager.cpp:122`, `src/ms2/client/ms2/ms2entitymanagerservice.cpp:130`, `src/ms2/client/ms2/reactor.cpp:136`, `src/ms2/client/ms2/ridee.cpp:307`, `src/ms2/client/ms2/scenestategame.cpp:537`, `src/ms2/client/ms2/uiconstructhelpdialog.cpp:29`, `src/ms2/client/ms2/uihomeinfodialog.cpp:86`, `src/ms2/client/ms2/uihomemenudialog.cpp:66`, `src/ms2/client/ms2/uihomeoptiondialog.cpp:36`, `src/ms2/client/ms2/uihousemark.cpp:71`

## Unk_EntityDirtyAccess

**struct** · size unknown · bases `egf::Entity` (source) · vftable unknown · source `src/ms2/client/ms2/ms2entitymanagerservice.cpp:137` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_EntityPoints

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/equipmodel.cpp:276` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x60]` |  |
| +0x60 | `NiPoint3` | `m_aPos[2]` | m_vPos |
| +0x78 | `NiPoint3` | `m_aPos78[1]` | the second point array |

## Unk_EntityWorldRecord

**struct** · size 0x78 (pin) · vftable unknown · source `src/ms2/client/ms2/entityworldmanager.h:40` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `bool` | `unloaded` |  |
| - | `double` | `time` |  |
| +0x10 | `egf::BlockIdentification` | `block` |  |
| +0x48 | `Unk_WorldEntityMap` | `allEntities` |  |
| +0x58 | `Unk_WorldEntityMap` | `loadedEntities` |  |
| +0x68 | `Unk_WorldEntityMap` | `createdEntities` |  |

## Unk_EntryArray

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/tableexporter.cpp:242` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_raw[8]` |  |

## Unk_EobSlot

**class** · size unknown · bases `ASUIComponent` (source) · vftable unknown · source `src/ms2/client/ms2/uiitemeventopenboxdialog.cpp:63` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_EpCfgData

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiepprogress.cpp:25` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[5]` |  |
| - | `unsigned char` | `m_bEnabled` |  |

## Unk_EpEntity

**class** · size unknown · bases `ASGameEntity` (source) · vftable unknown · source `src/ms2/client/ms2/uiepprogress.cpp:34` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_EqApp

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/equipment.cpp:213` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_00` |  |
| +0x08 | `Unk_EqSvcHolder` | `m_spServiceManager` |  |

## Unk_EqAssetSvc

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/equipment.cpp:201` · status partial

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
| 21 | own | `vfunc_21` | - | `virtual bool vfunc_21(const efd::`<br>`utf8string& strPath) = 0` |

## Unk_EqEquipSet

**class** · size unknown · bases `CEquipment` (source) · vftable unknown · source `src/ms2/client/ms2/equipslot.cpp:40` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_EqNotice

**class** · size unknown · bases `NoticeMessage` (source) · vftable unknown · source `src/ms2/client/ms2/equipment.cpp:279` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_EqPC

**class** · size unknown · bases `PC` (source) · vftable unknown · source `src/ms2/client/ms2/equipment.cpp:221` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_EqSceneDump

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/equipment.cpp:267` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_buf[6]` |  |

## Unk_EqSvcHolder

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/equipment.cpp:212` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_p` |  |

## Unk_EquipItemData

**struct** · size unknown · bases `CItemData` (source) · vftable unknown · source `src/ms2/client/ms2/astooltip_local.h:359` · status partial

flags: placeholder-name, size-unknown

*Other unit-local views:* `src/ms2/client/ms2/customize.cpp:46`, `src/ms2/client/ms2/equipitem.cpp:42`, `src/ms2/client/ms2/equipment.cpp:170`, `src/ms2/client/ms2/inventory.cpp:217`, `src/ms2/client/ms2/makeupcontroller.cpp:46`, `src/ms2/client/ms2/mypc.cpp:595`, `src/ms2/client/ms2/pc.cpp:461`, `src/ms2/client/ms2/ponytailphysxhelper.cpp:75`, `src/ms2/client/ms2/uibeautyshopdevdialog.cpp:82`, `src/ms2/client/ms2/uiitemcoloringdialog.cpp:114`, `src/ms2/client/ms2/uiitemeditdialog.cpp:108`

## Unk_EquipModelCalls

**class** · size unknown · bases `CEquipModel` (source) · vftable unknown · source `src/ms2/client/ms2/equipment.cpp:332` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_EquipOutfit

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/uiequipiconcontainer.cpp:31` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/uiitempreviewdialog.cpp:55`, `src/ms2/client/ms2/uimeratmarketdialog.cpp:314`, `src/ms2/client/ms2/uishopdialog.cpp:390`

## Unk_EquipReq

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/equipslot.cpp:80` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_nItemUid` |  |
| - | `int` | `m_nSlot` |  |

## Unk_EquipSkinRecord

**class** · size unknown · bases `Unk_UserProxyItemData` (source) · vftable unknown · source `src/ms2/client/ms2/equipment.cpp:315` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_18[0x40]` |  |
| +0x58 | `float` | `m_f58` |  |
| +0x5c | `float` | `m_f5c` |  |
| +0x60 | `float` | `m_f60` |  |
| +0x64 | `float` | `m_f64` |  |
| - | `char` | `m_pad_68[0xc]` |  |
| +0x74 | `NiPoint3` | `m_kCapPos[1]` | the user cap position |
| +0x80 | `NiPoint3` | `m_kCapRot[1]` | the user cap rotation (degrees) |

## Unk_EquipTpl

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/equipmodel.cpp:328` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_000[0x210]` |  |
| +0x210 | `int` | `m_nLevel` |  |
| - | `char` | `m_pad_214[4]` |  |
| +0x218 | `CString` | `m_strA0` | (two per hand) |
| +0x220 | `CString` | `m_strA1` |  |
| +0x228 | `CString` | `m_strA2` |  |
| +0x230 | `CString` | `m_strA3` |  |
| +0x238 | `char` | `m_bFlagA` |  |
| +0x239 | `char` | `m_bFlagB` |  |

## Unk_EsCamera

**class** · size unknown · bases `CameraMgr` (source) · vftable unknown · source `src/ms2/client/ms2/effectservice.cpp:1126` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_EsConfig

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/effectservice.cpp:1106` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_000[0x208]` |  |
| +0x208 | `CString` | `m_strSky208` |  |
| +0x210 | `CString` | `m_strSky210` |  |
| +0x218 | `CString` | `m_strSky218` |  |
| +0x220 | `CString` | `m_strSky220` |  |
| +0x228 | `CString` | `m_strSky228` |  |
| +0x230 | `CString` | `m_strSky230` |  |
| +0x238 | `CString` | `m_strSky238` |  |
| - | `char` | `m_pad_240[0x180]` |  |
| +0x3c0 | `CString` | `m_strArea3c0` |  |
| - | `CString` | `m_strArea3c8` |  |
| - | `CString` | `m_strArea3d0` |  |
| - | `CString` | `m_strArea3d8` |  |
| - | `CString` | `m_strArea3e0` |  |
| - | `CString` | `m_strArea3e8` |  |
| - | `CString` | `m_strArea3f0` |  |

## Unk_EsEffectGroup

**struct** · size 0x38 (pin) · vftable unknown · source `src/ms2/client/ms2/effectservice.h:172` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `int` | `m_sTotalEffectCount` | live effects of every<br>group |
| +0x00 | `unsigned` | `m_nId` |  |
| +0x08 | `std::list<`<br>`CEffectPtr>` | `m_listEffects` |  |
| +0x18 | `std::string` | `m_strName` | the effect file name |

## Unk_EsFadeObject

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/effectservice.cpp:1143` · status partial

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
| 41 | own | `SetFadeValue` | - | `virtual void SetFadeValue(float`<br>`fValue)` |

## Unk_EsOptionData

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/effectservice.cpp:1094` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x12]` |  |
| +0x12 | `bool` | `m_bHide12` | hides type-4 effects |
| +0x13 | `bool` | `m_bHide13` | hides type-2 effects |

## Unk_EsParams

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uienchantselectdialog.cpp:32` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x30]` |  |
| - | `void*` | `m_pButton` |  |

## Unk_EsPlayer

**class** · size unknown · bases `PC` (source) · vftable unknown · source `src/ms2/client/ms2/effectservice.cpp:217` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_EsSceneService

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/effectservice.cpp:1163` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const efd::ClassID` | `CLASS_ID` |  |

*Other unit-local views:* `src/ms2/client/ms2/worldservice_1.cpp:486`

## Unk_EsTracked

**class** · size unknown · bases `NiRefObject` (source) · vftable unknown · source `src/ms2/client/ms2/effectservice.h:201` · status partial

flags: placeholder-name, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `void*` | `m_unk_10` |  |
| +0x18 | `void*` | `m_unk_18` |  |
| +0x20 | `void*` | `m_unk_20` |  |
| +0x28 | `egf::EntityID` | `m_entity` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 2 | own | `vfunc_2` | - | `virtual bool vfunc_2()` |

## Unk_EsWorld

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/effectservice.cpp:220` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x2ac]` |  |
| +0x2ac | `int` | `m_n2ac` |  |

## Unk_EventLoadInfo

**struct** · size 0x20 (pin) · vftable unknown · source `src/ms2/client/ms2/soundservice.cpp:148` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned` | `m_uSize` |  |
| - | `unsigned` | `m_uPad` |  |
| - | `char*` | `m_pKey` |  |
| - | `float` | `m_f10` |  |
| - | `unsigned` | `m_u14` |  |
| - | `unsigned` | `m_u18` |  |
| - | `unsigned` | `m_u1c` |  |

## Unk_EventSink

**class** · size unknown · bases `CBigDataLogSystem` (source) · vftable unknown · source `src/ms2/client/ms2/ms2inputservice.cpp:74` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_EventVoice

**struct** · size 0x20 (pin) · vftable unknown · source `src/ms2/client/ms2/soundproperty.h:93` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_bOnlyCasterMyPC` | "onlyCasterMyPC" |
| +0x08 | `CString` | `m_strGroup` | "group" (lower-cased) |
| +0x10 | `CString` | `m_strSoundId` | "soundID" |
| +0x18 | `CString` | `m_strRestoreSoundId` | "restoreSoundID" |

## Unk_EvtListenerView

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uientityeventlistener.cpp:36` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~Unk_EvtListenerView` | - | `virtual`<br>`~Unk_EvtListenerView()` |
| 1 | own | `s1` | - | `virtual void s1(egf::`<br>`EntityID)` |
| 2 | own | `s2` | - | `virtual void s2(egf::`<br>`EntityID)` |
| 3 | own | `s3` | - | `virtual void s3(MS2Ptr<`<br>`CProxyGameObject>)` |
| 4 | own | `s4` | - | `virtual void s4(MS2Ptr<`<br>`CProxyGameObject>)` |
| 5 | own | `s5` | - | `virtual void s5(MS2Ptr<`<br>`CProxyGameObject>, int)` |

## Unk_EwActorSlots

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uileveluppackagewidgetdialog.cpp:90` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 75 | own | `MS2_EW_SLOTS` | - | `#define MS2_EW_SLOTS(a, b, c, d, e)`<br>`virtual void vfunc_##a(); virtual`<br>`void vfunc_##b(); virtual void`<br>`vfunc_##c(); \ virtual void`<br>`vfunc_##d(); virtual void`<br>`vfunc_##e(); MS2_EW_SLOTS` |
| 76 | own | `vfunc_76` | - | `virtual void vfunc_76()` |
| 77 | own | `vfunc_77` | - | `virtual void vfunc_77()` |
| 78 | own | `vfunc_78` | - | `virtual unsigned short vfunc_78()` |

## Unk_EwRoot

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uileveluppackagewidgetdialog.cpp:67` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_EwSelf

**class** · size unknown · bases `PC` (source) · vftable unknown · source `src/ms2/client/ms2/uileveluppackagewidgetdialog.cpp:104` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_ExpActor

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/getexp.cpp:78` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `GetClassInfo` | - | `virtual void* GetClassInfo()` |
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
| 18 | own | `GetPosition` | - | `virtual Vector3 GetPosition()` |

*Other unit-local views:* `src/ms2/client/ms2/uiexpbar.cpp:60`

## Unk_ExpCfgData

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiexpbar.cpp:44` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[8]` |  |
| - | `unsigned char` | `m_bShowPoint` |  |

## Unk_ExpEntity

**class** · size unknown · bases `ASGameEntity` (source) · vftable unknown · source `src/ms2/client/ms2/uiexpbar.cpp:65` · status partial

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

## Unk_ExpGlobals

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiexpbar.cpp:36` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0000[0x6b00]` |  |
| - | `Unk_ExpCfg` | `m_6b00` |  |

## Unk_ExProxyData

**class** · size unknown · bases `Unk_UserProxyItemData` (source) · vftable unknown · source `src/ms2/client/ms2/uiitemextractionscrolldialog.cpp:53` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8(CInputStream&`<br>`stream)` |

## Unk_ExpTarget

**struct** · size 0x70 (pin) · vftable unknown · source `src/ms2/client/ms2/getexp.cpp:113` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CString` | `m_strName` |  |
| +0x08 | `int` | `m_nOwnerId` |  |
| - | `int` | `m_pad_0c` |  |
| +0x10 | `efd::SmartPointer<NiAVObject>` | `m_spNode` | (0x1409fabf0) |
| - | `__int64 m_pad_18, m_pad_20, m_pad_28,`<br>`m_pad_30, m_pad_38, m_pad_40,`<br>`m_pad_48, m_pad_50, m_pad_58,`<br>`m_pad_60,` | `m_pad_68` |  |

*Other unit-local views:* `src/ms2/client/ms2/state.cpp:214`

## Unk_ExpUiScale

**class** · size unknown · bases `GFxManager` (source) · vftable unknown · source `src/ms2/client/ms2/uimassiveevent.cpp:29` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_FactoryItem

**struct** · size unknown · bases `CItemData` (source) · vftable unknown · source `src/ms2/client/ms2/itemcustomizecontroller_1b.cpp:37` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_FactoryPlayer

**struct** · size unknown · bases `PC` (source) · vftable unknown · source `src/ms2/client/ms2/itemcustomizecontroller_1b.cpp:54` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_FallAnimSvc

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/statefall.h:16` · status stub

flags: placeholder-name, size-unknown, no-fields

## Unk_FallConsts

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/statefall.cpp:45` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x48e8]` |  |
| - | `Unk_FallScale` | `m_scale` |  |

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
| 22 | own | `vfunc_22` | `0x14123c3a0` | `virtual void vfunc_22(`<br>`efd::Point3 kPos)` |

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

**class** · size unknown · bases `PCBase` (source) · vftable unknown · source `src/ms2/client/ms2/functioncubeobject.cpp:1097` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_FcAnimRow

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/functioncubeobject.cpp:1425` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x50]` |  |
| +0x50 | `CString` | `m_strName` | animation / model name |
| +0x58 | `void*` | `m_pFx` |  |
| - | `char` | `m_pad_60[4]` |  |
| +0x64 | `Vector3` | `m_vOffset` |  |

## Unk_FcAnimSvc

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/functioncubeobject.cpp:247` · status partial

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

*Other unit-local views:* `src/ms2/client/ms2/worldservice_1.cpp:192`

## Unk_FcBoxView

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/functioncubeobject.cpp:500` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x140ada620` | `virtual void vfunc_3(Unk_FcVec3`<br>`ptPos, Unk_FcVec3 ptDir, float`<br>`fScale)` |

## Unk_FcCellFloat

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/functioncubeobject.cpp:279` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x58]` |  |

## Unk_FcCellInt

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/functioncubeobject.cpp:277` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x58]` |  |

## Unk_FcCellStr

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/functioncubeobject.cpp:278` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x58]` |  |

## Unk_FcConstF

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/functioncubeobject.cpp:281` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[8]` |  |

## Unk_FcConstTable

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/functioncubeobject.cpp:282` · status partial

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

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/functioncubeobject.cpp:2263` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x10c]` |  |
| - | `int` | `m_n10c` |  |

## Unk_FcEquipSet

**class** · size unknown · bases `CEquipment` (source) · vftable unknown · source `src/ms2/client/ms2/functioncubeobject.cpp:2264` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_FcHmInfo

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/functioncubeobject.cpp:1146` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0xf8]` |  |
| +0xf8 | `int` | `m_nF8` |  |
| +0xfc | `int` | `m_nFC` |  |
| +0x100 | `int` | `m_nItemId` |  |

## Unk_FcItemRow

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/functioncubeobject.cpp:184` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_18` | (the store id<br>OpenObjectStore resets) |
| - | `char` | `m_pad_20[0xe0]` |  |
| +0x100 | `MS2Ptr<Unk_FcItemText>` | `m_spText` |  |

## Unk_FcItemSvc

**class** · size unknown · bases `Unk_FcRefObj` (source) · vftable unknown · source `src/ms2/client/ms2/functioncubeobject.cpp:202` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_FcItemSvcPtr

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/functioncubeobject.cpp:206` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_FcItemSvc*` | `m_p` |  |

## Unk_FcItemText

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/functioncubeobject.cpp:178` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_18[0x28]` |  |

## Unk_FcMasteryRow

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/functioncubeobject.cpp:1138` · status partial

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

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/functioncubeobject.cpp:169` · status partial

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

**struct** · size 0x70 (comment) · vftable unknown · source `src/ms2/client/ms2/functioncubeobject.cpp:225` · status full

flags: placeholder-name, unit-local-view

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CString` | `m_strName` |  |
| +0x08 | `int` | `m_nType` |  |
| +0x0c | `int` | `m_nPad0c` |  |

## Unk_FcSp16

**struct** · size 0x18 (comment) · vftable unknown · source `src/ms2/client/ms2/functioncubeobject.cpp:1130` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[16]` |  |

## Unk_FcSp24

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/functioncubeobject.cpp:1132` · status partial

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

*Other unit-local views:* `src/ms2/client/ms2/worldservice_1.cpp:186`

## Unk_FcUseInfo

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/client/ms2/mypc.cpp:645` · status full

flags: placeholder-name, unit-local-view

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CStringA` | `m_strKey` |  |
| +0x08 | `int` | `m_nFlag` | (written as a byte) |

*Other unit-local views:* `src/ms2/client/ms2/functioncubeobject.cpp:266`, `src/ms2/client/ms2/statenurturing.cpp:89`

## Unk_FcVec3

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/functioncubeobject.cpp:499` · status partial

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

**class** · size unknown · bases `UIDialog` (source) · vftable unknown · source `src/ms2/client/ms2/uifittingdolldialog.cpp:53` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_FdPlot

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uifittingdolldialog.cpp:91` · status partial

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

**struct** · size 0x88 (pin) · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/magicdata.cpp:1170` · status full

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

---
[Class Atlas](Class-Atlas) · [Class Atlas - client-ms2](Class-Atlas---client-ms2)

