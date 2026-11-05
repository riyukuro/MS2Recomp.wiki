# Client gameplay (src/ms2/client/ms2) (U - U)

[Class Atlas](Class-Atlas) · [Class Atlas - client-ms2](Class-Atlas---client-ms2) · 445 classes.

The vftable tables are the exe RTTI slot tables, one per subobject offset. `In source` is yes when the target VA is an explicit source slot address or the symbol names a virtual declared by the source class. Source virtual declarations are kept on their own table; inherited slots are not repeated.

## Unk_TcSlots

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/statetaxicalldata.cpp:90` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 20 | own | `MS2_TC_SLOTS` | - | `#define MS2_TC_SLOTS(a, b, c, d, e)`<br>`virtual void vfunc_##a(); virtual`<br>`void vfunc_##b(); virtual void`<br>`vfunc_##c(); \ virtual void`<br>`vfunc_##d(); virtual void`<br>`vfunc_##e(); MS2_TC_SLOTS` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22(Vector3`<br>`kPos)` |

## Unk_TcStrings

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/statetaxicalldata.cpp:52` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x368]` |  |
| +0x368 | `CString` | `m_strCall` |  |
| +0x370 | `CString` | `m_strArrive` |  |
| +0x378 | `CString` | `m_strLeave` |  |
| - | `char` | `m_pad_380[8]` |  |
| +0x388 | `CString` | `m_strBestCall` |  |
| +0x390 | `CString` | `m_strBestArrive` |  |
| +0x398 | `CString` | `m_strBestLeave` |  |

## Unk_TcUi

**class** · size unknown · bases `CUIService` (source) · vftable unknown · source `src/ms2/client/ms2/uitalkcinematic.cpp:105` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_TcValueApi

**class** · size unknown · bases `AdditionalCliList` (source) · vftable unknown · source `src/ms2/client/ms2/ms2clientplatformtencent.cpp:67` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_TcWedding

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uitalkcinematic.cpp:823` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x18]` |  |
| - | `unsigned` | `m_18` |  |

## Unk_TcXform

**struct** · size 0x34 (pin) · vftable unknown · source `src/ms2/client/ms2/statetaxicalldata.cpp:103` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_TcRot` | `m_rotate` |  |
| - | `float` | `m_afTranslate[3]` |  |
| - | `float` | `m_fScale` |  |

## Unk_TdXY

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiadpushlimiteddialog.cpp:91` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float x,` | `y` |  |

## Unk_TeCubeService

**class** · size unknown · bases `CubeMapInformationService` (source) · vftable unknown · source `src/ms2/client/ms2/uitriggereditordialog.cpp:117` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const efd::ClassID` | `CLASS_ID` |  |

## Unk_TeFramework

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uitriggereditordialog.cpp:122` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `efd::ServiceManagerPtr` | `manager` |  |

## Unk_TeRequest

**struct** · size 0x70 (pin) · vftable unknown · source `src/ms2/client/ms2/taileffectobject.cpp:46` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CString` | `m_strName` | effect path |
| +0x08 | `int` | `m_nOwnerId` |  |
| - | `int` | `m_nPad_0c` |  |
| +0x10 | `void*` | `m_spNode` | node smart pointer slot |
| +0x18 | `NiTransform*` | `m_pTransform` | placement for fire-and-forget<br>effects |
| - | `char` | `m_pad_20[0x70 - 0x20]` |  |

## Unk_TeScript

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uitriggereditordialog.cpp:138` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_TexColor

**struct** · size 0x4 (pin) · bases `efd::ColorA_UInt8` (source) · vftable unknown · source `src/ms2/client/ms2/textureutil.cpp:113` · status full

flags: placeholder-name, unit-local-view

## Unk_TexSizeKey

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/ms2texturedensityprocessor.h:13` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_nWidth` |  |
| - | `int` | `m_nHeight` |  |

## Unk_TexSlot

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/ms2texturedensityprocessor.h:21` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `efd::SmartPointer<NiTexture>` | `m_spTexture` |  |
| - | `unsigned` | `m_nFilterMode` |  |

## Unk_TextFilter

**class** · size unknown · bases `CServerStringGroup` (source) · vftable unknown · source `src/ms2/client/ms2/scenestatemulti.cpp:145` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/triggerservice.cpp:183`, `src/ms2/client/ms2/uiitemeventopenboxdialog.cpp:70`

## Unk_TextureFrame

**struct** · size 0x18 (pin) · vftable unknown · source `src/ms2/client/ms2/textureanimationdata.h:29` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CString` | `m_strFile` | "file" |
| +0x08 | `CString` | `m_strControl` | "control" |
| +0x10 | `int` | `m_nDelay` | "delay" |

## Unk_TfBanConfig

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiitemenchanttransformdialog.cpp:78` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[8]` |  |
| - | `Unk_14025e7b0` | `m_8` |  |

## Unk_TfInventory

**class** · size unknown · bases `Unk_Inventory` (source) · vftable unknown · source `src/ms2/client/ms2/uiitemenchanttransformdialog.cpp:64` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_ThFlags

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/texttohtml.cpp:207` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x30]` |  |
| - | `bool` | `m_30` |  |

## Unk_ThHallRef

**class** · size 0x10 (pin) · vftable unknown · source `src/ms2/client/ms2/texttohtml.cpp:223` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_0` |  |
| - | `void*` | `m_8` |  |

## Unk_ThItemRec

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/texttohtml.cpp:111` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x290]` |  |
| - | `CStringW` | `m_290` |  |
| - | `char` | `m_pad298[0x18]` |  |
| - | `Unk_CommandArgs` | `m_2b0` |  |

## Unk_ThMsg

**struct** · size 0x58 (pin) · vftable unknown · source `src/ms2/client/ms2/texttohtml.cpp:67` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned __int64` | `m_0` | the sender account id |
| - | `unsigned __int64` | `m_8` | the sender character id |
| - | `CStringW` | `m_10` | the sender name |
| - | `unsigned __int64` | `m_18` |  |
| - | `int` | `m_20` | the chat kind |
| - | `int` | `m_24` |  |
| - | `unsigned __int64` | `m_28` |  |
| - | `int` | `m_30` |  |
| - | `int` | `m_34` | the flag that switches to the own colour |
| - | `unsigned __int64` | `m_38` |  |
| - | `unsigned __int64` | `m_40` |  |
| - | `int` | `m_48` |  |
| - | `int` | `m_4c` | tested by FUN_141842770 |
| - | `int` | `m_50` | the item id of a megaphone |
| - | `int` | `m_54` |  |

## Unk_ThPc

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/texttohtml.cpp:121` · status partial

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
| 77 | own | `vfunc_77` | - | `virtual CStringW vfunc_77()` |

## Unk_ThRoomRef

**class** · size 0x10 (pin) · vftable unknown · source `src/ms2/client/ms2/texttohtml.cpp:214` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_0` |  |
| - | `void*` | `m_8` |  |

## Unk_ThWedding

**struct** · size 0x28 (pin) · vftable unknown · source `src/ms2/client/ms2/texttohtml.cpp:88` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned __int64` | `m_0` |  |
| - | `unsigned` | `m_8` | hall id |
| - | `int` | `m_c` | room id |
| - | `unsigned __int64` | `m_10` | the time |
| - | `CStringW` | `m_18` |  |
| - | `CStringW` | `m_20` |  |

## Unk_TimerCfg

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uitimerdialog.cpp:26` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x2f0]` |  |
| - | `CString` | `m_strEffect` |  |

## Unk_TiXmlElement

**class** · size 0x90 (comment) · vftable unknown · source `src/ms2/client/ms2/editcameramode.cpp:60` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x90]` |  |

## Unk_TList

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/cameramode.cpp:53` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad_00` |  |
| +0x08 | `Node*` | `m_pHead` |  |

*Nested types:* `Node`

## Unk_TlsSlot

**class** · size 0x4 (pin) · vftable unknown · source `src/ms2/client/ms2/textureutil.cpp:76` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `DWORD` | `m_dwIndex` |  |

## Unk_TnScript

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uitoplayernotify.cpp:26` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_ToolCallback

**class** · size 0x8 (pin) · vftable unknown · source `src/ms2/client/ms2/tooltreenodesdialog.h:24` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_ToolCallbackImpl*` | `m_pImpl` |  |

## Unk_ToolCallbackImpl

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/tooltreenodesdialog.h:15` · status partial

flags: placeholder-name, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~Unk_ToolCallbackImpl` | - | `virtual`<br>`~Unk_ToolCallbackImpl()` |
| 1 | own | `Clone` | - | `virtual`<br>`Unk_ToolCallbackImpl*`<br>`Clone()` |
| 2 | own | `Call` | - | `virtual void Call(CString`<br>`strText)` |

## Unk_ToolDummyRow

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/toolcolorlistbox.cpp:312` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CEffectDummy` | `m_dummy` |  |
| +0x50 | `CString` | `m_strTool` |  |
| +0x58 | `int` | `m_nTool` |  |

## Unk_TooltipBreakTable

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/astooltip_local.h:234` · status stub

flags: placeholder-name, size-unknown

## Unk_TooltipConfigPaths

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/astooltip_local.h:36` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0xc8]` |  |
| +0xc8 | `CString` | `m_strUgcMovie` |  |

## Unk_TooltipQuestHolder

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/astooltip_local.h:331` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_00[0x10]` |  |
| +0x10 | `Unk_TooltipQuestState` | `m_quests` |  |

## Unk_TooltipQuestState

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/astooltip_local.h:330` · status stub

flags: placeholder-name, size-unknown

## Unk_TpClip

**class** · size unknown · bases `ASMovieClip` (source) · vftable unknown · source `src/ms2/client/ms2/uitokenpocketdialog.cpp:27` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_TpComp

**class** · size unknown · bases `ASUIComponent` (source) · vftable unknown · source `src/ms2/client/ms2/uitokenpocketdialog.cpp:28` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_TpInput

**class** · size unknown · bases `ASTextInput` (source) · vftable unknown · source `src/ms2/client/ms2/uitextpreviewdialog.cpp:28` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_TpsKeys

**class** · size unknown · bases `CInputKeyHandler` (source) · vftable unknown · source `src/ms2/client/ms2/uitalkpanelsettingdialog.cpp:56` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_TradeDialog

**class** · size unknown · bases `UIDialog` (source) · vftable unknown · source `src/ms2/client/ms2/trademanagerex_1.cpp:53` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_178[0x28]` |  |
| +0x1a0 | `CStringW` | `m_strPartner` |  |

## Unk_TradeInventory

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/trademanagerex_1.cpp:65` · status partial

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
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17(CItem* pItem)` |
| 18 | own | `vfunc_18` | - | `virtual void vfunc_18(CItem* pItem)` |

## Unk_TradeItemTable

**class** · size 0x58 (pin) · vftable unknown · source `src/ms2/client/ms2/trademanagerex.h:91` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nSlots` |  |
| +0x08 | `ATL::CRBMap<__int64, MS2Ptr<CItem> >` | `m_byUid` |  |
| +0x38 | `ATL::CAtlArray<MS2Ptr<CItem> >` | `m_bySlot` |  |

## Unk_TradeOptions

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/trademanagerex_1.cpp:40` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_pad_00` |  |
| - | `bool` | `m_bRefuseTrade` |  |

## Unk_TrgFramework

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/triggercli.cpp:78` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `efd::ServiceManagerPtr` | `manager` |  |

## Unk_TrgNewTag

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/triggercli.h:29` · status stub

flags: placeholder-name, size-unknown

## Unk_TrgObject

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/triggercli.cpp:62` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad00[0xb4]` |  |
| +0xb4 | `int` | `m_nItemId` |  |

## Unk_TrgPtr

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/triggercli.h:35` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_00` |  |
| - | `T*` | `m_p` |  |

## Unk_TrgService

**class** · size unknown · bases `efd::ISystemService` (source) · vftable unknown · source `src/ms2/client/ms2/triggercli.cpp:73` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const efd::ClassID` | `CLASS_ID` |  |

## Unk_TrigArg

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/triggeractioncli.h:150` · status partial

flags: placeholder-name, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual bool vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual unsigned char vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual int vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual int vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual int vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual float vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual CStringA vfunc_6()` |

## Unk_TrigCamStep

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/triggerservice.h:37` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_nObject` |  |
| - | `int` | `m_bStart` |  |

## Unk_TriggerEvent

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/triggeractioncli.h:161` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_00` |  |
| - | `Unk_TrigArg` | `m_arg` | +8 |

## Unk_TriggerTimerCfg

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uitriggertimerdialog.cpp:38` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x2f0]` |  |
| - | `CString` | `m_strEffect` |  |

## Unk_TrigHandle

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/triggerservice.h:47` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_n` |  |

## Unk_TrigHintUI

**class** · size unknown · bases `UITriggerTimerDialog` (source) · vftable unknown · source `src/ms2/client/ms2/triggerservice.cpp:150` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_TrigPvpDlg

**class** · size unknown · bases `UIPvPObserverDialog` (source) · vftable unknown · source `src/ms2/client/ms2/triggerservice.cpp:176` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_TrigSvcFxReq

**struct** · size 0x70 (pin) · vftable unknown · source `src/ms2/client/ms2/triggerservice.cpp:94` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CStringA` | `m_strName` | +0 |
| - | `int` | `m_nOwnerId` | +8 |
| - | `int` | `m_pad_0c` |  |
| +0x10 | `void*` | `m_pSlot10` |  |
| +0x18 | `Unk_TrigFxXform*` | `m_pXform` |  |
| +0x20 | `void*` | `m_apPad20[10]` | (pointer-typed so the stack copy<br>is not a /GS buffer) |

## Unk_TrigTalkUI

**class** · size unknown · bases `UISidePopupTalk` (source) · vftable unknown · source `src/ms2/client/ms2/triggerservice.cpp:152` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_TwoLists

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/bosstargetcamera.cpp:396` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x18]` |  |
| - | `Unk_ListA` | `m_18` |  |
| - | `char` | `m_pad2[0x1f]` |  |
| - | `Unk_ListB` | `m_38` |  |

## Unk_UabColor3

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiavatarbase.cpp:2087` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float` | `x` |  |
| - | `float` | `y` |  |
| - | `float` | `z` |  |

## Unk_UabColorElem

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiavatarbase.cpp:2079` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad_00` |  |
| - | `ItemColorEx*` | `m_p` |  |

## Unk_UabPoint

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiavatarbase.cpp:117` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `x` |  |
| - | `int` | `y` |  |

## Unk_UbBoxView

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/ugcballobject.cpp:40` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x140ada620` | `virtual void vfunc_3(NiPoint3`<br>`ptPos, NiPoint3 ptDir, float fScale)` |

## Unk_UbPoint

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/ugcballobject.cpp:36` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float x, y,` | `z` |  |

## Unk_UbTag

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/ugcballobject.h:18` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad_00[12]` |  |
| +0x60 | `Vector3` | `m_ptPos` |  |

## Unk_UcCfg

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uicommon.cpp:1247` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0000[0x5338]` |  |
| - | `Unk_UcCfgInt` | `m_5338` |  |
| - | `Unk_UcCfgInt` | `m_5390` |  |
| - | `Unk_UcCfgInt` | `m_53e8` |  |
| - | `Unk_UcCfgInt` | `m_5440` |  |
| - | `Unk_UcCfgInt` | `m_5498` |  |
| - | `Unk_UcCfgInt` | `m_54f0` |  |
| +0x5548 | `Unk_UcCfgInt` | `m_5548` |  |
| - | `char` | `m_pad_55a0[0xd2f8 - 0x55a0]` |  |
| - | `Unk_UcCfgStr` | `m_d2f8` |  |
| +0xd358 | `Unk_UcCfgInt` | `m_d358` |  |

## Unk_UccGuildDlg

**struct** · size unknown · bases `Unk_UccGuildDlgHead`, `Unk_UccGuildDlgListener` (source) · vftable unknown · source `src/ms2/client/ms2/usercommandcli.cpp:1989` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_UccGuildDlgHead

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/usercommandcli.cpp:1987` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_00[0x18]` |  |

## Unk_UccGuildDlgListener

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/usercommandcli.cpp:1988` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_00` |  |

## Unk_UcCubeSvc

**class** · size unknown · bases `CubeMapInformationService` (source) · vftable unknown · source `src/ms2/client/ms2/uicommon.cpp:234` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_UcFlags

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uicommon.cpp:1949` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_p0` |  |
| - | `Unk_UcFlag` | `flags` |  |

## Unk_UcGuildObj

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uicommon.cpp:499` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad_00` |  |
| - | `void*` | `m_pad_08` |  |
| - | `void*` | `m_pad_10` |  |
| - | `void*` | `m_pad_18` |  |
| +0x20 | `__int64` | `m_nGuildId` |  |
| - | `void*` | `m_pad_28` |  |
| - | `void*` | `m_pad_30` |  |
| - | `void*` | `m_pad_38` |  |
| - | `void*` | `m_pad_40` |  |
| - | `void*` | `m_pad_48` |  |
| - | `void*` | `m_pad_50` |  |
| +0x58 | `int` | `m_nPlotX` | home plot of the guild |
| - | `int` | `m_nPlotY` |  |
| +0x60 | `int` | `m_nPlotZ` |  |

## Unk_UcGuildSvc

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uicommon.cpp:511` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad_00` |  |
| - | `CGuildInfo` | `m_info` |  |

## Unk_UcItemData

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uicommon.cpp:1166` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad_00[0x52]` |  |
| +0x290 | `CStringW` | `m_strType` |  |
| - | `void*` | `m_pad_298` |  |
| - | `void*` | `m_pad_2a0` |  |
| - | `void*` | `m_pad_2a8` |  |
| +0x2b0 | `Unk_CommandArgs` | `m_args` |  |

## Unk_UcItemExtra

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/uicommon.cpp:1980` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad_18` |  |
| - | `void*` | `m_pad_20` |  |
| +0x28 | `MS2Ptr<CItemEnchantInfo>` | `m_spEnchant` |  |

## Unk_UcMapData

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/uicommon.cpp:246` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad_18` |  |
| - | `void*` | `m_pad_20` |  |
| - | `void*` | `m_pad_28` |  |
| - | `void*` | `m_pad_30` |  |
| - | `void*` | `m_pad_38` |  |
| - | `void*` | `m_pad_40` |  |
| - | `void*` | `m_pad_48` |  |
| - | `void*` | `m_pad_50` |  |
| - | `int` | `m_nField58` |  |
| +0x5c | `int` | `m_nField5c` |  |

## Unk_UcPCInfo

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uicommon.cpp:257` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad_00` |  |
| - | `void*` | `m_pad_08` |  |
| - | `void*` | `m_pad_10` |  |
| - | `int` | `m_pad_18` |  |
| +0x1c | `int` | `m_nField1c` |  |

## Unk_UcProxyRef

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uicommon.cpp:524` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_unk_00` |  |
| - | `CProxyGameObject*` | `m_p` |  |

## Unk_UcRegionRec

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uicommon.cpp:1473` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad_00` |  |
| +0x08 | `CStringW` | `m_strName` |  |
| - | `void*` | `m_pad_10` |  |
| +0x18 | `CString` | `m_strEmblem` |  |

## Unk_UcSceneObj

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uicommon.cpp:1923` · status partial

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

## Unk_UcServerRec

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uicommon.cpp:1465` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad_00` |  |
| - | `void*` | `m_pad_08` |  |
| - | `void*` | `m_pad_10` |  |
| - | `void*` | `m_pad_18` |  |
| +0x20 | `CStringW` | `m_strName` |  |
| +0x28 | `CString` | `m_strIcon` |  |

## Unk_UcUiMgr

**class** · size unknown · bases `CUIService` (source) · vftable unknown · source `src/ms2/client/ms2/uicommon.cpp:642` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_UfDirRet

**struct** · size unknown · bases `efd::Point3` (source) · vftable unknown · source `src/ms2/client/ms2/stateusefurnituredata.cpp:107` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_UfUseInfo

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/stateusefurnituredata.cpp:79` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CString` | `m_strId` |  |
| +0x08 | `int` | `m_nCount` |  |
| - | `int` | `m_nPad0c` |  |

## Unk_UgcAvatarService

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/itemugcmesh.cpp:209` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `v00` | - | `virtual void v00()` |
| 1 | own | `v01` | - | `virtual void v01()` |
| 2 | own | `v02` | - | `virtual void v02()` |
| 3 | own | `v03` | - | `virtual void v03()` |
| 4 | own | `v04` | - | `virtual void v04()` |
| 5 | own | `v05` | - | `virtual void v05()` |
| 6 | own | `v06` | - | `virtual void v06()` |
| 7 | own | `v07` | - | `virtual void v07()` |
| 8 | own | `v08` | - | `virtual void v08()` |
| 9 | own | `v09` | - | `virtual void v09()` |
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
| 25 | own | `v25` | - | `virtual void v25()` |
| 26 | own | `Refresh` | - | `virtual void Refresh(unsigned`<br>`nCharacterId)` |

## Unk_UgcCell

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uicubeugchead.h:8` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int x, y,` | `z` |  |

## Unk_UgcClientPaths

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/ugcmanager_1.cpp:56` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad[0xd8 / 8]` |  |
| +0xd8 | `CString` | `m_strCaptureFile` |  |

*Other unit-local views:* `src/ms2/client/ms2/ugcmanager_4.cpp:113`

## Unk_UgcColor

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/itemugcmesh.cpp:196` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_rg` | NiColor-like 12-byte value (FUN_141b6dea0 copies 12<br>bytes); |
| - | `float` | `m_b` | the pointer member keeps the local out of /GS like the<br>exe |

## Unk_UgcCubeMgr

**class** · size unknown · bases `CUgcManager` (source) · vftable unknown · source `src/ms2/client/ms2/avatarcube.cpp:46` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_UgcCubeService

**class** · size unknown · bases `efd::ISystemService` (source) · vftable unknown · source `src/ms2/client/ms2/ugcmanager_2.cpp:162` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const efd::ClassID` | `CLASS_ID` |  |

## Unk_UgcDesc

**struct** · size unknown · bases `ItemModelData` (source) · vftable unknown · source `src/ms2/client/ms2/itemugcmesh.cpp:182` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_UgcEventDispatcher

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/ugcmanager_2.cpp:177` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~Unk_UgcEventDispatcher` | - | `virtual`<br>`~Unk_UgcEventDispatcher(`<br>`)` |
| 1 | own | `OnProfileImage` | - | `virtual void`<br>`OnProfileImage(__int64`<br>`characterId, CString`<br>`strPath)` |
| 2 | own | `OnItemIcon` | - | `virtual void OnItemIcon(`<br>`__int64 itemUid, CString`<br>`strPath)` |
| 3 | own | `OnCallBackIcon` | - | `virtual void`<br>`OnCallBackIcon(`<br>`UgcItemIcon::`<br>`CallBackData* pData,`<br>`const CString& strPath)` |

## Unk_UgcEventHub

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/ugcmanager_4.cpp:359` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1(__int64`<br>`characterId, CString strUrl)` |

## Unk_UgcExtra

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/itemugcmesh.cpp:94` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x18]` |  |
| +0x18 | `int` | `m_nType` |  |

## Unk_UgcFileResult

**struct** · size 0x20 (pin) · vftable unknown · source `src/ms2/client/ms2/ugcmanager.h:123` · status full

flags: placeholder-name, assumed-names

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nResult` | 0 = success, else an error code |
| +0x08 | `CStringW` | `m_strName` |  |
| +0x10 | `CStringW` | `m_strPath` |  |
| +0x18 | `int` | `m_bTemporary` |  |

## Unk_UgcFramework

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/ugcmanager_2.cpp:168` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `efd::ServiceManagerPtr` | `manager` |  |

## Unk_UgcImageData

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uiugcbannerdialog.cpp:81` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/uiugcimageuploaddialog.cpp:50`

## Unk_UgcItemData

**struct** · size unknown · bases `CItemData` (source) · vftable unknown · source `src/ms2/client/ms2/itemugcmesh.cpp:74` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_UgcLook

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/itemugcmesh.cpp:580` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x3c]` |  |
| +0x3c | `unsigned` | `m_aColor[2]` |  |

## Unk_UgcMode

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiugcextracndialog.cpp:93` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_0` |  |
| - | `unsigned char` | `m_1` |  |
| - | `unsigned char` | `m_2` |  |

## Unk_UgcPartInfo

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/itemugcmesh.cpp:124` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x48]` |  |
| +0x48 | `int` | `m_nSlot` |  |
| - | `char` | `m_pad4c[0x118 - 0x4c]` |  |
| +0x118 | `std::map<CString, CString>` | `m_names` |  |

## Unk_UgcPathConfig

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiugcitemeditdialog.cpp:162` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0xd8]` |  |
| +0xd8 | `CString` | `m_strUploadDir` |  |

## Unk_UgcPlace

**class** · size unknown · bases `CubeMapInformationService` (source) · vftable unknown · source `src/ms2/client/ms2/uiugcextracndialog.cpp:94` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_UgcPlatform

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/ugcmanager_2.cpp:215` · status partial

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
| 47 | own | `SetShopBanner` | - | `virtual void SetShopBanner(`<br>`CString strKey, CString strPath)` |

*Other unit-local views:* `src/ms2/client/ms2/ugcmanager_4.cpp:313`

## Unk_UgcPlayer

**struct** · size unknown · bases `Unk_UgcPlayerVtbl` (source) · vftable unknown · source `src/ms2/client/ms2/itemugcmesh.cpp:233` · status partial

flags: placeholder-name, unit-local-view, size-unknown

*Other unit-local views:* `src/ms2/client/ms2/ugcmanager_2.cpp:128`

## Unk_UgcPlayerVtbl

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/itemugcmesh.cpp:223` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `UGC_VSLOT10` | - | `UGC_VSLOT10() UGC_VSLOT10(1)`<br>`UGC_VSLOT10(2) UGC_VSLOT10(3)`<br>`UGC_VSLOT10(4) UGC_VSLOT10(5)`<br>`UGC_VSLOT10(6) UGC_VSLOT10(7)`<br>`UGC_VSLOT10(8) UGC_VSLOT10(9)`<br>`UGC_VSLOT10(10) UGC_VSLOT10(11)` |

## Unk_UgcPosePt

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/itemugcmesh.cpp:99` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float x, y,` | `z` |  |

## Unk_UgcProxy

**struct** · size unknown · bases `CItemExtraData` (source) · vftable unknown · source `src/ms2/client/ms2/itemugcmesh.cpp:104` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad64[0x74 - 0x64]` |  |

## Unk_UgcRawHead

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/itemugcmesh.cpp:1344` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char*` | `m_p` |  |

## Unk_UgcRoot

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/itemugcmesh.cpp:135` · status partial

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
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | - | `virtual NiAVObject* vfunc_18(const`<br>`char* szName)` |

## Unk_UgcScript

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uiugcbannerdialog.cpp:73` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/uiugcimageuploaddialog.cpp:43`

## Unk_UgcShot

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiugcextracndialog.cpp:33` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual int vfunc_2()` |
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
| 54 | own | `vfunc_54` | - | `virtual int vfunc_54(CStringW strA,`<br>`CStringW strB, int nMode, CStringW`<br>`strPath)` |

## Unk_UgcStock

**class** · size unknown · bases `CUGCMapItem` (source) · vftable unknown · source `src/ms2/client/ms2/ugccubepalette.cpp:90` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_UgcTextureCache

**class** · size unknown · bases `CNifLoadingService` (source) · vftable unknown · source `src/ms2/client/ms2/ugcmanager_1.cpp:45` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_UgcUpdatable

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiugcextracndialog.cpp:106` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1(float fTime)` |

## Unk_UgcWearer

**class** · size unknown · bases `PC` (source) · vftable unknown · source `src/ms2/client/ms2/ugcmanager_4.cpp:292` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_UhCameraView

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/ugchomebgdata.cpp:71` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x118]` |  |
| +0x118 | `MS2Ptr<CCameraMode>` | `m_mode` |  |

## Unk_UhpConfig

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiugchousingpointdialog.cpp:74` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[8]` |  |
| - | `Unk_UhpBlockFlags` | `m_flags` |  |

## Unk_UhpHome

**class** · size unknown · bases `CubeMapInformationService` (source) · vftable unknown · source `src/ms2/client/ms2/uiugchousingpointdialog.cpp:61` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_UhSetting

**struct** · size 0x3 (pin) · vftable unknown · source `src/ms2/client/ms2/ugchomebgdata.h:59` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_nBg` |  |
| - | `unsigned char` | `m_nLight` |  |
| - | `unsigned char` | `m_nCamera` |  |

## Unk_UisDlgPeek

**struct** · size unknown · bases `UIDialog` (source) · vftable unknown · source `src/ms2/client/ms2/uiservice.cpp:2876` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_UisInfo

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiservice.cpp:667` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_unk00[8]` |  |
| - | `float` | `m_fValue` |  |

## Unk_UisLog

**class** · size unknown · bases `CCrashManager` (source) · vftable unknown · source `src/ms2/client/ms2/uiservice.cpp:1857` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_UisLogger

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiservice.h:95` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x10]` |  |

## Unk_UisMap

**struct** · size 0x48 (pin) · vftable unknown · source `src/ms2/client/ms2/uiservice.h:79` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x48]` |  |

## Unk_UisMovie

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiservice.cpp:222` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_unk08[0x10]` |  |
| +0x18 | `Unk_UisMovieSlot` | `m_slot` |  |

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
| 37 | own | `vfunc_37` | - | `virtual bool vfunc_37(float x, float y,`<br>`int n, int m)` |

## Unk_UisMovieMgrCb

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiservice.cpp:3035` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_unk00[0x108]` |  |

## Unk_UisMovieObj

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiservice.cpp:206` · status partial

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
| 49 | own | `vfunc_49` | - | `virtual Unk_UisRootsOwner* vfunc_49()` |

## Unk_UisPtr8

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiservice.h:86` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[8]` |  |

## Unk_UisRef

**struct** · size 0x20 (comment) · vftable unknown · source `src/ms2/client/ms2/uiservice.cpp:379` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x20]` |  |

## Unk_UisRenderer

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiservice.cpp:3093` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual NiRenderTargetGroup* vfunc_4()` |

## Unk_UisRootsOwner

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiservice.cpp:205` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_unk00[0x20]` |  |
| - | `Unk_UisRootsSub` | `m_sub` |  |

## Unk_UisScene

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiservice.cpp:308` · status partial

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
| 62 | own | `vfunc_62` | - | `virtual int vfunc_62()` |
| 63 | own | `vfunc_63` | - | `virtual int vfunc_63()` |

## Unk_UisSingleton

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiservice.cpp:3057` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~Unk_UisSingleton` | - | `virtual ~Unk_UisSingleton()` |

## Unk_UisSlot23

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiservice.cpp:1058` · status partial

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
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23(int b)` |

## Unk_UisSlot6

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiservice.cpp:915` · status partial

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

## Unk_UisToggle

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiservice.cpp:924` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |

## Unk_UISwfEntity_25

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiavatarbase.cpp:118` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual Unk_UabPoint* vfunc_5(`<br>`Unk_UabPoint* pOut)` |

*Other unit-local views:* `src/ms2/client/ms2/uigamemenudialog.cpp:318`, `src/ms2/client/ms2/uirenderview.cpp:38`, `src/ms2/client/ms2/uiupperhuddialog.cpp:1212`

## Unk_UisWorld

**class** · size unknown · bases `WorldService` (source) · vftable unknown · source `src/ms2/client/ms2/uiservice.cpp:199` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_UmLevels

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uimanufacturedialog.cpp:111` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x5180]` |  |
| +0x5180 | `Unk_UmLevelInfo` | `m_5180` |  |

## Unk_UmMfItem

**struct** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/uimanufacturedialog.cpp:103` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_18[0x3c - 0x18]` |  |
| +0x3c | `int` | `m_3c` | the manufacture time (seconds) |

## Unk_UmPtrView

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/itemugcmesh.cpp:1306` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_0` |  |
| - | `void*` | `m_p` |  |

## Unk_UmU16Array

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/itemugcmesh.cpp:1358` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned short*` | `m_aT` |  |
| - | `unsigned` | `m_nAllocSize` |  |
| - | `unsigned` | `m_nSize` |  |

## Unk_UmWallet

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uimanufacturedialog.cpp:157` · status partial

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
| 40 | own | `vfunc_40` | - | `virtual bool vfunc_40(__int64 nAmount)` |
| 41 | own | `vfunc_41` | - | `virtual bool vfunc_41(__int64 nAmount)` |

## Unk_UpperActor

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiupperhpbar.cpp:49` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~Unk_UpperActor` | - | `virtual ~Unk_UpperActor()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void* vfunc_6()` |

*Other unit-local views:* `src/ms2/client/ms2/cameramode.cpp:23`

## Unk_UpperConfigData

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiupperhpbar.cpp:39` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_0` |  |
| - | `short` | `m_4` |  |
| - | `char` | `m_6` |  |
| - | `bool` | `m_hp` |  |
| - | `char` | `m_8` |  |
| - | `bool` | `m_buff` |  |

## Unk_UpperEvents

**class** · size unknown · bases `UIEntityEventDispatcher` (source) · vftable unknown · source `src/ms2/client/ms2/uientityeventlistener.cpp:48` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_UpperNpc

**class** · size unknown · bases `IRteWorldObject` (source) · vftable unknown · source `src/ms2/client/ms2/randomtargeteffect.h:43` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_08[0xf28 - 8]` |  |
| +0xf28 | `MS2Ptr<CRandomTargetEffect>` | `m_spEffect` |  |

## Unk_UpperPC

**class** · size unknown · bases `PC` (source) · vftable unknown · source `src/ms2/client/ms2/uiupperhpbar.cpp:57` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_UserSvc

**class** · size unknown · bases `CFeatureManager` (source) · vftable unknown · source `src/ms2/client/ms2/uiugccubepalettedialog.cpp:276` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_Utf8StringBody

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/triggeractioncli.cpp:480` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `std::string` | `m_string` |  |

## Unk_Utf8StringView

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_9.cpp:15` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `efd::utf8string::internal_string` | `m_string` |  |

## Unk_UtilArgb

**struct** · size 0xc (comment) · vftable unknown · source `src/ms2/client/ms2/util.cpp:182` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float r, g, b,` | `a` |  |

## Unk_UtilColorData

**class** · size unknown · bases `NiColorExtraData` (source) · vftable unknown · source `src/ms2/client/ms2/util.cpp:154` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_UtilConfig

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/util.cpp:891` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x60]` |  |
| - | `CStringA` | `m_kRoot` |  |

## Unk_UtilErrorDialog

**class** · size unknown · bases `CMemoryDepletionDlg` (source) · vftable unknown · source `src/ms2/client/ms2/util.cpp:99` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_UtilLogScope

**class** · size 0x10 (pin) · vftable unknown · source `src/ms2/client/ms2/util.cpp:1459` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `DWORD` | `m_dwThread` |  |
| - | `CStringA` | `m_kTag` |  |

*Other unit-local views:* `src/ms2/client/ms2/gamerankingcli.cpp:48`, `src/ms2/client/ms2/interactobject.cpp:1125`, `src/ms2/client/ms2/menteesearch.cpp:59`, `src/ms2/client/ms2/ms2.cpp:1540`, `src/ms2/client/ms2/ugcmanager_2.cpp:114`, `src/ms2/client/ms2/uiarcademaindialog.cpp:194`, `src/ms2/client/ms2/uiguilddialog.cpp:250`, `src/ms2/commonfiles/imagehttpclient.cpp:54`

## Unk_UtilObject

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/util.cpp:1129` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `s0` | - | `virtual void s0()` |
| 1 | own | `s1` | - | `virtual void s1()` |
| 2 | own | `s2` | - | `virtual void s2()` |
| 3 | own | `s3` | - | `virtual void s3()` |
| 4 | own | `s4` | - | `virtual void s4()` |
| 5 | own | `GetProperty` | - | `virtual bool GetProperty(unsigned`<br>`uId, void* pOut)` |
| 6 | own | `s6` | - | `virtual void s6()` |
| 7 | own | `GetKind` | - | `virtual int GetKind()` |

## Unk_UtilRangeEntry

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/util.cpp:1330` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x144]` |  |
| - | `float` | `m_144` |  |
| - | `float` | `m_148` |  |

## Unk_UtilSequence

**class** · size unknown · bases `NiControllerSequence` (source) · vftable unknown · source `src/ms2/client/ms2/util.cpp:161` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_UtilTransform

**struct** · size 0x34 (pin) · vftable unknown · source `src/ms2/client/ms2/util.cpp:170` · status full

flags: placeholder-name, unit-local-view

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `Unk_NiMatrix3` | `m_kRotate` |  |
| +0x24 | `NiPoint3` | `m_kTranslate` |  |
| +0x30 | `float` | `m_fScale` |  |

## Unk_UtilUInt3

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/util.cpp:197` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned x, y,` | `z` |  |

## Unk_UVPair

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/meshuvpicker.cpp:55` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned` | `m_a` |  |
| - | `unsigned` | `m_b` |  |

## Unk_UVPickerPtr

**struct** · size 0x8 (pin) · vftable unknown · source `src/ms2/client/ms2/itempickinghelper.h:57` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CMeshUVPicker*` | `m_p` |  |

## Unk_UVRect

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/client/ms2/charactermeshmerger.cpp:707` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `NiPoint2` | `m_kOffset` |  |
| - | `NiPoint2` | `m_kScale` |  |

*Other unit-local views:* `src/ms2/unnamed/unit_141073440_charactermeshmergercomdattail.cpp:167`, `src/ms2/unnamed/unit_1410799d0_charactermeshmergercomdattail2.cpp:41`

## Unk_VdMsgBox

**class** · size unknown · bases `CMsgBoxData` (source) · vftable unknown · source `src/ms2/client/ms2/uivipdialog.cpp:46` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_VdPlatform

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uivipdialog.cpp:50` · status partial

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

## Unk_Vec3

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/mouseinteract.h:15` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float x, y,` | `z` |  |

*Other unit-local views:* `src/ms2/commonfiles/commonstringtable.cpp:1455`

## Unk_Vec3Cli

**struct** · size unknown · bases `Unk_Vec3f` (source) · vftable unknown · source `src/ms2/client/ms2/fielddatacli.h:17` · status partial

flags: placeholder-name, size-unknown

## Unk_VibCubeSub

**class** · size unknown · bases `Unk_CubeHeightIndex` (source) · vftable unknown · source `src/ms2/client/ms2/entityvibrator.cpp:92` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_VibCubeSvc

**class** · size unknown · bases `CubeMapInformationService` (source) · vftable unknown · source `src/ms2/client/ms2/entityvibrator.cpp:80` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_VibEffectReq

**struct** · size 0x70 (pin) · vftable unknown · source `src/ms2/client/ms2/entityvibrator.cpp:118` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CString` | `m_name` |  |
| +0x08 | `int` | `m_type` |  |
| - | `int` | `m_pad_0c` |  |
| - | `void*` | `m_pad_10` |  |
| +0x18 | `Unk_VibXform*` | `m_pXform` |  |
| - | `void*` | `m_pad_20` |  |
| - | `void*` | `m_pad_28` |  |
| - | `void*` | `m_pad_30` |  |
| - | `void*` | `m_pad_38` |  |
| - | `void*` | `m_pad_40` |  |
| - | `void*` | `m_pad_48` |  |
| - | `void*` | `m_pad_50` |  |
| - | `void*` | `m_pad_58` |  |
| - | `void*` | `m_pad_60` |  |
| - | `void*` | `m_pad_68` |  |

*Other unit-local views:* `src/ms2/client/ms2/statemanager.cpp:922`

## Unk_VibMat

**struct** · size unknown · bases `Unk_NiMatrix3` (source) · vftable unknown · source `src/ms2/client/ms2/entityvibrator.cpp:96` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_VibNiMat

**struct** · size unknown · bases `Unk_NiMatrix3` (source) · vftable unknown · source `src/ms2/client/ms2/entityvibrator.cpp:134` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_VibParams

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/entityvibrator.cpp:60` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x18]` |  |
| - | `unsigned` | `m_18` | start time |
| - | `char` | `m_pad_1c[0x34]` |  |
| - | `Vector3` | `m_50` | impact point |

## Unk_VibrateEffectFactory

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/vibrateeffectparam.h:44` · status stub

flags: placeholder-name, size-unknown, no-fields

## Unk_VibXform

**struct** · size 0x34 (pin) · vftable unknown · source `src/ms2/client/ms2/entityvibrator.cpp:102` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_NiMatrix3` | `m_rot` |  |
| - | `NiPoint3` | `m_trans` |  |
| - | `float` | `m_scale` |  |

## Unk_VibZone

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/entityvibrator.cpp:54` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x58]` |  |
| +0x58 | `Unk_VibZoneMap` | `m_map` | model name -> effect name |

## Unk_VibZoneMap

**class** · size unknown · bases `ATL::CRBMap<CString, CString>` (source) · vftable unknown · source `src/ms2/client/ms2/entityvibrator.cpp:53` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_VtmActor

**struct** · size unknown · bases `Unk_VtmSlots16` (source) · vftable unknown · source `src/ms2/client/ms2/ms2visualtrackermanager.cpp:137` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetPosition` | - | `virtual void GetPosition(NiPoint3*`<br>`pOut)` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |

## Unk_VtmCaches

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/ms2visualtrackermanager.cpp:159` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad0[0x28]` |  |
| +0x28 | `Unk_VtmNifCount` | `m_nifs` |  |
| - | `char` | `m_pad1[0x20]` |  |
| +0x58 | `Unk_VtmTexCount` | `m_textures` |  |
| - | `char` | `m_pad2[0x70]` |  |
| +0xd8 | `int` | `m_nNifNotCache` | the debug counters: nif then<br>texture |
| - | `int` | `m_nNifForceKeep` |  |
| - | `int` | `m_nNifMySkill` |  |
| - | `int` | `m_nNifOtherSkill` |  |
| - | `int` | `m_nNifNpc` |  |
| - | `int` | `m_nNifDependTime` |  |
| +0xf0 | `int` | `m_nTexNotCache` |  |
| - | `int` | `m_nTexForceKeep` |  |
| - | `int` | `m_nTexMySkill` |  |
| - | `int` | `m_nTexOtherSkill` |  |
| - | `int` | `m_nTexNpc` |  |
| +0x104 | `int` | `m_nTexDependTime` |  |

## Unk_VtmCameraMgr

**class** · size unknown · bases `CameraMgr` (source) · vftable unknown · source `src/ms2/client/ms2/ms2visualtrackermanager.cpp:201` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_VtmCount

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/ms2visualtrackermanager.cpp:130` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pHead` |  |
| - | `unsigned __int64` | `m_nSize` |  |

## Unk_VtmMover

**struct** · size unknown · bases `Unk_VtmSlots88` (source) · vftable unknown · source `src/ms2/client/ms2/ms2visualtrackermanager.cpp:135` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetSpeed` | - | `virtual float GetSpeed()` |
| 88 | own | `vfunc_88` | - | `virtual void vfunc_88()` |
| 89 | own | `vfunc_89` | - | `virtual void vfunc_89()` |
| 90 | own | `vfunc_90` | - | `virtual void vfunc_90()` |
| 91 | own | `vfunc_91` | - | `virtual void vfunc_91()` |
| 92 | own | `vfunc_92` | - | `virtual void vfunc_92()` |
| 93 | own | `vfunc_93` | - | `virtual void vfunc_93()` |
| 94 | own | `vfunc_94` | - | `virtual void vfunc_94()` |

## Unk_VtmMovie

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/ms2visualtrackermanager.cpp:134` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x18]` |  |
| - | `efd::SmartPointer<Unk_VtmMovieView>` | `m_spView` |  |

## Unk_VtmMovieStats

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/ms2visualtrackermanager.cpp:132` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x20]` |  |
| - | `efd::SmartPointer<Unk_VtmObjectTable>` | `m_spObjects` |  |

## Unk_VtmMovieView

**struct** · size unknown · bases `Unk_VtmSlots48` (source) · vftable unknown · source `src/ms2/client/ms2/ms2visualtrackermanager.cpp:133` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 48 | own | `vfunc_48` | - | `virtual void vfunc_48()` |
| 49 | own | `vfunc_49` | - | `virtual Unk_VtmMovieStats* vfunc_49()` |

## Unk_VtmNifCount

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/ms2visualtrackermanager.cpp:157` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[8]` |  |
| - | `unsigned __int64` | `m_nCount` |  |

## Unk_VtmObjectTable

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/ms2visualtrackermanager.cpp:131` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x10]` |  |
| - | `Unk_VtmCount` | `m_items` |  |

## Unk_VtmSession

**class** · size unknown · bases `WorldService` (source) · vftable unknown · source `src/ms2/client/ms2/ms2visualtrackermanager.cpp:187` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_VtmSlots16

**struct** · size unknown · bases `Unk_VtmSlots8` (source) · vftable unknown · source `src/ms2/client/ms2/ms2visualtrackermanager.cpp:119` · status partial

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

## Unk_VtmSlots24

**struct** · size unknown · bases `Unk_VtmSlots16` (source) · vftable unknown · source `src/ms2/client/ms2/ms2visualtrackermanager.cpp:120` · status partial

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

## Unk_VtmSlots32

**struct** · size unknown · bases `Unk_VtmSlots24` (source) · vftable unknown · source `src/ms2/client/ms2/ms2visualtrackermanager.cpp:121` · status partial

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

## Unk_VtmSlots40

**struct** · size unknown · bases `Unk_VtmSlots32` (source) · vftable unknown · source `src/ms2/client/ms2/ms2visualtrackermanager.cpp:122` · status partial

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

## Unk_VtmSlots48

**struct** · size unknown · bases `Unk_VtmSlots40` (source) · vftable unknown · source `src/ms2/client/ms2/ms2visualtrackermanager.cpp:123` · status partial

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

## Unk_VtmSlots56

**struct** · size unknown · bases `Unk_VtmSlots48` (source) · vftable unknown · source `src/ms2/client/ms2/ms2visualtrackermanager.cpp:124` · status partial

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

## Unk_VtmSlots64

**struct** · size unknown · bases `Unk_VtmSlots56` (source) · vftable unknown · source `src/ms2/client/ms2/ms2visualtrackermanager.cpp:125` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 56 | own | `vfunc_56` | - | `virtual void vfunc_56()` |
| 57 | own | `vfunc_57` | - | `virtual void vfunc_57()` |
| 58 | own | `vfunc_58` | - | `virtual void vfunc_58()` |
| 59 | own | `vfunc_59` | - | `virtual void vfunc_59()` |
| 60 | own | `vfunc_60` | - | `virtual void vfunc_60()` |
| 61 | own | `vfunc_61` | - | `virtual void vfunc_61()` |
| 62 | own | `vfunc_62` | - | `virtual void vfunc_62()` |
| 63 | own | `vfunc_63` | - | `virtual void vfunc_63()` |

## Unk_VtmSlots72

**struct** · size unknown · bases `Unk_VtmSlots64` (source) · vftable unknown · source `src/ms2/client/ms2/ms2visualtrackermanager.cpp:126` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 64 | own | `vfunc_64` | - | `virtual void vfunc_64()` |
| 65 | own | `vfunc_65` | - | `virtual void vfunc_65()` |
| 66 | own | `vfunc_66` | - | `virtual void vfunc_66()` |
| 67 | own | `vfunc_67` | - | `virtual void vfunc_67()` |
| 68 | own | `vfunc_68` | - | `virtual void vfunc_68()` |
| 69 | own | `vfunc_69` | - | `virtual void vfunc_69()` |
| 70 | own | `vfunc_70` | - | `virtual void vfunc_70()` |
| 71 | own | `vfunc_71` | - | `virtual void vfunc_71()` |

## Unk_VtmSlots8

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/ms2visualtrackermanager.cpp:118` · status partial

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

## Unk_VtmSlots80

**struct** · size unknown · bases `Unk_VtmSlots72` (source) · vftable unknown · source `src/ms2/client/ms2/ms2visualtrackermanager.cpp:127` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 72 | own | `vfunc_72` | - | `virtual void vfunc_72()` |
| 73 | own | `vfunc_73` | - | `virtual void vfunc_73()` |
| 74 | own | `vfunc_74` | - | `virtual void vfunc_74()` |
| 75 | own | `vfunc_75` | - | `virtual void vfunc_75()` |
| 76 | own | `vfunc_76` | - | `virtual void vfunc_76()` |
| 77 | own | `vfunc_77` | - | `virtual void vfunc_77()` |
| 78 | own | `vfunc_78` | - | `virtual void vfunc_78()` |
| 79 | own | `vfunc_79` | - | `virtual void vfunc_79()` |

## Unk_VtmSlots88

**struct** · size unknown · bases `Unk_VtmSlots80` (source) · vftable unknown · source `src/ms2/client/ms2/ms2visualtrackermanager.cpp:128` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 80 | own | `vfunc_80` | - | `virtual void vfunc_80()` |
| 81 | own | `vfunc_81` | - | `virtual void vfunc_81()` |
| 82 | own | `vfunc_82` | - | `virtual void vfunc_82()` |
| 83 | own | `vfunc_83` | - | `virtual void vfunc_83()` |
| 84 | own | `vfunc_84` | - | `virtual void vfunc_84()` |
| 85 | own | `vfunc_85` | - | `virtual void vfunc_85()` |
| 86 | own | `vfunc_86` | - | `virtual void vfunc_86()` |
| 87 | own | `vfunc_87` | - | `virtual void vfunc_87()` |

## Unk_VtmTexCount

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/ms2visualtrackermanager.cpp:158` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[8]` |  |
| - | `unsigned __int64` | `m_nCount` |  |

## Unk_VwConfig

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/ugcviewerequip.cpp:77` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0xd8]` |  |
| - | `CStringA` | `m_strUploadDir` |  |

## Unk_VwDialogUi

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/ugcviewerequip.cpp:130` · status partial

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
| 55 | own | `vfunc_55` | - | `virtual int vfunc_55()` |

## Unk_VwEvents

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/ugcviewerequip.cpp:192` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4(int nDialog)` |

## Unk_VwSummary

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/ugcviewerequip.cpp:86` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x20]` |  |
| - | `int` | `m_nState` |  |

## Unk_VwWearer

**class** · size unknown · bases `PC` (source) · vftable unknown · source `src/ms2/client/ms2/ugcviewerequip.cpp:70` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_W6V2f8

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:115` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p0` |  |
| - | `void*` | `p1` |  |

*Other unit-local views:* `src/ms2/unnamed/unit_141bf99b8.cpp:389`

## Unk_W6V3a0

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:112` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p0` |  |
| - | `void*` | `p1` |  |

*Other unit-local views:* `src/ms2/unnamed/unit_141bf99b8.cpp:385`

## Unk_W6V420

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:114` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p0` |  |
| - | `void*` | `p1` |  |

*Other unit-local views:* `src/ms2/unnamed/unit_141bf99b8.cpp:388`

## Unk_W6V468

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:116` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p0` |  |
| - | `void*` | `p1` |  |

*Other unit-local views:* `src/ms2/unnamed/unit_141bf99b8.cpp:390`

## Unk_W6V738

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:111` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p` |  |

*Other unit-local views:* `src/ms2/unnamed/unit_141bf99b8.cpp:384`

## Unk_W6V780

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:113` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p0` |  |
| - | `void*` | `p1` |  |

*Other unit-local views:* `src/ms2/unnamed/unit_141bf99b8.cpp:386`

## Unk_WarFogParam

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/warfogeffect.h:15` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x18]` |  |
| +0x18 | `float` | `m_radius` |  |
| - | `char` | `m_pad_1c[0xc]` |  |
| +0x28 | `bool` | `m_flag28` |  |
| +0x29 | `unsigned char` | `m_alpha` | (percent) |
| +0x2a | `bool` | `m_flag2a` |  |

## Unk_WarFogRay

**struct** · size 0x64 (pin) · vftable unknown · source `src/ms2/client/ms2/warfogeffect.h:36` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `efd::Point3` | `m_origin` |  |
| +0x0c | `efd::Point3` | `m_dir` |  |
| +0x18 | `float` | `m_distance` |  |
| +0x1c | `unsigned int` | `m_mask` | (ctor -1) |
| +0x20 | `unsigned __int64 m_pad_20,` | `m_pad_28` | (five zeroed qwords) |
| - | `unsigned __int64 m_pad_30,`<br>`m_pad_38,` | `m_pad_40` |  |
| +0x48 | `int` | `m_flags` |  |
| +0x4c | `efd::Point3` | `m_hit` |  |
| +0x58 | `efd::Point3` | `m_normal` |  |

## Unk_WbBool

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiwebbrowser.cpp:71` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `bool` | `m_b` |  |
| - | `char` | `m_pad_01[0x57]` |  |

## Unk_WbBrowser

**class** · size unknown · bases `COffscreenWebBrowser` (source) · vftable unknown · source `src/ms2/client/ms2/uiwebbrowser.cpp:63` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_WbBrowserMgr

**class** · size unknown · bases `CWebBrowserService` (source) · vftable unknown · source `src/ms2/client/ms2/uiwebbrowser.cpp:65` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_WbConsts

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiwebbrowser.cpp:72` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0000[0x8620]` |  |
| - | `Unk_WbInt` | `m_8620` |  |
| - | `Unk_WbInt` | `m_8678` |  |
| - | `Unk_WbInt` | `m_86d0` |  |
| - | `Unk_WbInt` | `m_8728` |  |
| - | `Unk_WbBool` | `m_8780` |  |

## Unk_WbInt

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiwebbrowser.cpp:70` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_n` |  |
| - | `char` | `m_pad_04[0x54]` |  |

## Unk_WcAvatar

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiworldchampionrewarddialog.cpp:102` · status partial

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

## Unk_WcField

**class** · size unknown · bases `WorldService` (source) · vftable unknown · source `src/ms2/client/ms2/uiworldchampionrewarddialog.cpp:54` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_WcTitle

**class** · size unknown · bases `ASDisplayObject` (source) · vftable unknown · source `src/ms2/client/ms2/uiugcbannerdialog.cpp:87` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_WebGuideEntry

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/uidialog.cpp:149` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_WeddingMail

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/weddingmanager.cpp:112` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_pad_18[0x50]` |  |
| +0x68 | `CStringW` | `m_strPath` | the mail's xml body path |

## Unk_WeddingRecord

**struct** · size 0x138 (pin) · vftable unknown · source `src/ms2/client/ms2/weddingproxy.cpp:409` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_n00` |  |
| - | `__int64` | `m_n08` |  |
| - | `unsigned int` | `m_n10` |  |
| +0x18 | `Unk_WeddingPartner` | `m_a` |  |
| +0x68 | `Unk_WeddingPartner` | `m_b` |  |
| - | `unsigned int` | `m_nb8` |  |
| - | `unsigned int` | `m_nbc` |  |
| - | `__int64` | `m_nc0` |  |
| +0xc8 | `Unk_GuildArray` | `m_arr` |  |
| - | `__int64` | `m_ne8` |  |
| - | `__int64` | `m_nf0` |  |
| +0xf8 | `WeddingHallReservationFee` | `m_fee` |  |

## Unk_WeddingTicketView

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiweddinghallreservationpage.h:15` · status partial

flags: placeholder-name, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `__int64` | `m_unk00[4]` |  |
| +0x20 | `int` | `m_nHallId` |  |
| +0x24 | `int` | `m_nSlot` |  |
| +0x28 | `bool` | `m_bPrivate` |  |
| +0x29 | `unsigned char` | `m_pad29[7]` |  |
| +0x30 | `__int64` | `m_unk30` |  |
| +0x38 | `__int64` | `m_nOwnerId` |  |
| +0x40 | `__int64` | `m_nTime` |  |

## Unk_WeightedPicker

**class** · size 0x68 (pin) · vftable unknown · source `src/ms2/client/ms2/randomeffectparam.h:41` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `Unk_Random` | `m_kRandom` | (unused here) |
| +0x40 | `WeightMap` | `m_mapWeights` | key -> weight |
| +0x50 | `std::map<int, unsigned`<br>`int>` | `m_mapCumulative` | running total - 1 -> key |
| +0x60 | `int` | `m_nTotal` |  |

## Unk_WfEntTraits

**struct** · size unknown · bases `ATL::CElementTraitsBase<egf::EntityPtr>` (source) · vftable unknown · source `src/ms2/client/ms2/wireframemanager.h:16` · status partial

flags: placeholder-name, size-unknown

## Unk_WFTarget

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/postprocessing/worldfadeoutrenderstep.cpp:21` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~Unk_WFTarget` | - | `virtual ~Unk_WFTarget()` |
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
| 17 | own | `vfunc_17` | - | `virtual __int64 vfunc_17()` |

## Unk_WhisperInfo

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiwhispernotifydialog.cpp:76` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nId` | sender |
| - | `int` | `m_pad_04[3]` |  |
| +0x10 | `unsigned __int64` | `m_nTime` | when it was sent |

## Unk_WhisperItemData

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiwhispernotifydialog.cpp:84` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_pad[0x88]` |  |
| +0x88 | `unsigned` | `m_nMaxCount` |  |

## Unk_WhisperItemMgr

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiwhispernotifydialog.cpp:115` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_pad[0x10]` |  |
| - | `Unk_WhisperItemSource` | `m_source` |  |

## Unk_WhisperItemSource

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiwhispernotifydialog.cpp:107` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual MS2Ptr<CItemData> vfunc_3(int`<br>`nItemId)` |

## Unk_WhisperItemUgc

**struct** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/uiwhispernotifydialog.cpp:70` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CUgcItemLook` | `m_look` |  |

## Unk_WhisperScript

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uiwhispernotifydialog.cpp:57` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_WiGuest

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/uiweddinginvitationdialog.cpp:42` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_18` |  |
| - | `__int64` | `m_20` |  |
| - | `__int64` | `m_28` |  |
| +0x30 | `CStringW` | `m_strName` |  |

## Unk_WindObj

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/equipmodelforceapplier.cpp:55` · status partial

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
| 20 | own | `GetRotation` | - | `virtual Vector3 GetRotation()` |

## Unk_WindPropDesc

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/equipmodelforceapplier.cpp:89` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x30]` |  |
| +0x30 | `NiTObjectArray<NiPhysXActorDescPtr>` | `m_kActors` |  |

## Unk_WindSub

**class** · size unknown · bases `NiRefObject` (source) · vftable unknown · source `src/ms2/client/ms2/equipmodelforceapplier.cpp:78` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_10[0x50]` |  |
| +0x60 | `NxActor*` | `m_pActor` |  |

## Unk_WireframeRegistrar

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/wireframemanager.h:25` · status partial

flags: placeholder-name, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `const void*` | `m_pNameRecord` |  |
| +0x08 | `size_t` | `m_nReserved` |  |

## Unk_WiTicket

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiweddinginvitationdialog.cpp:50` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_pad_00[0x20]` |  |
| +0x20 | `int` | `m_nPackageId` |  |
| +0x24 | `int` | `m_nHallId` |  |
| - | `unsigned char` | `m_pad_28[0x18]` |  |
| +0x40 | `__int64` | `m_nTime` |  |
| +0x48 | `CStringW` | `m_strGroom` |  |
| +0x50 | `CStringW` | `m_strBride` |  |

## Unk_WkOption

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/statewalk.cpp:53` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0xc]` |  |
| - | `int` | `m_n0c` |  |

## Unk_WkOwnerSlots

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/statewalk.cpp:62` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 20 | own | `MS2_WK_SLOTS` | - | `#define MS2_WK_SLOTS(a, b, c,`<br>`d, e) virtual void vfunc_##a(`<br>`); virtual void vfunc_##b();`<br>`virtual void vfunc_##c(); \`<br>`virtual void vfunc_##d();`<br>`virtual void vfunc_##e();`<br>`MS2_WK_SLOTS` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22(efd::`<br>`Point3 kDir)` |
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23()` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24()` |
| 65 | own | `MS2_WK_SLOTS` | - | `MS2_WK_SLOTS(25, 26, 27, 28,`<br>`29) MS2_WK_SLOTS(30, 31, 32,`<br>`33, 34) MS2_WK_SLOTS(35, 36,`<br>`37, 38, 39) MS2_WK_SLOTS(40,`<br>`41, 42, 43, 44) MS2_WK_SLOTS(`<br>`45, 46, 47, 48, 49)`<br>`MS2_WK_SLOTS(50` |
| 66 | own | `vfunc_66` | - | `virtual void vfunc_66()` |
| 67 | own | `vfunc_67` | - | `virtual void vfunc_67()` |
| 68 | own | `vfunc_68` | `0x14166e100` | `#undef MS2_WK_SLOTS virtual`<br>`bool vfunc_68(efd::Point3`<br>`kMove, double fTime, int b,`<br>`unsigned c, int d)` |

## Unk_WmIcons

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiworldmapdialog.cpp:224` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0[0x1d0]` |  |
| - | `CString` | `m_1d0` |  |

## Unk_WmInstrumentMgr

**class** · size unknown · bases `CInstrumentManager` (source) · vftable unknown · source `src/ms2/client/ms2/uiwritemusicdialog.cpp:173` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_WmMapFlags

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiworldmapdialog.cpp:456` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_pad[0x20]` |  |
| - | `unsigned char` | `m_b20` |  |
| - | `unsigned char` | `m_b21` |  |
| - | `unsigned char` | `m_b22` |  |

## Unk_WmOwner

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiwritemusicdialog.cpp:191` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_nAccount` |  |
| - | `unsigned` | `m_n8` |  |
| - | `void*` | `m_p10` | a pointer-size id (a pointer member keeps<br>/GS off, as in the exe) |
| - | `__int64` | `m_n18` |  |

## Unk_WmScore

**struct** · size 0x28 (pin) · vftable unknown · source `src/ms2/client/ms2/uiwritemusicdialog.h:41` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `unsigned __int64` | `m_nItemUid` | the blank score item |
| +0x08 | `unsigned` | `m_nLength` | the play time (ms) |
| +0x0c | `int` | `m_nInstrument` | the instrument category |
| +0x10 | `CStringW` | `m_strTitle` |  |
| +0x18 | `CString` | `m_strMml` | the tabs joined by ":" |
| +0x20 | `int` | `m_nType` | 10 |

## Unk_WmScript

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uiwritemusicdialog.cpp:182` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_WmXmlDocState

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiwritemusicdialog.cpp:320` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x50 | `bool` | `m_bError` |  |
| +0x54 | `int` | `m_nErrorId` |  |
| +0x58 | `Unk_TiXmlString` | `m_errorDesc` |  |

## Unk_WmXmlNode

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiwritemusicdialog.cpp:302` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~Unk_WmXmlNode` | - | `virtual ~Unk_WmXmlNode()` |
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
| 11 | own | `ToText` | - | `virtual Unk_140165cf0* ToText(`<br>`)` |

## Unk_WorkerPtr

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/windowservice.cpp:127` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad_00` |  |
| - | `struct Unk_Worker*` | `m_p` |  |

## Unk_WorldMgr

**class** · size unknown · bases `WorldService` (source) · vftable unknown · source `src/ms2/client/ms2/uiugccubepalettedialog.cpp:374` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_WpConsts

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiwebbrowserpopup.cpp:19` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0000[0x8948]` |  |
| - | `Unk_WpInt` | `m_8948` |  |
| - | `Unk_WpInt` | `m_89a0` |  |
| - | `Unk_WpInt` | `m_89f8` |  |
| - | `Unk_WpInt` | `m_8a50` |  |

## Unk_WpInt

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiwebbrowserpopup.cpp:18` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_n` |  |
| - | `char` | `m_pad_04[0x54]` |  |

## Unk_Ws5ObjectEntry

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_5.cpp:29` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `efd::SmartPointer<GameObject>` | `m_obj` |  |
| - | `egf::EntityID` | `m_id` |  |

## Unk_Ws5RefA

**class** · size unknown · bases `NiRefObject` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_5.cpp:38` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_Ws5RefB

**class** · size unknown · bases `NiRefObject` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_5.cpp:39` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_Ws5RefC

**class** · size unknown · bases `NiRefObject` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_5.cpp:40` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_Ws5TipObj

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_5.cpp:37` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_Ws5TrackedNode

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:10169` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_sceneNode` |  |
| - | `int` | `m_state` |  |
| - | `egf::EntityID` | `m_entityId` |  |
| - | `int` | `m_group` |  |

*Other unit-local views:* `src/ms2/client/ms2/worldservice_5.cpp:21`

## Unk_Ws5UnitTag

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_5.cpp:36` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_WsA_ActorHandle

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:5131` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p` |  |

## Unk_WsA_BallRef

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:3095` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_p` |  |

## Unk_WsA_Blob56

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:955` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `raw[56]` |  |

## Unk_WsA_Effect

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:1030` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vf0` | - | `virtual void vf0()` |
| 1 | own | `vf1` | - | `virtual void vf1()` |
| 2 | own | `vf2` | - | `virtual void vf2()` |
| 3 | own | `vf3` | - | `virtual void vf3()` |
| 4 | own | `vf4` | - | `virtual void vf4()` |
| 5 | own | `SetAmount5` | - | `virtual void SetAmount5(float v)` |
| 6 | own | `vf6` | - | `virtual void vf6()` |
| 7 | own | `SetAmount7` | - | `virtual void SetAmount7(float v)` |
| 8 | own | `vf8` | - | `virtual void vf8()` |
| 9 | own | `SetAmount9` | - | `virtual void SetAmount9(float v)` |

## Unk_WsA_EffectInfo

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:986` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `pad_00[0x20]` |  |
| +0x20 | `CString` | `m_name` |  |
| +0x28 | `char` | `m_flag` |  |
| +0x2c | `float` | `m_scale` |  |
| +0x30 | `float` | `m_rotation` |  |

## Unk_WsA_EntityEvents

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:3036` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1(egf::EntityID id)` |

## Unk_WsA_EntityListener

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:997` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vf0` | - | `virtual void vf0()` |
| 1 | own | `OnEntityChanged` | - | `virtual void OnEntityChanged(`<br>`egf::Entity* ent)` |

## Unk_WsA_FieldData

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:979` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `pad_00[0x30]` |  |
| +0x30 | `CString` | `m_name` |  |

## Unk_WsA_FieldObj

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:3963` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_pad00[0x18]` |  |
| +0x18 | `egf::EntityID` | `m_entityId` | id of the egf entity |
| +0x20 | `int` | `m_id` | field object id (the<br>m_350 key) |
| - | `unsigned char` | `m_pad24[0x50 - 0x24]` |  |
| +0x50 | `Unk_WsA_Placement` | `m_placement` | the object's volume |
| +0x148 | `int` | `m_mapType` |  |
| +0x14c | `int` | `m_proxyId` |  |
| - | `unsigned char` | `m_pad150[0x160 -`<br>`0x150]` |  |
| +0x160 | `int` | `m_type` |  |
| - | `unsigned char` | `m_pad164[0x188 -`<br>`0x164]` |  |
| +0x188 | `int` | `m_count` | TYPE? summed by<br>FUN_141bc2b30 |

## Unk_WsA_Global8

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:954` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p` |  |

## Unk_WsA_GoFieldRef

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:3557` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_p0` |  |
| - | `void*` | `m_p1` |  |

## Unk_WsA_Hud

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:971` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vf0` | - | `virtual void vf0()` |
| 1 | own | `vf1` | - | `virtual void vf1()` |
| 2 | own | `OnObjectRemoved` | - | `virtual void OnObjectRemoved(`<br>`egf::EntityID objectId)` |

## Unk_WsA_IdPair

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:3398` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned __int64` | `key` |  |
| - | `egf::Entity*` | `value` |  |

## Unk_WsA_Iter

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:3396` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p` |  |

## Unk_WsA_KeyInfo

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:4186` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_pad00[0x40]` |  |
| +0x40 | `int` | `m_flag` |  |

## Unk_WsA_Listener

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:957` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `OnMapChange` | - | `virtual void OnMapChange(int mapId)` |

## Unk_WsA_LoadResult

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:3755` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `pad[0x18]` |  |
| +0x18 | `unsigned char` | `m_assetID[0x54 - 0x18]` |  |
| +0x54 | `int` | `m_result` |  |

## Unk_WsA_PcRef

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:3087` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_p` |  |

## Unk_WsA_PendingPc

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:3103` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `Unk_WsA_ObjPtr` | `m_spObj` |  |
| +0x08 | `egf::EntityID` | `m_id` |  |

## Unk_WsA_Placement

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:3962` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `raw[0xf8]` |  |

## Unk_WsA_PropObj

**class** · size unknown · bases `efd::MemObject` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:3691` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x98]` |  |

## Unk_WsA_PropPtr

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:1014` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_WsA_PropObj*` | `m_p` |  |

*Other unit-local views:* `src/ms2/client/ms2/worldservice_3.cpp:616`

## Unk_WsA_Ref

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:946` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `IncRefCount` | - | `virtual void IncRefCount()` |
| 2 | own | `DecRefCount` | - | `virtual void DecRefCount()` |

## Unk_WsA_RegObj

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:4147` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_pad00[0x40]` |  |
| +0x40 | `int` | `m_id` |  |

## Unk_WsA_RteCtrl

**class** · size 0x78 (comment) · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:3282` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x78]` |  |

## Unk_WsA_Slot2

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:963` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vf0` | - | `virtual void vf0()` |
| 1 | own | `vf1` | - | `virtual void vf1()` |
| 2 | own | `vf2` | - | `virtual void vf2()` |

## Unk_WsA_StateObj

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:1004` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vf0` | - | `virtual void vf0()` |
| 1 | own | `vf1` | - | `virtual void vf1()` |
| 2 | own | `vf2` | - | `virtual void vf2()` |
| 3 | own | `SetState` | - | `virtual void SetState(int v)` |

## Unk_WsA_UrnId

**struct** · size unknown · bases `Unk_WsA_Blob56` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:3338` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_WsA_Val16

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:3121` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `raw[16]` |  |

## Unk_WsA_View

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:1040` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vf0` | - | `virtual void vf0()` |
| 1 | own | `vf1` | - | `virtual void vf1()` |
| 2 | own | `vf2` | - | `virtual void vf2()` |
| 3 | own | `vf3` | - | `virtual void vf3()` |
| 4 | own | `vf4` | - | `virtual void vf4()` |
| 5 | own | `vf5` | - | `virtual void vf5()` |
| 6 | own | `vf6` | - | `virtual void vf6()` |
| 7 | own | `vf7` | - | `virtual void vf7()` |
| 8 | own | `vf8` | - | `virtual void vf8()` |
| 9 | own | `vf9` | - | `virtual void vf9()` |
| 10 | own | `vf10` | - | `virtual void vf10()` |
| 11 | own | `vf11` | - | `virtual void vf11()` |
| 12 | own | `vf12` | - | `virtual void vf12()` |
| 13 | own | `vf13` | - | `virtual void vf13()` |
| 14 | own | `vf14` | - | `virtual void vf14()` |
| 15 | own | `vf15` | - | `virtual void vf15()` |
| 16 | own | `vf16` | - | `virtual void vf16()` |
| 17 | own | `vf17` | - | `virtual void vf17()` |
| 18 | own | `vf18` | - | `virtual void vf18()` |
| 19 | own | `vf19` | - | `virtual void vf19()` |
| 20 | own | `vf20` | - | `virtual void vf20()` |
| 21 | own | `vf21` | - | `virtual void vf21()` |
| 22 | own | `vf22` | - | `virtual void vf22()` |
| 23 | own | `vf23` | - | `virtual void vf23()` |
| 24 | own | `vf24` | - | `virtual void vf24()` |
| 25 | own | `vf25` | - | `virtual void vf25()` |
| 26 | own | `vf26` | - | `virtual void vf26()` |
| 27 | own | `vf27` | - | `virtual void vf27()` |
| 28 | own | `vf28` | - | `virtual void vf28()` |
| 29 | own | `vf29` | - | `virtual void vf29()` |
| 30 | own | `vf30` | - | `virtual void vf30()` |
| 31 | own | `vf31` | - | `virtual void vf31()` |
| 32 | own | `vf32` | - | `virtual void vf32()` |
| 33 | own | `vf33` | - | `virtual void vf33()` |
| 34 | own | `vf34` | - | `virtual void vf34()` |
| 35 | own | `vf35` | - | `virtual void vf35()` |
| 36 | own | `vf36` | - | `virtual void vf36()` |
| 37 | own | `vf37` | - | `virtual void vf37()` |
| 38 | own | `vf38` | - | `virtual void vf38()` |
| 39 | own | `vf39` | - | `virtual void vf39()` |
| 40 | own | `vf40` | - | `virtual void vf40()` |
| 41 | own | `vf41` | - | `virtual void vf41()` |
| 42 | own | `vf42` | - | `virtual void vf42()` |
| 43 | own | `vf43` | - | `virtual void vf43()` |
| 44 | own | `vf44` | - | `virtual void vf44()` |
| 45 | own | `vf45` | - | `virtual void vf45()` |
| 46 | own | `vf46` | - | `virtual void vf46()` |
| 47 | own | `vf47` | - | `virtual void vf47()` |
| 48 | own | `vf48` | - | `virtual void vf48()` |
| 49 | own | `vf49` | - | `virtual void vf49()` |
| 50 | own | `vf50` | - | `virtual void vf50()` |
| 51 | own | `vf51` | - | `virtual void vf51()` |
| 52 | own | `vf52` | - | `virtual void vf52()` |
| 53 | own | `vf53` | - | `virtual void vf53()` |
| 54 | own | `vf54` | - | `virtual void vf54()` |
| 55 | own | `SetFlags` | - | `virtual void SetFlags(int a, int b,`<br>`int c)` |
| 56 | own | `SetEnabled` | - | `virtual void SetEnabled(bool v)` |
| 57 | own | `SetColorA` | - | `virtual void SetColorA(void* color)` |
| 58 | own | `SetColorB` | - | `virtual void SetColorB(void* color)` |
| 59 | own | `vf59` | - | `virtual void vf59()` |
| 60 | own | `vf60` | - | `virtual void vf60()` |
| 61 | own | `vf61` | - | `virtual void vf61()` |
| 62 | own | `vf62` | - | `virtual void vf62()` |
| 63 | own | `vf63` | - | `virtual void vf63()` |
| 64 | own | `vf64` | - | `virtual void vf64()` |
| 65 | own | `vf65` | - | `virtual void vf65()` |
| 66 | own | `vf66` | - | `virtual void vf66()` |
| 67 | own | `vf67` | - | `virtual void vf67()` |
| 68 | own | `vf68` | - | `virtual void vf68()` |
| 69 | own | `vf69` | - | `virtual void vf69()` |
| 70 | own | `vf70` | - | `virtual void vf70()` |
| 71 | own | `vf71` | - | `virtual void vf71()` |
| 72 | own | `vf72` | - | `virtual void vf72()` |
| 73 | own | `vf73` | - | `virtual void vf73()` |
| 74 | own | `vf74` | - | `virtual void vf74()` |
| 75 | own | `vf75` | - | `virtual void vf75()` |
| 76 | own | `vf76` | - | `virtual void vf76()` |
| 77 | own | `vf77` | - | `virtual void vf77()` |
| 78 | own | `vf78` | - | `virtual void vf78()` |
| 79 | own | `vf79` | - | `virtual void vf79()` |
| 80 | own | `GetEffect` | - | `virtual Unk_WsA_Effect* GetEffect(`<br>`int i)` |

## Unk_WsActorUpdater

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_4.cpp:220` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_WsB_Active

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:1116` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |

## Unk_WsB_Actor

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:1302` · status partial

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
| 18 | own | `GetPosition` | - | `virtual Vector3 GetPosition()` |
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
| 103 | own | `vfunc_103` | - | `virtual MS2Ptr<class`<br>`Unk_WsB_ZoneDef> vfunc_103()` |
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
| 118 | own | `vfunc_118` | - | `virtual int vfunc_118(Vector3 pos,`<br>`float* dist, CString& name)` |
| 119 | own | `vfunc_119` | - | `virtual void vfunc_119()` |

## Unk_WsB_ActorList

**struct** · size unknown · bases `Unk_WsB_Coll` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:4980` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_WsB_Coll

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:1438` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad[7]` |  |

## Unk_WsB_Com

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:1294` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_p` |  |

## Unk_WsB_Cullable

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:1284` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x40]` |  |
| +0x40 | `Unk_WsB_Sphere` | `m_bound` |  |

## Unk_WsB_Deletable

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:1595` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~Unk_WsB_Deletable` | - | `virtual ~Unk_WsB_Deletable(`<br>`)` |

## Unk_WsB_Detachable

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:1596` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_08[0x40 - 0x08]` |  |
| +0x40 | `Unk_WsB_Deletable*` | `m_attached` |  |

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

## Unk_WsB_Effect

**class** · size 0x10 (comment) · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:1075` · status partial

flags: placeholder-name, unit-local-view, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3(const Vector3& a,`<br>`const Vector3& b, float f)` |

## Unk_WsB_Lift

**class** · size 0x120 (comment) · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:1168` · status full

RTTI `name` · flags: placeholder-name, unit-local-view, offsets-incomplete

> // CLiftableObject (RTTI name, 0x120 bytes, ctor 0x141447080): a world prop the player can lift. Value of m_510.

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_18[0xb8 - 0x18]` |  |
| +0xb8 | `efd::SmartPointer<egf::Entity>` | `m_entity` |  |
| - | `char` | `m_pad_c0[0x120 - 0xc0]` |  |

*Other unit-local views:* `src/ms2/client/ms2/actionkeyobject.cpp:283`, `src/ms2/client/ms2/cubemapinformationservice_3.cpp:3486`, `src/ms2/client/ms2/worldservice_3.cpp:418`, `src/ms2/client/ms2/worldservice_4.cpp:215`

## Unk_WsB_MapInfo

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:1257` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_kind` | (1 = the instance map kind that<br>uses the stage BGM) |
| - | `char` | `m_pad_1c[0x4c - 0x1c]` |  |
| +0x4c | `int` | `m_4c` | (3 = special map type) |
| - | `char` | `m_pad_50[0xac - 0x50]` |  |
| +0xac | `int` | `m_ac` |  |
| +0xb0 | `int` | `m_b0` |  |
| - | `char` | `m_pad_b4[0x188 - 0xb4]` |  |
| +0x188 | `int` | `m_bgmId` |  |
| +0x18c | `int` | `m_bgmParam` |  |
| +0x190 | `float` | `m_bgmValue` |  |
| +0x194 | `int` | `m_combatBgmId` |  |
| +0x198 | `int` | `m_combatBgmParam` |  |
| +0x19c | `float` | `m_combatBgmValue` |  |
| - | `char` | `m_pad_1a0[0x1cc - 0x1a0]` |  |
| +0x1cc | `int` | `m_1cc` | passed to the shadow/UI object by<br>FUN_141bc72f0 |

## Unk_WsB_Marker

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:1094` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_18[8]` |  |
| +0x20 | `CString` | `m_name` |  |
| +0x28 | `efd::SmartPointer<egf::Entity>` | `m_entity` |  |
| +0x30 | `int` | `m_type` |  |
| - | `char` | `m_pad_34[4]` |  |
| +0x38 | `MS2Ptr<Unk_WsB_Effect>` | `m_effect` |  |
| - | `char` | `m_pad_48[0x100]` |  |
| +0x148 | `Vector3` | `m_pos` |  |
| - | `char` | `m_pad_154[0xc]` |  |
| +0x160 | `Vector3` | `m_pos2` |  |

*Other unit-local views:* `src/ms2/client/ms2/mypc.cpp:310`, `src/ms2/client/ms2/pcbase.cpp:448`, `src/ms2/client/ms2/scenestategame.cpp:210`, `src/ms2/client/ms2/statemanager.cpp:144`, `src/ms2/unnamed/unit_140d1ae30_itemfunctiondispatch.cpp:120`

## Unk_WsB_NiPt3

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:5490` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float x, y,` | `z` |  |

## Unk_WsB_Notice

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:1453` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_18[0x38 - 0x18]` |  |
| +0x38 | `unsigned` | `m_id` |  |
| - | `int` | `m_pad_3c` |  |
| +0x40 | `void*` | `m_owner` |  |
| - | `char` | `m_pad_48[0x58 - 0x48]` |  |
| +0x58 | `CStringW` | `m_text` |  |
| - | `char` | `m_pad_60[0x78 - 0x60]` |  |
| +0x78 | `int` | `m_kind` |  |

## Unk_WsB_NoticeMgr

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:1470` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `ShowNotice` | - | `virtual void ShowNotice(MS2Ptr<`<br>`Unk_WsB_Notice> n)` |
| 4 | own | `HideNotice` | - | `virtual void HideNotice(MS2Ptr<`<br>`Unk_WsB_Notice> n)` |

## Unk_WsB_Packet

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:1161` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad_00` |  |
| - | `Unk_WsB_Stream` | `m_stream` |  |

## Unk_WsB_Part

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:1480` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_WsB_Point3

**struct** · size unknown · bases `Vector3` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:5493` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_WsB_Prop

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:1188` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `efd::SmartPointer<egf::Entity>` | `m_entity` |  |
| +0x20 | `CString` | `m_name` |  |
| +0x28 | `int` | `m_state` |  |
| - | `char` | `m_pad_2c[0xc]` |  |
| +0x38 | `MS2Ptr<Unk_WsB_PropRec>` | `m_rec` |  |
| +0x48 | `int` | `m_kind` |  |
| +0x4c | `Vector3` | `m_pos` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3(int n)` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual int vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual int vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13()` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14(int n)` |

*Other unit-local views:* `src/ms2/client/ms2/actionkeyobject.cpp:308`, `src/ms2/client/ms2/dropitem.cpp:119`, `src/ms2/unnamed/unit_1413a9df0.cpp:70`

## Unk_WsB_PropRec

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:1179` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_18[0xb4 - 0x18]` |  |
| +0xb4 | `float` | `m_range` |  |
| +0xb8 | `int` | `m_id` |  |

## Unk_WsB_RefObj

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:1141` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `DeleteThis` | - | `virtual void DeleteThis()` |
| 1 | own | `IncRefCount` | - | `virtual void IncRefCount()` |
| 2 | own | `DecRefCount` | - | `virtual void DecRefCount()` |

## Unk_WsB_ShakeRef

**class** · size 0x10 (pin) · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:1442` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_unk` |  |
| - | `void*` | `m_p` |  |

## Unk_WsB_Spawn

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/reactor.cpp:91` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `DeleteThis` | - | `virtual void DeleteThis()` |
| 1 | own | `IncRefCount` | - | `virtual void IncRefCount()` |
| 2 | own | `DecRefCount` | - | `virtual void DecRefCount()` |

*Other unit-local views:* `src/ms2/client/ms2/actionkeyobject.cpp:311`, `src/ms2/client/ms2/worldservice_1.cpp:1232`

## Unk_WsB_Sphere

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:1283` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float x, y, z,` | `radius` |  |

## Unk_WsB_Stream

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:1149` · status partial

flags: placeholder-name, assumed-names, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `ReadBool` | - | `virtual bool ReadBool()` |
| 1 | own | `ReadU8` | - | `virtual unsigned char ReadU8()` |
| 2 | own | `ReadU16` | - | `virtual unsigned short ReadU16()` |
| 3 | own | `ReadU32` | - | `virtual unsigned ReadU32()` |
| 4 | own | `ReadU64` | - | `virtual unsigned __int64 ReadU64()` |
| 5 | own | `ReadFloat` | - | `virtual float ReadFloat()` |
| 6 | own | `ReadStringA` | - | `virtual CString ReadStringA()` |
| 7 | own | `ReadStringB` | - | `virtual CString ReadStringB()` |

## Unk_WsB_TagList

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:1127` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_unk` | +0 |
| - | `Unk_WsB_EntityList*` | `m_list` | +8 |

## Unk_WsB_TexLoader

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:1629` · status partial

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
| 7 | own | `Load` | - | `virtual void* Load(const char* path, int`<br>`flags)` |

## Unk_WsB_Unit

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:1482` · status partial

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
| 82 | own | `vfunc_82` | - | `virtual MS2Ptr<class Unk_WsB_Part>`<br>`vfunc_82()` |

## Unk_WsB_Vibrator

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:1427` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/worldservice_4.cpp:213`

## Unk_WsB_Zone

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:1584` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x38]` |  |
| +0x38 | `Unk_WsB_ZoneParams*` | `m_params` |  |

## Unk_WsB_ZoneDef

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:1591` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_WsB_ZoneParams

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:1571` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0xcc]` |  |
| +0xcc | `float` | `m_push` | push speed away from (>0) / towards (<0)<br>the zone centre |
| +0xd0 | `float` | `m_lift` | vertical speed |
| +0xd4 | `float` | `m_outer` | outer radius |
| +0xd8 | `float` | `m_inner` | inner radius |
| +0xdc | `float` | `m_baseZ` | height offset |

## Unk_WsC_ActorAnim

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:1782` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `SetTime` | - | `virtual void SetTime(float t)` |

## Unk_WsC_ActorUpdater

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:1763` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_WsC_AnimNode

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:1771` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x70]` |  |
| +0x70 | `float` | `m_baseTime` |  |
| - | `char` | `m_pad_74[4]` |  |
| +0x78 | `float` | `m_time` |  |

## Unk_WsC_Box

**class** · size 0x150 (pin) · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:1838` · status partial

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_18[0x28 - 0x18]` |  |
| +0x28 | `Vector3` | `m_center` |  |
| - | `char` | `m_pad_34[0x44 - 0x34]` |  |
| +0x44 | `NiColorA` | `m_color` |  |
| +0x54 | `bool` | `m_blocking` |  |
| - | `char` | `m_pad_55[0x78 - 0x55]` |  |
| +0x78 | `Vector3` | `m_size` |  |
| - | `char` | `m_pad_84[0x150 - 0x84]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `SetTransform` | - | `virtual void SetTransform(`<br>`Unk_WsB_NiPt3 pos, Unk_WsB_NiPt3`<br>`rot, float scale)` |
| 4 | own | `Build` | - | `virtual void Build()` |

## Unk_WsC_Breakable

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:1803` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `Init` | - | `virtual int Init(egf::Entity* e, int`<br>`mode)` |

## Unk_WsC_Config

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:1751` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_pad[0xb0]` |  |
| - | `Unk_WsC_Grid` | `m_grid` |  |
| +0xd0 | `int` | `m_d0` |  |

## Unk_WsC_GameObj

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/actionkeyobject.cpp:323` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_unk_08[0xe48]` |  |
| +0xe50 | `bool` | `m_bTalkable` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `DeleteThis` | - | `virtual void DeleteThis() const` |
| 1 | own | `IncRefCount` | - | `virtual void IncRefCount() const` |
| 2 | own | `DecRefCount` | - | `virtual void DecRefCount() const` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `TypeCast` | - | `virtual bool TypeCast(const efd::`<br>`ClassID id, void** ppValue) const` |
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

*Other unit-local views:* `src/ms2/client/ms2/additionalcli_1.cpp:47`, `src/ms2/client/ms2/basecollision.cpp:64`, `src/ms2/client/ms2/dropitem.cpp:54`, `src/ms2/client/ms2/ms2animationservice.cpp:110`, `src/ms2/client/ms2/uicameraeditdialog.cpp:135`, `src/ms2/client/ms2/uidamagetext.cpp:36`, `src/ms2/client/ms2/uidevelopdialog.cpp:53`, `src/ms2/client/ms2/uipartydialog.cpp:225`, `src/ms2/client/ms2/uiupperhpbar.cpp:41`, `src/ms2/client/ms2/worldservice_1.cpp:1884`, `src/ms2/unnamed/unit_140b0f4c0_petactor.cpp:75`, `src/ms2/unnamed/unit_14160fb10.cpp:100`

## Unk_WsC_Grid

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:1748` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_raw[0x20]` |  |

## Unk_WsC_Interact

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:1860` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `Init` | - | `virtual int Init(egf::Entity* e, int`<br>`mode)` |

## Unk_WsC_Liftable

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:1812` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_WsC_NpcAnim

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:1678` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_pad00[0x18]` |  |
| +0x18 | `Vector3` | `m_offset` |  |
| - | `unsigned char` | `m_pad24[4]` |  |
| +0x28 | `CString` | `m_anim` |  |

## Unk_WsC_ObjData

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:1755` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad0[0x2d8]` |  |
| +0x2d8 | `float` | `m_rangeBonus` |  |

## Unk_WsC_PickResult

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:1709` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_p` |  |

## Unk_WsC_Rgb

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:4353` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_p[2]` |  |

## Unk_WsC_SceneSvc

**class** · size unknown · bases `Unk_WsC_SvcRef` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:6663` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_WsC_SvcRef

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:1865` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `IncRefCount` | - | `virtual void IncRefCount()` |
| 2 | own | `DecRefCount` | - | `virtual void DecRefCount()` |

## Unk_WsC_TagPtr

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:1660` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_unk` | +0 |
| - | `Unk_WsC_EntityList*` | `m_list` | +8 |

*Other unit-local views:* `src/ms2/client/ms2/mouseinteract.cpp:182`, `src/ms2/client/ms2/ugchomebgdata.cpp:60`, `src/ms2/client/ms2/uiminimapentity.cpp:140`, `src/ms2/client/ms2/uipartydialog.cpp:3573`, `src/ms2/client/ms2/uiworldmapdialog.cpp:148`

## Unk_WsC_TargetBox

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:1820` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `Init` | - | `virtual int Init(Unk_WsC_EntityPtr e)` |

## Unk_WsC_TargetGuide

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:1828` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `Init` | - | `virtual int Init(Unk_WsC_EntityPtr e)` |

## Unk_WsConstants

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiworldshareinfoeventlistener.cpp:38` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_unrecovered[0x5910]` |  |
| - | `Unk_WsConstUInt*` | `m_unused` | placeholder, the two<br>fields below are at<br>+0x5910 / +0x5968 |

## Unk_WsD_Actor

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2061` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `pad_8[0xdb8 - 8]` |  |
| +0xdb8 | `unsigned __int64` | `m_uniqueId` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `GetClassId` | - | `virtual int GetClassId()` |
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

## Unk_WsD_Cell

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:7970` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int x, y,` | `z` |  |

## Unk_WsD_Com8

**struct** · size 0x8 (comment) · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:1983` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_p` |  |

## Unk_WsD_Constants

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2050` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `pad_0[0x1b88]` |  |
| - | `Unk_WsD_ConstEntry` | `m_1b88` |  |
| - | `Unk_WsD_ConstEntry` | `m_e2b8` | float |
| +0xe310 | `Unk_WsD_ConstEntryInt` | `m_e310` | int |

## Unk_WsD_ConstEntry

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2047` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `pad_0[8]` |  |
| - | `char` | `m_isSet` |  |
| - | `char` | `pad_9[0x47]` |  |
| +0x50 | `float` | `m_value` |  |
| - | `char` | `pad_54[4]` |  |

## Unk_WsD_ConstEntryInt

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2049` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `pad_0[8]` |  |
| - | `char` | `m_isSet` |  |
| - | `char` | `pad_9[0x47]` |  |
| - | `int` | `m_value` |  |
| - | `char` | `pad_54[4]` |  |

## Unk_WsD_EffectCtx

**struct** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_3.cpp:409` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_WsD_EffectMsg

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2045` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_vtbl` |  |
| - | `Unk_WsD_Stream` | `m_stream` |  |

## Unk_WsD_Entry

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2203` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `GetKind` | - | `virtual int GetKind()` |

## Unk_WsD_FadeObj

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:7993` · status partial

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
| 18 | own | `GetPosition` | - | `virtual Vector3 GetPosition()` |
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
| 42 | own | `SetAlpha` | - | `virtual void SetAlpha(float alpha,`<br>`bool flag)` |

## Unk_WsD_FieldObj

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:1986` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `ContainsPoint` | - | `virtual int ContainsPoint(Vector3`<br>`pt)` |
| 3 | own | `DistanceTo` | - | `virtual float DistanceTo(Vector3`<br>`pt)` |

## Unk_WsD_FlagObj

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2021` · status partial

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
| 47 | own | `SetFlag` | - | `virtual void SetFlag(bool b)` |

## Unk_WsD_IdRange

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:8694` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned*` | `m_begin` |  |
| - | `unsigned*` | `m_end` |  |

## Unk_WsD_Linked

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2209` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `pad[0xb8]` |  |
| - | `int` | `m_id` |  |

## Unk_WsD_Listener

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2106` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `OnEvent5` | - | `virtual void OnEvent5(int arg)` |
| 6 | own | `OnEvent6` | - | `virtual void OnEvent6(int arg)` |
| 7 | own | `OnEvent7` | - | `virtual void OnEvent7(int arg)` |

## Unk_WsD_LockGuard

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:8999` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_lock` |  |

## Unk_WsD_ModalDlg

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2258` · status partial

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
| 91 | own | `Create` | - | `virtual int Create(unsigned id, CWnd*`<br>`parent)` |

## Unk_WsD_MountPtr

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:7978` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_p0` |  |
| - | `void*` | `m_p1` |  |

## Unk_WsD_MountRec

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:7975` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `pad[0xb4]` |  |
| +0xb4 | `int` | `m_zone` |  |

## Unk_WsD_Msg

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2201` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad` |  |
| - | `Unk_WsD_MsgBody` | `m_body` |  |

## Unk_WsD_MsgBody

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2190` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |

## Unk_WsD_Notified

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2210` · status partial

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
| 7 | own | `GetClassId` | - | `virtual int GetClassId()` |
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
| 40 | own | `Notify` | - | `virtual void Notify(float a, float b,`<br>`float c, float d)` |
| 41 | own | `vfunc_41` | - | `virtual void vfunc_41()` |
| 42 | own | `FadeOut` | - | `virtual void FadeOut(float alpha, int`<br>`flag)` |

## Unk_WsD_Npc

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2138` · status partial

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
| 18 | own | `GetPosition` | - | `virtual Vector3* GetPosition(`<br>`Vector3* out)` |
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
| 42 | own | `SetAlpha` | - | `virtual void SetAlpha(float alpha,`<br>`int flag)` |

## Unk_WsD_NpcPos

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2115` · status partial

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
| 18 | own | `GetPosition` | - | `virtual Vector3 GetPosition()` |

## Unk_WsD_ObjC

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2087` · status partial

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
| 7 | own | `GetClassId` | - | `virtual int GetClassId()` |

## Unk_WsD_PcHolder

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:8041` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_p` |  |

## Unk_WsD_Player

**struct** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:1995` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `pad_18[0xec]` |  |
| +0x104 | `int` | `m_104` | class/job index |
| - | `char` | `pad_108[0x4c]` |  |
| +0x154 | `float` | `m_154` |  |
| - | `char` | `pad_158[0x94]` |  |
| +0x1ec | `float` | `m_1ec` |  |
| +0x1f0 | `char` | `m_1f0` |  |
| - | `char` | `pad_1f1[0x4b]` |  |
| +0x23c | `float` | `m_23c` |  |
| +0x240 | `float` | `m_240` |  |
| - | `char` | `pad_244[0xc]` |  |
| +0x250 | `char` | `m_250` |  |
| - | `char` | `pad_251[0x7]` |  |
| +0x258 | `int` | `m_258` |  |

## Unk_WsD_Positioned

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2076` · status partial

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
| 18 | own | `GetPosition` | - | `virtual Vector3 GetPosition()` |

## Unk_WsD_ResHolder

**struct** · size unknown · bases `Unk_WsP16` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:8170` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_WsD_Resource

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:8166` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `pad[0x21]` |  |
| - | `bool` | `m_loaded` |  |

## Unk_WsD_Stream

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2039` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |

## Unk_WsD_TipHolder

**class** · size unknown · bases `Unk_WsD_Com8` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:8453` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_WsD_TipObj

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2354` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `Hide` | - | `virtual void Hide()` |
| 3 | own | `Show` | - | `virtual void Show()` |

## Unk_WsD_WarFog

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:7752` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x38]` |  |

## Unk_WsD_ZoneRec

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2187` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `pad[8]` |  |
| - | `int` | `m_zone` |  |

## Unk_WsDeletable

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice.h:85` · status partial

flags: placeholder-name, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `Unk_Slot0` | - | `virtual void Unk_Slot0()` |
| 1 | own | `~Unk_WsDeletable` | - | `virtual ~Unk_WsDeletable()` |

## Unk_WsE09150

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:608` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `pad_0[0x14]` |  |
| - | `bool` | `m_14` |  |
| - | `bool` | `m_15` |  |

## Unk_WsE_EntityWorld

**class** · size unknown · bases `EntityWorldManager` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2447` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_WsE_FieldObject

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2371` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `egf::EntityID` | `m_entityId` | id of the egf entity (0 = none) |
| +0x20 | `int` | `m_id` | field object id (m_350 key;<br>entity prop 0x60f82816) |
| +0x24 | `int` | `m_visible` | entity prop 0xa0b6b179;<br>FUN_141bc30a0 arg |
| +0x28 | `int` | `m_enabled` | entity prop 0x14969c28;<br>FUN_141bc3000 arg |
| +0x2c | `Vector3` | `m_pos` | entity prop 0xfd95ca52 |
| +0x38 | `Vector3` | `m_scale` | entity prop 0x68c7c29d |
| +0x44 | `Vector3` | `m_rot` | entity prop 0xfb190620 |
| +0x50 | `Placement` | `m_placement` |  |
| +0x148 | `int` | `m_mapType` | entity prop 0xa162d321 |
| +0x14c | `int` | `m_proxyId` | copied to the proxy at +0x38 |
| +0x150 | `int` | `m_portalTarget` | entity prop 0x1b8b1161 (types 4<br>and 0xb) |
| +0x154 | `int` | `m_hidden` | nonzero -> entity prop 0xe084c8de |
| - | `unsigned char` | `m_pad158[8]` |  |
| +0x160 | `int` | `m_type` | object type |
| - | `unsigned char` | `m_pad164[0x1c]` |  |
| +0x180 | `CStringA` | `m_model` | asset name (entity prop<br>0x770e5fc6) |

*Nested types:* `Placement`

## Unk_WsE_IdBits

**struct** · size unknown · bases `egf::EntityID` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2451` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_WsE_NotifyAdd

**class** · size 0x20 (pin) · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2426` · status full

flags: placeholder-name, unit-local-view

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `Unk_WsE_FieldObject*` | `m_object` |  |

## Unk_WsE_Proxy

**class** · size 0xe8 (pin) · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2410` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `MS2Ptr<Unk_WsE_FieldObject>` | `m_owner` |  |
| - | `unsigned char` | `m_pad28[0x10]` |  |
| +0x38 | `int` | `m_proxyId` |  |
| - | `unsigned char` | `m_pad3c[0x44]` |  |
| +0x80 | `int` | `m_fieldId` |  |
| - | `unsigned char` | `m_pad84[0xe8 - 0x84]` |  |

## Unk_WsE_TagPtr

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2437` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_unk` | +0 |
| - | `Unk_WsE_EntityList*` | `m_list` | +8 |

## Unk_WsEffect848

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:177` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/worldservice_4.cpp:217`

## Unk_WsElem

**struct** · size 0x8 (comment) · vftable unknown · source `src/ms2/client/ms2/worldservice.h:128` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p` |  |

## Unk_WsEntity738

**class** · size unknown · bases `efd::IBase` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:179` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/worldservice_4.cpp:221`

## Unk_WsF_CacheData

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2686` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `pad[0x13f8]` |  |
| +0x13f8 | `Unk_WsF_Param` | `hitVolume` |  |

## Unk_WsF_EnteredSet

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2473` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `raw[0x30]` |  |

## Unk_WsF_Fld38

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2471` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `raw[16]` |  |

## Unk_WsF_Fld48

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2472` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `raw[16]` |  |

## Unk_WsF_GameObj

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2557` · status partial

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
| 18 | own | `GetPosition` | - | `virtual Vector3 GetPosition()` |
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
| 122 | own | `IsOwnedBy` | - | `virtual int IsOwnedBy(void* player)` |

## Unk_WsF_Guid

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2513` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned __int64` | `v` |  |

## Unk_WsF_ItemInfo

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2500` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `pad[0x10c]` |  |
| +0x10c | `int` | `tagLevel` |  |

## Unk_WsF_Param

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2685` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `raw[8]` |  |

## Unk_WsF_Place

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2516` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `pad[0x80]` |  |
| +0x80 | `Unk_WsF_PlaceRef` | `info` |  |

## Unk_WsF_PlaceInfo

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2514` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `pad[0x1c]` |  |
| - | `unsigned` | `minTick` |  |

## Unk_WsF_PlaceRef

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2515` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `vt` |  |
| - | `Unk_WsF_PlaceInfo*` | `p` |  |

## Unk_WsF_Pt

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2520` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float` | `v[3]` |  |

## Unk_WsF_PtP

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2521` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float x, y,` | `z` |  |

## Unk_WsF_RangeObj

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2468` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `pad[0x54]` |  |
| - | `bool` | `notify` |  |

## Unk_WsF_TagEnter

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2523` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CString` | `name` |  |
| - | `unsigned __int64` | `tagId` |  |
| - | `unsigned` | `f38` |  |
| - | `unsigned short` | `f48` |  |
| - | `unsigned` | `f58` |  |
| - | `unsigned` | `f5c` |  |
| - | `unsigned` | `f8c` |  |
| - | `Unk_WsF_Pt` | `pos` |  |

## Unk_WsF_TagLeave

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2536` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CString` | `name` |  |
| - | `unsigned __int64` | `tagId` |  |
| - | `unsigned` | `f38` |  |
| - | `unsigned short` | `f48` |  |
| - | `unsigned` | `f58` |  |
| - | `unsigned` | `f5c` |  |

## Unk_WsF_TagObj

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2474` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `pad0[0x18]` |  |
| +0x18 | `unsigned __int64` | `tagId` |  |
| - | `char` | `pad1[0x18]` |  |
| +0x38 | `Unk_WsF_Fld38` | `f38` |  |
| +0x48 | `Unk_WsF_Fld48` | `f48` |  |
| +0x58 | `unsigned` | `f58` |  |
| +0x5c | `unsigned` | `f5c` |  |
| - | `char` | `pad2[0x2c]` |  |
| +0x8c | `unsigned` | `f8c` |  |
| +0x90 | `Unk_WsF_EnteredSet` | `entered` |  |

## Unk_WsF_ValObj

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2493` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `pad[0x18]` |  |
| - | `int` | `level` |  |

## Unk_WsF_Weak

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2466` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `vt` |  |
| - | `void*` | `p` |  |

## Unk_WsFieldRefRaw

**struct** · size 0x10 (comment) · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:4215` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_raw[0x10]` |  |

*Other unit-local views:* `src/ms2/client/ms2/worldservice_3.cpp:626`

## Unk_WsG_Actor

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2695` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vf00` | - | `virtual void vf00()` |
| 1 | own | `AddRef` | - | `virtual unsigned long`<br>`AddRef()` |
| 2 | own | `Release` | - | `virtual unsigned long`<br>`Release()` |
| 3 | own | `vf03` | - | `virtual void vf03()` |
| 4 | own | `vf04` | - | `virtual void vf04()` |
| 5 | own | `vf05` | - | `virtual void vf05()` |
| 6 | own | `vf06` | - | `virtual void vf06()` |
| 7 | own | `GetClassId` | `0x6200004` | `virtual int GetClassId()` |
| 8 | own | `vf08` | - | `virtual void vf08()` |
| 9 | own | `vf09` | - | `virtual void vf09()` |
| 10 | own | `vf10` | - | `virtual void vf10()` |
| 11 | own | `vf11` | - | `virtual void vf11()` |
| 12 | own | `vf12` | - | `virtual void vf12()` |
| 13 | own | `vf13` | - | `virtual void vf13()` |
| 14 | own | `vf14` | - | `virtual void vf14()` |
| 15 | own | `vf15` | - | `virtual void vf15()` |
| 16 | own | `vf16` | - | `virtual void vf16()` |
| 17 | own | `vf17` | - | `virtual void vf17()` |
| 18 | own | `GetPosition` | - | `virtual Vector3`<br>`GetPosition()` |
| 19 | own | `vf19` | - | `virtual void vf19()` |
| 20 | own | `vf20` | - | `virtual void vf20()` |
| 21 | own | `vf21` | - | `virtual void vf21()` |
| 22 | own | `vf22` | - | `virtual void vf22()` |
| 23 | own | `vf23` | - | `virtual void vf23()` |
| 24 | own | `vf24` | - | `virtual void vf24()` |
| 25 | own | `vf25` | - | `virtual void vf25()` |
| 26 | own | `vf26` | - | `virtual void vf26()` |
| 27 | own | `vf27` | - | `virtual void vf27()` |
| 28 | own | `vf28` | - | `virtual void vf28()` |
| 29 | own | `vf29` | - | `virtual void vf29()` |
| 30 | own | `vf30` | - | `virtual void vf30()` |
| 31 | own | `vf31` | - | `virtual void vf31()` |
| 32 | own | `vf32` | - | `virtual void vf32()` |
| 33 | own | `vf33` | - | `virtual void vf33()` |
| 34 | own | `vf34` | - | `virtual void vf34()` |
| 35 | own | `vf35` | - | `virtual void vf35()` |
| 36 | own | `vf36` | - | `virtual void vf36()` |
| 37 | own | `vf37` | - | `virtual void vf37()` |
| 38 | own | `vf38` | - | `virtual void vf38()` |
| 39 | own | `vf39` | - | `virtual void vf39()` |
| 40 | own | `vf40` | - | `virtual void vf40()` |
| 41 | own | `vf41` | - | `virtual void vf41()` |
| 42 | own | `vf42` | - | `virtual void vf42()` |
| 43 | own | `vf43` | - | `virtual void vf43()` |
| 44 | own | `vf44` | - | `virtual void vf44()` |
| 45 | own | `SetDistanceToFocus` | - | `virtual void`<br>`SetDistanceToFocus(float`<br>`fDist)` |
| 46 | own | `SetCameraPosition` | - | `virtual void`<br>`SetCameraPosition(const`<br>`Vector3& pos)` |

## Unk_WsG_App

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2789` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vf00` | - | `virtual void vf00()` |
| 1 | own | `vf01` | - | `virtual void vf01()` |
| 2 | own | `vf02` | - | `virtual void vf02()` |
| 3 | own | `vf03` | - | `virtual void vf03()` |
| 4 | own | `vf04` | - | `virtual void vf04()` |
| 5 | own | `vf05` | - | `virtual void vf05()` |
| 6 | own | `vf06` | - | `virtual void vf06()` |
| 7 | own | `vf07` | - | `virtual void vf07()` |
| 8 | own | `vf08` | - | `virtual void vf08()` |
| 9 | own | `vf09` | - | `virtual void vf09()` |
| 10 | own | `vf10` | - | `virtual void vf10()` |
| 11 | own | `vf11` | - | `virtual void vf11()` |
| 12 | own | `vf12` | - | `virtual void vf12()` |
| 13 | own | `vf13` | - | `virtual void vf13()` |
| 14 | own | `vf14` | - | `virtual void vf14()` |
| 15 | own | `vf15` | - | `virtual void vf15()` |
| 16 | own | `vf16` | - | `virtual void vf16()` |
| 17 | own | `vf17` | - | `virtual void vf17()` |
| 18 | own | `vf18` | - | `virtual void vf18()` |
| 19 | own | `vf19` | - | `virtual void vf19()` |
| 20 | own | `vf20` | - | `virtual void vf20()` |
| 21 | own | `vf21` | - | `virtual void vf21()` |
| 22 | own | `vf22` | - | `virtual void vf22()` |
| 23 | own | `vf23` | - | `virtual void vf23()` |
| 24 | own | `vf24` | - | `virtual void vf24()` |
| 25 | own | `vf25` | - | `virtual void vf25()` |
| 26 | own | `vf26` | - | `virtual void vf26()` |
| 27 | own | `IsRunning` | - | `virtual int IsRunning()` |
| 28 | own | `vf28` | - | `virtual void vf28()` |
| 29 | own | `vf29` | - | `virtual void vf29()` |
| 30 | own | `vf30` | - | `virtual void vf30()` |
| 31 | own | `vf31` | - | `virtual void vf31()` |
| 32 | own | `vf32` | - | `virtual void vf32()` |
| 33 | own | `vf33` | - | `virtual void vf33()` |
| 34 | own | `vf34` | - | `virtual void vf34()` |
| 35 | own | `vf35` | - | `virtual void vf35()` |
| 36 | own | `vf36` | - | `virtual void vf36()` |
| 37 | own | `vf37` | - | `virtual void vf37()` |
| 38 | own | `vf38` | - | `virtual void vf38()` |
| 39 | own | `vf39` | - | `virtual void vf39()` |
| 40 | own | `vf40` | - | `virtual void vf40()` |
| 41 | own | `vf41` | - | `virtual void vf41()` |
| 42 | own | `vf42` | - | `virtual void vf42()` |
| 43 | own | `vf43` | - | `virtual void vf43()` |
| 44 | own | `vf44` | - | `virtual void vf44()` |
| 45 | own | `vf45` | - | `virtual void vf45()` |
| 46 | own | `vf46` | - | `virtual void vf46()` |
| 47 | own | `vf47` | - | `virtual void vf47()` |
| 48 | own | `vf48` | - | `virtual void vf48()` |
| 49 | own | `vf49` | - | `virtual void vf49()` |
| 50 | own | `vf50` | - | `virtual void vf50()` |
| 51 | own | `vf51` | - | `virtual void vf51()` |
| 52 | own | `vf52` | - | `virtual void vf52()` |
| 53 | own | `vf53` | - | `virtual void vf53()` |
| 54 | own | `vf54` | - | `virtual void vf54()` |
| 55 | own | `vf55` | - | `virtual void vf55()` |
| 56 | own | `vf56` | - | `virtual void vf56()` |
| 57 | own | `vf57` | - | `virtual void vf57()` |
| 58 | own | `vf58` | - | `virtual void vf58()` |
| 59 | own | `vf59` | - | `virtual void vf59()` |
| 60 | own | `vf60` | - | `virtual void vf60()` |
| 61 | own | `vf61` | - | `virtual void vf61()` |
| 62 | own | `vf62` | - | `virtual void vf62()` |
| 63 | own | `vf63` | - | `virtual void vf63()` |
| 64 | own | `vf64` | - | `virtual void vf64()` |
| 65 | own | `vf65` | - | `virtual void vf65()` |
| 66 | own | `vf66` | - | `virtual void vf66()` |
| 67 | own | `vf67` | - | `virtual void vf67()` |
| 68 | own | `vf68` | - | `virtual void vf68()` |
| 69 | own | `vf69` | - | `virtual void vf69()` |
| 70 | own | `vf70` | - | `virtual void vf70()` |
| 71 | own | `vf71` | - | `virtual void vf71()` |
| 72 | own | `OnQuit` | - | `virtual void OnQuit()` |

## Unk_WsG_ArrayHandle

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2850` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_unk` |  |
| - | `Unk_WsG_EntryArray*` | `m_p` |  |

## Unk_WsG_CamCtl

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2745` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vf00` | - | `virtual void vf00()` |
| 1 | own | `vf01` | - | `virtual void vf01()` |
| 2 | own | `vf02` | - | `virtual void vf02()` |
| 3 | own | `vf03` | - | `virtual void vf03()` |
| 4 | own | `vf04` | - | `virtual void vf04()` |
| 5 | own | `vf05` | - | `virtual void vf05()` |
| 6 | own | `vf06` | - | `virtual void vf06()` |
| 7 | own | `vf07` | - | `virtual void vf07()` |
| 8 | own | `vf08` | - | `virtual void vf08()` |
| 9 | own | `vf09` | - | `virtual void vf09()` |
| 10 | own | `vf10` | - | `virtual void vf10()` |
| 11 | own | `vf11` | - | `virtual void vf11()` |
| 12 | own | `vf12` | - | `virtual void vf12()` |
| 13 | own | `vf13` | - | `virtual void vf13()` |
| 14 | own | `vf14` | - | `virtual void vf14()` |
| 15 | own | `vf15` | - | `virtual void vf15()` |
| 16 | own | `vf16` | - | `virtual void vf16()` |
| 17 | own | `GetMin` | - | `virtual float GetMin()` |
| 18 | own | `vf18` | - | `virtual void vf18()` |
| 19 | own | `GetCurrent` | - | `virtual float GetCurrent()` |
| 20 | own | `vf20` | - | `virtual void vf20()` |
| 21 | own | `Reset` | - | `virtual void Reset(float fValue, int`<br>`nFlags)` |

## Unk_WsG_Constants

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2822` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_pad0[0x1b88]` |  |
| +0x1b88 | `Unk_WsG_ConstEntry` | `m_playerHeight` |  |
| +0x1be0 | `Unk_WsG_ConstEntry` | `m_zoneDefault` |  |
| +0x1c38 | `Unk_WsG_ConstEntry` | `m_propDefault` |  |
| - | `unsigned char` | `m_pad1[0xd038 - 0x1c90]` |  |
| +0xd038 | `Unk_WsG_ConstEntry` | `m_nearDistance` |  |
| +0xd090 | `Unk_WsG_ConstEntry` | `m_nearValue` |  |

## Unk_WsG_ConstEntry

**struct** · size 0x58 (comment) · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2821` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_raw[0x58]` |  |

## Unk_WsG_EntryArray

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2849` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_WsG_EntryHandle*` | `m_data` |  |
| - | `unsigned __int64` | `m_count` |  |

## Unk_WsG_EntryHandle

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2848` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_unk` |  |
| - | `Unk_WsG_PropEntry*` | `m_p` |  |

## Unk_WsG_HiderPtr

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:9544` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_p` |  |

## Unk_WsG_Pair0b8

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2857` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned __int64` | `m_key` |  |
| - | `Unk_WsV0b8` | `m_value` |  |

## Unk_WsG_PropEntry

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2838` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_pad00[0x18]` |  |
| +0x18 | `int` | `m_kind` | 0 / 1 / 2 |
| - | `int` | `m_pad1c` |  |
| +0x20 | `Unk_WsG_Ref16` | `m_ref20` | (kinds 0 and 1) |
| +0x30 | `Unk_WsG_Ref16` | `m_ref30` | (kind 2) |

## Unk_WsG_PropMap

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2853` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_head` |  |
| - | `unsigned __int64` | `m_size` |  |

## Unk_WsG_PropMapIt

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2854` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_node` |  |

## Unk_WsG_PropPair

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2851` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_actorId` |  |
| - | `int` | `m_pad` |  |
| - | `Unk_WsG_ArrayHandle` | `m_array` |  |

## Unk_WsG_Ptr350

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:9559` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_0` |  |
| - | `void*` | `m_p` |  |

## Unk_WsG_Ptr3a0

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:9555` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_0` |  |
| - | `void*` | `m_p` |  |

## Unk_WsG_Ptr4b0

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:9551` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_0` |  |
| - | `void*` | `m_p` |  |

## Unk_WsG_Ptr510

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:9553` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_0` |  |
| - | `void*` | `m_p` |  |

## Unk_WsG_Ptr678

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:9557` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_0` |  |
| - | `void*` | `m_p` |  |

## Unk_WsG_Ref16

**struct** · size 0x10 (comment) · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2837` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_unk` |  |
| - | `void*` | `m_p` |  |

## Unk_WsG_ShowerPtr

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:9546` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_p` |  |

## Unk_WsG_Sys6a840

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2779` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vf00` | - | `virtual void vf00()` |
| 1 | own | `vf01` | - | `virtual void vf01()` |
| 2 | own | `vf02` | - | `virtual void vf02()` |
| 3 | own | `vf03` | - | `virtual void vf03()` |
| 4 | own | `vf04` | - | `virtual void vf04()` |
| 5 | own | `vf05` | - | `virtual void vf05()` |
| 6 | own | `vf06` | - | `virtual void vf06()` |
| 7 | own | `vf07` | - | `virtual void vf07()` |
| 8 | own | `vf08` | - | `virtual void vf08()` |
| 9 | own | `vf09` | - | `virtual void vf09()` |
| 10 | own | `vf10` | - | `virtual void vf10()` |
| 11 | own | `vf11` | - | `virtual void vf11()` |
| 12 | own | `vf12` | - | `virtual void vf12()` |
| 13 | own | `vf13` | - | `virtual void vf13()` |
| 14 | own | `vf14` | - | `virtual void vf14()` |
| 15 | own | `vf15` | - | `virtual void vf15()` |
| 16 | own | `vf16` | - | `virtual void vf16()` |
| 17 | own | `vf17` | - | `virtual void vf17()` |
| 18 | own | `vf18` | - | `virtual void vf18()` |
| 19 | own | `vf19` | - | `virtual void vf19()` |
| 20 | own | `vf20` | - | `virtual void vf20()` |
| 21 | own | `vf21` | - | `virtual void vf21()` |
| 22 | own | `vf22` | - | `virtual void vf22()` |
| 23 | own | `vf23` | - | `virtual void vf23()` |
| 24 | own | `vf24` | - | `virtual void vf24()` |
| 25 | own | `vf25` | - | `virtual void vf25()` |
| 26 | own | `vf26` | - | `virtual void vf26()` |
| 27 | own | `vf27` | - | `virtual void vf27()` |
| 28 | own | `vf28` | - | `virtual void vf28()` |
| 29 | own | `vf29` | - | `virtual void vf29()` |
| 30 | own | `vf30` | - | `virtual void vf30()` |
| 31 | own | `vf31` | - | `virtual void vf31()` |
| 32 | own | `OnSpecialActorRefreshed` | - | `virtual void`<br>`OnSpecialActorRefreshed(`<br>`int nClassId, int`<br>`nActorId)` |

## Unk_WsG_Task

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2736` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vf00` | - | `virtual void vf00()` |
| 1 | own | `vf01` | - | `virtual void vf01()` |
| 2 | own | `Tick` | - | `virtual bool Tick()` |

## Unk_WsG_Ticker

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2811` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vf00` | - | `virtual void vf00()` |
| 1 | own | `vf01` | - | `virtual void vf01()` |
| 2 | own | `vf02` | - | `virtual void vf02()` |
| 3 | own | `vf03` | - | `virtual void vf03()` |
| 4 | own | `vf04` | - | `virtual void vf04()` |
| 5 | own | `vf05` | - | `virtual void vf05()` |
| 6 | own | `vf06` | - | `virtual void vf06()` |
| 7 | own | `vf07` | - | `virtual void vf07()` |
| 8 | own | `vf08` | - | `virtual void vf08()` |
| 9 | own | `vf09` | - | `virtual void vf09()` |
| 10 | own | `vf10` | - | `virtual void vf10()` |
| 11 | own | `Update` | - | `virtual void Update()` |

## Unk_WsG_TimedObj

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2718` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_pad08[0x18 - 0x08]` |  |
| +0x18 | `double` | `m_startTime` |  |
| +0x20 | `double` | `m_duration` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vf00` | - | `virtual void vf00()` |
| 1 | own | `AddRef` | - | `virtual unsigned long AddRef()` |
| 2 | own | `Release` | - | `virtual unsigned long Release()` |
| 3 | own | `vf03` | - | `virtual void vf03()` |
| 4 | own | `vf04` | - | `virtual void vf04()` |
| 5 | own | `vf05` | - | `virtual void vf05()` |
| 6 | own | `vf06` | - | `virtual void vf06()` |
| 7 | own | `vf07` | - | `virtual void vf07()` |
| 8 | own | `vf08` | - | `virtual void vf08()` |
| 9 | own | `vf09` | - | `virtual void vf09()` |
| 10 | own | `vf10` | - | `virtual void vf10()` |
| 11 | own | `vf11` | - | `virtual void vf11()` |
| 12 | own | `vf12` | - | `virtual void vf12()` |
| 13 | own | `vf13` | - | `virtual void vf13()` |
| 14 | own | `OnExpire` | - | `virtual void OnExpire()` |

## Unk_WsG_Updater

**struct** · size unknown · bases `MS2ActorUpdater` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:9454` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_WsG_Zone

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2776` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_pad[0xa4]` |  |
| - | `float` | `m_range` |  |
| +0xa8 | `float` | `m_value` |  |

## Unk_WsG_ZoneRef

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:9471` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_unk` |  |
| - | `Unk_WsG_Zone*` | `m_p` |  |

## Unk_WsG_ZoneTemp

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:9462` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_unk` |  |
| - | `Unk_WsG_Zone*` | `m_p` |  |

## Unk_WsH_AssetId

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2899` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `raw[56]` |  |

## Unk_WsH_ListObj

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2884` · status partial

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

## Unk_WsH_MapInfo

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2893` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_pad[0x30]` |  |
| +0x30 | `CString` | `m_name` |  |

---
[Class Atlas](Class-Atlas) · [Class Atlas - client-ms2](Class-Atlas---client-ms2)

