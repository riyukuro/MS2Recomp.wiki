# Client gameplay (src/ms2/client/ms2) (U - U)

[Class Atlas](Class-Atlas) · [Class Atlas - client-ms2](Class-Atlas---client-ms2) · 168 classes.

The vftable tables are the exe RTTI slot tables, one per subobject offset. `In source` is yes when the target VA is an explicit source slot address or the symbol names a virtual declared by the source class. Source virtual declarations are kept on their own table; inherited slots are not repeated.

## Unk_AnimSvc

**class** · size unknown · bases `egmAnimation::AnimationService` (source) · vftable unknown · source `src/ms2/client/ms2/animationmanager.cpp:79` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/cubecraft_1.cpp:170`, `src/ms2/client/ms2/kfmmodel.cpp:81`

## Unk_AnimTable

**struct** · size 0x50 (pin) · vftable unknown · source `src/ms2/client/ms2/animationcallbackmanager.h:159` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `ItemMap` | `m_items` |  |
| +0x48 | `NiActorManager*` | `m_pActor` | the bound actor manager |

## Unk_AntiHackRecord

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/antihackmanager.cpp:44` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `void*` | `m_pUnk0` |  |
| +0x08 | `Unk_AntiHackArg` | `m_kArg` |  |

## Unk_AptPlayer

**class** · size unknown · bases `MyPC` (source) · vftable unknown · source `src/ms2/client/ms2/uiapartmentdialog.cpp:49` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_AptScript

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uiapartmentdialog.cpp:42` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_ArcConfigRoot

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiarcademaindialog.cpp:167` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[8]` |  |
| - | `Unk_ArcConfig` | `m_config` |  |

## Unk_ArcFlight

**struct** · size 0x38 (pin) · vftable unknown · source `src/ms2/client/ms2/arccontroller.h:14` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `float` | `m_flightScale` | flight time |
| +0x04 | `float` | `m_speed` |  |
| +0x08 | `float` | `m_gravity` |  |
| +0x0c | `Vector3` | `m_target` |  |
| +0x18 | `Vector3` | `m_direction` | horizontal unit direction |
| +0x24 | `Vector3` | `m_origin` |  |
| +0x30 | `efd::Point2` | `m_angle` | cos (x) / sin (y) of the launch angle |

## Unk_ArcRankClip

**class** · size unknown · bases `ASMovieClip` (source) · vftable unknown · source `src/ms2/client/ms2/uiarcademaindialog.cpp:135` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_ArcRankDataView

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiarcademaindialog.cpp:170` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_00` |  |
| - | `Unk_RankData*` | `m_p` |  |

## Unk_ArcSolution

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/mapmetamanager.cpp:77` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `float` | `m_flightScale` | horizontal distance / (cos * speed) |
| +0x04 | `float` | `m_speed` |  |
| +0x08 | `float` | `m_gravity` |  |
| +0x0c | `efd::Point3` | `m_target` |  |
| +0x18 | `efd::Point3` | `m_direction` |  |
| +0x24 | `efd::Point3` | `m_origin` |  |
| +0x30 | `float` | `m_cos` |  |
| +0x34 | `float` | `m_sin` |  |

## Unk_ArgVec

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/ascommondepth.cpp:86` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `std::vector<Scaleform::GFx::Value>` | `v` |  |

## Unk_Arr16

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiugccubepalettedialog.cpp:440` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char*` | `m_pData` |  |
| - | `unsigned __int64` | `m_nCount` |  |

*Other unit-local views:* `src/ms2/commonfiles/commonstruct_2.cpp:1002`, `src/ms2/commonfiles/questdata.cpp:188`, `src/ms2/unnamed/unit_1404f01e0_iteratorcomparators.cpp:64`

## Unk_AsBuff

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/aseffect.h:26` · status partial

flags: placeholder-name, size-unknown

> // The buff object itself is AdditionalCli (RTTI; unit additionalcli.cpp, not recovered yet): Unk_AsBuff stands in.

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_18` | buff id |
| +0x1c | `int` | `m_1c` |  |
| +0x20 | `unsigned` | `m_20` | expiry time (ms clock) |
| +0x24 | `unsigned` | `m_24` | stack count |

## Unk_AsBuffInfo

**class** · size unknown · bases `AdditionalLevelData` (source) · vftable unknown · source `src/ms2/client/ms2/aseffect.cpp:53` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_ASChildFinder

**class** · size unknown · bases `ASDisplayObjectContainer` (source) · vftable unknown · source `src/ms2/client/ms2/uidialog.cpp:102` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/uipvpguildteamdialog.cpp:136`

## Unk_ASComponentSlots

**class** · size unknown · bases `ASUIComponent` (source) · vftable unknown · source `src/ms2/client/ms2/uidungeonroomdialog.cpp:227` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | `0x1422c7f40` | `virtual void vfunc_18()` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20()` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22()` |
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23()` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24(bool`<br>`bRefresh)` |

## Unk_ASDialogSlots

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiskillbookautodistributedialog.cpp:143` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `V0` | - | `virtual void V0()` |
| 1 | own | `V1` | - | `virtual void V1()` |
| 2 | own | `V2` | - | `virtual void V2()` |
| 3 | own | `V3` | - | `virtual void V3()` |
| 4 | own | `V4` | - | `virtual void V4()` |
| 5 | own | `V5` | - | `virtual void V5()` |
| 6 | own | `V6` | - | `virtual void V6()` |
| 7 | own | `V7` | - | `virtual void V7()` |
| 8 | own | `V8` | - | `virtual void V8()` |
| 9 | own | `V9` | - | `virtual void V9()` |
| 10 | own | `V10` | - | `virtual void V10()` |
| 11 | own | `V11` | - | `virtual void V11()` |
| 12 | own | `V12` | - | `virtual void V12()` |
| 13 | own | `V13` | - | `virtual void V13()` |
| 14 | own | `V14` | - | `virtual void V14()` |
| 15 | own | `V15` | - | `virtual void V15()` |
| 16 | own | `V16` | - | `virtual void V16()` |
| 17 | own | `V17` | - | `virtual void V17()` |
| 18 | own | `V18` | - | `virtual void V18()` |
| 19 | own | `V19` | - | `virtual void V19()` |
| 20 | own | `V20` | - | `virtual void V20()` |
| 21 | own | `V21` | - | `virtual void V21()` |
| 22 | own | `V22` | - | `virtual void V22()` |
| 23 | own | `V23` | - | `virtual void V23()` |
| 24 | own | `Invalidate` | - | `virtual void Invalidate(bool bNow)` |

## Unk_AssetEvent

**struct** · size 0x50 (pin) · vftable unknown · source `src/ms2/client/ms2/ms2animationservice.cpp:136` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x40]` |  |
| - | `int` | `m_nState` |  |
| - | `int` | `m_nPad` |  |
| - | `char*` | `m_pAsset` |  |

## Unk_AtConst

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiactiontooltip.cpp:54` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_unknown` |  |

## Unk_AtConstants

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiactiontooltip.cpp:56` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0[0xc768]` |  |
| - | `Unk_AtConst` | `m_c768` |  |
| - | `char` | `m_pad_c770[0xc7c0 - 0xc770]` |  |
| +0xc7c0 | `Unk_AtConst` | `m_c7c0` |  |

## Unk_AtlasResult

**struct** · size 0x18 (pin) · vftable unknown · source `src/ms2/client/ms2/charactermeshmerger.cpp:717` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `efd::SmartPointer<`<br>`NiTexturingProperty>` | `m_spTexturing` | +0 |
| - | `efd::map<NiMesh*,`<br>`Unk_UVRect>` | `m_kPlacement` | +8; keyed by NiMesh*: its<br>tree calls the NiMesh-map<br>comparator copy<br>0x14106a370,<br>set<NiAVObject*> ca |

*Other unit-local views:* `src/ms2/unnamed/unit_141073440_charactermeshmergercomdattail.cpp:176`, `src/ms2/unnamed/unit_1410799d0_charactermeshmergercomdattail2.cpp:50`

## Unk_AttachDummy

**struct** · size 0x188 (pin) · vftable unknown · source `src/ms2/client/ms2/equipmodel.cpp:313` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x50]` |  |
| +0x50 | `char` | `m_aRotate[0x24]` | local rotate |
| +0x74 | `NiPoint3` | `m_kTranslate` | local translate |
| - | `char` | `m_pad_80[0xb8]` |  |
| +0x138 | `void*` | `m_pFollow` | the node it follows |
| +0x140 | `Unk_HoldHandle` | `m_hold` |  |
| +0x150 | `int` | `m_nMode` |  |
| +0x154 | `int` | `m_nFlag` |  |
| +0x158 | `NiPoint3` | `m_kBasePos` |  |
| +0x164 | `char` | `m_aBaseRotate[0x24]` |  |

## Unk_AttendAvatarMgr

**class** · size unknown · bases `WorldService` (source) · vftable unknown · source `src/ms2/client/ms2/getexp.cpp:106` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_AttendCursor

**class** · size unknown · bases `ItemPreviewMgr` (source) · vftable unknown · source `src/ms2/client/ms2/uiattendgiftdialog.cpp:181` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_AttendItem

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiattendgiftdialog.cpp:96` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual int vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual int vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual int vfunc_2()` |

## Unk_AttendReward

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/uiattendgiftdialog.cpp:97` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_AttendItem` | `m_item` |  |

## Unk_AttendTable

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uileveluppackagewidgetdialog.cpp:140` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad_00` |  |
| - | `void*` | `m_pad_08` |  |
| - | `void*` | `m_pad_10` |  |
| +0x18 | `GameEventUserValue::VariableMap` | `m_map` |  |

*Other unit-local views:* `src/ms2/client/ms2/uiattendgiftdialog.cpp:150`, `src/ms2/commonfiles/gamerule.cpp:340`

## Unk_AttendUIMgr

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiattendgiftdialog.cpp:161` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `p0` | - | `virtual void p0()` |
| 1 | own | `p1` | - | `virtual void p1()` |
| 2 | own | `p2` | - | `virtual void p2()` |
| 3 | own | `p3` | - | `virtual void p3()` |
| 4 | own | `p4` | - | `virtual void p4()` |
| 5 | own | `p5` | - | `virtual void p5()` |
| 6 | own | `p6` | - | `virtual void p6()` |
| 7 | own | `p7` | - | `virtual void p7()` |
| 8 | own | `p8` | - | `virtual void p8()` |
| 9 | own | `p9` | - | `virtual void p9()` |
| 10 | own | `p10` | - | `virtual void p10()` |
| 11 | own | `p11` | - | `virtual void p11()` |
| 12 | own | `p12` | - | `virtual void p12()` |
| 13 | own | `p13` | - | `virtual void p13()` |
| 14 | own | `p14` | - | `virtual void p14()` |
| 15 | own | `p15` | - | `virtual void p15()` |
| 16 | own | `p16` | - | `virtual void p16()` |
| 17 | own | `p17` | - | `virtual void p17()` |
| 18 | own | `p18` | - | `virtual void p18()` |
| 19 | own | `p19` | - | `virtual void p19()` |
| 20 | own | `p20` | - | `virtual void p20()` |
| 21 | own | `p21` | - | `virtual void p21()` |
| 22 | own | `p22` | - | `virtual void p22()` |
| 23 | own | `p23` | - | `virtual void p23()` |
| 24 | own | `p24` | - | `virtual void p24()` |
| 25 | own | `p25` | - | `virtual void p25()` |
| 26 | own | `p26` | - | `virtual void p26()` |
| 27 | own | `p27` | - | `virtual void p27()` |
| 28 | own | `p28` | - | `virtual void p28()` |
| 29 | own | `p29` | - | `virtual void p29()` |
| 30 | own | `p30` | - | `virtual void p30()` |
| 31 | own | `p31` | - | `virtual void p31()` |
| 32 | own | `p32` | - | `virtual void p32()` |
| 33 | own | `p33` | - | `virtual void p33()` |
| 34 | own | `p34` | - | `virtual void p34()` |
| 35 | own | `p35` | - | `virtual void p35()` |
| 36 | own | `p36` | - | `virtual void p36()` |
| 37 | own | `p37` | - | `virtual void p37()` |
| 38 | own | `p38` | - | `virtual void p38()` |
| 39 | own | `p39` | - | `virtual void p39()` |
| 40 | own | `p40` | - | `virtual void p40()` |
| 41 | own | `p41` | - | `virtual void p41()` |
| 42 | own | `p42` | - | `virtual void p42()` |
| 43 | own | `vfunc_43` | - | `virtual void vfunc_43(int,int,int)` |

## Unk_AttendValue

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/actionkeyobject.cpp:3087` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad_00` |  |
| - | `void*` | `m_pad_08` |  |
| - | `void*` | `m_pad_10` |  |
| - | `void*` | `m_pad_18` |  |
| +0x20 | `CStringW` | `m_strValue` | the stored text |
| +0x28 | `CMsTime` | `m_expire` | the expiry |

*Other unit-local views:* `src/ms2/client/ms2/uileveluppackagewidgetdialog.cpp:127`

## Unk_AuCfgValue

**class** · size 0x58 (comment) · vftable unknown · source `src/ms2/client/ms2/ms2actorupdater.cpp:21` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x58]` |  |

*Other unit-local views:* `src/ms2/client/ms2/uimasteryobjectmark.cpp:55`, `src/ms2/client/ms2/uiquestnavigation.cpp:73`

## Unk_AuConfig

**struct** · size 0x4608 (pin) · vftable unknown · source `src/ms2/client/ms2/store.cpp:46` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x44a8]` |  |
| - | `Unk_GuildConstInt m_44a8, m_4500, m_4558,` | `m_45b0` |  |

*Other unit-local views:* `src/ms2/client/ms2/ms2actorupdater.cpp:26`, `src/ms2/client/ms2/uimasteryobjectmark.cpp:60`, `src/ms2/client/ms2/uiquestnavigation.cpp:79`

## Unk_AudioCam

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/soundservice.cpp:123` · status partial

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

## Unk_AuEntity

**class** · size unknown · bases `UIDialog` (source) · vftable unknown · source `src/ms2/client/ms2/uiitemautouseoptiondialog.cpp:153` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_AuPlayer

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiitemautouseoptiondialog.cpp:52` · status partial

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

## Unk_AvAnimRec

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/avatarpc.cpp:109` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[8]` |  |
| +0x08 | `efd::SmartPointer<NiActorManager>` | `m_spSeq` |  |
| - | `char` | `m_pad_10[0x3c]` |  |
| +0x4c | `bool` | `m_bFlag` |  |

## Unk_AvAnimTarget

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/avatarpc.cpp:93` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0xa1]` |  |
| +0xa1 | `bool` | `m_bA1` |  |

## Unk_AvBox

**struct** · size 0x10 (comment) · vftable unknown · source `src/ms2/client/ms2/avatarpc.cpp:1630` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad_00` |  |
| - | `void*` | `m_p` |  |

## Unk_AvEffectRequest

**struct** · size 0x70 (pin) · vftable unknown · source `src/ms2/client/ms2/avatarpc.cpp:183` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `void*` | `m_pName` | (CString) |
| +0x08 | `int` | `m_nKind` |  |
| - | `int` | `m_pad_0c` |  |
| - | `void*` | `m_pad_10[0xc]` |  |

## Unk_AvGlobals

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/avatarpc.cpp:165` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0000[0x43e8]` |  |
| +0x43e8 | `Unk_AvTextCfg` | `m_cfgMale` |  |
| +0x4448 | `Unk_AvTextCfg` | `m_cfgFemale` |  |
| - | `char` | `m_pad_44a8[0x9a98 - 0x44a8]` |  |
| +0x9a98 | `int` | `m_nGlideAction` |  |

## Unk_AvPackageMapView

**class** · size unknown · bases `std::map<Unk_AvPackageKey, MS2Ptr<CAvatarPackageEquip> >` (source) · vftable unknown · source `src/ms2/client/ms2/uiavatarbase.cpp:1086` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_AvPtrArray

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/avatarpc.cpp:1631` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void**` | `m_pData` |  |
| - | `unsigned __int64` | `m_nSize` |  |
| - | `unsigned __int64` | `m_nAlloc` |  |
| - | `int` | `m_nGrowBy` |  |

## Unk_AvSeqCtl

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/avatarpc.cpp:99` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x30]` |  |
| +0x30 | `efd::SmartPointer<NiControllerManager>` | `m_spTarget` |  |
| - | `char` | `m_pad_38[0xc]` |  |
| - | `float` | `m_n44` |  |
| - | `float` | `m_n48` |  |

## Unk_AvTextCfg

**class** · size 0x60 (pin) · vftable unknown · source `src/ms2/client/ms2/avatarpc.cpp:157` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x60]` |  |

*Other unit-local views:* `src/ms2/client/ms2/uiitemeditdialog.cpp:95`

## Unk_AvWorld

**class** · size unknown · bases `WorldService` (source) · vftable unknown · source `src/ms2/client/ms2/avatarpc.cpp:177` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_BannerActor

**class** · size unknown · bases `PCBase` (source) · vftable unknown · source `src/ms2/client/ms2/uibanner.cpp:64` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_BannerASObj

**class** · size unknown · bases `ASObj` (source) · vftable unknown · source `src/ms2/client/ms2/uibanner.cpp:38` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_BannerCfgFloat

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uibanner.cpp:43` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x58]` |  |

## Unk_BannerClip

**class** · size unknown · bases `ASGameEntity` (source) · vftable unknown · source `src/ms2/client/ms2/uibanner.cpp:31` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_BannerDay

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/ugcmanager_4.cpp:260` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_0` |  |
| +0x04 | `int` | `m_4` |  |
| +0x08 | `int` | `m_nDate` |  |

*Other unit-local views:* `src/ms2/client/ms2/uiugcbannerdialog.cpp:132`

## Unk_BattleActor

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/battlerecordmanager.cpp:39` · status partial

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

## Unk_BattleDamage

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/battlerecordmanager.cpp:120` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned __int64` | `pad_0` |  |
| - | `unsigned __int64` | `pad_8` |  |
| - | `unsigned __int64` | `pad_10` |  |
| - | `unsigned __int64` | `pad_18` |  |
| - | `unsigned __int64` | `pad_20` |  |
| - | `unsigned __int64` | `pad_30` |  |
| - | `unsigned __int64` | `pad_38` |  |
| - | `unsigned __int64` | `pad_40` |  |
| - | `unsigned __int64` | `pad_48` |  |
| - | `unsigned __int64` | `pad_50` |  |
| - | `unsigned __int64` | `pad_58` |  |
| - | `unsigned __int64` | `pad_60` |  |
| - | `unsigned __int64` | `pad_68` |  |
| - | `unsigned __int64` | `pad_70` |  |
| - | `unsigned __int64` | `pad_78` |  |
| - | `unsigned __int64` | `pad_80` |  |
| - | `unsigned __int64` | `pad_88` |  |
| +0x90 | `ATL::CAtlArray<int>` | `hitTypes` |  |
| +0xb0 | `ATL::CAtlArray<__int64>` | `values` |  |

## Unk_BattlePtr

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/battlerecordmanager.h:8` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `pad` |  |
| - | `T*` | `p` |  |

## Unk_BattleState

**struct** · size 0x14 (pin) · vftable unknown · source `src/ms2/client/ms2/gameoptionbattle.h:7` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `int` | `m_n08` | (default 7) |
| +0x0c | `int` | `m_n0c` | (default 3) |
| +0x10 | `int` | `m_n10` | (default 3) |

## Unk_BbButton

**class** · size unknown · bases `ASDisplayObject` (source) · vftable unknown · source `src/ms2/client/ms2/uiitembillboarddialog.h:29` · status partial

flags: placeholder-name, size-unknown, no-fields

## Unk_BcGoPlace

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/basecollision.cpp:96` · status partial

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
| 18 | own | `vfunc_18` | - | `virtual efd::Point3 vfunc_18()` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | - | `virtual efd::Point3 vfunc_20()` |

## Unk_BcRotSetter

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/basecollision.cpp:87` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2(NiPoint3 kPos,`<br>`const NiMatrix3& kRot, float fScale)` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3(NiPoint3 kPos,`<br>`efd::Point3 kRot, float fScale)` |

## Unk_BdActor

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uibuddyeventlistener.cpp:157` · status partial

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

## Unk_BdList

**class** · size unknown · bases `ASDisplayObject` (source) · vftable unknown · source `src/ms2/client/ms2/uibuddyeventlistener.cpp:122` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_BdProxyRef

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/client/ms2/uibuddyeventlistener.cpp:142` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_unk_00` |  |
| - | `CProxyGameObject*` | `m_p` |  |

## Unk_BdScript

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uibuddyeventlistener.cpp:101` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_BdStream

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uibuddyeventlistener.cpp:127` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual unsigned char vfunc_1()` |

## Unk_BdWorld

**class** · size unknown · bases `WorldService` (source) · vftable unknown · source `src/ms2/client/ms2/uibuddyeventlistener.cpp:181` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_Be790B

**struct** · size unknown · bases `std::map<int, std::map<int, long> >` (source) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:1237` · status partial

flags: placeholder-name, unit-local-view, size-unknown

*Other unit-local views:* `src/ms2/client/ms2/uiskillbookautodistributedialog.cpp:366`

## Unk_BeamTarget

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/beameffect.h:21` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x10]` |  |
| +0x10 | `void*` | `m_hNode` | handle of the owner's<br>scene node |
| - | `char` | `m_pad_18[0x10]` |  |
| +0x28 | `ATL::CAtlArray<`<br>`Vector3>*` | `m_pPoints` | the points of the beam<br>(first and last are the<br>end points) |

## Unk_BgComPtr

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/gfxmoviebackground.h:28` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `T*` | `m_p` |  |

## Unk_BgOverlay

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/gfxmoviebackground.h:43` · status partial

flags: placeholder-name, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |

## Unk_BgOwner

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/gfxmoviebackground.cpp:146` · status partial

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
| 60 | own | `vfunc_60` | - | `virtual void vfunc_60(MS2Ptr<AScript>`<br>`spScript)` |
| 61 | own | `vfunc_61` | - | `virtual void vfunc_61(MS2Ptr<AScript>`<br>`spScript, const Scaleform::GFx::`<br>`Value* pArgs, unsigned nArgs)` |

## Unk_BgServiceCell

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/gfxmoviebackground.cpp:383` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_spManager` |  |

## Unk_BgTarget

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/gfxmoviebackground.h:19` · status partial

flags: placeholder-name, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |

## Unk_BGTNodeIt

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/bgtransparencymgr.cpp:759` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char*` | `m_pNode` |  |

## Unk_BGTRegion

**struct** · size 0x20 (pin) · vftable unknown · source `src/ms2/client/ms2/bgtransparencymgr.h:50` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `NiAVObject*` | `m_pNode` | scene node |
| +0x08 | `int` | `m_nKind` | 0: always, 1: only with the world flag |
| - | `int` | `m_pad_0c` |  |
| +0x10 | `egf::EntityID` | `m_id` |  |
| +0x18 | `int` | `m_nGroup` | key of the linked-entity groups (> 0) |
| - | `int` | `m_pad_1c` |  |

## Unk_BgWorldMgr

**class** · size unknown · bases `WorldService` (source) · vftable unknown · source `src/ms2/client/ms2/gfxmoviebackground.cpp:302` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_BillOwner

**struct** · size 0x20 (pin) · vftable unknown · source `src/ms2/client/ms2/astooltip_local.h:220` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_nAccount` |  |
| - | `unsigned` | `m_nType` |  |
| - | `void*` | `m_pCharacter` | the own character id (stored as a<br>pointer-size value) |
| - | `__int64` | `m_n18` |  |

*Other unit-local views:* `src/ms2/client/ms2/asbilldata.cpp:70`, `src/ms2/client/ms2/uimeratmarketdialog.cpp:378`, `src/ms2/client/ms2/uimeratmarketregisterdialog.cpp:93`

## Unk_BingoClip

**class** · size unknown · bases `ASMovieClip` (source) · vftable unknown · source `src/ms2/client/ms2/uibingoeventdialog.cpp:132` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/uicollectitemgroupeventdialog.cpp:88`

## Unk_BingoPanel

**struct** · size 0x60 (pin) · vftable unknown · source `src/ms2/client/ms2/uibingoeventdialog.h:64` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `MS2Ptr<ASMovieClip>` | `m_icon` |  |
| +0x10 | `MS2Ptr<ASItemSlot>` | `m_slot` |  |
| +0x20 | `MS2Ptr<ASTextField>` | `m_text` |  |
| +0x30 | `MS2Ptr<Unk_140acd6e0>` | `m_use` |  |
| +0x40 | `MS2Ptr<Unk_140acd6e0>` | `m_cancel` |  |
| +0x50 | `MS2Ptr<ASMovieClip>` | `m_effect` |  |

## Unk_BingoSlot

**class** · size unknown · bases `ASItemSlot` (source) · vftable unknown · source `src/ms2/client/ms2/uibingoeventdialog.cpp:129` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_BingoSlots

**class** · size 0x10 (pin) · vftable unknown · source `src/ms2/client/ms2/uibingoeventdialog.h:25` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_00` |  |
| +0x08 | `Array*` | `m_p` |  |

## Unk_BingoStep

**struct** · size 0x20 (pin) · vftable unknown · source `src/ms2/client/ms2/uibingoeventdialog.h:79` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_kind` |  |
| +0x08 | `MS2Ptr<ASMovieClip>` | `m_clip` |  |
| +0x18 | `int` | `m_index` | board cell (-1 none) |
| +0x1c | `bool` | `m_flag` | plus pencil |

## Unk_BingoText

**class** · size unknown · bases `ASTextField` (source) · vftable unknown · source `src/ms2/client/ms2/uibingoeventdialog.cpp:126` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_BirthdayActor

**class** · size unknown · bases `PC` (source) · vftable unknown · source `src/ms2/client/ms2/uibirthdaycarddialog.cpp:26` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_pad_00[0x23d]` |  |
| +0x11e8 | `__int64` | `m_nBirthday` |  |

## Unk_BitRef

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/lighteffectparam.h:26` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_LightUpdateBits*` | `m_pBits` |  |
| - | `unsigned` | `m_nPos` |  |

*Other unit-local views:* `src/ms2/unnamed/unit_140d73aa0_messageboxfactory.cpp:40`, `src/ms2/unnamed/unit_140d74b20_termsagreementmessagebox.cpp:55`

## Unk_BlendState

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/alphacomponent.cpp:52` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_nSrc` |  |
| - | `int` | `m_nDest` |  |

## Unk_BlGlobals

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uibeautylistdialog.cpp:24` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0000[0x61f8]` |  |
| - | `Unk_BlConstInt` | `m_61f8` |  |
| - | `char` | `m_pad_61f9[0x62a8 - 0x61f9]` |  |
| - | `Unk_BlConstInt` | `m_62a8` |  |
| - | `char` | `m_pad_62a9[0x6358 - 0x62a9]` |  |
| - | `Unk_BlConstInt` | `m_6358` |  |

## Unk_BlindTargetNotify

**class** · size unknown · bases `NotifyBlindTarget` (source) · vftable unknown · source `src/ms2/client/ms2/uiblueprintmarketdialog.cpp:144` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nKind` |  |
| +0x20 | `Unk_MeratProductKey` | `m_target` | the reported product |

*Other unit-local views:* `src/ms2/client/ms2/uimeratmarketdialog.cpp:403`

## Unk_BlockStream

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/blockmanager.cpp:51` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `v0` | - | `virtual void v0()` |
| 1 | own | `ReadByte` | - | `virtual unsigned char ReadByte()` |
| 2 | own | `v2` | - | `virtual void v2()` |
| 3 | own | `ReadInt` | - | `virtual int ReadInt()` |
| 4 | own | `ReadLong` | - | `virtual __int64 ReadLong()` |

## Unk_BmConstants

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/blackmarketman.cpp:45` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x6aa8]` |  |
| +0x6aa8 | `Unk_BmConstInt` | `m_nRegisterFee` |  |

## Unk_BmNiPoint3

**struct** · size unknown · bases `Vector3` (source) · vftable unknown · source `src/ms2/client/ms2/beameffect.cpp:418` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_BoAnimService

**class** · size unknown · bases `Unk_AnimSvc` (source) · vftable unknown · source `src/ms2/client/ms2/breakableobject.cpp:75` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_BoBoxSlots

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/breakableobject.cpp:223` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3(NiPoint3 ptPos,`<br>`NiPoint3 ptDir, float fScale)` |

## Unk_BootyMovie

**class** · size unknown · bases `ASDialog` (source) · vftable unknown · source `src/ms2/client/ms2/uibootypopup.cpp:53` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_BossObject

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/bosstargetcamera.cpp:43` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual bool vfunc_5(unsigned nHash,`<br>`Unk_CameraTargetEntity** ppValue)` |

## Unk_BpAScript

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uibuddyeventlistener.cpp:112` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/uiitemblueprintcreatedialog.cpp:149`

## Unk_BpIdentity

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiitemblueprintcreatedialog.cpp:5293` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p0` |  |
| - | `void*` | `p8` |  |
| - | `void*` | `p10` |  |
| - | `void*` | `p18` |  |
| - | `void*` | `p20` |  |
| - | `void*` | `p28` |  |
| - | `void*` | `p30` |  |
| - | `void*` | `p38` |  |
| - | `void*` | `p40` |  |
| - | `void*` | `p48` |  |
| - | `void*` | `p50` |  |
| - | `void*` | `p58` |  |
| - | `void*` | `p60` |  |
| - | `void*` | `p68` |  |
| - | `void*` | `p70` |  |
| - | `void*` | `p78` |  |
| - | `void*` | `p80` |  |
| - | `void*` | `p88` |  |
| - | `void*` | `p90` |  |
| - | `void*` | `p98` |  |
| - | `void*` | `pa0` |  |
| - | `void*` | `pa8` |  |
| - | `void*` | `pb0` |  |
| - | `void*` | `pb8` |  |
| - | `void*` | `pc0` |  |
| - | `void*` | `pc8` |  |
| - | `void*` | `pd0` |  |
| +0xd8 | `CString` | `name` |  |

## Unk_BpImage

**class** · size unknown · bases `CUploadFile` (source) · vftable unknown · source `src/ms2/client/ms2/uiitemblueprintcreatedialog.cpp:46` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_BpImageDialog

**class** · size unknown · bases `UIDialog` (source) · vftable unknown · source `src/ms2/client/ms2/uiitemblueprintcreatedialog.cpp:124` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p178` |  |
| - | `void*` | `p180` |  |
| - | `int` | `m_type` |  |

## Unk_BpImageResult

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiitemblueprintcreatedialog.cpp:145` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p0` |  |
| - | `CStringW` | `path` |  |
| - | `CStringW` | `other` |  |
| - | `void*` | `p18` |  |

## Unk_BpPtr

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiitemblueprintcreatedialog.h:17` · status partial

flags: placeholder-name, assumed-names, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `pad` |  |
| - | `T*` | `p` |  |

## Unk_BpSavedQuery

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/client/ms2/uiblueprintmarketdialog.h:33` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CStringW` | `m_strText` |  |
| +0x08 | `__int64` | `m_nId` |  |

## Unk_BpSettings

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiitemblueprintcreatedialog.cpp:156` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p0` |  |
| - | `void*` | `p8` |  |
| - | `void*` | `p10` |  |
| - | `void*` | `p18` |  |
| - | `void*` | `p20` |  |
| - | `void*` | `p28` |  |
| - | `void*` | `p30` |  |
| - | `void*` | `p38` |  |
| - | `void*` | `p40` |  |
| - | `void*` | `p48` |  |
| - | `void*` | `p50` |  |
| - | `void*` | `p58` |  |
| - | `void*` | `p60` |  |
| - | `void*` | `p68` |  |
| - | `void*` | `p70` |  |
| - | `void*` | `p78` |  |
| - | `void*` | `p80` |  |
| - | `void*` | `p88` |  |
| - | `void*` | `p90` |  |
| - | `void*` | `p98` |  |
| - | `void*` | `pa0` |  |
| - | `void*` | `pa8` |  |
| - | `void*` | `pb0` |  |
| - | `void*` | `pb8` |  |
| - | `void*` | `pc0` |  |
| - | `void*` | `pc8` |  |
| - | `void*` | `pd0` |  |
| - | `void*` | `pd8` |  |
| - | `void*` | `pe0` |  |
| - | `void*` | `pe8` |  |
| - | `void*` | `pf0` |  |
| - | `void*` | `pf8` |  |
| - | `void*` | `p100` |  |
| - | `void*` | `p108` |  |
| - | `void*` | `p110` |  |
| - | `void*` | `p118` |  |
| - | `void*` | `p120` |  |
| - | `void*` | `p128` |  |
| - | `void*` | `p130` |  |
| - | `void*` | `p138` |  |
| - | `void*` | `p140` |  |
| - | `void*` | `p148` |  |
| - | `void*` | `p150` |  |
| - | `void*` | `p158` |  |
| - | `void*` | `p160` |  |
| - | `void*` | `p168` |  |
| - | `void*` | `p170` |  |
| - | `void*` | `p178` |  |
| - | `void*` | `p180` |  |
| - | `void*` | `p188` |  |
| - | `void*` | `p190` |  |
| - | `void*` | `p198` |  |
| - | `void*` | `p1a0` |  |
| - | `void*` | `p1a8` |  |
| - | `void*` | `p1b0` |  |
| - | `void*` | `p1b8` |  |
| - | `void*` | `p1c0` |  |
| - | `void*` | `p1c8` |  |
| - | `void*` | `p1d0` |  |
| - | `void*` | `p1d8` |  |
| - | `void*` | `p1e0` |  |
| - | `void*` | `p1e8` |  |
| - | `void*` | `p1f0` |  |
| - | `void*` | `p1f8` |  |
| - | `void*` | `p200` |  |
| - | `void*` | `p208` |  |
| - | `void*` | `p210` |  |
| - | `void*` | `p218` |  |
| - | `void*` | `p220` |  |
| - | `void*` | `p228` |  |
| - | `void*` | `p230` |  |
| - | `void*` | `p238` |  |
| - | `void*` | `p240` |  |
| - | `void*` | `p248` |  |
| - | `void*` | `p250` |  |
| - | `void*` | `p258` |  |
| - | `void*` | `p260` |  |
| - | `void*` | `p268` |  |
| - | `void*` | `p270` |  |
| - | `void*` | `p278` |  |
| - | `void*` | `p280` |  |
| - | `void*` | `p288` |  |
| - | `void*` | `p290` |  |
| - | `void*` | `p298` |  |
| - | `void*` | `p2a0` |  |
| - | `void*` | `p2a8` |  |
| - | `void*` | `p2b0` |  |
| - | `void*` | `p2b8` |  |
| - | `void*` | `p2c0` |  |
| - | `void*` | `p2c8` |  |
| - | `void*` | `p2d0` |  |
| - | `void*` | `p2d8` |  |
| - | `void*` | `p2e0` |  |
| - | `void*` | `p2e8` |  |
| - | `void*` | `p2f0` |  |
| - | `void*` | `p2f8` |  |
| - | `void*` | `p300` |  |
| - | `void*` | `p308` |  |
| - | `void*` | `p310` |  |
| - | `void*` | `p318` |  |
| - | `void*` | `p320` |  |
| - | `void*` | `p328` |  |
| - | `void*` | `p330` |  |
| - | `void*` | `p338` |  |
| - | `void*` | `p340` |  |
| - | `void*` | `p348` |  |
| - | `void*` | `p350` |  |
| - | `void*` | `p358` |  |
| - | `void*` | `p360` |  |
| - | `void*` | `p368` |  |
| - | `void*` | `p370` |  |
| - | `void*` | `p378` |  |
| - | `void*` | `p380` |  |
| - | `void*` | `p388` |  |
| - | `void*` | `p390` |  |
| - | `void*` | `p398` |  |
| - | `void*` | `p3a0` |  |
| - | `void*` | `p3a8` |  |
| - | `void*` | `p3b0` |  |
| - | `void*` | `p3b8` |  |
| - | `void*` | `p3c0` |  |
| - | `void*` | `p3c8` |  |
| - | `void*` | `p3d0` |  |
| - | `void*` | `p3d8` |  |
| - | `void*` | `p3e0` |  |
| - | `void*` | `p3e8` |  |
| - | `void*` | `p3f0` |  |
| - | `void*` | `p3f8` |  |
| - | `void*` | `p400` |  |
| - | `void*` | `p408` |  |
| - | `void*` | `p410` |  |
| - | `void*` | `p418` |  |
| - | `void*` | `p420` |  |
| - | `void*` | `p428` |  |
| - | `void*` | `p430` |  |
| - | `void*` | `p438` |  |
| - | `void*` | `p440` |  |
| - | `void*` | `p448` |  |
| - | `void*` | `p450` |  |
| - | `void*` | `p458` |  |
| - | `void*` | `p460` |  |
| - | `void*` | `p468` |  |
| - | `void*` | `p470` |  |
| - | `void*` | `p478` |  |
| - | `void*` | `p480` |  |
| - | `void*` | `p488` |  |
| - | `void*` | `p490` |  |
| - | `void*` | `p498` |  |
| - | `void*` | `p4a0` |  |
| - | `void*` | `p4a8` |  |
| - | `void*` | `p4b0` |  |
| - | `void*` | `p4b8` |  |
| - | `void*` | `p4c0` |  |
| - | `void*` | `p4c8` |  |
| - | `void*` | `p4d0` |  |
| - | `void*` | `p4d8` |  |
| - | `void*` | `p4e0` |  |
| - | `void*` | `p4e8` |  |
| - | `void*` | `p4f0` |  |
| - | `void*` | `p4f8` |  |
| - | `void*` | `p500` |  |
| - | `void*` | `p508` |  |
| - | `void*` | `p510` |  |
| - | `void*` | `p518` |  |
| - | `void*` | `p520` |  |
| - | `void*` | `p528` |  |
| - | `void*` | `p530` |  |
| - | `void*` | `p538` |  |
| - | `void*` | `p540` |  |
| - | `void*` | `p548` |  |
| - | `void*` | `p550` |  |
| - | `void*` | `p558` |  |
| - | `void*` | `p560` |  |
| - | `void*` | `p568` |  |
| - | `void*` | `p570` |  |
| - | `void*` | `p578` |  |
| - | `void*` | `p580` |  |
| - | `void*` | `p588` |  |
| - | `void*` | `p590` |  |
| - | `void*` | `p598` |  |
| - | `void*` | `p5a0` |  |
| - | `void*` | `p5a8` |  |
| - | `void*` | `p5b0` |  |
| - | `void*` | `p5b8` |  |
| - | `void*` | `p5c0` |  |
| - | `void*` | `p5c8` |  |
| - | `void*` | `p5d0` |  |
| - | `void*` | `p5d8` |  |
| - | `void*` | `p5e0` |  |
| - | `void*` | `p5e8` |  |
| - | `void*` | `p5f0` |  |
| - | `void*` | `p5f8` |  |
| - | `void*` | `p600` |  |
| - | `void*` | `p608` |  |
| - | `void*` | `p610` |  |
| - | `void*` | `p618` |  |
| - | `void*` | `p620` |  |
| - | `void*` | `p628` |  |
| - | `void*` | `p630` |  |
| - | `void*` | `p638` |  |
| - | `void*` | `p640` |  |
| - | `void*` | `p648` |  |
| - | `void*` | `p650` |  |
| - | `void*` | `p658` |  |
| - | `void*` | `p660` |  |
| - | `void*` | `p668` |  |
| - | `void*` | `p670` |  |
| - | `void*` | `p678` |  |
| - | `void*` | `p680` |  |
| - | `void*` | `p688` |  |
| - | `void*` | `p690` |  |
| - | `void*` | `p698` |  |
| - | `void*` | `p6a0` |  |
| - | `void*` | `p6a8` |  |
| - | `void*` | `p6b0` |  |
| - | `void*` | `p6b8` |  |
| - | `void*` | `p6c0` |  |
| - | `void*` | `p6c8` |  |
| - | `void*` | `p6d0` |  |
| - | `void*` | `p6d8` |  |
| - | `void*` | `p6e0` |  |
| - | `void*` | `p6e8` |  |
| - | `void*` | `p6f0` |  |
| - | `void*` | `p6f8` |  |
| - | `void*` | `p700` |  |
| - | `void*` | `p708` |  |
| - | `void*` | `p710` |  |
| - | `void*` | `p718` |  |
| - | `void*` | `p720` |  |
| - | `void*` | `p728` |  |
| - | `void*` | `p730` |  |
| - | `void*` | `p738` |  |
| - | `void*` | `p740` |  |
| - | `void*` | `p748` |  |
| - | `void*` | `p750` |  |
| - | `void*` | `p758` |  |
| - | `void*` | `p760` |  |
| - | `void*` | `p768` |  |
| - | `void*` | `p770` |  |
| - | `void*` | `p778` |  |
| - | `void*` | `p780` |  |
| - | `void*` | `p788` |  |
| - | `void*` | `p790` |  |
| - | `void*` | `p798` |  |
| - | `void*` | `p7a0` |  |
| - | `void*` | `p7a8` |  |
| - | `void*` | `p7b0` |  |
| - | `void*` | `p7b8` |  |
| - | `void*` | `p7c0` |  |
| - | `void*` | `p7c8` |  |
| - | `void*` | `p7d0` |  |
| - | `void*` | `p7d8` |  |
| - | `void*` | `p7e0` |  |
| - | `void*` | `p7e8` |  |
| - | `void*` | `p7f0` |  |
| - | `void*` | `p7f8` |  |
| - | `void*` | `p800` |  |
| - | `void*` | `p808` |  |
| - | `void*` | `p810` |  |
| - | `void*` | `p818` |  |
| - | `void*` | `p820` |  |
| - | `void*` | `p828` |  |
| - | `void*` | `p830` |  |
| - | `void*` | `p838` |  |
| - | `void*` | `p840` |  |
| - | `void*` | `p848` |  |
| - | `void*` | `p850` |  |
| - | `void*` | `p858` |  |
| - | `void*` | `p860` |  |
| - | `void*` | `p868` |  |
| - | `void*` | `p870` |  |
| - | `void*` | `p878` |  |
| - | `void*` | `p880` |  |
| - | `void*` | `p888` |  |
| - | `void*` | `p890` |  |
| - | `void*` | `p898` |  |
| - | `void*` | `p8a0` |  |
| - | `void*` | `p8a8` |  |
| - | `void*` | `p8b0` |  |
| - | `void*` | `p8b8` |  |
| - | `void*` | `p8c0` |  |
| - | `void*` | `p8c8` |  |
| - | `void*` | `p8d0` |  |
| - | `void*` | `p8d8` |  |
| - | `void*` | `p8e0` |  |
| - | `void*` | `p8e8` |  |
| - | `void*` | `p8f0` |  |
| - | `void*` | `p8f8` |  |
| - | `void*` | `p900` |  |
| - | `void*` | `p908` |  |
| - | `void*` | `p910` |  |
| - | `void*` | `p918` |  |
| - | `void*` | `p920` |  |
| - | `void*` | `p928` |  |
| - | `void*` | `p930` |  |
| - | `void*` | `p938` |  |
| - | `void*` | `p940` |  |
| - | `void*` | `p948` |  |
| - | `void*` | `p950` |  |
| - | `void*` | `p958` |  |
| - | `void*` | `p960` |  |
| - | `void*` | `p968` |  |
| - | `void*` | `p970` |  |
| - | `void*` | `p978` |  |
| - | `void*` | `p980` |  |
| - | `void*` | `p988` |  |
| - | `void*` | `p990` |  |
| - | `void*` | `p998` |  |
| - | `void*` | `p9a0` |  |
| - | `void*` | `p9a8` |  |
| - | `void*` | `p9b0` |  |
| - | `void*` | `p9b8` |  |
| - | `void*` | `p9c0` |  |
| - | `void*` | `p9c8` |  |
| - | `void*` | `p9d0` |  |
| - | `void*` | `p9d8` |  |
| - | `void*` | `p9e0` |  |
| - | `void*` | `p9e8` |  |
| - | `void*` | `p9f0` |  |
| - | `void*` | `p9f8` |  |
| - | `void*` | `pa00` |  |
| - | `void*` | `pa08` |  |
| - | `void*` | `pa10` |  |
| - | `void*` | `pa18` |  |
| - | `void*` | `pa20` |  |
| - | `void*` | `pa28` |  |
| - | `void*` | `pa30` |  |
| - | `void*` | `pa38` |  |
| - | `void*` | `pa40` |  |
| - | `void*` | `pa48` |  |
| - | `void*` | `pa50` |  |
| - | `void*` | `pa58` |  |
| - | `void*` | `pa60` |  |
| - | `void*` | `pa68` |  |
| - | `void*` | `pa70` |  |
| - | `void*` | `pa78` |  |
| - | `void*` | `pa80` |  |
| - | `void*` | `pa88` |  |
| - | `void*` | `pa90` |  |
| - | `void*` | `pa98` |  |
| - | `void*` | `paa0` |  |
| - | `void*` | `paa8` |  |
| - | `void*` | `pab0` |  |
| - | `void*` | `pab8` |  |
| - | `void*` | `pac0` |  |
| - | `void*` | `pac8` |  |
| - | `void*` | `pad0` |  |
| - | `void*` | `pad8` |  |
| - | `void*` | `pae0` |  |
| - | `void*` | `pae8` |  |
| - | `void*` | `paf0` |  |
| - | `void*` | `paf8` |  |
| - | `void*` | `pb00` |  |
| - | `void*` | `pb08` |  |
| - | `void*` | `pb10` |  |
| - | `void*` | `pb18` |  |
| - | `void*` | `pb20` |  |
| - | `void*` | `pb28` |  |
| - | `void*` | `pb30` |  |
| - | `void*` | `pb38` |  |
| - | `void*` | `pb40` |  |
| - | `void*` | `pb48` |  |
| - | `void*` | `pb50` |  |
| - | `void*` | `pb58` |  |
| - | `void*` | `pb60` |  |
| - | `void*` | `pb68` |  |
| - | `void*` | `pb70` |  |
| - | `void*` | `pb78` |  |
| - | `void*` | `pb80` |  |
| - | `void*` | `pb88` |  |
| - | `void*` | `pb90` |  |
| - | `void*` | `pb98` |  |
| - | `void*` | `pba0` |  |
| - | `void*` | `pba8` |  |
| - | `void*` | `pbb0` |  |
| - | `void*` | `pbb8` |  |
| - | `void*` | `pbc0` |  |
| - | `void*` | `pbc8` |  |
| - | `void*` | `pbd0` |  |
| - | `void*` | `pbd8` |  |
| - | `void*` | `pbe0` |  |
| - | `void*` | `pbe8` |  |
| - | `void*` | `pbf0` |  |
| - | `void*` | `pbf8` |  |
| - | `void*` | `pc00` |  |
| - | `void*` | `pc08` |  |
| - | `void*` | `pc10` |  |
| - | `void*` | `pc18` |  |
| - | `void*` | `pc20` |  |
| - | `void*` | `pc28` |  |
| - | `void*` | `pc30` |  |
| - | `void*` | `pc38` |  |
| - | `void*` | `pc40` |  |
| - | `void*` | `pc48` |  |
| - | `void*` | `pc50` |  |
| - | `void*` | `pc58` |  |
| - | `void*` | `pc60` |  |
| - | `void*` | `pc68` |  |
| - | `void*` | `pc70` |  |
| - | `void*` | `pc78` |  |
| - | `void*` | `pc80` |  |
| - | `void*` | `pc88` |  |
| - | `void*` | `pc90` |  |
| - | `void*` | `pc98` |  |
| - | `void*` | `pca0` |  |
| - | `void*` | `pca8` |  |
| - | `void*` | `pcb0` |  |
| - | `void*` | `pcb8` |  |
| - | `void*` | `pcc0` |  |
| - | `void*` | `pcc8` |  |
| - | `void*` | `pcd0` |  |
| - | `void*` | `pcd8` |  |
| - | `void*` | `pce0` |  |
| - | `void*` | `pce8` |  |
| - | `void*` | `pcf0` |  |
| - | `void*` | `pcf8` |  |
| - | `void*` | `pd00` |  |
| - | `void*` | `pd08` |  |
| - | `void*` | `pd10` |  |
| - | `void*` | `pd18` |  |
| - | `void*` | `pd20` |  |
| - | `void*` | `pd28` |  |
| - | `void*` | `pd30` |  |
| - | `void*` | `pd38` |  |
| - | `void*` | `pd40` |  |
| - | `void*` | `pd48` |  |
| - | `void*` | `pd50` |  |
| - | `void*` | `pd58` |  |
| - | `void*` | `pd60` |  |
| - | `void*` | `pd68` |  |
| - | `void*` | `pd70` |  |
| - | `void*` | `pd78` |  |
| - | `void*` | `pd80` |  |
| - | `void*` | `pd88` |  |
| - | `void*` | `pd90` |  |
| - | `void*` | `pd98` |  |
| - | `void*` | `pda0` |  |
| - | `void*` | `pda8` |  |
| - | `void*` | `pdb0` |  |
| - | `void*` | `pdb8` |  |
| - | `void*` | `pdc0` |  |
| - | `void*` | `pdc8` |  |
| - | `void*` | `pdd0` |  |
| - | `void*` | `pdd8` |  |
| - | `void*` | `pde0` |  |
| - | `void*` | `pde8` |  |
| - | `void*` | `pdf0` |  |
| - | `void*` | `pdf8` |  |
| - | `void*` | `pe00` |  |
| - | `void*` | `pe08` |  |
| - | `void*` | `pe10` |  |
| - | `void*` | `pe18` |  |
| - | `void*` | `pe20` |  |
| - | `void*` | `pe28` |  |
| - | `void*` | `pe30` |  |
| - | `void*` | `pe38` |  |
| - | `void*` | `pe40` |  |
| - | `void*` | `pe48` |  |
| - | `void*` | `pe50` |  |
| - | `void*` | `pe58` |  |
| - | `void*` | `pe60` |  |
| - | `void*` | `pe68` |  |
| - | `void*` | `pe70` |  |
| - | `void*` | `pe78` |  |
| - | `void*` | `pe80` |  |
| - | `void*` | `pe88` |  |
| - | `void*` | `pe90` |  |
| - | `void*` | `pe98` |  |
| - | `void*` | `pea0` |  |
| - | `void*` | `pea8` |  |
| - | `void*` | `peb0` |  |
| - | `void*` | `peb8` |  |
| - | `void*` | `pec0` |  |
| - | `void*` | `pec8` |  |
| - | `void*` | `ped0` |  |
| - | `void*` | `ped8` |  |
| - | `void*` | `pee0` |  |
| - | `void*` | `pee8` |  |
| - | `void*` | `pef0` |  |
| - | `void*` | `pef8` |  |
| - | `void*` | `pf00` |  |
| - | `void*` | `pf08` |  |
| - | `void*` | `pf10` |  |
| - | `void*` | `pf18` |  |
| - | `void*` | `pf20` |  |
| - | `void*` | `pf28` |  |
| - | `void*` | `pf30` |  |
| - | `void*` | `pf38` |  |
| - | `void*` | `pf40` |  |
| - | `void*` | `pf48` |  |
| - | `void*` | `pf50` |  |
| - | `void*` | `pf58` |  |
| - | `void*` | `pf60` |  |
| - | `void*` | `pf68` |  |
| - | `void*` | `pf70` |  |
| - | `void*` | `pf78` |  |
| - | `void*` | `pf80` |  |
| - | `void*` | `pf88` |  |
| - | `void*` | `pf90` |  |
| - | `void*` | `pf98` |  |
| - | `void*` | `pfa0` |  |
| - | `void*` | `pfa8` |  |
| - | `void*` | `pfb0` |  |
| - | `void*` | `pfb8` |  |
| - | `void*` | `pfc0` |  |
| - | `void*` | `pfc8` |  |
| - | `void*` | `pfd0` |  |
| - | `void*` | `pfd8` |  |
| - | `void*` | `pfe0` |  |
| - | `void*` | `pfe8` |  |
| - | `void*` | `pff0` |  |
| - | `void*` | `pff8` |  |
| - | `void*` | `p1000` |  |
| - | `void*` | `p1008` |  |
| - | `void*` | `p1010` |  |
| - | `void*` | `p1018` |  |
| - | `void*` | `p1020` |  |
| - | `void*` | `p1028` |  |
| - | `void*` | `p1030` |  |
| - | `void*` | `p1038` |  |
| - | `void*` | `p1040` |  |
| - | `void*` | `p1048` |  |
| - | `void*` | `p1050` |  |
| - | `void*` | `p1058` |  |
| - | `void*` | `p1060` |  |
| - | `void*` | `p1068` |  |
| - | `void*` | `p1070` |  |
| - | `void*` | `p1078` |  |
| - | `void*` | `p1080` |  |
| - | `void*` | `p1088` |  |
| - | `void*` | `p1090` |  |
| - | `void*` | `p1098` |  |
| - | `void*` | `p10a0` |  |
| - | `void*` | `p10a8` |  |
| - | `void*` | `p10b0` |  |
| - | `void*` | `p10b8` |  |
| - | `void*` | `p10c0` |  |
| - | `void*` | `p10c8` |  |
| - | `void*` | `p10d0` |  |
| - | `void*` | `p10d8` |  |
| - | `void*` | `p10e0` |  |
| - | `void*` | `p10e8` |  |
| - | `void*` | `p10f0` |  |
| - | `void*` | `p10f8` |  |
| - | `void*` | `p1100` |  |
| - | `void*` | `p1108` |  |
| - | `void*` | `p1110` |  |
| - | `void*` | `p1118` |  |
| - | `void*` | `p1120` |  |
| - | `void*` | `p1128` |  |
| - | `void*` | `p1130` |  |
| - | `void*` | `p1138` |  |
| - | `void*` | `p1140` |  |
| - | `void*` | `p1148` |  |
| - | `void*` | `p1150` |  |
| - | `void*` | `p1158` |  |
| - | `void*` | `p1160` |  |
| - | `void*` | `p1168` |  |
| - | `void*` | `p1170` |  |
| - | `void*` | `p1178` |  |
| - | `void*` | `p1180` |  |
| - | `void*` | `p1188` |  |
| - | `void*` | `p1190` |  |
| - | `void*` | `p1198` |  |
| - | `void*` | `p11a0` |  |
| - | `void*` | `p11a8` |  |
| - | `void*` | `p11b0` |  |
| - | `void*` | `p11b8` |  |
| - | `void*` | `p11c0` |  |
| - | `void*` | `p11c8` |  |
| - | `void*` | `p11d0` |  |
| - | `void*` | `p11d8` |  |
| - | `void*` | `p11e0` |  |
| - | `void*` | `p11e8` |  |
| - | `void*` | `p11f0` |  |
| - | `void*` | `p11f8` |  |
| - | `void*` | `p1200` |  |
| - | `void*` | `p1208` |  |
| - | `void*` | `p1210` |  |
| - | `void*` | `p1218` |  |
| - | `void*` | `p1220` |  |
| - | `void*` | `p1228` |  |
| - | `void*` | `p1230` |  |
| - | `void*` | `p1238` |  |
| - | `void*` | `p1240` |  |
| - | `void*` | `p1248` |  |
| - | `void*` | `p1250` |  |
| - | `void*` | `p1258` |  |
| - | `void*` | `p1260` |  |
| - | `void*` | `p1268` |  |
| - | `void*` | `p1270` |  |
| - | `void*` | `p1278` |  |
| - | `void*` | `p1280` |  |
| - | `void*` | `p1288` |  |
| - | `void*` | `p1290` |  |
| - | `void*` | `p1298` |  |
| - | `void*` | `p12a0` |  |
| - | `void*` | `p12a8` |  |
| - | `void*` | `p12b0` |  |
| - | `void*` | `p12b8` |  |
| - | `void*` | `p12c0` |  |
| - | `void*` | `p12c8` |  |
| - | `void*` | `p12d0` |  |
| - | `void*` | `p12d8` |  |
| - | `void*` | `p12e0` |  |
| - | `void*` | `p12e8` |  |
| - | `void*` | `p12f0` |  |
| - | `void*` | `p12f8` |  |
| - | `void*` | `p1300` |  |
| - | `void*` | `p1308` |  |
| - | `void*` | `p1310` |  |
| - | `void*` | `p1318` |  |
| - | `void*` | `p1320` |  |
| - | `void*` | `p1328` |  |
| - | `void*` | `p1330` |  |
| - | `void*` | `p1338` |  |
| - | `void*` | `p1340` |  |
| - | `void*` | `p1348` |  |
| - | `void*` | `p1350` |  |
| - | `void*` | `p1358` |  |
| - | `void*` | `p1360` |  |
| - | `void*` | `p1368` |  |
| - | `void*` | `p1370` |  |
| - | `void*` | `p1378` |  |
| - | `void*` | `p1380` |  |
| - | `void*` | `p1388` |  |
| - | `void*` | `p1390` |  |
| - | `void*` | `p1398` |  |
| - | `void*` | `p13a0` |  |
| - | `void*` | `p13a8` |  |
| - | `void*` | `p13b0` |  |
| - | `void*` | `p13b8` |  |
| - | `void*` | `p13c0` |  |
| - | `void*` | `p13c8` |  |
| - | `void*` | `p13d0` |  |
| - | `void*` | `p13d8` |  |
| - | `void*` | `p13e0` |  |
| - | `void*` | `p13e8` |  |
| - | `void*` | `p13f0` |  |
| - | `void*` | `p13f8` |  |
| - | `void*` | `p1400` |  |
| - | `void*` | `p1408` |  |
| - | `void*` | `p1410` |  |
| - | `void*` | `p1418` |  |
| - | `void*` | `p1420` |  |
| - | `void*` | `p1428` |  |
| - | `void*` | `p1430` |  |
| - | `void*` | `p1438` |  |
| - | `void*` | `p1440` |  |
| - | `void*` | `p1448` |  |
| - | `void*` | `p1450` |  |
| - | `void*` | `p1458` |  |
| - | `void*` | `p1460` |  |
| - | `void*` | `p1468` |  |
| - | `void*` | `p1470` |  |
| - | `void*` | `p1478` |  |
| - | `void*` | `p1480` |  |
| - | `void*` | `p1488` |  |
| - | `void*` | `p1490` |  |
| - | `void*` | `p1498` |  |
| - | `void*` | `p14a0` |  |
| - | `void*` | `p14a8` |  |
| - | `void*` | `p14b0` |  |
| - | `void*` | `p14b8` |  |
| - | `void*` | `p14c0` |  |
| - | `void*` | `p14c8` |  |
| - | `void*` | `p14d0` |  |
| - | `void*` | `p14d8` |  |
| - | `void*` | `p14e0` |  |
| - | `void*` | `p14e8` |  |
| - | `void*` | `p14f0` |  |
| - | `void*` | `p14f8` |  |
| - | `void*` | `p1500` |  |
| - | `void*` | `p1508` |  |
| - | `void*` | `p1510` |  |
| - | `void*` | `p1518` |  |
| - | `void*` | `p1520` |  |
| - | `void*` | `p1528` |  |
| - | `void*` | `p1530` |  |
| - | `void*` | `p1538` |  |
| - | `void*` | `p1540` |  |
| - | `void*` | `p1548` |  |
| - | `void*` | `p1550` |  |
| - | `void*` | `p1558` |  |
| - | `void*` | `p1560` |  |
| - | `void*` | `p1568` |  |
| - | `void*` | `p1570` |  |
| - | `void*` | `p1578` |  |
| - | `void*` | `p1580` |  |
| - | `void*` | `p1588` |  |
| - | `void*` | `p1590` |  |
| - | `void*` | `p1598` |  |
| - | `void*` | `p15a0` |  |
| - | `void*` | `p15a8` |  |
| - | `void*` | `p15b0` |  |
| - | `void*` | `p15b8` |  |
| - | `void*` | `p15c0` |  |
| - | `void*` | `p15c8` |  |
| - | `void*` | `p15d0` |  |
| - | `void*` | `p15d8` |  |
| - | `void*` | `p15e0` |  |
| - | `void*` | `p15e8` |  |
| - | `void*` | `p15f0` |  |
| - | `void*` | `p15f8` |  |
| - | `void*` | `p1600` |  |
| - | `void*` | `p1608` |  |
| - | `void*` | `p1610` |  |
| - | `void*` | `p1618` |  |
| - | `void*` | `p1620` |  |
| - | `void*` | `p1628` |  |
| - | `void*` | `p1630` |  |
| - | `void*` | `p1638` |  |
| - | `void*` | `p1640` |  |
| - | `void*` | `p1648` |  |
| - | `void*` | `p1650` |  |
| - | `void*` | `p1658` |  |
| - | `void*` | `p1660` |  |
| - | `void*` | `p1668` |  |
| - | `void*` | `p1670` |  |
| - | `void*` | `p1678` |  |
| - | `void*` | `p1680` |  |
| - | `void*` | `p1688` |  |
| - | `void*` | `p1690` |  |
| - | `void*` | `p1698` |  |
| - | `void*` | `p16a0` |  |
| - | `void*` | `p16a8` |  |
| - | `void*` | `p16b0` |  |
| - | `void*` | `p16b8` |  |
| - | `void*` | `p16c0` |  |
| - | `void*` | `p16c8` |  |
| - | `void*` | `p16d0` |  |
| - | `void*` | `p16d8` |  |
| - | `void*` | `p16e0` |  |
| - | `void*` | `p16e8` |  |
| - | `void*` | `p16f0` |  |
| - | `void*` | `p16f8` |  |
| - | `void*` | `p1700` |  |
| - | `void*` | `p1708` |  |
| - | `void*` | `p1710` |  |
| - | `void*` | `p1718` |  |
| - | `void*` | `p1720` |  |
| - | `void*` | `p1728` |  |
| - | `void*` | `p1730` |  |
| - | `void*` | `p1738` |  |
| - | `void*` | `p1740` |  |
| - | `void*` | `p1748` |  |
| - | `void*` | `p1750` |  |
| - | `void*` | `p1758` |  |
| - | `void*` | `p1760` |  |
| - | `void*` | `p1768` |  |
| - | `void*` | `p1770` |  |
| - | `void*` | `p1778` |  |
| - | `void*` | `p1780` |  |
| - | `void*` | `p1788` |  |
| - | `void*` | `p1790` |  |
| - | `void*` | `p1798` |  |
| - | `void*` | `p17a0` |  |
| - | `void*` | `p17a8` |  |
| - | `void*` | `p17b0` |  |
| - | `void*` | `p17b8` |  |
| - | `void*` | `p17c0` |  |
| - | `void*` | `p17c8` |  |
| - | `void*` | `p17d0` |  |
| - | `void*` | `p17d8` |  |
| - | `void*` | `p17e0` |  |
| - | `void*` | `p17e8` |  |
| - | `void*` | `p17f0` |  |
| - | `void*` | `p17f8` |  |
| - | `void*` | `p1800` |  |
| - | `void*` | `p1808` |  |
| - | `void*` | `p1810` |  |
| - | `void*` | `p1818` |  |
| - | `void*` | `p1820` |  |
| - | `void*` | `p1828` |  |
| - | `void*` | `p1830` |  |
| - | `void*` | `p1838` |  |
| - | `void*` | `p1840` |  |
| - | `void*` | `p1848` |  |
| - | `void*` | `p1850` |  |
| - | `void*` | `p1858` |  |
| - | `void*` | `p1860` |  |
| - | `void*` | `p1868` |  |
| - | `void*` | `p1870` |  |
| - | `void*` | `p1878` |  |
| - | `void*` | `p1880` |  |
| - | `void*` | `p1888` |  |
| - | `void*` | `p1890` |  |
| - | `void*` | `p1898` |  |
| - | `void*` | `p18a0` |  |
| - | `void*` | `p18a8` |  |
| - | `void*` | `p18b0` |  |
| - | `void*` | `p18b8` |  |
| - | `void*` | `p18c0` |  |
| - | `void*` | `p18c8` |  |
| - | `void*` | `p18d0` |  |
| - | `void*` | `p18d8` |  |
| - | `void*` | `p18e0` |  |
| - | `void*` | `p18e8` |  |
| - | `void*` | `p18f0` |  |
| - | `void*` | `p18f8` |  |
| - | `void*` | `p1900` |  |
| - | `void*` | `p1908` |  |
| - | `void*` | `p1910` |  |
| - | `void*` | `p1918` |  |
| - | `void*` | `p1920` |  |
| - | `void*` | `p1928` |  |
| - | `void*` | `p1930` |  |
| - | `void*` | `p1938` |  |
| - | `void*` | `p1940` |  |
| - | `void*` | `p1948` |  |
| - | `void*` | `p1950` |  |
| - | `void*` | `p1958` |  |
| - | `void*` | `p1960` |  |
| - | `void*` | `p1968` |  |
| - | `void*` | `p1970` |  |
| - | `void*` | `p1978` |  |
| - | `void*` | `p1980` |  |
| - | `void*` | `p1988` |  |
| - | `void*` | `p1990` |  |
| - | `void*` | `p1998` |  |
| - | `void*` | `p19a0` |  |
| - | `void*` | `p19a8` |  |
| - | `void*` | `p19b0` |  |
| - | `void*` | `p19b8` |  |
| - | `void*` | `p19c0` |  |
| - | `void*` | `p19c8` |  |
| - | `void*` | `p19d0` |  |
| - | `void*` | `p19d8` |  |
| - | `void*` | `p19e0` |  |
| - | `void*` | `p19e8` |  |
| - | `void*` | `p19f0` |  |
| - | `void*` | `p19f8` |  |
| - | `void*` | `p1a00` |  |
| - | `void*` | `p1a08` |  |
| - | `void*` | `p1a10` |  |
| - | `void*` | `p1a18` |  |
| - | `void*` | `p1a20` |  |
| - | `void*` | `p1a28` |  |
| - | `void*` | `p1a30` |  |
| - | `void*` | `p1a38` |  |
| - | `void*` | `p1a40` |  |
| - | `void*` | `p1a48` |  |
| - | `void*` | `p1a50` |  |
| - | `void*` | `p1a58` |  |
| - | `void*` | `p1a60` |  |
| - | `void*` | `p1a68` |  |
| - | `void*` | `p1a70` |  |
| - | `void*` | `p1a78` |  |
| - | `void*` | `p1a80` |  |
| - | `void*` | `p1a88` |  |
| - | `void*` | `p1a90` |  |
| - | `void*` | `p1a98` |  |
| - | `void*` | `p1aa0` |  |
| - | `void*` | `p1aa8` |  |
| - | `void*` | `p1ab0` |  |
| - | `void*` | `p1ab8` |  |
| - | `void*` | `p1ac0` |  |
| - | `void*` | `p1ac8` |  |
| - | `void*` | `p1ad0` |  |
| - | `void*` | `p1ad8` |  |
| - | `void*` | `p1ae0` |  |
| - | `void*` | `p1ae8` |  |
| - | `void*` | `p1af0` |  |
| - | `void*` | `p1af8` |  |
| - | `void*` | `p1b00` |  |
| - | `void*` | `p1b08` |  |
| - | `void*` | `p1b10` |  |
| - | `void*` | `p1b18` |  |
| - | `void*` | `p1b20` |  |
| - | `void*` | `p1b28` |  |
| - | `void*` | `p1b30` |  |
| - | `void*` | `p1b38` |  |
| - | `void*` | `p1b40` |  |
| - | `void*` | `p1b48` |  |
| - | `void*` | `p1b50` |  |
| - | `void*` | `p1b58` |  |
| - | `void*` | `p1b60` |  |
| - | `void*` | `p1b68` |  |
| - | `void*` | `p1b70` |  |
| - | `void*` | `p1b78` |  |
| - | `void*` | `p1b80` |  |
| - | `void*` | `p1b88` |  |
| - | `void*` | `p1b90` |  |
| - | `void*` | `p1b98` |  |
| - | `void*` | `p1ba0` |  |
| - | `void*` | `p1ba8` |  |
| - | `void*` | `p1bb0` |  |
| - | `void*` | `p1bb8` |  |
| - | `void*` | `p1bc0` |  |
| - | `void*` | `p1bc8` |  |
| - | `void*` | `p1bd0` |  |
| - | `void*` | `p1bd8` |  |
| - | `void*` | `p1be0` |  |
| - | `void*` | `p1be8` |  |
| - | `void*` | `p1bf0` |  |
| - | `void*` | `p1bf8` |  |
| - | `void*` | `p1c00` |  |
| - | `void*` | `p1c08` |  |
| - | `void*` | `p1c10` |  |
| - | `void*` | `p1c18` |  |
| - | `void*` | `p1c20` |  |
| - | `void*` | `p1c28` |  |
| - | `void*` | `p1c30` |  |
| - | `void*` | `p1c38` |  |
| - | `void*` | `p1c40` |  |
| - | `void*` | `p1c48` |  |
| - | `void*` | `p1c50` |  |
| - | `void*` | `p1c58` |  |
| - | `void*` | `p1c60` |  |
| - | `void*` | `p1c68` |  |
| - | `void*` | `p1c70` |  |
| - | `void*` | `p1c78` |  |
| - | `void*` | `p1c80` |  |
| - | `void*` | `p1c88` |  |
| - | `void*` | `p1c90` |  |
| - | `void*` | `p1c98` |  |
| - | `void*` | `p1ca0` |  |
| - | `void*` | `p1ca8` |  |
| - | `void*` | `p1cb0` |  |
| - | `void*` | `p1cb8` |  |
| - | `void*` | `p1cc0` |  |
| - | `void*` | `p1cc8` |  |
| - | `void*` | `p1cd0` |  |
| - | `void*` | `p1cd8` |  |
| - | `void*` | `p1ce0` |  |
| - | `void*` | `p1ce8` |  |
| - | `void*` | `p1cf0` |  |
| - | `void*` | `p1cf8` |  |
| - | `void*` | `p1d00` |  |
| - | `void*` | `p1d08` |  |
| - | `void*` | `p1d10` |  |
| - | `void*` | `p1d18` |  |
| - | `void*` | `p1d20` |  |
| - | `void*` | `p1d28` |  |
| - | `void*` | `p1d30` |  |
| - | `void*` | `p1d38` |  |
| - | `void*` | `p1d40` |  |
| - | `void*` | `p1d48` |  |
| - | `void*` | `p1d50` |  |
| - | `void*` | `p1d58` |  |
| - | `void*` | `p1d60` |  |
| - | `void*` | `p1d68` |  |
| - | `void*` | `p1d70` |  |
| - | `void*` | `p1d78` |  |
| - | `void*` | `p1d80` |  |
| - | `void*` | `p1d88` |  |
| - | `void*` | `p1d90` |  |
| - | `void*` | `p1d98` |  |
| - | `void*` | `p1da0` |  |
| - | `void*` | `p1da8` |  |
| - | `void*` | `p1db0` |  |
| - | `void*` | `p1db8` |  |
| - | `void*` | `p1dc0` |  |
| - | `void*` | `p1dc8` |  |
| - | `void*` | `p1dd0` |  |
| - | `void*` | `p1dd8` |  |
| - | `void*` | `p1de0` |  |
| - | `void*` | `p1de8` |  |
| - | `void*` | `p1df0` |  |
| - | `void*` | `p1df8` |  |
| - | `void*` | `p1e00` |  |
| - | `void*` | `p1e08` |  |
| - | `void*` | `p1e10` |  |
| - | `void*` | `p1e18` |  |
| - | `void*` | `p1e20` |  |
| - | `void*` | `p1e28` |  |
| - | `void*` | `p1e30` |  |
| - | `void*` | `p1e38` |  |
| - | `void*` | `p1e40` |  |
| - | `void*` | `p1e48` |  |
| - | `void*` | `p1e50` |  |
| - | `void*` | `p1e58` |  |
| - | `void*` | `p1e60` |  |
| - | `void*` | `p1e68` |  |
| - | `void*` | `p1e70` |  |
| - | `void*` | `p1e78` |  |
| - | `void*` | `p1e80` |  |
| - | `void*` | `p1e88` |  |
| - | `void*` | `p1e90` |  |
| - | `void*` | `p1e98` |  |
| - | `void*` | `p1ea0` |  |
| - | `void*` | `p1ea8` |  |
| - | `void*` | `p1eb0` |  |
| - | `void*` | `p1eb8` |  |
| - | `void*` | `p1ec0` |  |
| - | `void*` | `p1ec8` |  |
| - | `void*` | `p1ed0` |  |
| - | `void*` | `p1ed8` |  |
| - | `void*` | `p1ee0` |  |
| - | `void*` | `p1ee8` |  |
| - | `void*` | `p1ef0` |  |
| - | `void*` | `p1ef8` |  |
| - | `void*` | `p1f00` |  |
| - | `void*` | `p1f08` |  |
| - | `void*` | `p1f10` |  |
| - | `void*` | `p1f18` |  |
| - | `void*` | `p1f20` |  |
| - | `void*` | `p1f28` |  |
| - | `void*` | `p1f30` |  |
| - | `void*` | `p1f38` |  |
| - | `void*` | `p1f40` |  |
| - | `void*` | `p1f48` |  |
| - | `void*` | `p1f50` |  |
| - | `void*` | `p1f58` |  |
| - | `void*` | `p1f60` |  |
| - | `void*` | `p1f68` |  |
| - | `void*` | `p1f70` |  |
| - | `void*` | `p1f78` |  |
| - | `void*` | `p1f80` |  |
| - | `void*` | `p1f88` |  |
| - | `void*` | `p1f90` |  |
| - | `void*` | `p1f98` |  |
| - | `void*` | `p1fa0` |  |
| - | `void*` | `p1fa8` |  |
| - | `void*` | `p1fb0` |  |
| - | `void*` | `p1fb8` |  |
| - | `void*` | `p1fc0` |  |
| - | `void*` | `p1fc8` |  |
| - | `void*` | `p1fd0` |  |
| - | `void*` | `p1fd8` |  |
| - | `void*` | `p1fe0` |  |
| - | `void*` | `p1fe8` |  |
| - | `void*` | `p1ff0` |  |
| - | `void*` | `p1ff8` |  |
| - | `void*` | `p2000` |  |
| - | `void*` | `p2008` |  |
| - | `void*` | `p2010` |  |
| - | `void*` | `p2018` |  |
| - | `void*` | `p2020` |  |
| - | `void*` | `p2028` |  |
| - | `void*` | `p2030` |  |
| - | `void*` | `p2038` |  |
| - | `void*` | `p2040` |  |
| - | `void*` | `p2048` |  |
| - | `void*` | `p2050` |  |
| - | `void*` | `p2058` |  |
| - | `void*` | `p2060` |  |
| - | `void*` | `p2068` |  |
| - | `void*` | `p2070` |  |
| - | `void*` | `p2078` |  |
| - | `void*` | `p2080` |  |
| - | `void*` | `p2088` |  |
| - | `void*` | `p2090` |  |
| - | `void*` | `p2098` |  |
| - | `void*` | `p20a0` |  |
| - | `void*` | `p20a8` |  |
| - | `void*` | `p20b0` |  |
| - | `void*` | `p20b8` |  |
| - | `void*` | `p20c0` |  |
| - | `void*` | `p20c8` |  |
| - | `void*` | `p20d0` |  |
| - | `void*` | `p20d8` |  |
| - | `void*` | `p20e0` |  |
| - | `void*` | `p20e8` |  |
| - | `void*` | `p20f0` |  |
| - | `void*` | `p20f8` |  |
| - | `void*` | `p2100` |  |
| - | `void*` | `p2108` |  |
| - | `void*` | `p2110` |  |
| - | `void*` | `p2118` |  |
| - | `void*` | `p2120` |  |
| - | `void*` | `p2128` |  |
| - | `void*` | `p2130` |  |
| - | `void*` | `p2138` |  |
| - | `void*` | `p2140` |  |
| - | `void*` | `p2148` |  |
| - | `void*` | `p2150` |  |
| - | `void*` | `p2158` |  |
| - | `void*` | `p2160` |  |
| - | `void*` | `p2168` |  |
| - | `void*` | `p2170` |  |
| - | `void*` | `p2178` |  |
| - | `void*` | `p2180` |  |
| - | `void*` | `p2188` |  |
| - | `void*` | `p2190` |  |
| - | `void*` | `p2198` |  |
| - | `void*` | `p21a0` |  |
| - | `void*` | `p21a8` |  |
| - | `void*` | `p21b0` |  |
| - | `void*` | `p21b8` |  |
| - | `void*` | `p21c0` |  |
| - | `void*` | `p21c8` |  |
| - | `void*` | `p21d0` |  |
| - | `void*` | `p21d8` |  |
| - | `void*` | `p21e0` |  |
| - | `void*` | `p21e8` |  |
| - | `void*` | `p21f0` |  |
| - | `void*` | `p21f8` |  |
| - | `void*` | `p2200` |  |
| - | `void*` | `p2208` |  |
| - | `void*` | `p2210` |  |
| - | `void*` | `p2218` |  |
| - | `void*` | `p2220` |  |
| - | `void*` | `p2228` |  |
| - | `void*` | `p2230` |  |
| - | `void*` | `p2238` |  |
| - | `void*` | `p2240` |  |
| - | `void*` | `p2248` |  |
| - | `void*` | `p2250` |  |
| - | `void*` | `p2258` |  |
| - | `void*` | `p2260` |  |
| - | `void*` | `p2268` |  |
| - | `void*` | `p2270` |  |
| - | `void*` | `p2278` |  |
| - | `void*` | `p2280` |  |
| - | `void*` | `p2288` |  |
| - | `void*` | `p2290` |  |
| - | `void*` | `p2298` |  |
| - | `void*` | `p22a0` |  |
| - | `void*` | `p22a8` |  |
| - | `void*` | `p22b0` |  |
| - | `void*` | `p22b8` |  |
| - | `void*` | `p22c0` |  |
| - | `void*` | `p22c8` |  |
| - | `void*` | `p22d0` |  |
| - | `void*` | `p22d8` |  |
| - | `void*` | `p22e0` |  |
| - | `void*` | `p22e8` |  |
| - | `void*` | `p22f0` |  |
| - | `void*` | `p22f8` |  |
| - | `void*` | `p2300` |  |
| - | `void*` | `p2308` |  |
| - | `void*` | `p2310` |  |
| - | `void*` | `p2318` |  |
| - | `void*` | `p2320` |  |
| - | `void*` | `p2328` |  |
| - | `void*` | `p2330` |  |
| - | `void*` | `p2338` |  |
| - | `void*` | `p2340` |  |
| - | `void*` | `p2348` |  |
| - | `void*` | `p2350` |  |
| - | `void*` | `p2358` |  |
| - | `void*` | `p2360` |  |
| - | `void*` | `p2368` |  |
| - | `void*` | `p2370` |  |
| - | `void*` | `p2378` |  |
| - | `void*` | `p2380` |  |
| - | `void*` | `p2388` |  |
| - | `void*` | `p2390` |  |
| - | `void*` | `p2398` |  |
| - | `void*` | `p23a0` |  |
| - | `void*` | `p23a8` |  |
| - | `void*` | `p23b0` |  |
| - | `void*` | `p23b8` |  |
| - | `void*` | `p23c0` |  |
| - | `void*` | `p23c8` |  |
| - | `void*` | `p23d0` |  |
| - | `void*` | `p23d8` |  |
| - | `void*` | `p23e0` |  |
| - | `void*` | `p23e8` |  |
| - | `void*` | `p23f0` |  |
| - | `void*` | `p23f8` |  |
| - | `void*` | `p2400` |  |
| - | `void*` | `p2408` |  |
| - | `void*` | `p2410` |  |
| - | `void*` | `p2418` |  |
| - | `void*` | `p2420` |  |
| - | `void*` | `p2428` |  |
| - | `void*` | `p2430` |  |
| - | `void*` | `p2438` |  |
| - | `void*` | `p2440` |  |
| - | `void*` | `p2448` |  |
| - | `void*` | `p2450` |  |
| - | `void*` | `p2458` |  |
| - | `void*` | `p2460` |  |
| - | `void*` | `p2468` |  |
| - | `void*` | `p2470` |  |
| - | `void*` | `p2478` |  |
| - | `void*` | `p2480` |  |
| - | `void*` | `p2488` |  |
| - | `void*` | `p2490` |  |
| - | `void*` | `p2498` |  |
| - | `void*` | `p24a0` |  |
| - | `void*` | `p24a8` |  |
| - | `void*` | `p24b0` |  |
| - | `void*` | `p24b8` |  |
| - | `void*` | `p24c0` |  |
| - | `void*` | `p24c8` |  |
| - | `void*` | `p24d0` |  |
| - | `void*` | `p24d8` |  |
| - | `void*` | `p24e0` |  |
| - | `void*` | `p24e8` |  |
| - | `void*` | `p24f0` |  |
| - | `void*` | `p24f8` |  |
| - | `void*` | `p2500` |  |
| - | `void*` | `p2508` |  |
| - | `void*` | `p2510` |  |
| - | `void*` | `p2518` |  |
| - | `void*` | `p2520` |  |
| - | `void*` | `p2528` |  |
| - | `void*` | `p2530` |  |
| - | `void*` | `p2538` |  |
| - | `void*` | `p2540` |  |
| - | `void*` | `p2548` |  |
| - | `void*` | `p2550` |  |
| - | `void*` | `p2558` |  |
| - | `void*` | `p2560` |  |
| - | `void*` | `p2568` |  |
| - | `void*` | `p2570` |  |
| - | `void*` | `p2578` |  |
| - | `void*` | `p2580` |  |
| - | `void*` | `p2588` |  |
| - | `void*` | `p2590` |  |
| - | `void*` | `p2598` |  |
| - | `void*` | `p25a0` |  |
| - | `void*` | `p25a8` |  |
| - | `void*` | `p25b0` |  |
| - | `void*` | `p25b8` |  |
| - | `void*` | `p25c0` |  |
| - | `void*` | `p25c8` |  |
| - | `void*` | `p25d0` |  |
| - | `void*` | `p25d8` |  |
| - | `void*` | `p25e0` |  |
| - | `void*` | `p25e8` |  |
| - | `void*` | `p25f0` |  |
| - | `void*` | `p25f8` |  |
| - | `void*` | `p2600` |  |
| - | `void*` | `p2608` |  |
| - | `void*` | `p2610` |  |
| - | `void*` | `p2618` |  |
| - | `void*` | `p2620` |  |
| - | `void*` | `p2628` |  |
| - | `void*` | `p2630` |  |
| - | `void*` | `p2638` |  |
| - | `void*` | `p2640` |  |
| - | `void*` | `p2648` |  |
| - | `void*` | `p2650` |  |
| - | `void*` | `p2658` |  |
| - | `void*` | `p2660` |  |
| - | `void*` | `p2668` |  |
| - | `void*` | `p2670` |  |
| - | `void*` | `p2678` |  |
| - | `void*` | `p2680` |  |
| - | `void*` | `p2688` |  |
| - | `void*` | `p2690` |  |
| - | `void*` | `p2698` |  |
| - | `void*` | `p26a0` |  |
| - | `void*` | `p26a8` |  |
| - | `void*` | `p26b0` |  |
| - | `void*` | `p26b8` |  |
| - | `void*` | `p26c0` |  |
| - | `void*` | `p26c8` |  |
| - | `void*` | `p26d0` |  |
| - | `void*` | `p26d8` |  |
| - | `void*` | `p26e0` |  |
| - | `void*` | `p26e8` |  |
| - | `void*` | `p26f0` |  |
| - | `void*` | `p26f8` |  |
| - | `void*` | `p2700` |  |
| - | `void*` | `p2708` |  |
| - | `void*` | `p2710` |  |
| - | `void*` | `p2718` |  |
| - | `void*` | `p2720` |  |
| - | `void*` | `p2728` |  |
| - | `void*` | `p2730` |  |
| - | `void*` | `p2738` |  |
| - | `void*` | `p2740` |  |
| - | `void*` | `p2748` |  |
| - | `void*` | `p2750` |  |
| - | `void*` | `p2758` |  |
| - | `void*` | `p2760` |  |
| - | `void*` | `p2768` |  |
| - | `void*` | `p2770` |  |
| - | `void*` | `p2778` |  |
| - | `void*` | `p2780` |  |
| - | `void*` | `p2788` |  |
| - | `void*` | `p2790` |  |
| - | `void*` | `p2798` |  |
| - | `void*` | `p27a0` |  |
| - | `void*` | `p27a8` |  |
| - | `void*` | `p27b0` |  |
| - | `void*` | `p27b8` |  |
| - | `void*` | `p27c0` |  |
| - | `void*` | `p27c8` |  |
| - | `void*` | `p27d0` |  |
| - | `void*` | `p27d8` |  |
| - | `void*` | `p27e0` |  |
| - | `void*` | `p27e8` |  |
| - | `void*` | `p27f0` |  |
| - | `void*` | `p27f8` |  |
| - | `void*` | `p2800` |  |
| - | `void*` | `p2808` |  |
| - | `void*` | `p2810` |  |
| - | `void*` | `p2818` |  |
| - | `void*` | `p2820` |  |
| - | `void*` | `p2828` |  |
| - | `void*` | `p2830` |  |
| - | `void*` | `p2838` |  |
| - | `void*` | `p2840` |  |
| - | `void*` | `p2848` |  |
| - | `void*` | `p2850` |  |
| - | `void*` | `p2858` |  |
| - | `void*` | `p2860` |  |
| - | `void*` | `p2868` |  |
| - | `void*` | `p2870` |  |
| - | `void*` | `p2878` |  |
| - | `void*` | `p2880` |  |
| - | `void*` | `p2888` |  |
| - | `void*` | `p2890` |  |
| - | `void*` | `p2898` |  |
| - | `void*` | `p28a0` |  |
| - | `void*` | `p28a8` |  |
| - | `void*` | `p28b0` |  |
| - | `void*` | `p28b8` |  |
| - | `void*` | `p28c0` |  |
| - | `void*` | `p28c8` |  |
| - | `void*` | `p28d0` |  |
| - | `void*` | `p28d8` |  |
| - | `void*` | `p28e0` |  |
| - | `void*` | `p28e8` |  |
| - | `void*` | `p28f0` |  |
| - | `void*` | `p28f8` |  |
| - | `void*` | `p2900` |  |
| - | `void*` | `p2908` |  |
| - | `void*` | `p2910` |  |
| - | `void*` | `p2918` |  |
| - | `void*` | `p2920` |  |
| - | `void*` | `p2928` |  |
| - | `void*` | `p2930` |  |
| - | `void*` | `p2938` |  |
| - | `void*` | `p2940` |  |
| - | `void*` | `p2948` |  |
| - | `void*` | `p2950` |  |
| - | `void*` | `p2958` |  |
| - | `void*` | `p2960` |  |
| - | `void*` | `p2968` |  |
| - | `void*` | `p2970` |  |
| - | `void*` | `p2978` |  |
| - | `void*` | `p2980` |  |
| - | `void*` | `p2988` |  |
| - | `void*` | `p2990` |  |
| - | `void*` | `p2998` |  |
| - | `void*` | `p29a0` |  |
| - | `void*` | `p29a8` |  |
| - | `void*` | `p29b0` |  |
| - | `void*` | `p29b8` |  |
| - | `void*` | `p29c0` |  |
| - | `void*` | `p29c8` |  |
| - | `void*` | `p29d0` |  |
| - | `void*` | `p29d8` |  |
| - | `void*` | `p29e0` |  |
| - | `void*` | `p29e8` |  |
| - | `void*` | `p29f0` |  |
| - | `void*` | `p29f8` |  |
| - | `void*` | `p2a00` |  |
| - | `void*` | `p2a08` |  |
| - | `void*` | `p2a10` |  |
| - | `void*` | `p2a18` |  |
| - | `void*` | `p2a20` |  |
| - | `void*` | `p2a28` |  |
| - | `void*` | `p2a30` |  |
| - | `void*` | `p2a38` |  |
| - | `void*` | `p2a40` |  |
| - | `void*` | `p2a48` |  |
| - | `void*` | `p2a50` |  |
| - | `void*` | `p2a58` |  |
| - | `void*` | `p2a60` |  |
| - | `void*` | `p2a68` |  |
| - | `void*` | `p2a70` |  |
| - | `void*` | `p2a78` |  |
| - | `void*` | `p2a80` |  |
| - | `void*` | `p2a88` |  |
| - | `void*` | `p2a90` |  |
| - | `void*` | `p2a98` |  |
| - | `void*` | `p2aa0` |  |
| - | `void*` | `p2aa8` |  |
| - | `void*` | `p2ab0` |  |
| - | `void*` | `p2ab8` |  |
| - | `void*` | `p2ac0` |  |
| - | `void*` | `p2ac8` |  |
| - | `void*` | `p2ad0` |  |
| - | `void*` | `p2ad8` |  |
| - | `void*` | `p2ae0` |  |
| - | `void*` | `p2ae8` |  |
| - | `void*` | `p2af0` |  |
| - | `void*` | `p2af8` |  |
| - | `void*` | `p2b00` |  |
| - | `void*` | `p2b08` |  |
| - | `void*` | `p2b10` |  |
| - | `void*` | `p2b18` |  |
| - | `void*` | `p2b20` |  |
| - | `void*` | `p2b28` |  |
| - | `void*` | `p2b30` |  |
| - | `void*` | `p2b38` |  |
| - | `void*` | `p2b40` |  |
| - | `void*` | `p2b48` |  |
| - | `void*` | `p2b50` |  |
| - | `void*` | `p2b58` |  |
| - | `void*` | `p2b60` |  |
| - | `void*` | `p2b68` |  |
| - | `void*` | `p2b70` |  |
| - | `void*` | `p2b78` |  |
| - | `void*` | `p2b80` |  |
| - | `void*` | `p2b88` |  |
| - | `void*` | `p2b90` |  |
| - | `void*` | `p2b98` |  |
| - | `void*` | `p2ba0` |  |
| - | `void*` | `p2ba8` |  |
| - | `void*` | `p2bb0` |  |
| - | `void*` | `p2bb8` |  |
| - | `void*` | `p2bc0` |  |
| - | `void*` | `p2bc8` |  |
| - | `void*` | `p2bd0` |  |
| - | `void*` | `p2bd8` |  |
| - | `void*` | `p2be0` |  |
| - | `void*` | `p2be8` |  |
| - | `void*` | `p2bf0` |  |
| - | `void*` | `p2bf8` |  |
| - | `void*` | `p2c00` |  |
| - | `void*` | `p2c08` |  |
| - | `void*` | `p2c10` |  |
| - | `void*` | `p2c18` |  |
| - | `void*` | `p2c20` |  |
| - | `void*` | `p2c28` |  |
| - | `void*` | `p2c30` |  |
| - | `void*` | `p2c38` |  |
| - | `void*` | `p2c40` |  |
| - | `void*` | `p2c48` |  |
| - | `void*` | `p2c50` |  |
| - | `void*` | `p2c58` |  |
| - | `void*` | `p2c60` |  |
| - | `void*` | `p2c68` |  |
| - | `void*` | `p2c70` |  |
| - | `void*` | `p2c78` |  |
| - | `void*` | `p2c80` |  |
| - | `void*` | `p2c88` |  |
| - | `void*` | `p2c90` |  |
| - | `void*` | `p2c98` |  |
| - | `void*` | `p2ca0` |  |
| - | `void*` | `p2ca8` |  |
| - | `void*` | `p2cb0` |  |
| - | `void*` | `p2cb8` |  |
| - | `void*` | `p2cc0` |  |
| - | `void*` | `p2cc8` |  |
| - | `void*` | `p2cd0` |  |
| - | `void*` | `p2cd8` |  |
| - | `void*` | `p2ce0` |  |
| - | `void*` | `p2ce8` |  |
| - | `void*` | `p2cf0` |  |
| - | `void*` | `p2cf8` |  |
| - | `void*` | `p2d00` |  |
| - | `void*` | `p2d08` |  |
| - | `void*` | `p2d10` |  |
| - | `void*` | `p2d18` |  |
| - | `void*` | `p2d20` |  |
| - | `void*` | `p2d28` |  |
| - | `void*` | `p2d30` |  |
| - | `void*` | `p2d38` |  |
| - | `void*` | `p2d40` |  |
| - | `void*` | `p2d48` |  |
| - | `void*` | `p2d50` |  |
| - | `void*` | `p2d58` |  |
| - | `void*` | `p2d60` |  |
| - | `void*` | `p2d68` |  |
| - | `void*` | `p2d70` |  |
| - | `void*` | `p2d78` |  |
| - | `void*` | `p2d80` |  |
| - | `void*` | `p2d88` |  |
| - | `void*` | `p2d90` |  |
| - | `void*` | `p2d98` |  |
| - | `void*` | `p2da0` |  |
| - | `void*` | `p2da8` |  |
| - | `void*` | `p2db0` |  |
| - | `void*` | `p2db8` |  |
| - | `void*` | `p2dc0` |  |
| - | `void*` | `p2dc8` |  |
| - | `void*` | `p2dd0` |  |
| - | `void*` | `p2dd8` |  |
| - | `void*` | `p2de0` |  |
| - | `void*` | `p2de8` |  |
| - | `void*` | `p2df0` |  |
| - | `void*` | `p2df8` |  |
| - | `void*` | `p2e00` |  |
| - | `void*` | `p2e08` |  |
| - | `void*` | `p2e10` |  |
| - | `void*` | `p2e18` |  |
| - | `void*` | `p2e20` |  |
| - | `void*` | `p2e28` |  |
| - | `void*` | `p2e30` |  |
| - | `void*` | `p2e38` |  |
| - | `void*` | `p2e40` |  |
| - | `void*` | `p2e48` |  |
| - | `void*` | `p2e50` |  |
| - | `void*` | `p2e58` |  |
| - | `void*` | `p2e60` |  |
| - | `void*` | `p2e68` |  |
| - | `void*` | `p2e70` |  |
| - | `void*` | `p2e78` |  |
| - | `void*` | `p2e80` |  |
| - | `void*` | `p2e88` |  |
| - | `void*` | `p2e90` |  |
| - | `void*` | `p2e98` |  |
| - | `void*` | `p2ea0` |  |
| - | `void*` | `p2ea8` |  |
| - | `void*` | `p2eb0` |  |
| - | `void*` | `p2eb8` |  |
| - | `void*` | `p2ec0` |  |
| - | `void*` | `p2ec8` |  |
| - | `void*` | `p2ed0` |  |
| - | `void*` | `p2ed8` |  |
| - | `void*` | `p2ee0` |  |
| - | `void*` | `p2ee8` |  |
| - | `void*` | `p2ef0` |  |
| - | `void*` | `p2ef8` |  |
| - | `void*` | `p2f00` |  |
| - | `void*` | `p2f08` |  |
| - | `void*` | `p2f10` |  |
| - | `void*` | `p2f18` |  |
| - | `void*` | `p2f20` |  |
| - | `void*` | `p2f28` |  |
| - | `void*` | `p2f30` |  |
| - | `void*` | `p2f38` |  |
| - | `void*` | `p2f40` |  |
| - | `void*` | `p2f48` |  |
| - | `void*` | `p2f50` |  |
| - | `void*` | `p2f58` |  |
| - | `void*` | `p2f60` |  |
| - | `void*` | `p2f68` |  |
| - | `void*` | `p2f70` |  |
| - | `void*` | `p2f78` |  |
| - | `void*` | `p2f80` |  |
| - | `void*` | `p2f88` |  |
| - | `void*` | `p2f90` |  |
| - | `void*` | `p2f98` |  |
| - | `void*` | `p2fa0` |  |
| - | `void*` | `p2fa8` |  |
| - | `void*` | `p2fb0` |  |
| - | `void*` | `p2fb8` |  |
| - | `void*` | `p2fc0` |  |
| - | `void*` | `p2fc8` |  |
| - | `void*` | `p2fd0` |  |
| - | `void*` | `p2fd8` |  |
| - | `void*` | `p2fe0` |  |
| - | `void*` | `p2fe8` |  |
| - | `void*` | `p2ff0` |  |
| - | `void*` | `p2ff8` |  |
| - | `void*` | `p3000` |  |
| - | `void*` | `p3008` |  |
| - | `void*` | `p3010` |  |
| - | `void*` | `p3018` |  |
| - | `void*` | `p3020` |  |
| - | `void*` | `p3028` |  |
| - | `void*` | `p3030` |  |
| - | `void*` | `p3038` |  |
| - | `void*` | `p3040` |  |
| - | `void*` | `p3048` |  |
| - | `void*` | `p3050` |  |
| - | `void*` | `p3058` |  |
| - | `void*` | `p3060` |  |
| - | `void*` | `p3068` |  |
| - | `void*` | `p3070` |  |
| - | `void*` | `p3078` |  |
| - | `void*` | `p3080` |  |
| - | `void*` | `p3088` |  |
| - | `void*` | `p3090` |  |
| - | `void*` | `p3098` |  |
| - | `void*` | `p30a0` |  |
| - | `void*` | `p30a8` |  |
| - | `void*` | `p30b0` |  |
| - | `void*` | `p30b8` |  |
| - | `void*` | `p30c0` |  |
| - | `void*` | `p30c8` |  |
| - | `void*` | `p30d0` |  |
| - | `void*` | `p30d8` |  |
| - | `void*` | `p30e0` |  |
| - | `void*` | `p30e8` |  |
| - | `void*` | `p30f0` |  |
| - | `void*` | `p30f8` |  |
| - | `void*` | `p3100` |  |
| - | `void*` | `p3108` |  |
| - | `void*` | `p3110` |  |
| - | `void*` | `p3118` |  |
| - | `void*` | `p3120` |  |
| - | `void*` | `p3128` |  |
| - | `void*` | `p3130` |  |
| - | `void*` | `p3138` |  |
| - | `void*` | `p3140` |  |
| - | `void*` | `p3148` |  |
| - | `void*` | `p3150` |  |
| - | `void*` | `p3158` |  |
| - | `void*` | `p3160` |  |
| - | `void*` | `p3168` |  |
| - | `void*` | `p3170` |  |
| - | `void*` | `p3178` |  |
| - | `void*` | `p3180` |  |
| - | `void*` | `p3188` |  |
| - | `void*` | `p3190` |  |
| - | `void*` | `p3198` |  |
| - | `void*` | `p31a0` |  |
| - | `void*` | `p31a8` |  |
| - | `void*` | `p31b0` |  |
| - | `void*` | `p31b8` |  |
| - | `void*` | `p31c0` |  |
| - | `void*` | `p31c8` |  |
| - | `void*` | `p31d0` |  |
| - | `void*` | `p31d8` |  |
| - | `void*` | `p31e0` |  |
| - | `void*` | `p31e8` |  |
| - | `void*` | `p31f0` |  |
| - | `void*` | `p31f8` |  |
| - | `void*` | `p3200` |  |
| - | `void*` | `p3208` |  |
| - | `void*` | `p3210` |  |
| - | `void*` | `p3218` |  |
| - | `void*` | `p3220` |  |
| - | `void*` | `p3228` |  |
| - | `void*` | `p3230` |  |
| - | `void*` | `p3238` |  |
| - | `void*` | `p3240` |  |
| - | `void*` | `p3248` |  |
| - | `void*` | `p3250` |  |
| - | `void*` | `p3258` |  |
| - | `void*` | `p3260` |  |
| - | `void*` | `p3268` |  |
| - | `void*` | `p3270` |  |
| - | `void*` | `p3278` |  |
| - | `void*` | `p3280` |  |
| - | `void*` | `p3288` |  |
| - | `void*` | `p3290` |  |
| - | `void*` | `p3298` |  |
| - | `void*` | `p32a0` |  |
| - | `void*` | `p32a8` |  |
| - | `void*` | `p32b0` |  |
| - | `void*` | `p32b8` |  |
| - | `void*` | `p32c0` |  |
| - | `void*` | `p32c8` |  |
| - | `void*` | `p32d0` |  |
| - | `void*` | `p32d8` |  |
| - | `void*` | `p32e0` |  |
| - | `void*` | `p32e8` |  |
| - | `void*` | `p32f0` |  |
| - | `void*` | `p32f8` |  |
| - | `void*` | `p3300` |  |
| - | `void*` | `p3308` |  |
| - | `void*` | `p3310` |  |
| - | `void*` | `p3318` |  |
| - | `void*` | `p3320` |  |
| - | `void*` | `p3328` |  |
| - | `void*` | `p3330` |  |
| - | `void*` | `p3338` |  |
| - | `void*` | `p3340` |  |
| - | `void*` | `p3348` |  |
| - | `void*` | `p3350` |  |
| - | `void*` | `p3358` |  |
| - | `void*` | `p3360` |  |
| - | `void*` | `p3368` |  |
| - | `void*` | `p3370` |  |
| - | `void*` | `p3378` |  |
| - | `void*` | `p3380` |  |
| - | `void*` | `p3388` |  |
| - | `void*` | `p3390` |  |
| - | `void*` | `p3398` |  |
| - | `void*` | `p33a0` |  |
| - | `void*` | `p33a8` |  |
| - | `void*` | `p33b0` |  |
| - | `void*` | `p33b8` |  |
| - | `void*` | `p33c0` |  |
| - | `void*` | `p33c8` |  |
| - | `void*` | `p33d0` |  |
| - | `void*` | `p33d8` |  |
| - | `void*` | `p33e0` |  |
| - | `void*` | `p33e8` |  |
| - | `void*` | `p33f0` |  |
| - | `void*` | `p33f8` |  |
| - | `void*` | `p3400` |  |
| - | `void*` | `p3408` |  |
| - | `void*` | `p3410` |  |
| - | `void*` | `p3418` |  |
| - | `void*` | `p3420` |  |
| - | `void*` | `p3428` |  |
| - | `void*` | `p3430` |  |
| - | `void*` | `p3438` |  |
| - | `void*` | `p3440` |  |
| - | `void*` | `p3448` |  |
| - | `void*` | `p3450` |  |
| - | `void*` | `p3458` |  |
| - | `void*` | `p3460` |  |
| - | `void*` | `p3468` |  |
| - | `void*` | `p3470` |  |
| - | `void*` | `p3478` |  |
| - | `void*` | `p3480` |  |
| - | `void*` | `p3488` |  |
| - | `void*` | `p3490` |  |
| - | `void*` | `p3498` |  |
| - | `void*` | `p34a0` |  |
| - | `void*` | `p34a8` |  |
| - | `void*` | `p34b0` |  |
| - | `void*` | `p34b8` |  |
| - | `void*` | `p34c0` |  |
| - | `void*` | `p34c8` |  |
| - | `void*` | `p34d0` |  |
| - | `void*` | `p34d8` |  |
| - | `void*` | `p34e0` |  |
| - | `void*` | `p34e8` |  |
| - | `void*` | `p34f0` |  |
| - | `void*` | `p34f8` |  |
| - | `void*` | `p3500` |  |
| - | `void*` | `p3508` |  |
| - | `void*` | `p3510` |  |
| - | `void*` | `p3518` |  |
| - | `void*` | `p3520` |  |
| - | `void*` | `p3528` |  |
| - | `void*` | `p3530` |  |
| - | `void*` | `p3538` |  |
| - | `void*` | `p3540` |  |
| - | `void*` | `p3548` |  |
| - | `void*` | `p3550` |  |
| - | `void*` | `p3558` |  |
| - | `void*` | `p3560` |  |
| - | `void*` | `p3568` |  |
| - | `void*` | `p3570` |  |
| - | `void*` | `p3578` |  |
| - | `void*` | `p3580` |  |
| - | `void*` | `p3588` |  |
| - | `void*` | `p3590` |  |
| - | `void*` | `p3598` |  |
| - | `void*` | `p35a0` |  |
| - | `void*` | `p35a8` |  |
| - | `void*` | `p35b0` |  |
| - | `void*` | `p35b8` |  |
| - | `void*` | `p35c0` |  |
| - | `void*` | `p35c8` |  |
| - | `void*` | `p35d0` |  |
| - | `void*` | `p35d8` |  |
| - | `void*` | `p35e0` |  |
| - | `void*` | `p35e8` |  |
| - | `void*` | `p35f0` |  |
| - | `void*` | `p35f8` |  |
| - | `void*` | `p3600` |  |
| - | `void*` | `p3608` |  |
| - | `void*` | `p3610` |  |
| - | `void*` | `p3618` |  |
| - | `void*` | `p3620` |  |
| - | `void*` | `p3628` |  |
| - | `void*` | `p3630` |  |
| - | `void*` | `p3638` |  |
| - | `void*` | `p3640` |  |
| - | `void*` | `p3648` |  |
| - | `void*` | `p3650` |  |
| - | `void*` | `p3658` |  |
| - | `void*` | `p3660` |  |
| - | `void*` | `p3668` |  |
| - | `void*` | `p3670` |  |
| - | `void*` | `p3678` |  |
| - | `void*` | `p3680` |  |
| - | `void*` | `p3688` |  |
| - | `void*` | `p3690` |  |
| - | `void*` | `p3698` |  |
| - | `void*` | `p36a0` |  |
| - | `void*` | `p36a8` |  |
| - | `void*` | `p36b0` |  |
| - | `void*` | `p36b8` |  |
| - | `void*` | `p36c0` |  |
| - | `void*` | `p36c8` |  |
| - | `void*` | `p36d0` |  |
| - | `void*` | `p36d8` |  |
| - | `void*` | `p36e0` |  |
| - | `void*` | `p36e8` |  |
| - | `void*` | `p36f0` |  |
| - | `void*` | `p36f8` |  |
| - | `void*` | `p3700` |  |
| - | `void*` | `p3708` |  |
| - | `void*` | `p3710` |  |
| - | `void*` | `p3718` |  |
| - | `void*` | `p3720` |  |
| - | `void*` | `p3728` |  |
| - | `void*` | `p3730` |  |
| - | `void*` | `p3738` |  |
| - | `void*` | `p3740` |  |
| - | `void*` | `p3748` |  |
| - | `void*` | `p3750` |  |
| - | `void*` | `p3758` |  |
| - | `void*` | `p3760` |  |
| - | `void*` | `p3768` |  |
| - | `void*` | `p3770` |  |
| - | `void*` | `p3778` |  |
| - | `void*` | `p3780` |  |
| - | `void*` | `p3788` |  |
| - | `void*` | `p3790` |  |
| - | `void*` | `p3798` |  |
| - | `void*` | `p37a0` |  |
| - | `void*` | `p37a8` |  |
| - | `void*` | `p37b0` |  |
| - | `void*` | `p37b8` |  |
| - | `void*` | `p37c0` |  |
| - | `void*` | `p37c8` |  |
| - | `void*` | `p37d0` |  |
| - | `void*` | `p37d8` |  |
| - | `void*` | `p37e0` |  |
| - | `void*` | `p37e8` |  |
| - | `void*` | `p37f0` |  |
| - | `void*` | `p37f8` |  |
| - | `void*` | `p3800` |  |
| - | `void*` | `p3808` |  |
| - | `void*` | `p3810` |  |
| - | `void*` | `p3818` |  |
| - | `void*` | `p3820` |  |
| - | `void*` | `p3828` |  |
| - | `void*` | `p3830` |  |
| - | `void*` | `p3838` |  |
| - | `void*` | `p3840` |  |
| - | `void*` | `p3848` |  |
| - | `void*` | `p3850` |  |
| - | `void*` | `p3858` |  |
| - | `void*` | `p3860` |  |
| - | `void*` | `p3868` |  |
| - | `void*` | `p3870` |  |
| - | `void*` | `p3878` |  |
| - | `void*` | `p3880` |  |
| - | `void*` | `p3888` |  |
| - | `void*` | `p3890` |  |
| - | `void*` | `p3898` |  |
| - | `void*` | `p38a0` |  |
| - | `void*` | `p38a8` |  |
| - | `void*` | `p38b0` |  |
| - | `void*` | `p38b8` |  |
| - | `void*` | `p38c0` |  |
| - | `void*` | `p38c8` |  |
| - | `void*` | `p38d0` |  |
| - | `void*` | `p38d8` |  |
| - | `void*` | `p38e0` |  |
| - | `void*` | `p38e8` |  |
| - | `void*` | `p38f0` |  |
| - | `void*` | `p38f8` |  |
| - | `void*` | `p3900` |  |
| - | `void*` | `p3908` |  |
| - | `void*` | `p3910` |  |
| - | `void*` | `p3918` |  |
| - | `void*` | `p3920` |  |
| - | `void*` | `p3928` |  |
| - | `void*` | `p3930` |  |
| - | `void*` | `p3938` |  |
| - | `void*` | `p3940` |  |
| - | `void*` | `p3948` |  |
| - | `void*` | `p3950` |  |
| - | `void*` | `p3958` |  |
| - | `void*` | `p3960` |  |
| - | `void*` | `p3968` |  |
| - | `void*` | `p3970` |  |
| - | `void*` | `p3978` |  |
| - | `void*` | `p3980` |  |
| - | `void*` | `p3988` |  |
| - | `void*` | `p3990` |  |
| - | `void*` | `p3998` |  |
| - | `void*` | `p39a0` |  |
| - | `void*` | `p39a8` |  |
| - | `void*` | `p39b0` |  |
| - | `void*` | `p39b8` |  |
| - | `void*` | `p39c0` |  |
| - | `void*` | `p39c8` |  |
| - | `void*` | `p39d0` |  |
| - | `void*` | `p39d8` |  |
| - | `void*` | `p39e0` |  |
| - | `void*` | `p39e8` |  |
| - | `void*` | `p39f0` |  |
| - | `void*` | `p39f8` |  |
| - | `void*` | `p3a00` |  |
| - | `void*` | `p3a08` |  |
| - | `void*` | `p3a10` |  |
| - | `void*` | `p3a18` |  |
| - | `void*` | `p3a20` |  |
| - | `void*` | `p3a28` |  |
| - | `void*` | `p3a30` |  |
| - | `void*` | `p3a38` |  |
| - | `void*` | `p3a40` |  |
| - | `void*` | `p3a48` |  |
| - | `void*` | `p3a50` |  |
| - | `void*` | `p3a58` |  |
| - | `void*` | `p3a60` |  |
| - | `void*` | `p3a68` |  |
| - | `void*` | `p3a70` |  |
| - | `void*` | `p3a78` |  |
| - | `void*` | `p3a80` |  |
| - | `void*` | `p3a88` |  |
| - | `void*` | `p3a90` |  |
| - | `void*` | `p3a98` |  |
| - | `void*` | `p3aa0` |  |
| - | `void*` | `p3aa8` |  |
| - | `void*` | `p3ab0` |  |
| - | `void*` | `p3ab8` |  |
| - | `void*` | `p3ac0` |  |
| - | `void*` | `p3ac8` |  |
| - | `void*` | `p3ad0` |  |
| - | `void*` | `p3ad8` |  |
| - | `void*` | `p3ae0` |  |
| - | `void*` | `p3ae8` |  |
| - | `void*` | `p3af0` |  |
| - | `void*` | `p3af8` |  |
| - | `void*` | `p3b00` |  |
| - | `void*` | `p3b08` |  |
| - | `void*` | `p3b10` |  |
| - | `void*` | `p3b18` |  |
| - | `void*` | `p3b20` |  |
| - | `void*` | `p3b28` |  |
| - | `void*` | `p3b30` |  |
| - | `void*` | `p3b38` |  |
| - | `void*` | `p3b40` |  |
| - | `void*` | `p3b48` |  |
| - | `void*` | `p3b50` |  |
| - | `void*` | `p3b58` |  |
| - | `void*` | `p3b60` |  |
| - | `void*` | `p3b68` |  |
| - | `void*` | `p3b70` |  |
| - | `void*` | `p3b78` |  |
| - | `void*` | `p3b80` |  |
| - | `void*` | `p3b88` |  |
| - | `void*` | `p3b90` |  |
| - | `void*` | `p3b98` |  |
| - | `void*` | `p3ba0` |  |
| - | `void*` | `p3ba8` |  |
| - | `void*` | `p3bb0` |  |
| - | `void*` | `p3bb8` |  |
| - | `void*` | `p3bc0` |  |
| - | `void*` | `p3bc8` |  |
| - | `void*` | `p3bd0` |  |
| - | `void*` | `p3bd8` |  |
| - | `void*` | `p3be0` |  |
| - | `void*` | `p3be8` |  |
| - | `void*` | `p3bf0` |  |
| - | `void*` | `p3bf8` |  |
| - | `void*` | `p3c00` |  |
| - | `void*` | `p3c08` |  |
| - | `void*` | `p3c10` |  |
| - | `void*` | `p3c18` |  |
| - | `void*` | `p3c20` |  |
| - | `void*` | `p3c28` |  |
| - | `void*` | `p3c30` |  |
| - | `void*` | `p3c38` |  |
| - | `void*` | `p3c40` |  |
| - | `void*` | `p3c48` |  |
| - | `void*` | `p3c50` |  |
| - | `void*` | `p3c58` |  |
| - | `void*` | `p3c60` |  |
| - | `void*` | `p3c68` |  |
| - | `void*` | `p3c70` |  |
| - | `void*` | `p3c78` |  |
| - | `void*` | `p3c80` |  |
| - | `void*` | `p3c88` |  |
| - | `void*` | `p3c90` |  |
| - | `void*` | `p3c98` |  |
| - | `void*` | `p3ca0` |  |
| - | `void*` | `p3ca8` |  |
| - | `void*` | `p3cb0` |  |
| - | `void*` | `p3cb8` |  |
| - | `void*` | `p3cc0` |  |
| - | `void*` | `p3cc8` |  |
| - | `void*` | `p3cd0` |  |
| - | `void*` | `p3cd8` |  |
| - | `void*` | `p3ce0` |  |
| - | `void*` | `p3ce8` |  |
| - | `void*` | `p3cf0` |  |
| - | `void*` | `p3cf8` |  |
| - | `void*` | `p3d00` |  |
| - | `void*` | `p3d08` |  |
| - | `void*` | `p3d10` |  |
| - | `void*` | `p3d18` |  |
| - | `void*` | `p3d20` |  |
| - | `void*` | `p3d28` |  |
| - | `void*` | `p3d30` |  |
| - | `void*` | `p3d38` |  |
| - | `void*` | `p3d40` |  |
| - | `void*` | `p3d48` |  |
| - | `void*` | `p3d50` |  |
| - | `void*` | `p3d58` |  |
| - | `void*` | `p3d60` |  |
| - | `void*` | `p3d68` |  |
| - | `void*` | `p3d70` |  |
| - | `void*` | `p3d78` |  |
| - | `void*` | `p3d80` |  |
| - | `void*` | `p3d88` |  |
| - | `void*` | `p3d90` |  |
| - | `void*` | `p3d98` |  |
| - | `void*` | `p3da0` |  |
| - | `void*` | `p3da8` |  |
| - | `void*` | `p3db0` |  |
| - | `void*` | `p3db8` |  |
| - | `void*` | `p3dc0` |  |
| - | `void*` | `p3dc8` |  |
| - | `void*` | `p3dd0` |  |
| - | `void*` | `p3dd8` |  |
| - | `void*` | `p3de0` |  |
| - | `void*` | `p3de8` |  |
| - | `void*` | `p3df0` |  |
| - | `void*` | `p3df8` |  |
| - | `void*` | `p3e00` |  |
| - | `void*` | `p3e08` |  |
| - | `void*` | `p3e10` |  |
| - | `void*` | `p3e18` |  |
| - | `void*` | `p3e20` |  |
| - | `void*` | `p3e28` |  |
| - | `void*` | `p3e30` |  |
| - | `void*` | `p3e38` |  |
| - | `void*` | `p3e40` |  |
| - | `void*` | `p3e48` |  |
| - | `void*` | `p3e50` |  |
| - | `void*` | `p3e58` |  |
| - | `void*` | `p3e60` |  |
| - | `void*` | `p3e68` |  |
| - | `void*` | `p3e70` |  |
| - | `void*` | `p3e78` |  |
| - | `void*` | `p3e80` |  |
| - | `void*` | `p3e88` |  |
| - | `void*` | `p3e90` |  |
| - | `void*` | `p3e98` |  |
| - | `void*` | `p3ea0` |  |
| - | `void*` | `p3ea8` |  |
| - | `void*` | `p3eb0` |  |
| - | `void*` | `p3eb8` |  |
| - | `void*` | `p3ec0` |  |
| - | `void*` | `p3ec8` |  |
| - | `void*` | `p3ed0` |  |
| - | `void*` | `p3ed8` |  |
| - | `void*` | `p3ee0` |  |
| - | `void*` | `p3ee8` |  |
| - | `void*` | `p3ef0` |  |
| - | `void*` | `p3ef8` |  |
| - | `void*` | `p3f00` |  |
| - | `void*` | `p3f08` |  |
| - | `void*` | `p3f10` |  |
| - | `void*` | `p3f18` |  |
| - | `void*` | `p3f20` |  |
| - | `void*` | `p3f28` |  |
| - | `void*` | `p3f30` |  |
| - | `void*` | `p3f38` |  |
| - | `void*` | `p3f40` |  |
| - | `void*` | `p3f48` |  |
| - | `void*` | `p3f50` |  |
| - | `void*` | `p3f58` |  |
| - | `void*` | `p3f60` |  |
| - | `void*` | `p3f68` |  |
| - | `void*` | `p3f70` |  |
| - | `void*` | `p3f78` |  |
| - | `void*` | `p3f80` |  |
| - | `void*` | `p3f88` |  |
| - | `void*` | `p3f90` |  |
| - | `void*` | `p3f98` |  |
| - | `void*` | `p3fa0` |  |
| - | `void*` | `p3fa8` |  |
| - | `void*` | `p3fb0` |  |
| - | `void*` | `p3fb8` |  |
| - | `void*` | `p3fc0` |  |
| - | `void*` | `p3fc8` |  |
| - | `void*` | `p3fd0` |  |
| - | `void*` | `p3fd8` |  |
| - | `void*` | `p3fe0` |  |
| - | `void*` | `p3fe8` |  |
| - | `void*` | `p3ff0` |  |
| - | `void*` | `p3ff8` |  |
| - | `void*` | `p4000` |  |
| - | `void*` | `p4008` |  |
| - | `void*` | `p4010` |  |
| - | `void*` | `p4018` |  |
| - | `void*` | `p4020` |  |
| - | `void*` | `p4028` |  |
| - | `void*` | `p4030` |  |
| - | `void*` | `p4038` |  |
| - | `void*` | `p4040` |  |
| - | `void*` | `p4048` |  |
| - | `void*` | `p4050` |  |
| - | `void*` | `p4058` |  |
| - | `void*` | `p4060` |  |
| - | `void*` | `p4068` |  |
| - | `void*` | `p4070` |  |
| - | `void*` | `p4078` |  |
| - | `void*` | `p4080` |  |
| - | `void*` | `p4088` |  |
| - | `void*` | `p4090` |  |
| - | `void*` | `p4098` |  |
| - | `void*` | `p40a0` |  |
| - | `void*` | `p40a8` |  |
| - | `void*` | `p40b0` |  |
| - | `void*` | `p40b8` |  |
| - | `void*` | `p40c0` |  |
| - | `void*` | `p40c8` |  |
| - | `void*` | `p40d0` |  |
| - | `void*` | `p40d8` |  |
| - | `void*` | `p40e0` |  |
| - | `void*` | `p40e8` |  |
| - | `void*` | `p40f0` |  |
| - | `void*` | `p40f8` |  |
| - | `void*` | `p4100` |  |
| - | `void*` | `p4108` |  |
| - | `void*` | `p4110` |  |
| - | `void*` | `p4118` |  |
| - | `void*` | `p4120` |  |
| - | `void*` | `p4128` |  |
| - | `void*` | `p4130` |  |
| - | `void*` | `p4138` |  |
| - | `void*` | `p4140` |  |
| - | `void*` | `p4148` |  |
| - | `void*` | `p4150` |  |
| - | `void*` | `p4158` |  |
| - | `void*` | `p4160` |  |
| - | `void*` | `p4168` |  |
| - | `void*` | `p4170` |  |
| - | `void*` | `p4178` |  |
| - | `void*` | `p4180` |  |
| - | `void*` | `p4188` |  |
| - | `void*` | `p4190` |  |
| - | `void*` | `p4198` |  |
| - | `void*` | `p41a0` |  |
| - | `void*` | `p41a8` |  |
| - | `void*` | `p41b0` |  |
| - | `void*` | `p41b8` |  |
| - | `void*` | `p41c0` |  |
| - | `void*` | `p41c8` |  |
| - | `void*` | `p41d0` |  |
| - | `void*` | `p41d8` |  |
| - | `void*` | `p41e0` |  |
| - | `void*` | `p41e8` |  |
| - | `void*` | `p41f0` |  |
| - | `void*` | `p41f8` |  |
| - | `void*` | `p4200` |  |
| - | `void*` | `p4208` |  |
| - | `void*` | `p4210` |  |
| - | `void*` | `p4218` |  |
| - | `void*` | `p4220` |  |
| - | `void*` | `p4228` |  |
| - | `void*` | `p4230` |  |
| - | `void*` | `p4238` |  |
| - | `void*` | `p4240` |  |
| - | `void*` | `p4248` |  |
| - | `void*` | `p4250` |  |
| - | `void*` | `p4258` |  |
| - | `void*` | `p4260` |  |
| - | `void*` | `p4268` |  |
| - | `void*` | `p4270` |  |
| - | `void*` | `p4278` |  |
| - | `void*` | `p4280` |  |
| - | `void*` | `p4288` |  |
| - | `void*` | `p4290` |  |
| - | `void*` | `p4298` |  |
| - | `void*` | `p42a0` |  |
| - | `void*` | `p42a8` |  |
| - | `void*` | `p42b0` |  |
| - | `void*` | `p42b8` |  |
| - | `void*` | `p42c0` |  |
| - | `void*` | `p42c8` |  |
| - | `void*` | `p42d0` |  |
| - | `void*` | `p42d8` |  |
| - | `void*` | `p42e0` |  |
| - | `void*` | `p42e8` |  |
| - | `void*` | `p42f0` |  |
| - | `void*` | `p42f8` |  |
| - | `void*` | `p4300` |  |
| - | `void*` | `p4308` |  |
| - | `void*` | `p4310` |  |
| - | `void*` | `p4318` |  |
| - | `void*` | `p4320` |  |
| - | `void*` | `p4328` |  |
| - | `void*` | `p4330` |  |
| - | `void*` | `p4338` |  |
| - | `void*` | `p4340` |  |
| - | `void*` | `p4348` |  |
| - | `void*` | `p4350` |  |
| - | `void*` | `p4358` |  |
| - | `void*` | `p4360` |  |
| - | `void*` | `p4368` |  |
| - | `void*` | `p4370` |  |
| - | `void*` | `p4378` |  |
| - | `void*` | `p4380` |  |
| - | `void*` | `p4388` |  |
| - | `void*` | `p4390` |  |
| - | `void*` | `p4398` |  |
| - | `void*` | `p43a0` |  |
| - | `void*` | `p43a8` |  |
| - | `void*` | `p43b0` |  |
| - | `void*` | `p43b8` |  |
| - | `void*` | `p43c0` |  |
| - | `void*` | `p43c8` |  |
| - | `void*` | `p43d0` |  |
| - | `void*` | `p43d8` |  |
| - | `void*` | `p43e0` |  |
| - | `void*` | `p43e8` |  |
| - | `void*` | `p43f0` |  |
| - | `void*` | `p43f8` |  |
| - | `void*` | `p4400` |  |
| - | `void*` | `p4408` |  |
| - | `void*` | `p4410` |  |
| - | `void*` | `p4418` |  |
| - | `void*` | `p4420` |  |
| - | `void*` | `p4428` |  |
| - | `void*` | `p4430` |  |
| - | `void*` | `p4438` |  |
| - | `void*` | `p4440` |  |
| - | `void*` | `p4448` |  |
| - | `void*` | `p4450` |  |
| - | `void*` | `p4458` |  |
| - | `void*` | `p4460` |  |
| - | `void*` | `p4468` |  |
| - | `void*` | `p4470` |  |
| - | `void*` | `p4478` |  |
| - | `void*` | `p4480` |  |
| - | `void*` | `p4488` |  |
| - | `void*` | `p4490` |  |
| - | `void*` | `p4498` |  |
| - | `void*` | `p44a0` |  |
| - | `void*` | `p44a8` |  |
| - | `void*` | `p44b0` |  |
| - | `void*` | `p44b8` |  |
| - | `void*` | `p44c0` |  |
| - | `void*` | `p44c8` |  |
| - | `void*` | `p44d0` |  |
| - | `void*` | `p44d8` |  |
| - | `void*` | `p44e0` |  |
| - | `void*` | `p44e8` |  |
| - | `void*` | `p44f0` |  |
| - | `void*` | `p44f8` |  |
| - | `void*` | `p4500` |  |
| - | `void*` | `p4508` |  |
| - | `void*` | `p4510` |  |
| - | `void*` | `p4518` |  |
| - | `void*` | `p4520` |  |
| - | `void*` | `p4528` |  |
| - | `void*` | `p4530` |  |
| - | `void*` | `p4538` |  |
| - | `void*` | `p4540` |  |
| - | `void*` | `p4548` |  |
| - | `void*` | `p4550` |  |
| - | `void*` | `p4558` |  |
| - | `void*` | `p4560` |  |
| - | `void*` | `p4568` |  |
| - | `void*` | `p4570` |  |
| - | `void*` | `p4578` |  |
| - | `void*` | `p4580` |  |
| - | `void*` | `p4588` |  |
| - | `void*` | `p4590` |  |
| - | `void*` | `p4598` |  |
| - | `void*` | `p45a0` |  |
| - | `void*` | `p45a8` |  |
| - | `void*` | `p45b0` |  |
| - | `void*` | `p45b8` |  |
| - | `void*` | `p45c0` |  |
| - | `void*` | `p45c8` |  |
| - | `void*` | `p45d0` |  |
| - | `void*` | `p45d8` |  |
| - | `void*` | `p45e0` |  |
| - | `void*` | `p45e8` |  |
| - | `void*` | `p45f0` |  |
| - | `void*` | `p45f8` |  |
| - | `void*` | `p4600` |  |
| - | `void*` | `p4608` |  |
| - | `void*` | `p4610` |  |
| - | `void*` | `p4618` |  |
| - | `void*` | `p4620` |  |
| - | `void*` | `p4628` |  |
| - | `void*` | `p4630` |  |
| - | `void*` | `p4638` |  |
| - | `void*` | `p4640` |  |
| - | `void*` | `p4648` |  |
| - | `void*` | `p4650` |  |
| - | `void*` | `p4658` |  |
| - | `void*` | `p4660` |  |
| - | `void*` | `p4668` |  |
| - | `void*` | `p4670` |  |
| - | `void*` | `p4678` |  |
| - | `void*` | `p4680` |  |
| - | `void*` | `p4688` |  |
| - | `void*` | `p4690` |  |
| - | `void*` | `p4698` |  |
| - | `void*` | `p46a0` |  |
| - | `void*` | `p46a8` |  |
| - | `void*` | `p46b0` |  |
| - | `void*` | `p46b8` |  |
| - | `void*` | `p46c0` |  |
| - | `void*` | `p46c8` |  |
| - | `void*` | `p46d0` |  |
| - | `void*` | `p46d8` |  |
| - | `void*` | `p46e0` |  |
| - | `void*` | `p46e8` |  |
| - | `void*` | `p46f0` |  |
| - | `void*` | `p46f8` |  |
| - | `void*` | `p4700` |  |
| - | `void*` | `p4708` |  |
| - | `void*` | `p4710` |  |
| - | `void*` | `p4718` |  |
| - | `void*` | `p4720` |  |
| - | `void*` | `p4728` |  |
| - | `void*` | `p4730` |  |
| - | `void*` | `p4738` |  |
| - | `void*` | `p4740` |  |
| - | `void*` | `p4748` |  |
| - | `void*` | `p4750` |  |
| - | `void*` | `p4758` |  |
| - | `void*` | `p4760` |  |
| - | `void*` | `p4768` |  |
| - | `void*` | `p4770` |  |
| - | `void*` | `p4778` |  |
| - | `void*` | `p4780` |  |
| - | `void*` | `p4788` |  |
| - | `void*` | `p4790` |  |
| - | `void*` | `p4798` |  |
| - | `void*` | `p47a0` |  |
| - | `void*` | `p47a8` |  |
| - | `void*` | `p47b0` |  |
| - | `void*` | `p47b8` |  |
| - | `void*` | `p47c0` |  |
| - | `void*` | `p47c8` |  |
| - | `void*` | `p47d0` |  |
| - | `void*` | `p47d8` |  |
| - | `void*` | `p47e0` |  |
| - | `void*` | `p47e8` |  |
| - | `void*` | `p47f0` |  |
| - | `void*` | `p47f8` |  |
| - | `void*` | `p4800` |  |
| - | `void*` | `p4808` |  |
| - | `void*` | `p4810` |  |
| - | `void*` | `p4818` |  |
| - | `void*` | `p4820` |  |
| - | `void*` | `p4828` |  |
| - | `void*` | `p4830` |  |
| - | `void*` | `p4838` |  |
| - | `void*` | `p4840` |  |
| - | `void*` | `p4848` |  |
| - | `void*` | `p4850` |  |
| - | `void*` | `p4858` |  |
| - | `void*` | `p4860` |  |
| - | `void*` | `p4868` |  |
| - | `void*` | `p4870` |  |
| - | `void*` | `p4878` |  |
| - | `void*` | `p4880` |  |
| - | `void*` | `p4888` |  |
| - | `void*` | `p4890` |  |
| - | `void*` | `p4898` |  |
| - | `void*` | `p48a0` |  |
| - | `void*` | `p48a8` |  |
| - | `void*` | `p48b0` |  |
| - | `void*` | `p48b8` |  |
| - | `void*` | `p48c0` |  |
| - | `void*` | `p48c8` |  |
| - | `void*` | `p48d0` |  |
| - | `void*` | `p48d8` |  |
| - | `void*` | `p48e0` |  |
| - | `void*` | `p48e8` |  |
| - | `void*` | `p48f0` |  |
| - | `void*` | `p48f8` |  |
| - | `void*` | `p4900` |  |
| - | `void*` | `p4908` |  |
| - | `void*` | `p4910` |  |
| - | `void*` | `p4918` |  |
| - | `void*` | `p4920` |  |
| - | `void*` | `p4928` |  |
| - | `void*` | `p4930` |  |
| - | `void*` | `p4938` |  |
| - | `void*` | `p4940` |  |
| - | `void*` | `p4948` |  |
| - | `void*` | `p4950` |  |
| - | `void*` | `p4958` |  |
| - | `void*` | `p4960` |  |
| - | `void*` | `p4968` |  |
| - | `void*` | `p4970` |  |
| - | `void*` | `p4978` |  |
| - | `void*` | `p4980` |  |
| - | `void*` | `p4988` |  |
| - | `void*` | `p4990` |  |
| - | `void*` | `p4998` |  |
| - | `void*` | `p49a0` |  |
| - | `void*` | `p49a8` |  |
| - | `void*` | `p49b0` |  |
| - | `void*` | `p49b8` |  |
| - | `void*` | `p49c0` |  |
| - | `void*` | `p49c8` |  |
| - | `void*` | `p49d0` |  |
| - | `void*` | `p49d8` |  |
| - | `void*` | `p49e0` |  |
| - | `void*` | `p49e8` |  |
| - | `void*` | `p49f0` |  |
| - | `void*` | `p49f8` |  |
| - | `void*` | `p4a00` |  |
| - | `void*` | `p4a08` |  |
| - | `void*` | `p4a10` |  |
| - | `void*` | `p4a18` |  |
| - | `void*` | `p4a20` |  |
| - | `void*` | `p4a28` |  |
| - | `void*` | `p4a30` |  |
| - | `void*` | `p4a38` |  |
| - | `void*` | `p4a40` |  |
| - | `void*` | `p4a48` |  |
| - | `void*` | `p4a50` |  |
| - | `void*` | `p4a58` |  |
| - | `void*` | `p4a60` |  |
| - | `void*` | `p4a68` |  |
| - | `void*` | `p4a70` |  |
| - | `void*` | `p4a78` |  |
| - | `void*` | `p4a80` |  |
| - | `void*` | `p4a88` |  |
| - | `void*` | `p4a90` |  |
| - | `void*` | `p4a98` |  |
| - | `void*` | `p4aa0` |  |
| - | `void*` | `p4aa8` |  |
| - | `void*` | `p4ab0` |  |
| - | `void*` | `p4ab8` |  |
| - | `void*` | `p4ac0` |  |
| - | `void*` | `p4ac8` |  |
| - | `void*` | `p4ad0` |  |
| - | `void*` | `p4ad8` |  |
| - | `void*` | `p4ae0` |  |
| - | `void*` | `p4ae8` |  |
| - | `void*` | `p4af0` |  |
| - | `void*` | `p4af8` |  |
| - | `void*` | `p4b00` |  |
| - | `void*` | `p4b08` |  |
| - | `void*` | `p4b10` |  |
| - | `void*` | `p4b18` |  |
| - | `void*` | `p4b20` |  |
| - | `void*` | `p4b28` |  |
| - | `void*` | `p4b30` |  |
| - | `void*` | `p4b38` |  |
| - | `void*` | `p4b40` |  |
| - | `void*` | `p4b48` |  |
| - | `void*` | `p4b50` |  |
| - | `void*` | `p4b58` |  |
| - | `void*` | `p4b60` |  |
| - | `void*` | `p4b68` |  |
| - | `void*` | `p4b70` |  |
| - | `void*` | `p4b78` |  |
| - | `void*` | `p4b80` |  |
| - | `void*` | `p4b88` |  |
| - | `void*` | `p4b90` |  |
| - | `void*` | `p4b98` |  |
| - | `void*` | `p4ba0` |  |
| - | `void*` | `p4ba8` |  |
| - | `void*` | `p4bb0` |  |
| - | `void*` | `p4bb8` |  |
| - | `void*` | `p4bc0` |  |
| - | `void*` | `p4bc8` |  |
| - | `void*` | `p4bd0` |  |
| - | `void*` | `p4bd8` |  |
| - | `void*` | `p4be0` |  |
| - | `void*` | `p4be8` |  |
| - | `void*` | `p4bf0` |  |
| - | `void*` | `p4bf8` |  |
| - | `void*` | `p4c00` |  |
| - | `void*` | `p4c08` |  |
| - | `void*` | `p4c10` |  |
| - | `void*` | `p4c18` |  |
| - | `void*` | `p4c20` |  |
| - | `void*` | `p4c28` |  |
| - | `void*` | `p4c30` |  |
| - | `void*` | `p4c38` |  |
| - | `void*` | `p4c40` |  |
| - | `void*` | `p4c48` |  |
| - | `void*` | `p4c50` |  |
| - | `void*` | `p4c58` |  |
| - | `void*` | `p4c60` |  |
| - | `void*` | `p4c68` |  |
| - | `void*` | `p4c70` |  |
| - | `void*` | `p4c78` |  |
| - | `void*` | `p4c80` |  |
| - | `void*` | `p4c88` |  |
| - | `void*` | `p4c90` |  |
| - | `void*` | `p4c98` |  |
| - | `void*` | `p4ca0` |  |
| - | `void*` | `p4ca8` |  |
| - | `void*` | `p4cb0` |  |
| - | `void*` | `p4cb8` |  |
| - | `void*` | `p4cc0` |  |
| - | `void*` | `p4cc8` |  |
| - | `void*` | `p4cd0` |  |
| - | `void*` | `p4cd8` |  |
| - | `void*` | `p4ce0` |  |
| - | `void*` | `p4ce8` |  |
| - | `void*` | `p4cf0` |  |
| - | `void*` | `p4cf8` |  |
| - | `void*` | `p4d00` |  |
| - | `void*` | `p4d08` |  |
| - | `void*` | `p4d10` |  |
| - | `void*` | `p4d18` |  |
| - | `void*` | `p4d20` |  |
| - | `void*` | `p4d28` |  |
| - | `void*` | `p4d30` |  |
| - | `void*` | `p4d38` |  |
| - | `void*` | `p4d40` |  |
| - | `void*` | `p4d48` |  |
| - | `void*` | `p4d50` |  |
| - | `void*` | `p4d58` |  |
| - | `void*` | `p4d60` |  |
| - | `void*` | `p4d68` |  |
| - | `void*` | `p4d70` |  |
| - | `void*` | `p4d78` |  |
| - | `void*` | `p4d80` |  |
| - | `void*` | `p4d88` |  |
| - | `void*` | `p4d90` |  |
| - | `void*` | `p4d98` |  |
| - | `void*` | `p4da0` |  |
| - | `void*` | `p4da8` |  |
| - | `void*` | `p4db0` |  |
| - | `void*` | `p4db8` |  |
| - | `void*` | `p4dc0` |  |
| - | `void*` | `p4dc8` |  |
| - | `void*` | `p4dd0` |  |
| - | `void*` | `p4dd8` |  |
| - | `void*` | `p4de0` |  |
| - | `void*` | `p4de8` |  |
| - | `void*` | `p4df0` |  |
| - | `void*` | `p4df8` |  |
| - | `void*` | `p4e00` |  |
| - | `void*` | `p4e08` |  |
| - | `void*` | `p4e10` |  |
| - | `void*` | `p4e18` |  |
| - | `void*` | `p4e20` |  |
| - | `void*` | `p4e28` |  |
| - | `void*` | `p4e30` |  |
| - | `void*` | `p4e38` |  |
| - | `void*` | `p4e40` |  |
| - | `void*` | `p4e48` |  |
| - | `void*` | `p4e50` |  |
| - | `void*` | `p4e58` |  |
| - | `void*` | `p4e60` |  |
| - | `void*` | `p4e68` |  |
| - | `void*` | `p4e70` |  |
| - | `void*` | `p4e78` |  |
| - | `void*` | `p4e80` |  |
| - | `void*` | `p4e88` |  |
| - | `void*` | `p4e90` |  |
| - | `void*` | `p4e98` |  |
| - | `void*` | `p4ea0` |  |
| - | `void*` | `p4ea8` |  |
| - | `void*` | `p4eb0` |  |
| - | `void*` | `p4eb8` |  |
| - | `void*` | `p4ec0` |  |
| - | `void*` | `p4ec8` |  |
| - | `void*` | `p4ed0` |  |
| - | `void*` | `p4ed8` |  |
| - | `void*` | `p4ee0` |  |
| - | `void*` | `p4ee8` |  |
| - | `void*` | `p4ef0` |  |
| - | `void*` | `p4ef8` |  |
| - | `void*` | `p4f00` |  |
| - | `void*` | `p4f08` |  |
| - | `void*` | `p4f10` |  |
| - | `void*` | `p4f18` |  |
| - | `void*` | `p4f20` |  |
| - | `void*` | `p4f28` |  |
| - | `void*` | `p4f30` |  |
| - | `void*` | `p4f38` |  |
| - | `void*` | `p4f40` |  |
| - | `void*` | `p4f48` |  |
| - | `void*` | `p4f50` |  |
| - | `void*` | `p4f58` |  |
| - | `void*` | `p4f60` |  |
| - | `void*` | `p4f68` |  |
| - | `void*` | `p4f70` |  |
| - | `void*` | `p4f78` |  |
| - | `void*` | `p4f80` |  |
| - | `void*` | `p4f88` |  |
| - | `void*` | `p4f90` |  |
| - | `void*` | `p4f98` |  |
| - | `void*` | `p4fa0` |  |
| - | `void*` | `p4fa8` |  |
| - | `void*` | `p4fb0` |  |
| - | `void*` | `p4fb8` |  |
| - | `void*` | `p4fc0` |  |
| - | `void*` | `p4fc8` |  |
| - | `void*` | `p4fd0` |  |
| - | `void*` | `p4fd8` |  |
| - | `void*` | `p4fe0` |  |
| - | `void*` | `p4fe8` |  |
| - | `void*` | `p4ff0` |  |
| - | `void*` | `p4ff8` |  |
| - | `void*` | `p5000` |  |
| - | `void*` | `p5008` |  |
| - | `void*` | `p5010` |  |
| - | `void*` | `p5018` |  |
| - | `void*` | `p5020` |  |
| - | `void*` | `p5028` |  |
| - | `void*` | `p5030` |  |
| - | `void*` | `p5038` |  |
| - | `void*` | `p5040` |  |
| - | `void*` | `p5048` |  |
| - | `void*` | `p5050` |  |
| - | `void*` | `p5058` |  |
| - | `void*` | `p5060` |  |
| - | `void*` | `p5068` |  |
| - | `void*` | `p5070` |  |
| - | `void*` | `p5078` |  |
| - | `void*` | `p5080` |  |
| - | `void*` | `p5088` |  |
| - | `void*` | `p5090` |  |
| - | `void*` | `p5098` |  |
| - | `void*` | `p50a0` |  |
| - | `void*` | `p50a8` |  |
| - | `void*` | `p50b0` |  |
| - | `void*` | `p50b8` |  |
| - | `void*` | `p50c0` |  |
| - | `void*` | `p50c8` |  |
| - | `void*` | `p50d0` |  |
| - | `void*` | `p50d8` |  |
| - | `void*` | `p50e0` |  |
| - | `void*` | `p50e8` |  |
| - | `void*` | `p50f0` |  |
| - | `void*` | `p50f8` |  |
| - | `void*` | `p5100` |  |
| - | `void*` | `p5108` |  |
| - | `void*` | `p5110` |  |
| - | `void*` | `p5118` |  |
| - | `void*` | `p5120` |  |
| - | `void*` | `p5128` |  |
| - | `void*` | `p5130` |  |
| - | `void*` | `p5138` |  |
| - | `void*` | `p5140` |  |
| - | `void*` | `p5148` |  |
| - | `void*` | `p5150` |  |
| - | `void*` | `p5158` |  |
| - | `void*` | `p5160` |  |
| - | `void*` | `p5168` |  |
| - | `void*` | `p5170` |  |
| - | `void*` | `p5178` |  |
| - | `void*` | `p5180` |  |
| - | `void*` | `p5188` |  |
| - | `void*` | `p5190` |  |
| - | `void*` | `p5198` |  |
| - | `void*` | `p51a0` |  |
| - | `void*` | `p51a8` |  |
| - | `void*` | `p51b0` |  |
| - | `void*` | `p51b8` |  |
| - | `void*` | `p51c0` |  |
| - | `void*` | `p51c8` |  |
| - | `void*` | `p51d0` |  |
| - | `void*` | `p51d8` |  |
| - | `void*` | `p51e0` |  |
| - | `void*` | `p51e8` |  |
| - | `void*` | `p51f0` |  |
| - | `void*` | `p51f8` |  |
| - | `void*` | `p5200` |  |
| - | `void*` | `p5208` |  |
| - | `void*` | `p5210` |  |
| - | `void*` | `p5218` |  |
| - | `void*` | `p5220` |  |
| - | `void*` | `p5228` |  |
| - | `void*` | `p5230` |  |
| - | `void*` | `p5238` |  |
| - | `void*` | `p5240` |  |
| - | `void*` | `p5248` |  |
| - | `void*` | `p5250` |  |
| - | `void*` | `p5258` |  |
| - | `void*` | `p5260` |  |
| - | `void*` | `p5268` |  |
| - | `void*` | `p5270` |  |
| - | `void*` | `p5278` |  |
| - | `void*` | `p5280` |  |
| - | `void*` | `p5288` |  |
| - | `void*` | `p5290` |  |
| - | `void*` | `p5298` |  |
| - | `void*` | `p52a0` |  |
| - | `void*` | `p52a8` |  |
| - | `void*` | `p52b0` |  |
| - | `void*` | `p52b8` |  |
| - | `void*` | `p52c0` |  |
| - | `void*` | `p52c8` |  |
| - | `void*` | `p52d0` |  |
| - | `void*` | `p52d8` |  |
| - | `void*` | `p52e0` |  |
| - | `void*` | `p52e8` |  |
| - | `void*` | `p52f0` |  |
| - | `void*` | `p52f8` |  |
| - | `void*` | `p5300` |  |
| - | `void*` | `p5308` |  |
| - | `void*` | `p5310` |  |
| - | `void*` | `p5318` |  |
| - | `void*` | `p5320` |  |
| - | `void*` | `p5328` |  |
| - | `void*` | `p5330` |  |
| - | `void*` | `p5338` |  |
| - | `void*` | `p5340` |  |
| - | `void*` | `p5348` |  |
| - | `void*` | `p5350` |  |
| - | `void*` | `p5358` |  |
| - | `void*` | `p5360` |  |
| - | `void*` | `p5368` |  |
| - | `void*` | `p5370` |  |
| - | `void*` | `p5378` |  |
| - | `void*` | `p5380` |  |
| - | `void*` | `p5388` |  |
| - | `void*` | `p5390` |  |
| - | `void*` | `p5398` |  |
| - | `void*` | `p53a0` |  |
| - | `void*` | `p53a8` |  |
| - | `void*` | `p53b0` |  |
| - | `void*` | `p53b8` |  |
| - | `void*` | `p53c0` |  |
| - | `void*` | `p53c8` |  |
| - | `void*` | `p53d0` |  |
| - | `void*` | `p53d8` |  |
| - | `void*` | `p53e0` |  |
| - | `void*` | `p53e8` |  |
| - | `void*` | `p53f0` |  |
| - | `void*` | `p53f8` |  |
| - | `void*` | `p5400` |  |
| - | `void*` | `p5408` |  |
| - | `void*` | `p5410` |  |
| - | `void*` | `p5418` |  |
| - | `void*` | `p5420` |  |
| - | `void*` | `p5428` |  |
| - | `void*` | `p5430` |  |
| - | `void*` | `p5438` |  |
| - | `void*` | `p5440` |  |
| - | `void*` | `p5448` |  |
| - | `void*` | `p5450` |  |
| - | `void*` | `p5458` |  |
| - | `void*` | `p5460` |  |
| - | `void*` | `p5468` |  |
| - | `void*` | `p5470` |  |
| - | `void*` | `p5478` |  |
| - | `void*` | `p5480` |  |
| - | `void*` | `p5488` |  |
| - | `void*` | `p5490` |  |
| - | `void*` | `p5498` |  |
| - | `void*` | `p54a0` |  |
| - | `void*` | `p54a8` |  |
| - | `void*` | `p54b0` |  |
| - | `void*` | `p54b8` |  |
| - | `void*` | `p54c0` |  |
| - | `void*` | `p54c8` |  |
| - | `void*` | `p54d0` |  |
| - | `void*` | `p54d8` |  |
| - | `void*` | `p54e0` |  |
| - | `void*` | `p54e8` |  |
| - | `void*` | `p54f0` |  |
| - | `void*` | `p54f8` |  |
| - | `void*` | `p5500` |  |
| - | `void*` | `p5508` |  |
| - | `void*` | `p5510` |  |
| - | `void*` | `p5518` |  |
| - | `void*` | `p5520` |  |
| - | `void*` | `p5528` |  |
| - | `void*` | `p5530` |  |
| - | `void*` | `p5538` |  |
| - | `void*` | `p5540` |  |
| - | `void*` | `p5548` |  |
| - | `void*` | `p5550` |  |
| - | `void*` | `p5558` |  |
| - | `void*` | `p5560` |  |
| - | `void*` | `p5568` |  |
| - | `void*` | `p5570` |  |
| - | `void*` | `p5578` |  |
| - | `void*` | `p5580` |  |
| - | `void*` | `p5588` |  |
| - | `void*` | `p5590` |  |
| - | `void*` | `p5598` |  |
| - | `void*` | `p55a0` |  |
| - | `void*` | `p55a8` |  |
| - | `void*` | `p55b0` |  |
| - | `void*` | `p55b8` |  |
| - | `void*` | `p55c0` |  |
| - | `void*` | `p55c8` |  |
| - | `void*` | `p55d0` |  |
| - | `void*` | `p55d8` |  |
| - | `void*` | `p55e0` |  |
| - | `void*` | `p55e8` |  |
| - | `void*` | `p55f0` |  |
| - | `void*` | `p55f8` |  |
| - | `void*` | `p5600` |  |
| - | `void*` | `p5608` |  |
| - | `void*` | `p5610` |  |
| - | `void*` | `p5618` |  |
| - | `void*` | `p5620` |  |
| - | `void*` | `p5628` |  |
| - | `void*` | `p5630` |  |
| - | `void*` | `p5638` |  |
| - | `void*` | `p5640` |  |
| - | `void*` | `p5648` |  |
| - | `void*` | `p5650` |  |
| - | `void*` | `p5658` |  |
| - | `void*` | `p5660` |  |
| - | `void*` | `p5668` |  |
| - | `void*` | `p5670` |  |
| - | `void*` | `p5678` |  |
| - | `void*` | `p5680` |  |
| - | `void*` | `p5688` |  |
| - | `void*` | `p5690` |  |
| - | `void*` | `p5698` |  |
| - | `void*` | `p56a0` |  |
| - | `void*` | `p56a8` |  |
| - | `void*` | `p56b0` |  |
| - | `void*` | `p56b8` |  |
| - | `void*` | `p56c0` |  |
| - | `void*` | `p56c8` |  |
| - | `void*` | `p56d0` |  |
| - | `void*` | `p56d8` |  |
| - | `void*` | `p56e0` |  |
| - | `void*` | `p56e8` |  |
| - | `void*` | `p56f0` |  |
| - | `void*` | `p56f8` |  |
| - | `void*` | `p5700` |  |
| - | `void*` | `p5708` |  |
| - | `void*` | `p5710` |  |
| - | `void*` | `p5718` |  |
| - | `void*` | `p5720` |  |
| - | `void*` | `p5728` |  |
| - | `void*` | `p5730` |  |
| - | `void*` | `p5738` |  |
| - | `void*` | `p5740` |  |
| - | `void*` | `p5748` |  |
| - | `void*` | `p5750` |  |
| - | `void*` | `p5758` |  |
| - | `void*` | `p5760` |  |
| - | `void*` | `p5768` |  |
| - | `void*` | `p5770` |  |
| - | `void*` | `p5778` |  |
| - | `void*` | `p5780` |  |
| - | `void*` | `p5788` |  |
| - | `void*` | `p5790` |  |
| - | `void*` | `p5798` |  |
| - | `void*` | `p57a0` |  |
| - | `void*` | `p57a8` |  |
| - | `void*` | `p57b0` |  |
| - | `void*` | `p57b8` |  |
| - | `void*` | `p57c0` |  |
| - | `void*` | `p57c8` |  |
| - | `void*` | `p57d0` |  |
| - | `void*` | `p57d8` |  |
| - | `void*` | `p57e0` |  |
| - | `void*` | `p57e8` |  |
| - | `void*` | `p57f0` |  |
| - | `void*` | `p57f8` |  |
| - | `void*` | `p5800` |  |
| - | `void*` | `p5808` |  |
| - | `void*` | `p5810` |  |
| - | `void*` | `p5818` |  |
| - | `void*` | `p5820` |  |
| - | `void*` | `p5828` |  |
| - | `void*` | `p5830` |  |
| - | `void*` | `p5838` |  |
| - | `void*` | `p5840` |  |
| - | `void*` | `p5848` |  |
| - | `void*` | `p5850` |  |
| - | `void*` | `p5858` |  |
| - | `void*` | `p5860` |  |
| - | `void*` | `p5868` |  |
| - | `void*` | `p5870` |  |
| - | `void*` | `p5878` |  |
| - | `void*` | `p5880` |  |
| - | `void*` | `p5888` |  |
| - | `void*` | `p5890` |  |
| - | `void*` | `p5898` |  |
| - | `void*` | `p58a0` |  |
| - | `void*` | `p58a8` |  |
| - | `void*` | `p58b0` |  |
| - | `void*` | `p58b8` |  |
| - | `void*` | `p58c0` |  |
| - | `void*` | `p58c8` |  |
| - | `void*` | `p58d0` |  |
| - | `void*` | `p58d8` |  |
| - | `void*` | `p58e0` |  |
| - | `void*` | `p58e8` |  |
| - | `void*` | `p58f0` |  |
| - | `void*` | `p58f8` |  |
| - | `void*` | `p5900` |  |
| - | `void*` | `p5908` |  |
| - | `void*` | `p5910` |  |
| - | `void*` | `p5918` |  |
| - | `void*` | `p5920` |  |
| - | `void*` | `p5928` |  |
| - | `void*` | `p5930` |  |
| - | `void*` | `p5938` |  |
| - | `void*` | `p5940` |  |
| - | `void*` | `p5948` |  |
| - | `void*` | `p5950` |  |
| - | `void*` | `p5958` |  |
| - | `void*` | `p5960` |  |
| - | `void*` | `p5968` |  |
| - | `void*` | `p5970` |  |
| - | `void*` | `p5978` |  |
| - | `void*` | `p5980` |  |
| - | `void*` | `p5988` |  |
| - | `void*` | `p5990` |  |
| - | `void*` | `p5998` |  |
| - | `void*` | `p59a0` |  |
| - | `void*` | `p59a8` |  |
| - | `void*` | `p59b0` |  |
| - | `void*` | `p59b8` |  |
| - | `void*` | `p59c0` |  |
| - | `void*` | `p59c8` |  |
| - | `void*` | `p59d0` |  |
| - | `void*` | `p59d8` |  |
| - | `void*` | `p59e0` |  |
| - | `void*` | `p59e8` |  |
| - | `void*` | `p59f0` |  |
| - | `void*` | `p59f8` |  |
| - | `void*` | `p5a00` |  |
| - | `void*` | `p5a08` |  |
| - | `void*` | `p5a10` |  |
| - | `void*` | `p5a18` |  |
| - | `void*` | `p5a20` |  |
| - | `void*` | `p5a28` |  |
| - | `void*` | `p5a30` |  |
| - | `void*` | `p5a38` |  |
| - | `void*` | `p5a40` |  |
| - | `void*` | `p5a48` |  |
| - | `void*` | `p5a50` |  |
| - | `void*` | `p5a58` |  |
| - | `void*` | `p5a60` |  |
| - | `void*` | `p5a68` |  |
| - | `void*` | `p5a70` |  |
| - | `void*` | `p5a78` |  |
| - | `void*` | `p5a80` |  |
| - | `void*` | `p5a88` |  |
| - | `void*` | `p5a90` |  |
| - | `void*` | `p5a98` |  |
| - | `void*` | `p5aa0` |  |
| - | `void*` | `p5aa8` |  |
| - | `void*` | `p5ab0` |  |
| - | `void*` | `p5ab8` |  |
| - | `void*` | `p5ac0` |  |
| - | `void*` | `p5ac8` |  |
| - | `void*` | `p5ad0` |  |
| - | `void*` | `p5ad8` |  |
| - | `void*` | `p5ae0` |  |
| - | `void*` | `p5ae8` |  |
| - | `void*` | `p5af0` |  |
| - | `void*` | `p5af8` |  |
| - | `void*` | `p5b00` |  |
| - | `void*` | `p5b08` |  |
| - | `void*` | `p5b10` |  |
| - | `void*` | `p5b18` |  |
| - | `void*` | `p5b20` |  |
| - | `void*` | `p5b28` |  |
| - | `void*` | `p5b30` |  |
| - | `void*` | `p5b38` |  |
| - | `void*` | `p5b40` |  |
| - | `void*` | `p5b48` |  |
| - | `void*` | `p5b50` |  |
| - | `void*` | `p5b58` |  |
| - | `void*` | `p5b60` |  |
| - | `void*` | `p5b68` |  |
| - | `void*` | `p5b70` |  |
| - | `void*` | `p5b78` |  |
| - | `void*` | `p5b80` |  |
| - | `void*` | `p5b88` |  |
| - | `void*` | `p5b90` |  |
| - | `void*` | `p5b98` |  |
| - | `void*` | `p5ba0` |  |
| - | `void*` | `p5ba8` |  |
| - | `void*` | `p5bb0` |  |
| - | `void*` | `p5bb8` |  |
| - | `void*` | `p5bc0` |  |
| - | `void*` | `p5bc8` |  |
| - | `void*` | `p5bd0` |  |
| - | `void*` | `p5bd8` |  |
| - | `void*` | `p5be0` |  |
| - | `void*` | `p5be8` |  |
| - | `void*` | `p5bf0` |  |
| - | `void*` | `p5bf8` |  |
| - | `void*` | `p5c00` |  |
| - | `void*` | `p5c08` |  |
| - | `void*` | `p5c10` |  |
| - | `void*` | `p5c18` |  |
| - | `void*` | `p5c20` |  |
| - | `void*` | `p5c28` |  |
| - | `void*` | `p5c30` |  |
| - | `void*` | `p5c38` |  |
| - | `void*` | `p5c40` |  |
| - | `void*` | `p5c48` |  |
| - | `void*` | `p5c50` |  |
| - | `void*` | `p5c58` |  |
| - | `void*` | `p5c60` |  |
| - | `void*` | `p5c68` |  |
| - | `void*` | `p5c70` |  |
| - | `void*` | `p5c78` |  |
| - | `void*` | `p5c80` |  |
| - | `void*` | `p5c88` |  |
| - | `void*` | `p5c90` |  |
| - | `void*` | `p5c98` |  |
| - | `void*` | `p5ca0` |  |
| - | `void*` | `p5ca8` |  |
| - | `void*` | `p5cb0` |  |
| - | `void*` | `p5cb8` |  |
| - | `void*` | `p5cc0` |  |
| - | `void*` | `p5cc8` |  |
| - | `void*` | `p5cd0` |  |
| - | `void*` | `p5cd8` |  |
| - | `void*` | `p5ce0` |  |
| - | `void*` | `p5ce8` |  |
| - | `void*` | `p5cf0` |  |
| - | `void*` | `p5cf8` |  |
| - | `void*` | `p5d00` |  |
| - | `void*` | `p5d08` |  |
| - | `void*` | `p5d10` |  |
| - | `void*` | `p5d18` |  |
| - | `void*` | `p5d20` |  |
| - | `void*` | `p5d28` |  |
| - | `void*` | `p5d30` |  |
| - | `void*` | `p5d38` |  |
| - | `void*` | `p5d40` |  |
| - | `void*` | `p5d48` |  |
| - | `void*` | `p5d50` |  |
| - | `void*` | `p5d58` |  |
| - | `void*` | `p5d60` |  |
| - | `void*` | `p5d68` |  |
| - | `void*` | `p5d70` |  |
| - | `void*` | `p5d78` |  |
| - | `void*` | `p5d80` |  |
| - | `void*` | `p5d88` |  |
| - | `void*` | `p5d90` |  |
| - | `void*` | `p5d98` |  |
| - | `void*` | `p5da0` |  |
| - | `void*` | `p5da8` |  |
| - | `void*` | `p5db0` |  |
| - | `void*` | `p5db8` |  |
| - | `void*` | `p5dc0` |  |
| - | `void*` | `p5dc8` |  |
| - | `void*` | `p5dd0` |  |
| - | `void*` | `p5dd8` |  |
| - | `void*` | `p5de0` |  |
| - | `void*` | `p5de8` |  |
| - | `void*` | `p5df0` |  |
| - | `void*` | `p5df8` |  |
| - | `void*` | `p5e00` |  |
| - | `void*` | `p5e08` |  |
| - | `void*` | `p5e10` |  |
| - | `void*` | `p5e18` |  |
| - | `void*` | `p5e20` |  |
| - | `void*` | `p5e28` |  |
| - | `void*` | `p5e30` |  |
| - | `void*` | `p5e38` |  |
| - | `void*` | `p5e40` |  |
| - | `void*` | `p5e48` |  |
| - | `void*` | `p5e50` |  |
| - | `void*` | `p5e58` |  |
| - | `void*` | `p5e60` |  |
| - | `void*` | `p5e68` |  |
| - | `void*` | `p5e70` |  |
| - | `void*` | `p5e78` |  |
| - | `void*` | `p5e80` |  |
| - | `void*` | `p5e88` |  |
| - | `void*` | `p5e90` |  |
| - | `void*` | `p5e98` |  |
| - | `void*` | `p5ea0` |  |
| - | `void*` | `p5ea8` |  |
| - | `void*` | `p5eb0` |  |
| - | `void*` | `p5eb8` |  |
| - | `void*` | `p5ec0` |  |
| - | `void*` | `p5ec8` |  |
| - | `void*` | `p5ed0` |  |
| - | `void*` | `p5ed8` |  |
| - | `void*` | `p5ee0` |  |
| - | `void*` | `p5ee8` |  |
| - | `void*` | `p5ef0` |  |
| - | `void*` | `p5ef8` |  |
| - | `void*` | `p5f00` |  |
| - | `void*` | `p5f08` |  |
| - | `void*` | `p5f10` |  |
| - | `void*` | `p5f18` |  |
| - | `void*` | `p5f20` |  |
| - | `void*` | `p5f28` |  |
| - | `void*` | `p5f30` |  |
| - | `void*` | `p5f38` |  |
| - | `void*` | `p5f40` |  |
| - | `void*` | `p5f48` |  |
| - | `void*` | `p5f50` |  |
| - | `void*` | `p5f58` |  |
| - | `void*` | `p5f60` |  |
| - | `void*` | `p5f68` |  |
| - | `void*` | `p5f70` |  |
| - | `void*` | `p5f78` |  |
| - | `void*` | `p5f80` |  |
| - | `void*` | `p5f88` |  |
| - | `void*` | `p5f90` |  |
| - | `void*` | `p5f98` |  |
| - | `void*` | `p5fa0` |  |
| - | `void*` | `p5fa8` |  |
| - | `void*` | `p5fb0` |  |
| - | `void*` | `p5fb8` |  |
| - | `void*` | `p5fc0` |  |
| - | `void*` | `p5fc8` |  |
| - | `void*` | `p5fd0` |  |
| - | `void*` | `p5fd8` |  |
| - | `void*` | `p5fe0` |  |
| - | `void*` | `p5fe8` |  |
| - | `void*` | `p5ff0` |  |
| - | `void*` | `p5ff8` |  |
| - | `void*` | `p6000` |  |
| - | `void*` | `p6008` |  |
| - | `void*` | `p6010` |  |
| - | `void*` | `p6018` |  |
| - | `void*` | `p6020` |  |
| - | `void*` | `p6028` |  |
| - | `void*` | `p6030` |  |
| - | `void*` | `p6038` |  |
| - | `void*` | `p6040` |  |
| - | `void*` | `p6048` |  |
| - | `void*` | `p6050` |  |
| - | `void*` | `p6058` |  |
| - | `void*` | `p6060` |  |
| - | `void*` | `p6068` |  |
| - | `void*` | `p6070` |  |
| - | `void*` | `p6078` |  |
| - | `void*` | `p6080` |  |
| - | `void*` | `p6088` |  |
| - | `void*` | `p6090` |  |
| - | `void*` | `p6098` |  |
| - | `void*` | `p60a0` |  |
| - | `void*` | `p60a8` |  |
| - | `void*` | `p60b0` |  |
| - | `void*` | `p60b8` |  |
| - | `void*` | `p60c0` |  |
| - | `void*` | `p60c8` |  |
| - | `void*` | `p60d0` |  |
| - | `void*` | `p60d8` |  |
| - | `void*` | `p60e0` |  |
| - | `void*` | `p60e8` |  |
| - | `void*` | `p60f0` |  |
| - | `void*` | `p60f8` |  |
| - | `void*` | `p6100` |  |
| - | `void*` | `p6108` |  |
| - | `void*` | `p6110` |  |
| - | `void*` | `p6118` |  |
| - | `void*` | `p6120` |  |
| - | `void*` | `p6128` |  |
| - | `void*` | `p6130` |  |
| - | `void*` | `p6138` |  |
| - | `void*` | `p6140` |  |
| - | `void*` | `p6148` |  |
| - | `void*` | `p6150` |  |
| - | `void*` | `p6158` |  |
| - | `void*` | `p6160` |  |
| - | `void*` | `p6168` |  |
| - | `void*` | `p6170` |  |
| - | `void*` | `p6178` |  |
| - | `void*` | `p6180` |  |
| - | `void*` | `p6188` |  |
| - | `void*` | `p6190` |  |
| - | `void*` | `p6198` |  |
| - | `void*` | `p61a0` |  |
| - | `void*` | `p61a8` |  |
| - | `void*` | `p61b0` |  |
| - | `void*` | `p61b8` |  |
| - | `void*` | `p61c0` |  |
| - | `void*` | `p61c8` |  |
| - | `void*` | `p61d0` |  |
| - | `void*` | `p61d8` |  |
| - | `void*` | `p61e0` |  |
| - | `void*` | `p61e8` |  |
| - | `void*` | `p61f0` |  |
| - | `void*` | `p61f8` |  |
| - | `void*` | `p6200` |  |
| - | `void*` | `p6208` |  |
| - | `void*` | `p6210` |  |
| - | `void*` | `p6218` |  |
| - | `void*` | `p6220` |  |
| - | `void*` | `p6228` |  |
| - | `void*` | `p6230` |  |
| - | `void*` | `p6238` |  |
| - | `void*` | `p6240` |  |
| - | `void*` | `p6248` |  |
| - | `void*` | `p6250` |  |
| - | `void*` | `p6258` |  |
| - | `void*` | `p6260` |  |
| - | `void*` | `p6268` |  |
| - | `void*` | `p6270` |  |
| - | `void*` | `p6278` |  |
| - | `void*` | `p6280` |  |
| - | `void*` | `p6288` |  |
| - | `void*` | `p6290` |  |
| - | `void*` | `p6298` |  |
| - | `void*` | `p62a0` |  |
| - | `void*` | `p62a8` |  |
| - | `void*` | `p62b0` |  |
| - | `void*` | `p62b8` |  |
| - | `void*` | `p62c0` |  |
| - | `void*` | `p62c8` |  |
| - | `void*` | `p62d0` |  |
| - | `void*` | `p62d8` |  |
| - | `void*` | `p62e0` |  |
| - | `void*` | `p62e8` |  |
| - | `void*` | `p62f0` |  |
| - | `void*` | `p62f8` |  |
| - | `void*` | `p6300` |  |
| - | `void*` | `p6308` |  |
| - | `void*` | `p6310` |  |
| - | `void*` | `p6318` |  |
| - | `void*` | `p6320` |  |
| - | `void*` | `p6328` |  |
| - | `void*` | `p6330` |  |
| - | `void*` | `p6338` |  |
| - | `void*` | `p6340` |  |
| - | `void*` | `p6348` |  |
| - | `void*` | `p6350` |  |
| - | `void*` | `p6358` |  |
| - | `void*` | `p6360` |  |
| - | `void*` | `p6368` |  |
| - | `void*` | `p6370` |  |
| - | `void*` | `p6378` |  |
| - | `void*` | `p6380` |  |
| - | `void*` | `p6388` |  |
| - | `void*` | `p6390` |  |
| - | `void*` | `p6398` |  |
| - | `void*` | `p63a0` |  |
| - | `void*` | `p63a8` |  |
| - | `void*` | `p63b0` |  |
| - | `void*` | `p63b8` |  |
| - | `void*` | `p63c0` |  |
| - | `void*` | `p63c8` |  |
| - | `void*` | `p63d0` |  |
| - | `void*` | `p63d8` |  |
| - | `void*` | `p63e0` |  |
| - | `void*` | `p63e8` |  |
| - | `void*` | `p63f0` |  |
| - | `void*` | `p63f8` |  |
| - | `void*` | `p6400` |  |
| - | `void*` | `p6408` |  |
| - | `void*` | `p6410` |  |
| - | `void*` | `p6418` |  |
| - | `void*` | `p6420` |  |
| - | `void*` | `p6428` |  |
| - | `void*` | `p6430` |  |
| - | `void*` | `p6438` |  |
| - | `void*` | `p6440` |  |
| - | `void*` | `p6448` |  |
| - | `void*` | `p6450` |  |
| - | `void*` | `p6458` |  |
| - | `void*` | `p6460` |  |
| - | `void*` | `p6468` |  |
| - | `void*` | `p6470` |  |
| - | `void*` | `p6478` |  |
| - | `void*` | `p6480` |  |
| - | `void*` | `p6488` |  |
| - | `void*` | `p6490` |  |
| - | `void*` | `p6498` |  |
| - | `void*` | `p64a0` |  |
| - | `void*` | `p64a8` |  |
| - | `void*` | `p64b0` |  |
| - | `void*` | `p64b8` |  |
| - | `void*` | `p64c0` |  |
| - | `void*` | `p64c8` |  |
| - | `void*` | `p64d0` |  |
| - | `void*` | `p64d8` |  |
| - | `void*` | `p64e0` |  |
| - | `void*` | `p64e8` |  |
| - | `void*` | `p64f0` |  |
| - | `void*` | `p64f8` |  |
| - | `void*` | `p6500` |  |
| - | `void*` | `p6508` |  |
| - | `void*` | `p6510` |  |
| - | `void*` | `p6518` |  |
| - | `void*` | `p6520` |  |
| - | `void*` | `p6528` |  |
| - | `void*` | `p6530` |  |
| - | `void*` | `p6538` |  |
| - | `void*` | `p6540` |  |
| - | `void*` | `p6548` |  |
| - | `void*` | `p6550` |  |
| - | `void*` | `p6558` |  |
| - | `void*` | `p6560` |  |
| - | `void*` | `p6568` |  |
| - | `void*` | `p6570` |  |
| - | `void*` | `p6578` |  |
| - | `void*` | `p6580` |  |
| - | `void*` | `p6588` |  |
| - | `void*` | `p6590` |  |
| - | `void*` | `p6598` |  |
| - | `void*` | `p65a0` |  |
| - | `void*` | `p65a8` |  |
| - | `void*` | `p65b0` |  |
| - | `void*` | `p65b8` |  |
| - | `void*` | `p65c0` |  |
| - | `void*` | `p65c8` |  |
| - | `void*` | `p65d0` |  |
| - | `void*` | `p65d8` |  |
| - | `void*` | `p65e0` |  |
| - | `void*` | `p65e8` |  |
| - | `void*` | `p65f0` |  |
| - | `void*` | `p65f8` |  |
| - | `void*` | `p6600` |  |
| - | `void*` | `p6608` |  |
| - | `void*` | `p6610` |  |
| - | `void*` | `p6618` |  |
| - | `void*` | `p6620` |  |
| - | `void*` | `p6628` |  |
| - | `void*` | `p6630` |  |
| - | `void*` | `p6638` |  |
| - | `void*` | `p6640` |  |
| - | `void*` | `p6648` |  |
| - | `void*` | `p6650` |  |
| - | `void*` | `p6658` |  |
| - | `void*` | `p6660` |  |
| - | `void*` | `p6668` |  |
| - | `void*` | `p6670` |  |
| - | `void*` | `p6678` |  |
| - | `void*` | `p6680` |  |
| - | `void*` | `p6688` |  |
| - | `void*` | `p6690` |  |
| - | `void*` | `p6698` |  |
| - | `void*` | `p66a0` |  |
| - | `void*` | `p66a8` |  |
| - | `void*` | `p66b0` |  |
| - | `void*` | `p66b8` |  |
| - | `void*` | `p66c0` |  |
| - | `void*` | `p66c8` |  |
| - | `void*` | `p66d0` |  |
| - | `void*` | `p66d8` |  |
| - | `void*` | `p66e0` |  |
| - | `void*` | `p66e8` |  |
| - | `void*` | `p66f0` |  |
| - | `void*` | `p66f8` |  |
| - | `void*` | `p6700` |  |
| - | `void*` | `p6708` |  |
| - | `void*` | `p6710` |  |
| - | `void*` | `p6718` |  |
| - | `void*` | `p6720` |  |
| - | `void*` | `p6728` |  |
| - | `void*` | `p6730` |  |
| - | `void*` | `p6738` |  |
| - | `void*` | `p6740` |  |
| - | `void*` | `p6748` |  |
| - | `void*` | `p6750` |  |
| - | `void*` | `p6758` |  |
| - | `void*` | `p6760` |  |
| - | `void*` | `p6768` |  |
| - | `void*` | `p6770` |  |
| - | `void*` | `p6778` |  |
| - | `void*` | `p6780` |  |
| - | `void*` | `p6788` |  |
| - | `void*` | `p6790` |  |
| - | `void*` | `p6798` |  |
| - | `void*` | `p67a0` |  |
| - | `void*` | `p67a8` |  |
| - | `void*` | `p67b0` |  |
| - | `void*` | `p67b8` |  |
| - | `void*` | `p67c0` |  |
| - | `void*` | `p67c8` |  |
| - | `void*` | `p67d0` |  |
| - | `void*` | `p67d8` |  |
| - | `void*` | `p67e0` |  |
| - | `void*` | `p67e8` |  |
| - | `void*` | `p67f0` |  |
| - | `void*` | `p67f8` |  |
| - | `void*` | `p6800` |  |
| - | `void*` | `p6808` |  |
| - | `void*` | `p6810` |  |
| - | `void*` | `p6818` |  |
| - | `void*` | `p6820` |  |
| - | `void*` | `p6828` |  |
| - | `void*` | `p6830` |  |
| - | `void*` | `p6838` |  |
| - | `void*` | `p6840` |  |
| - | `void*` | `p6848` |  |
| - | `void*` | `p6850` |  |
| - | `void*` | `p6858` |  |
| - | `void*` | `p6860` |  |
| - | `void*` | `p6868` |  |
| - | `void*` | `p6870` |  |
| - | `void*` | `p6878` |  |
| - | `void*` | `p6880` |  |
| - | `void*` | `p6888` |  |
| - | `void*` | `p6890` |  |
| - | `void*` | `p6898` |  |
| - | `void*` | `p68a0` |  |
| - | `void*` | `p68a8` |  |
| - | `void*` | `p68b0` |  |
| - | `void*` | `p68b8` |  |
| - | `void*` | `p68c0` |  |
| - | `void*` | `p68c8` |  |
| - | `void*` | `p68d0` |  |
| - | `void*` | `p68d8` |  |
| - | `void*` | `p68e0` |  |
| - | `void*` | `p68e8` |  |
| - | `void*` | `p68f0` |  |
| - | `void*` | `p68f8` |  |
| - | `void*` | `p6900` |  |
| - | `void*` | `p6908` |  |
| - | `void*` | `p6910` |  |
| - | `void*` | `p6918` |  |
| - | `void*` | `p6920` |  |
| - | `void*` | `p6928` |  |
| - | `void*` | `p6930` |  |
| - | `void*` | `p6938` |  |
| - | `void*` | `p6940` |  |
| - | `void*` | `p6948` |  |
| - | `void*` | `p6950` |  |
| - | `void*` | `p6958` |  |
| - | `void*` | `p6960` |  |
| - | `void*` | `p6968` |  |
| - | `void*` | `p6970` |  |
| - | `void*` | `p6978` |  |
| - | `void*` | `p6980` |  |
| - | `void*` | `p6988` |  |
| - | `void*` | `p6990` |  |
| - | `void*` | `p6998` |  |
| - | `void*` | `p69a0` |  |
| - | `void*` | `p69a8` |  |
| - | `void*` | `p69b0` |  |
| - | `void*` | `p69b8` |  |
| - | `void*` | `p69c0` |  |
| - | `void*` | `p69c8` |  |
| - | `void*` | `p69d0` |  |
| - | `void*` | `p69d8` |  |
| - | `void*` | `p69e0` |  |
| - | `void*` | `p69e8` |  |
| - | `void*` | `p69f0` |  |
| - | `void*` | `p69f8` |  |
| - | `void*` | `p6a00` |  |
| - | `void*` | `p6a08` |  |
| - | `void*` | `p6a10` |  |
| - | `void*` | `p6a18` |  |
| - | `void*` | `p6a20` |  |
| - | `void*` | `p6a28` |  |
| - | `void*` | `p6a30` |  |
| - | `void*` | `p6a38` |  |
| - | `void*` | `p6a40` |  |
| - | `void*` | `p6a48` |  |
| - | `void*` | `p6a50` |  |
| - | `void*` | `p6a58` |  |
| - | `void*` | `p6a60` |  |
| - | `void*` | `p6a68` |  |
| - | `void*` | `p6a70` |  |
| - | `void*` | `p6a78` |  |
| - | `void*` | `p6a80` |  |
| - | `void*` | `p6a88` |  |
| - | `void*` | `p6a90` |  |
| - | `void*` | `p6a98` |  |
| - | `void*` | `p6aa0` |  |
| - | `void*` | `p6aa8` |  |
| - | `void*` | `p6ab0` |  |
| - | `void*` | `p6ab8` |  |
| - | `void*` | `p6ac0` |  |
| - | `void*` | `p6ac8` |  |
| - | `void*` | `p6ad0` |  |
| - | `void*` | `p6ad8` |  |
| - | `void*` | `p6ae0` |  |
| - | `void*` | `p6ae8` |  |
| - | `void*` | `p6af0` |  |
| - | `void*` | `p6af8` |  |
| - | `void*` | `p6b00` |  |
| - | `void*` | `p6b08` |  |
| - | `void*` | `p6b10` |  |
| - | `void*` | `p6b18` |  |
| - | `void*` | `p6b20` |  |
| - | `void*` | `p6b28` |  |
| - | `void*` | `p6b30` |  |
| - | `void*` | `p6b38` |  |
| - | `void*` | `p6b40` |  |
| - | `void*` | `p6b48` |  |
| - | `void*` | `p6b50` |  |
| - | `void*` | `p6b58` |  |
| - | `void*` | `p6b60` |  |
| - | `void*` | `p6b68` |  |
| - | `void*` | `p6b70` |  |
| - | `void*` | `p6b78` |  |
| - | `void*` | `p6b80` |  |
| - | `void*` | `p6b88` |  |
| - | `void*` | `p6b90` |  |
| - | `void*` | `p6b98` |  |
| - | `void*` | `p6ba0` |  |
| - | `void*` | `p6ba8` |  |
| - | `void*` | `p6bb0` |  |
| - | `void*` | `p6bb8` |  |
| - | `void*` | `p6bc0` |  |
| - | `void*` | `p6bc8` |  |
| - | `void*` | `p6bd0` |  |
| - | `void*` | `p6bd8` |  |
| - | `void*` | `p6be0` |  |
| - | `void*` | `p6be8` |  |
| - | `void*` | `p6bf0` |  |
| - | `void*` | `p6bf8` |  |
| - | `void*` | `p6c00` |  |
| - | `void*` | `p6c08` |  |
| - | `void*` | `p6c10` |  |
| - | `void*` | `p6c18` |  |
| - | `void*` | `p6c20` |  |
| - | `void*` | `p6c28` |  |
| - | `void*` | `p6c30` |  |
| - | `void*` | `p6c38` |  |
| - | `void*` | `p6c40` |  |
| - | `void*` | `p6c48` |  |
| - | `void*` | `p6c50` |  |
| - | `void*` | `p6c58` |  |
| - | `void*` | `p6c60` |  |
| - | `void*` | `p6c68` |  |
| - | `void*` | `p6c70` |  |
| - | `void*` | `p6c78` |  |
| - | `void*` | `p6c80` |  |
| - | `void*` | `p6c88` |  |
| - | `void*` | `p6c90` |  |
| - | `void*` | `p6c98` |  |
| - | `void*` | `p6ca0` |  |
| - | `void*` | `p6ca8` |  |
| - | `void*` | `p6cb0` |  |
| - | `void*` | `p6cb8` |  |
| - | `void*` | `p6cc0` |  |
| - | `void*` | `p6cc8` |  |
| - | `void*` | `p6cd0` |  |
| - | `void*` | `p6cd8` |  |
| - | `void*` | `p6ce0` |  |
| - | `void*` | `p6ce8` |  |
| - | `void*` | `p6cf0` |  |
| - | `void*` | `p6cf8` |  |
| - | `void*` | `p6d00` |  |
| - | `void*` | `p6d08` |  |
| - | `void*` | `p6d10` |  |
| - | `void*` | `p6d18` |  |
| - | `void*` | `p6d20` |  |
| - | `void*` | `p6d28` |  |
| - | `void*` | `p6d30` |  |
| - | `void*` | `p6d38` |  |
| - | `void*` | `p6d40` |  |
| - | `void*` | `p6d48` |  |
| - | `void*` | `p6d50` |  |
| - | `void*` | `p6d58` |  |
| - | `void*` | `p6d60` |  |
| - | `void*` | `p6d68` |  |
| - | `void*` | `p6d70` |  |
| - | `void*` | `p6d78` |  |
| - | `void*` | `p6d80` |  |
| - | `void*` | `p6d88` |  |
| - | `void*` | `p6d90` |  |
| - | `void*` | `p6d98` |  |
| - | `void*` | `p6da0` |  |
| - | `void*` | `p6da8` |  |
| - | `void*` | `p6db0` |  |
| - | `void*` | `p6db8` |  |
| - | `void*` | `p6dc0` |  |
| - | `void*` | `p6dc8` |  |
| - | `void*` | `p6dd0` |  |
| - | `void*` | `p6dd8` |  |
| - | `void*` | `p6de0` |  |
| - | `void*` | `p6de8` |  |
| - | `void*` | `p6df0` |  |
| - | `void*` | `p6df8` |  |
| - | `void*` | `p6e00` |  |
| - | `void*` | `p6e08` |  |
| - | `void*` | `p6e10` |  |
| - | `void*` | `p6e18` |  |
| - | `void*` | `p6e20` |  |
| - | `void*` | `p6e28` |  |
| - | `void*` | `p6e30` |  |
| - | `void*` | `p6e38` |  |
| - | `void*` | `p6e40` |  |
| - | `void*` | `p6e48` |  |
| - | `void*` | `p6e50` |  |
| - | `void*` | `p6e58` |  |
| - | `void*` | `p6e60` |  |
| - | `void*` | `p6e68` |  |
| - | `void*` | `p6e70` |  |
| - | `void*` | `p6e78` |  |
| - | `void*` | `p6e80` |  |
| - | `void*` | `p6e88` |  |
| - | `void*` | `p6e90` |  |
| - | `void*` | `p6e98` |  |
| - | `void*` | `p6ea0` |  |
| - | `void*` | `p6ea8` |  |
| - | `void*` | `p6eb0` |  |
| - | `void*` | `p6eb8` |  |
| - | `void*` | `p6ec0` |  |
| - | `void*` | `p6ec8` |  |
| - | `void*` | `p6ed0` |  |
| - | `void*` | `p6ed8` |  |
| - | `void*` | `p6ee0` |  |
| - | `void*` | `p6ee8` |  |
| - | `void*` | `p6ef0` |  |
| - | `void*` | `p6ef8` |  |
| - | `void*` | `p6f00` |  |
| - | `void*` | `p6f08` |  |
| - | `void*` | `p6f10` |  |
| - | `void*` | `p6f18` |  |
| - | `void*` | `p6f20` |  |
| - | `void*` | `p6f28` |  |
| - | `void*` | `p6f30` |  |
| - | `void*` | `p6f38` |  |
| - | `void*` | `p6f40` |  |
| - | `void*` | `p6f48` |  |
| - | `void*` | `p6f50` |  |
| - | `void*` | `p6f58` |  |
| - | `void*` | `p6f60` |  |
| - | `void*` | `p6f68` |  |
| - | `void*` | `p6f70` |  |
| - | `void*` | `p6f78` |  |
| - | `void*` | `p6f80` |  |
| - | `void*` | `p6f88` |  |
| - | `void*` | `p6f90` |  |
| - | `void*` | `p6f98` |  |
| - | `void*` | `p6fa0` |  |
| - | `void*` | `p6fa8` |  |
| - | `void*` | `p6fb0` |  |
| - | `void*` | `p6fb8` |  |
| - | `void*` | `p6fc0` |  |
| - | `void*` | `p6fc8` |  |
| - | `void*` | `p6fd0` |  |
| - | `void*` | `p6fd8` |  |
| - | `void*` | `p6fe0` |  |
| - | `void*` | `p6fe8` |  |
| - | `void*` | `p6ff0` |  |
| - | `void*` | `p6ff8` |  |
| - | `void*` | `p7000` |  |
| - | `void*` | `p7008` |  |
| - | `void*` | `p7010` |  |
| - | `void*` | `p7018` |  |
| - | `void*` | `p7020` |  |
| - | `void*` | `p7028` |  |
| - | `void*` | `p7030` |  |
| - | `void*` | `p7038` |  |
| - | `void*` | `p7040` |  |
| - | `void*` | `p7048` |  |
| - | `void*` | `p7050` |  |
| - | `void*` | `p7058` |  |
| - | `void*` | `p7060` |  |
| - | `void*` | `p7068` |  |
| - | `void*` | `p7070` |  |
| - | `void*` | `p7078` |  |
| - | `void*` | `p7080` |  |
| - | `void*` | `p7088` |  |
| - | `void*` | `p7090` |  |
| - | `void*` | `p7098` |  |
| - | `void*` | `p70a0` |  |
| - | `void*` | `p70a8` |  |
| - | `void*` | `p70b0` |  |
| - | `void*` | `p70b8` |  |
| - | `void*` | `p70c0` |  |
| - | `void*` | `p70c8` |  |
| - | `void*` | `p70d0` |  |
| - | `void*` | `p70d8` |  |
| - | `void*` | `p70e0` |  |
| - | `void*` | `p70e8` |  |
| - | `void*` | `p70f0` |  |
| - | `void*` | `p70f8` |  |
| - | `void*` | `p7100` |  |
| - | `void*` | `p7108` |  |
| - | `void*` | `p7110` |  |
| - | `void*` | `p7118` |  |
| - | `void*` | `p7120` |  |
| - | `void*` | `p7128` |  |
| - | `void*` | `p7130` |  |
| - | `void*` | `p7138` |  |
| - | `void*` | `p7140` |  |
| - | `void*` | `p7148` |  |
| - | `void*` | `p7150` |  |
| - | `void*` | `p7158` |  |
| - | `void*` | `p7160` |  |
| - | `void*` | `p7168` |  |
| - | `void*` | `p7170` |  |
| - | `void*` | `p7178` |  |
| - | `void*` | `p7180` |  |
| - | `void*` | `p7188` |  |
| - | `void*` | `p7190` |  |
| - | `void*` | `p7198` |  |
| - | `void*` | `p71a0` |  |
| - | `void*` | `p71a8` |  |
| - | `void*` | `p71b0` |  |
| - | `void*` | `p71b8` |  |
| - | `void*` | `p71c0` |  |
| - | `void*` | `p71c8` |  |
| - | `void*` | `p71d0` |  |
| - | `void*` | `p71d8` |  |
| - | `void*` | `p71e0` |  |
| - | `void*` | `p71e8` |  |
| - | `void*` | `p71f0` |  |
| - | `void*` | `p71f8` |  |
| - | `void*` | `p7200` |  |
| - | `void*` | `p7208` |  |
| - | `void*` | `p7210` |  |
| - | `void*` | `p7218` |  |
| - | `void*` | `p7220` |  |
| - | `void*` | `p7228` |  |
| - | `void*` | `p7230` |  |
| - | `void*` | `p7238` |  |
| - | `void*` | `p7240` |  |
| - | `void*` | `p7248` |  |
| - | `void*` | `p7250` |  |
| - | `void*` | `p7258` |  |
| - | `void*` | `p7260` |  |
| - | `void*` | `p7268` |  |
| - | `void*` | `p7270` |  |
| - | `void*` | `p7278` |  |
| - | `void*` | `p7280` |  |
| - | `void*` | `p7288` |  |
| - | `void*` | `p7290` |  |
| - | `void*` | `p7298` |  |
| - | `void*` | `p72a0` |  |
| - | `void*` | `p72a8` |  |
| - | `void*` | `p72b0` |  |
| - | `void*` | `p72b8` |  |
| - | `void*` | `p72c0` |  |
| - | `void*` | `p72c8` |  |
| - | `void*` | `p72d0` |  |
| - | `void*` | `p72d8` |  |
| - | `void*` | `p72e0` |  |
| - | `void*` | `p72e8` |  |
| - | `void*` | `p72f0` |  |
| - | `void*` | `p72f8` |  |
| - | `void*` | `p7300` |  |
| - | `void*` | `p7308` |  |
| - | `void*` | `p7310` |  |
| - | `void*` | `p7318` |  |
| - | `void*` | `p7320` |  |
| - | `void*` | `p7328` |  |
| - | `void*` | `p7330` |  |
| - | `void*` | `p7338` |  |
| - | `void*` | `p7340` |  |
| - | `void*` | `p7348` |  |
| - | `void*` | `p7350` |  |
| - | `void*` | `p7358` |  |
| - | `void*` | `p7360` |  |
| - | `void*` | `p7368` |  |
| - | `void*` | `p7370` |  |
| - | `void*` | `p7378` |  |
| - | `void*` | `p7380` |  |
| - | `void*` | `p7388` |  |
| - | `void*` | `p7390` |  |
| - | `void*` | `p7398` |  |
| - | `void*` | `p73a0` |  |
| - | `void*` | `p73a8` |  |
| - | `void*` | `p73b0` |  |
| - | `void*` | `p73b8` |  |
| - | `void*` | `p73c0` |  |
| - | `void*` | `p73c8` |  |
| - | `void*` | `p73d0` |  |
| - | `void*` | `p73d8` |  |
| - | `void*` | `p73e0` |  |
| - | `void*` | `p73e8` |  |
| - | `void*` | `p73f0` |  |
| - | `void*` | `p73f8` |  |
| - | `void*` | `p7400` |  |
| - | `void*` | `p7408` |  |
| - | `void*` | `p7410` |  |
| - | `void*` | `p7418` |  |
| - | `void*` | `p7420` |  |
| - | `void*` | `p7428` |  |
| - | `void*` | `p7430` |  |
| - | `void*` | `p7438` |  |
| - | `void*` | `p7440` |  |
| - | `void*` | `p7448` |  |
| - | `void*` | `p7450` |  |
| - | `void*` | `p7458` |  |
| - | `void*` | `p7460` |  |
| - | `void*` | `p7468` |  |
| - | `void*` | `p7470` |  |
| - | `void*` | `p7478` |  |
| - | `void*` | `p7480` |  |
| - | `void*` | `p7488` |  |
| - | `void*` | `p7490` |  |
| - | `void*` | `p7498` |  |
| - | `void*` | `p74a0` |  |
| - | `void*` | `p74a8` |  |
| - | `void*` | `p74b0` |  |
| - | `void*` | `p74b8` |  |
| - | `void*` | `p74c0` |  |
| - | `void*` | `p74c8` |  |
| - | `void*` | `p74d0` |  |
| - | `void*` | `p74d8` |  |
| - | `void*` | `p74e0` |  |
| - | `void*` | `p74e8` |  |
| - | `void*` | `p74f0` |  |
| - | `void*` | `p74f8` |  |
| - | `void*` | `p7500` |  |
| - | `void*` | `p7508` |  |
| - | `void*` | `p7510` |  |
| - | `void*` | `p7518` |  |
| - | `void*` | `p7520` |  |
| - | `void*` | `p7528` |  |
| - | `void*` | `p7530` |  |
| - | `void*` | `p7538` |  |
| - | `void*` | `p7540` |  |
| - | `void*` | `p7548` |  |
| - | `void*` | `p7550` |  |
| - | `void*` | `p7558` |  |
| - | `void*` | `p7560` |  |
| - | `void*` | `p7568` |  |
| - | `void*` | `p7570` |  |
| - | `void*` | `p7578` |  |
| - | `void*` | `p7580` |  |
| - | `void*` | `p7588` |  |
| - | `void*` | `p7590` |  |
| - | `void*` | `p7598` |  |
| - | `void*` | `p75a0` |  |
| - | `void*` | `p75a8` |  |
| - | `void*` | `p75b0` |  |
| - | `void*` | `p75b8` |  |
| - | `void*` | `p75c0` |  |
| - | `void*` | `p75c8` |  |
| - | `void*` | `p75d0` |  |
| - | `void*` | `p75d8` |  |
| - | `void*` | `p75e0` |  |
| - | `void*` | `p75e8` |  |
| - | `void*` | `p75f0` |  |
| - | `void*` | `p75f8` |  |
| - | `void*` | `p7600` |  |
| - | `void*` | `p7608` |  |
| - | `void*` | `p7610` |  |
| - | `void*` | `p7618` |  |
| - | `void*` | `p7620` |  |
| - | `void*` | `p7628` |  |
| - | `void*` | `p7630` |  |
| - | `void*` | `p7638` |  |
| - | `void*` | `p7640` |  |
| - | `void*` | `p7648` |  |
| - | `void*` | `p7650` |  |
| - | `void*` | `p7658` |  |
| - | `void*` | `p7660` |  |
| - | `void*` | `p7668` |  |
| - | `void*` | `p7670` |  |
| - | `void*` | `p7678` |  |
| - | `void*` | `p7680` |  |
| - | `void*` | `p7688` |  |
| - | `void*` | `p7690` |  |
| - | `void*` | `p7698` |  |
| - | `void*` | `p76a0` |  |
| - | `void*` | `p76a8` |  |
| - | `void*` | `p76b0` |  |
| - | `void*` | `p76b8` |  |
| - | `void*` | `p76c0` |  |
| - | `void*` | `p76c8` |  |
| - | `void*` | `p76d0` |  |
| - | `void*` | `p76d8` |  |
| - | `void*` | `p76e0` |  |
| - | `void*` | `p76e8` |  |
| - | `void*` | `p76f0` |  |
| - | `void*` | `p76f8` |  |
| - | `void*` | `p7700` |  |
| - | `void*` | `p7708` |  |
| - | `void*` | `p7710` |  |
| - | `void*` | `p7718` |  |
| - | `void*` | `p7720` |  |
| - | `void*` | `p7728` |  |
| - | `void*` | `p7730` |  |
| - | `void*` | `p7738` |  |
| - | `void*` | `p7740` |  |
| - | `void*` | `p7748` |  |
| - | `void*` | `p7750` |  |
| - | `void*` | `p7758` |  |
| - | `void*` | `p7760` |  |
| - | `void*` | `p7768` |  |
| - | `void*` | `p7770` |  |
| - | `void*` | `p7778` |  |
| - | `void*` | `p7780` |  |
| - | `void*` | `p7788` |  |
| - | `void*` | `p7790` |  |
| - | `void*` | `p7798` |  |
| - | `void*` | `p77a0` |  |
| - | `void*` | `p77a8` |  |
| - | `void*` | `p77b0` |  |
| - | `void*` | `p77b8` |  |
| - | `void*` | `p77c0` |  |
| - | `void*` | `p77c8` |  |
| - | `void*` | `p77d0` |  |
| - | `void*` | `p77d8` |  |
| - | `void*` | `p77e0` |  |
| - | `void*` | `p77e8` |  |
| - | `void*` | `p77f0` |  |
| - | `void*` | `p77f8` |  |
| - | `void*` | `p7800` |  |
| - | `void*` | `p7808` |  |
| - | `void*` | `p7810` |  |
| - | `void*` | `p7818` |  |
| - | `void*` | `p7820` |  |
| - | `void*` | `p7828` |  |
| - | `void*` | `p7830` |  |
| - | `void*` | `p7838` |  |
| - | `void*` | `p7840` |  |
| - | `void*` | `p7848` |  |
| - | `void*` | `p7850` |  |
| - | `void*` | `p7858` |  |
| - | `void*` | `p7860` |  |
| - | `void*` | `p7868` |  |
| - | `void*` | `p7870` |  |
| - | `void*` | `p7878` |  |
| - | `void*` | `p7880` |  |
| - | `void*` | `p7888` |  |
| - | `void*` | `p7890` |  |
| - | `void*` | `p7898` |  |
| - | `void*` | `p78a0` |  |
| - | `void*` | `p78a8` |  |
| - | `void*` | `p78b0` |  |
| - | `void*` | `p78b8` |  |
| - | `void*` | `p78c0` |  |
| - | `void*` | `p78c8` |  |
| - | `void*` | `p78d0` |  |
| - | `void*` | `p78d8` |  |
| - | `void*` | `p78e0` |  |
| - | `void*` | `p78e8` |  |
| - | `void*` | `p78f0` |  |
| - | `void*` | `p78f8` |  |
| - | `void*` | `p7900` |  |
| - | `void*` | `p7908` |  |
| - | `void*` | `p7910` |  |
| - | `void*` | `p7918` |  |
| - | `void*` | `p7920` |  |
| - | `void*` | `p7928` |  |
| - | `void*` | `p7930` |  |
| - | `void*` | `p7938` |  |
| - | `void*` | `p7940` |  |
| - | `void*` | `p7948` |  |
| - | `void*` | `p7950` |  |
| - | `void*` | `p7958` |  |
| - | `void*` | `p7960` |  |
| - | `void*` | `p7968` |  |
| - | `void*` | `p7970` |  |
| - | `void*` | `p7978` |  |
| - | `void*` | `p7980` |  |
| - | `void*` | `p7988` |  |
| - | `void*` | `p7990` |  |
| - | `void*` | `p7998` |  |
| - | `void*` | `p79a0` |  |
| - | `void*` | `p79a8` |  |
| - | `void*` | `p79b0` |  |
| - | `void*` | `p79b8` |  |
| - | `void*` | `p79c0` |  |
| - | `void*` | `p79c8` |  |
| - | `void*` | `p79d0` |  |
| - | `void*` | `p79d8` |  |
| - | `void*` | `p79e0` |  |
| - | `void*` | `p79e8` |  |
| - | `void*` | `p79f0` |  |
| - | `void*` | `p79f8` |  |
| - | `void*` | `p7a00` |  |
| - | `void*` | `p7a08` |  |
| - | `void*` | `p7a10` |  |
| - | `void*` | `p7a18` |  |
| - | `void*` | `p7a20` |  |
| - | `void*` | `p7a28` |  |
| - | `void*` | `p7a30` |  |
| - | `void*` | `p7a38` |  |
| - | `void*` | `p7a40` |  |
| - | `void*` | `p7a48` |  |
| - | `void*` | `p7a50` |  |
| - | `void*` | `p7a58` |  |
| - | `void*` | `p7a60` |  |
| - | `void*` | `p7a68` |  |
| - | `void*` | `p7a70` |  |
| - | `void*` | `p7a78` |  |
| - | `void*` | `p7a80` |  |
| - | `void*` | `p7a88` |  |
| - | `void*` | `p7a90` |  |
| - | `void*` | `p7a98` |  |
| - | `void*` | `p7aa0` |  |
| - | `void*` | `p7aa8` |  |
| - | `void*` | `p7ab0` |  |
| - | `void*` | `p7ab8` |  |
| - | `void*` | `p7ac0` |  |
| - | `void*` | `p7ac8` |  |
| - | `void*` | `p7ad0` |  |
| - | `void*` | `p7ad8` |  |
| - | `void*` | `p7ae0` |  |
| - | `void*` | `p7ae8` |  |
| - | `void*` | `p7af0` |  |
| - | `void*` | `p7af8` |  |
| - | `void*` | `p7b00` |  |
| - | `void*` | `p7b08` |  |
| - | `void*` | `p7b10` |  |
| - | `void*` | `p7b18` |  |
| - | `void*` | `p7b20` |  |
| - | `void*` | `p7b28` |  |
| - | `void*` | `p7b30` |  |
| - | `void*` | `p7b38` |  |
| - | `void*` | `p7b40` |  |
| - | `void*` | `p7b48` |  |
| - | `void*` | `p7b50` |  |
| - | `void*` | `p7b58` |  |
| - | `void*` | `p7b60` |  |
| - | `void*` | `p7b68` |  |
| - | `void*` | `p7b70` |  |
| - | `void*` | `p7b78` |  |
| - | `void*` | `p7b80` |  |
| - | `void*` | `p7b88` |  |
| - | `void*` | `p7b90` |  |
| - | `void*` | `p7b98` |  |
| - | `void*` | `p7ba0` |  |
| - | `void*` | `p7ba8` |  |
| - | `void*` | `p7bb0` |  |
| - | `void*` | `p7bb8` |  |
| - | `void*` | `p7bc0` |  |
| - | `void*` | `p7bc8` |  |
| - | `void*` | `p7bd0` |  |
| - | `void*` | `p7bd8` |  |
| - | `void*` | `p7be0` |  |
| - | `void*` | `p7be8` |  |
| - | `void*` | `p7bf0` |  |
| - | `void*` | `p7bf8` |  |
| - | `void*` | `p7c00` |  |
| - | `void*` | `p7c08` |  |
| - | `void*` | `p7c10` |  |
| - | `void*` | `p7c18` |  |
| - | `void*` | `p7c20` |  |
| - | `void*` | `p7c28` |  |
| - | `void*` | `p7c30` |  |
| - | `void*` | `p7c38` |  |
| - | `void*` | `p7c40` |  |
| - | `void*` | `p7c48` |  |
| - | `void*` | `p7c50` |  |
| - | `void*` | `p7c58` |  |
| - | `void*` | `p7c60` |  |
| - | `void*` | `p7c68` |  |
| - | `void*` | `p7c70` |  |
| - | `void*` | `p7c78` |  |
| - | `void*` | `p7c80` |  |
| - | `void*` | `p7c88` |  |
| - | `void*` | `p7c90` |  |
| - | `void*` | `p7c98` |  |
| - | `void*` | `p7ca0` |  |
| - | `void*` | `p7ca8` |  |
| - | `void*` | `p7cb0` |  |
| - | `void*` | `p7cb8` |  |
| - | `void*` | `p7cc0` |  |
| - | `void*` | `p7cc8` |  |
| - | `void*` | `p7cd0` |  |
| - | `void*` | `p7cd8` |  |
| - | `void*` | `p7ce0` |  |
| - | `void*` | `p7ce8` |  |
| - | `void*` | `p7cf0` |  |
| - | `void*` | `p7cf8` |  |
| - | `void*` | `p7d00` |  |
| - | `void*` | `p7d08` |  |
| - | `void*` | `p7d10` |  |
| - | `void*` | `p7d18` |  |
| - | `void*` | `p7d20` |  |
| - | `void*` | `p7d28` |  |
| - | `void*` | `p7d30` |  |
| - | `void*` | `p7d38` |  |
| - | `void*` | `p7d40` |  |
| - | `void*` | `p7d48` |  |
| - | `void*` | `p7d50` |  |
| - | `void*` | `p7d58` |  |
| - | `void*` | `p7d60` |  |
| - | `void*` | `p7d68` |  |
| - | `void*` | `p7d70` |  |
| - | `void*` | `p7d78` |  |
| - | `void*` | `p7d80` |  |
| - | `void*` | `p7d88` |  |
| - | `void*` | `p7d90` |  |
| - | `void*` | `p7d98` |  |
| - | `void*` | `p7da0` |  |
| - | `void*` | `p7da8` |  |
| - | `void*` | `p7db0` |  |
| - | `void*` | `p7db8` |  |
| - | `void*` | `p7dc0` |  |
| - | `void*` | `p7dc8` |  |
| - | `void*` | `p7dd0` |  |
| - | `void*` | `p7dd8` |  |
| - | `void*` | `p7de0` |  |
| - | `void*` | `p7de8` |  |
| - | `void*` | `p7df0` |  |
| - | `void*` | `p7df8` |  |
| - | `void*` | `p7e00` |  |
| - | `void*` | `p7e08` |  |
| - | `void*` | `p7e10` |  |
| - | `void*` | `p7e18` |  |
| - | `void*` | `p7e20` |  |
| - | `void*` | `p7e28` |  |
| - | `void*` | `p7e30` |  |
| - | `void*` | `p7e38` |  |
| - | `void*` | `p7e40` |  |
| - | `void*` | `p7e48` |  |
| - | `void*` | `p7e50` |  |
| - | `void*` | `p7e58` |  |
| - | `void*` | `p7e60` |  |
| - | `void*` | `p7e68` |  |
| - | `void*` | `p7e70` |  |
| - | `void*` | `p7e78` |  |
| - | `void*` | `p7e80` |  |
| - | `void*` | `p7e88` |  |
| - | `void*` | `p7e90` |  |
| - | `void*` | `p7e98` |  |
| - | `void*` | `p7ea0` |  |
| - | `void*` | `p7ea8` |  |
| - | `void*` | `p7eb0` |  |
| - | `void*` | `p7eb8` |  |
| - | `void*` | `p7ec0` |  |
| - | `void*` | `p7ec8` |  |
| - | `void*` | `p7ed0` |  |
| - | `void*` | `p7ed8` |  |
| - | `void*` | `p7ee0` |  |
| - | `void*` | `p7ee8` |  |
| - | `void*` | `p7ef0` |  |
| - | `void*` | `p7ef8` |  |
| - | `void*` | `p7f00` |  |
| - | `void*` | `p7f08` |  |
| - | `void*` | `p7f10` |  |
| - | `void*` | `p7f18` |  |
| - | `void*` | `p7f20` |  |
| - | `void*` | `p7f28` |  |
| - | `void*` | `p7f30` |  |
| - | `void*` | `p7f38` |  |
| - | `void*` | `p7f40` |  |
| - | `void*` | `p7f48` |  |
| - | `void*` | `p7f50` |  |
| - | `void*` | `p7f58` |  |
| - | `void*` | `p7f60` |  |
| - | `void*` | `p7f68` |  |
| - | `void*` | `p7f70` |  |
| - | `void*` | `p7f78` |  |
| - | `void*` | `p7f80` |  |
| - | `void*` | `p7f88` |  |
| - | `void*` | `p7f90` |  |
| - | `void*` | `p7f98` |  |
| - | `void*` | `p7fa0` |  |
| - | `void*` | `p7fa8` |  |
| - | `void*` | `p7fb0` |  |
| - | `void*` | `p7fb8` |  |
| - | `void*` | `p7fc0` |  |
| - | `void*` | `p7fc8` |  |
| - | `void*` | `p7fd0` |  |
| - | `void*` | `p7fd8` |  |
| - | `void*` | `p7fe0` |  |
| - | `void*` | `p7fe8` |  |
| - | `void*` | `p7ff0` |  |
| - | `void*` | `p7ff8` |  |
| - | `void*` | `p8000` |  |
| - | `void*` | `p8008` |  |
| - | `void*` | `p8010` |  |
| - | `void*` | `p8018` |  |
| - | `void*` | `p8020` |  |
| - | `void*` | `p8028` |  |
| - | `void*` | `p8030` |  |
| - | `void*` | `p8038` |  |
| - | `void*` | `p8040` |  |
| - | `void*` | `p8048` |  |
| - | `void*` | `p8050` |  |
| - | `void*` | `p8058` |  |
| - | `void*` | `p8060` |  |
| - | `void*` | `p8068` |  |
| - | `void*` | `p8070` |  |
| - | `void*` | `p8078` |  |
| - | `void*` | `p8080` |  |
| - | `void*` | `p8088` |  |
| - | `void*` | `p8090` |  |
| - | `void*` | `p8098` |  |
| - | `void*` | `p80a0` |  |
| - | `void*` | `p80a8` |  |
| - | `void*` | `p80b0` |  |
| - | `void*` | `p80b8` |  |
| - | `void*` | `p80c0` |  |
| - | `void*` | `p80c8` |  |
| - | `void*` | `p80d0` |  |
| - | `void*` | `p80d8` |  |
| - | `void*` | `p80e0` |  |
| - | `void*` | `p80e8` |  |
| - | `void*` | `p80f0` |  |
| - | `void*` | `p80f8` |  |
| - | `void*` | `p8100` |  |
| - | `void*` | `p8108` |  |
| - | `void*` | `p8110` |  |
| - | `void*` | `p8118` |  |
| - | `void*` | `p8120` |  |
| - | `void*` | `p8128` |  |
| - | `void*` | `p8130` |  |
| - | `void*` | `p8138` |  |
| - | `void*` | `p8140` |  |
| - | `void*` | `p8148` |  |
| - | `void*` | `p8150` |  |
| - | `void*` | `p8158` |  |
| - | `void*` | `p8160` |  |
| - | `void*` | `p8168` |  |
| - | `void*` | `p8170` |  |
| - | `void*` | `p8178` |  |
| - | `void*` | `p8180` |  |
| - | `void*` | `p8188` |  |
| - | `void*` | `p8190` |  |
| - | `void*` | `p8198` |  |
| - | `void*` | `p81a0` |  |
| - | `void*` | `p81a8` |  |
| - | `void*` | `p81b0` |  |
| - | `void*` | `p81b8` |  |
| - | `void*` | `p81c0` |  |
| - | `void*` | `p81c8` |  |
| - | `void*` | `p81d0` |  |
| - | `void*` | `p81d8` |  |
| - | `void*` | `p81e0` |  |
| - | `void*` | `p81e8` |  |
| - | `void*` | `p81f0` |  |
| - | `void*` | `p81f8` |  |
| - | `void*` | `p8200` |  |
| - | `void*` | `p8208` |  |
| - | `void*` | `p8210` |  |
| - | `void*` | `p8218` |  |
| - | `void*` | `p8220` |  |
| - | `void*` | `p8228` |  |
| - | `void*` | `p8230` |  |
| - | `void*` | `p8238` |  |
| - | `void*` | `p8240` |  |
| - | `void*` | `p8248` |  |
| - | `void*` | `p8250` |  |
| - | `void*` | `p8258` |  |
| - | `void*` | `p8260` |  |
| - | `void*` | `p8268` |  |
| - | `void*` | `p8270` |  |
| - | `void*` | `p8278` |  |
| - | `void*` | `p8280` |  |
| - | `void*` | `p8288` |  |
| - | `void*` | `p8290` |  |
| - | `void*` | `p8298` |  |
| - | `void*` | `p82a0` |  |
| - | `void*` | `p82a8` |  |
| - | `void*` | `p82b0` |  |
| - | `void*` | `p82b8` |  |
| - | `void*` | `p82c0` |  |
| - | `void*` | `p82c8` |  |
| - | `void*` | `p82d0` |  |
| - | `void*` | `p82d8` |  |
| - | `void*` | `p82e0` |  |
| - | `void*` | `p82e8` |  |
| - | `void*` | `p82f0` |  |
| - | `void*` | `p82f8` |  |
| - | `void*` | `p8300` |  |
| - | `void*` | `p8308` |  |
| - | `void*` | `p8310` |  |
| - | `void*` | `p8318` |  |
| - | `void*` | `p8320` |  |
| - | `void*` | `p8328` |  |
| - | `void*` | `p8330` |  |
| - | `void*` | `p8338` |  |
| - | `void*` | `p8340` |  |
| - | `void*` | `p8348` |  |
| - | `void*` | `p8350` |  |
| - | `void*` | `p8358` |  |
| - | `void*` | `p8360` |  |
| - | `void*` | `p8368` |  |
| - | `void*` | `p8370` |  |
| - | `void*` | `p8378` |  |
| - | `void*` | `p8380` |  |
| - | `void*` | `p8388` |  |
| - | `void*` | `p8390` |  |
| - | `void*` | `p8398` |  |
| - | `void*` | `p83a0` |  |
| - | `void*` | `p83a8` |  |
| - | `void*` | `p83b0` |  |
| - | `void*` | `p83b8` |  |
| - | `void*` | `p83c0` |  |
| - | `void*` | `p83c8` |  |
| - | `void*` | `p83d0` |  |
| - | `void*` | `p83d8` |  |
| - | `void*` | `p83e0` |  |
| - | `void*` | `p83e8` |  |
| - | `void*` | `p83f0` |  |
| - | `void*` | `p83f8` |  |
| - | `void*` | `p8400` |  |
| - | `void*` | `p8408` |  |
| - | `void*` | `p8410` |  |
| - | `void*` | `p8418` |  |
| - | `void*` | `p8420` |  |
| - | `void*` | `p8428` |  |
| - | `void*` | `p8430` |  |
| - | `void*` | `p8438` |  |
| - | `void*` | `p8440` |  |
| - | `void*` | `p8448` |  |
| - | `void*` | `p8450` |  |
| - | `void*` | `p8458` |  |
| - | `void*` | `p8460` |  |
| - | `void*` | `p8468` |  |
| - | `void*` | `p8470` |  |
| - | `void*` | `p8478` |  |
| - | `void*` | `p8480` |  |
| - | `void*` | `p8488` |  |
| - | `void*` | `p8490` |  |
| - | `void*` | `p8498` |  |
| - | `void*` | `p84a0` |  |
| - | `void*` | `p84a8` |  |
| - | `void*` | `p84b0` |  |
| - | `void*` | `p84b8` |  |
| - | `void*` | `p84c0` |  |
| - | `void*` | `p84c8` |  |
| - | `void*` | `p84d0` |  |
| - | `void*` | `p84d8` |  |
| - | `void*` | `p84e0` |  |
| - | `void*` | `p84e8` |  |
| - | `void*` | `p84f0` |  |
| - | `void*` | `p84f8` |  |
| - | `void*` | `p8500` |  |
| - | `void*` | `p8508` |  |
| - | `void*` | `p8510` |  |
| - | `void*` | `p8518` |  |
| - | `void*` | `p8520` |  |
| - | `void*` | `p8528` |  |
| - | `void*` | `p8530` |  |
| - | `void*` | `p8538` |  |
| - | `void*` | `p8540` |  |
| - | `void*` | `p8548` |  |
| - | `void*` | `p8550` |  |
| - | `void*` | `p8558` |  |
| - | `void*` | `p8560` |  |
| - | `void*` | `p8568` |  |
| - | `void*` | `p8570` |  |
| - | `void*` | `p8578` |  |
| - | `void*` | `p8580` |  |
| - | `void*` | `p8588` |  |
| - | `void*` | `p8590` |  |
| - | `void*` | `p8598` |  |
| - | `void*` | `p85a0` |  |
| - | `void*` | `p85a8` |  |
| - | `void*` | `p85b0` |  |
| - | `void*` | `p85b8` |  |
| - | `void*` | `p85c0` |  |
| - | `void*` | `p85c8` |  |
| - | `void*` | `p85d0` |  |
| - | `void*` | `p85d8` |  |
| - | `void*` | `p85e0` |  |
| - | `void*` | `p85e8` |  |
| - | `void*` | `p85f0` |  |
| - | `void*` | `p85f8` |  |
| - | `void*` | `p8600` |  |
| - | `void*` | `p8608` |  |
| - | `void*` | `p8610` |  |
| - | `void*` | `p8618` |  |
| - | `void*` | `p8620` |  |
| - | `void*` | `p8628` |  |
| - | `void*` | `p8630` |  |
| - | `void*` | `p8638` |  |
| - | `void*` | `p8640` |  |
| - | `void*` | `p8648` |  |
| - | `void*` | `p8650` |  |
| - | `void*` | `p8658` |  |
| - | `void*` | `p8660` |  |
| - | `void*` | `p8668` |  |
| - | `void*` | `p8670` |  |
| - | `void*` | `p8678` |  |
| - | `void*` | `p8680` |  |
| - | `void*` | `p8688` |  |
| - | `void*` | `p8690` |  |
| - | `void*` | `p8698` |  |
| - | `void*` | `p86a0` |  |
| - | `void*` | `p86a8` |  |
| - | `void*` | `p86b0` |  |
| - | `void*` | `p86b8` |  |
| - | `void*` | `p86c0` |  |
| - | `void*` | `p86c8` |  |
| - | `void*` | `p86d0` |  |
| - | `void*` | `p86d8` |  |
| - | `void*` | `p86e0` |  |
| - | `void*` | `p86e8` |  |
| - | `void*` | `p86f0` |  |
| - | `void*` | `p86f8` |  |
| - | `void*` | `p8700` |  |
| - | `void*` | `p8708` |  |
| - | `void*` | `p8710` |  |
| - | `void*` | `p8718` |  |
| - | `void*` | `p8720` |  |
| - | `void*` | `p8728` |  |
| - | `void*` | `p8730` |  |
| - | `void*` | `p8738` |  |
| - | `void*` | `p8740` |  |
| - | `void*` | `p8748` |  |
| - | `void*` | `p8750` |  |
| - | `void*` | `p8758` |  |
| - | `void*` | `p8760` |  |
| - | `void*` | `p8768` |  |
| - | `void*` | `p8770` |  |
| - | `void*` | `p8778` |  |
| - | `void*` | `p8780` |  |
| - | `void*` | `p8788` |  |
| - | `void*` | `p8790` |  |
| - | `void*` | `p8798` |  |
| - | `void*` | `p87a0` |  |
| - | `void*` | `p87a8` |  |
| - | `void*` | `p87b0` |  |
| - | `void*` | `p87b8` |  |
| - | `void*` | `p87c0` |  |
| - | `void*` | `p87c8` |  |
| - | `void*` | `p87d0` |  |
| - | `void*` | `p87d8` |  |
| - | `void*` | `p87e0` |  |
| - | `void*` | `p87e8` |  |
| - | `void*` | `p87f0` |  |
| - | `void*` | `p87f8` |  |
| - | `void*` | `p8800` |  |
| - | `void*` | `p8808` |  |
| - | `void*` | `p8810` |  |
| - | `void*` | `p8818` |  |
| - | `void*` | `p8820` |  |
| - | `void*` | `p8828` |  |
| - | `void*` | `p8830` |  |
| - | `void*` | `p8838` |  |
| - | `void*` | `p8840` |  |
| - | `void*` | `p8848` |  |
| - | `void*` | `p8850` |  |
| - | `void*` | `p8858` |  |
| - | `void*` | `p8860` |  |
| - | `void*` | `p8868` |  |
| - | `void*` | `p8870` |  |
| - | `void*` | `p8878` |  |
| - | `void*` | `p8880` |  |
| - | `void*` | `p8888` |  |
| - | `void*` | `p8890` |  |
| - | `void*` | `p8898` |  |
| - | `void*` | `p88a0` |  |
| - | `void*` | `p88a8` |  |
| - | `void*` | `p88b0` |  |
| - | `void*` | `p88b8` |  |
| - | `void*` | `p88c0` |  |
| - | `void*` | `p88c8` |  |
| - | `void*` | `p88d0` |  |
| - | `void*` | `p88d8` |  |
| - | `void*` | `p88e0` |  |
| - | `void*` | `p88e8` |  |
| - | `void*` | `p88f0` |  |
| - | `void*` | `p88f8` |  |
| - | `void*` | `p8900` |  |
| - | `void*` | `p8908` |  |
| - | `void*` | `p8910` |  |
| - | `void*` | `p8918` |  |
| - | `void*` | `p8920` |  |
| - | `void*` | `p8928` |  |
| - | `void*` | `p8930` |  |
| - | `void*` | `p8938` |  |
| - | `void*` | `p8940` |  |
| - | `void*` | `p8948` |  |
| - | `void*` | `p8950` |  |
| - | `void*` | `p8958` |  |
| - | `void*` | `p8960` |  |
| - | `void*` | `p8968` |  |
| - | `void*` | `p8970` |  |
| - | `void*` | `p8978` |  |
| - | `void*` | `p8980` |  |
| - | `void*` | `p8988` |  |
| - | `void*` | `p8990` |  |
| - | `void*` | `p8998` |  |
| - | `void*` | `p89a0` |  |
| - | `void*` | `p89a8` |  |
| - | `void*` | `p89b0` |  |
| - | `void*` | `p89b8` |  |
| - | `void*` | `p89c0` |  |
| - | `void*` | `p89c8` |  |
| - | `void*` | `p89d0` |  |
| - | `void*` | `p89d8` |  |
| - | `void*` | `p89e0` |  |
| - | `void*` | `p89e8` |  |
| - | `void*` | `p89f0` |  |
| - | `void*` | `p89f8` |  |
| - | `void*` | `p8a00` |  |
| - | `void*` | `p8a08` |  |
| - | `void*` | `p8a10` |  |
| - | `void*` | `p8a18` |  |
| - | `void*` | `p8a20` |  |
| - | `void*` | `p8a28` |  |
| - | `void*` | `p8a30` |  |
| - | `void*` | `p8a38` |  |
| - | `void*` | `p8a40` |  |
| - | `void*` | `p8a48` |  |
| - | `void*` | `p8a50` |  |
| - | `void*` | `p8a58` |  |
| - | `void*` | `p8a60` |  |
| - | `void*` | `p8a68` |  |
| - | `void*` | `p8a70` |  |
| - | `void*` | `p8a78` |  |
| - | `void*` | `p8a80` |  |
| - | `void*` | `p8a88` |  |
| - | `void*` | `p8a90` |  |
| - | `void*` | `p8a98` |  |
| - | `void*` | `p8aa0` |  |
| - | `void*` | `p8aa8` |  |
| - | `void*` | `p8ab0` |  |
| - | `void*` | `p8ab8` |  |
| - | `void*` | `p8ac0` |  |
| - | `void*` | `p8ac8` |  |
| - | `void*` | `p8ad0` |  |
| - | `void*` | `p8ad8` |  |
| - | `void*` | `p8ae0` |  |
| - | `void*` | `p8ae8` |  |
| - | `void*` | `p8af0` |  |
| - | `void*` | `p8af8` |  |
| - | `void*` | `p8b00` |  |
| - | `void*` | `p8b08` |  |
| - | `void*` | `p8b10` |  |
| - | `void*` | `p8b18` |  |
| - | `void*` | `p8b20` |  |
| - | `void*` | `p8b28` |  |
| - | `void*` | `p8b30` |  |
| - | `void*` | `p8b38` |  |
| - | `void*` | `p8b40` |  |
| - | `void*` | `p8b48` |  |
| - | `void*` | `p8b50` |  |
| - | `void*` | `p8b58` |  |
| - | `void*` | `p8b60` |  |
| - | `void*` | `p8b68` |  |
| - | `void*` | `p8b70` |  |
| - | `void*` | `p8b78` |  |
| - | `void*` | `p8b80` |  |
| - | `void*` | `p8b88` |  |
| - | `void*` | `p8b90` |  |
| - | `void*` | `p8b98` |  |
| - | `void*` | `p8ba0` |  |
| - | `void*` | `p8ba8` |  |
| - | `void*` | `p8bb0` |  |
| - | `void*` | `p8bb8` |  |
| - | `void*` | `p8bc0` |  |
| - | `void*` | `p8bc8` |  |
| - | `void*` | `p8bd0` |  |
| - | `void*` | `p8bd8` |  |
| - | `void*` | `p8be0` |  |
| - | `void*` | `p8be8` |  |
| - | `void*` | `p8bf0` |  |
| - | `void*` | `p8bf8` |  |
| - | `void*` | `p8c00` |  |
| - | `void*` | `p8c08` |  |
| - | `void*` | `p8c10` |  |
| - | `void*` | `p8c18` |  |
| - | `void*` | `p8c20` |  |
| - | `void*` | `p8c28` |  |
| - | `void*` | `p8c30` |  |
| - | `void*` | `p8c38` |  |
| - | `void*` | `p8c40` |  |
| - | `void*` | `p8c48` |  |
| - | `void*` | `p8c50` |  |
| - | `void*` | `p8c58` |  |
| - | `void*` | `p8c60` |  |
| - | `void*` | `p8c68` |  |
| - | `void*` | `p8c70` |  |
| - | `void*` | `p8c78` |  |
| - | `void*` | `p8c80` |  |
| - | `void*` | `p8c88` |  |
| - | `void*` | `p8c90` |  |
| - | `void*` | `p8c98` |  |
| - | `void*` | `p8ca0` |  |
| - | `void*` | `p8ca8` |  |
| - | `void*` | `p8cb0` |  |
| - | `void*` | `p8cb8` |  |
| - | `void*` | `p8cc0` |  |
| - | `void*` | `p8cc8` |  |
| - | `void*` | `p8cd0` |  |
| - | `void*` | `p8cd8` |  |
| - | `void*` | `p8ce0` |  |
| - | `void*` | `p8ce8` |  |
| - | `void*` | `p8cf0` |  |
| - | `void*` | `p8cf8` |  |
| - | `void*` | `p8d00` |  |
| - | `void*` | `p8d08` |  |
| - | `void*` | `p8d10` |  |
| - | `void*` | `p8d18` |  |
| - | `void*` | `p8d20` |  |
| - | `void*` | `p8d28` |  |
| - | `void*` | `p8d30` |  |
| - | `void*` | `p8d38` |  |
| - | `void*` | `p8d40` |  |
| - | `void*` | `p8d48` |  |
| - | `void*` | `p8d50` |  |
| - | `void*` | `p8d58` |  |
| - | `void*` | `p8d60` |  |
| - | `void*` | `p8d68` |  |
| - | `void*` | `p8d70` |  |
| - | `void*` | `p8d78` |  |
| - | `void*` | `p8d80` |  |
| - | `void*` | `p8d88` |  |
| - | `void*` | `p8d90` |  |
| - | `void*` | `p8d98` |  |
| - | `void*` | `p8da0` |  |
| - | `void*` | `p8da8` |  |
| - | `void*` | `p8db0` |  |
| - | `void*` | `p8db8` |  |
| - | `void*` | `p8dc0` |  |
| - | `void*` | `p8dc8` |  |
| - | `void*` | `p8dd0` |  |
| - | `void*` | `p8dd8` |  |
| - | `void*` | `p8de0` |  |
| - | `void*` | `p8de8` |  |
| - | `void*` | `p8df0` |  |
| - | `void*` | `p8df8` |  |
| - | `void*` | `p8e00` |  |
| - | `void*` | `p8e08` |  |
| - | `void*` | `p8e10` |  |
| - | `void*` | `p8e18` |  |
| - | `void*` | `p8e20` |  |
| - | `void*` | `p8e28` |  |
| - | `void*` | `p8e30` |  |
| - | `void*` | `p8e38` |  |
| - | `void*` | `p8e40` |  |
| - | `void*` | `p8e48` |  |
| - | `void*` | `p8e50` |  |
| - | `void*` | `p8e58` |  |
| - | `void*` | `p8e60` |  |
| - | `void*` | `p8e68` |  |
| - | `void*` | `p8e70` |  |
| - | `void*` | `p8e78` |  |
| - | `void*` | `p8e80` |  |
| - | `void*` | `p8e88` |  |
| - | `void*` | `p8e90` |  |
| - | `void*` | `p8e98` |  |
| - | `void*` | `p8ea0` |  |
| - | `void*` | `p8ea8` |  |
| - | `void*` | `p8eb0` |  |
| - | `void*` | `p8eb8` |  |
| - | `void*` | `p8ec0` |  |
| - | `void*` | `p8ec8` |  |
| - | `void*` | `p8ed0` |  |
| - | `void*` | `p8ed8` |  |
| - | `void*` | `p8ee0` |  |
| - | `void*` | `p8ee8` |  |
| - | `void*` | `p8ef0` |  |
| - | `void*` | `p8ef8` |  |
| - | `void*` | `p8f00` |  |
| - | `void*` | `p8f08` |  |
| - | `void*` | `p8f10` |  |
| - | `void*` | `p8f18` |  |
| - | `void*` | `p8f20` |  |
| - | `void*` | `p8f28` |  |
| - | `void*` | `p8f30` |  |
| - | `void*` | `p8f38` |  |
| - | `void*` | `p8f40` |  |
| - | `void*` | `p8f48` |  |
| - | `void*` | `p8f50` |  |
| - | `void*` | `p8f58` |  |
| - | `void*` | `p8f60` |  |
| - | `void*` | `p8f68` |  |
| - | `void*` | `p8f70` |  |
| - | `void*` | `p8f78` |  |
| - | `void*` | `p8f80` |  |
| - | `void*` | `p8f88` |  |
| - | `void*` | `p8f90` |  |
| - | `void*` | `p8f98` |  |
| - | `void*` | `p8fa0` |  |
| - | `void*` | `p8fa8` |  |
| - | `void*` | `p8fb0` |  |
| - | `void*` | `p8fb8` |  |
| - | `void*` | `p8fc0` |  |
| - | `void*` | `p8fc8` |  |
| - | `void*` | `p8fd0` |  |
| - | `void*` | `p8fd8` |  |
| - | `void*` | `p8fe0` |  |
| - | `void*` | `p8fe8` |  |
| - | `void*` | `p8ff0` |  |
| - | `void*` | `p8ff8` |  |
| - | `void*` | `p9000` |  |
| - | `void*` | `p9008` |  |
| - | `void*` | `p9010` |  |
| - | `void*` | `p9018` |  |
| - | `void*` | `p9020` |  |
| - | `void*` | `p9028` |  |
| - | `void*` | `p9030` |  |
| - | `void*` | `p9038` |  |
| - | `void*` | `p9040` |  |
| - | `void*` | `p9048` |  |
| - | `void*` | `p9050` |  |
| - | `void*` | `p9058` |  |
| - | `void*` | `p9060` |  |
| - | `void*` | `p9068` |  |
| - | `void*` | `p9070` |  |
| - | `void*` | `p9078` |  |
| - | `void*` | `p9080` |  |
| - | `void*` | `p9088` |  |
| - | `void*` | `p9090` |  |
| - | `void*` | `p9098` |  |
| - | `void*` | `p90a0` |  |
| - | `void*` | `p90a8` |  |
| - | `void*` | `p90b0` |  |
| - | `void*` | `p90b8` |  |
| - | `void*` | `p90c0` |  |
| - | `void*` | `p90c8` |  |
| - | `void*` | `p90d0` |  |
| - | `void*` | `p90d8` |  |
| - | `void*` | `p90e0` |  |
| - | `void*` | `p90e8` |  |
| - | `void*` | `p90f0` |  |
| - | `void*` | `p90f8` |  |
| - | `void*` | `p9100` |  |
| - | `void*` | `p9108` |  |
| - | `void*` | `p9110` |  |
| - | `void*` | `p9118` |  |
| - | `void*` | `p9120` |  |
| - | `void*` | `p9128` |  |
| - | `void*` | `p9130` |  |
| - | `void*` | `p9138` |  |
| - | `void*` | `p9140` |  |
| - | `void*` | `p9148` |  |
| - | `void*` | `p9150` |  |
| - | `void*` | `p9158` |  |
| - | `void*` | `p9160` |  |
| - | `void*` | `p9168` |  |
| - | `void*` | `p9170` |  |
| - | `void*` | `p9178` |  |
| - | `void*` | `p9180` |  |
| - | `void*` | `p9188` |  |
| - | `void*` | `p9190` |  |
| - | `void*` | `p9198` |  |
| - | `void*` | `p91a0` |  |
| - | `void*` | `p91a8` |  |
| - | `void*` | `p91b0` |  |
| - | `void*` | `p91b8` |  |
| - | `void*` | `p91c0` |  |
| - | `void*` | `p91c8` |  |
| - | `void*` | `p91d0` |  |
| - | `void*` | `p91d8` |  |
| - | `void*` | `p91e0` |  |
| - | `void*` | `p91e8` |  |
| - | `void*` | `p91f0` |  |
| - | `void*` | `p91f8` |  |
| - | `void*` | `p9200` |  |
| - | `void*` | `p9208` |  |
| - | `void*` | `p9210` |  |
| - | `void*` | `p9218` |  |
| - | `void*` | `p9220` |  |
| - | `void*` | `p9228` |  |
| - | `void*` | `p9230` |  |
| - | `void*` | `p9238` |  |
| - | `void*` | `p9240` |  |
| - | `void*` | `p9248` |  |
| - | `void*` | `p9250` |  |
| - | `void*` | `p9258` |  |
| - | `void*` | `p9260` |  |
| - | `void*` | `p9268` |  |
| - | `void*` | `p9270` |  |
| - | `void*` | `p9278` |  |
| - | `void*` | `p9280` |  |
| - | `void*` | `p9288` |  |
| - | `void*` | `p9290` |  |
| - | `void*` | `p9298` |  |
| - | `void*` | `p92a0` |  |
| - | `void*` | `p92a8` |  |
| - | `void*` | `p92b0` |  |
| - | `void*` | `p92b8` |  |
| - | `void*` | `p92c0` |  |
| - | `void*` | `p92c8` |  |
| - | `void*` | `p92d0` |  |
| - | `void*` | `p92d8` |  |
| - | `void*` | `p92e0` |  |
| - | `void*` | `p92e8` |  |
| - | `void*` | `p92f0` |  |
| - | `void*` | `p92f8` |  |
| - | `void*` | `p9300` |  |
| - | `void*` | `p9308` |  |
| - | `void*` | `p9310` |  |
| - | `void*` | `p9318` |  |
| - | `void*` | `p9320` |  |
| - | `void*` | `p9328` |  |
| - | `void*` | `p9330` |  |
| - | `void*` | `p9338` |  |
| - | `void*` | `p9340` |  |
| - | `void*` | `p9348` |  |
| - | `void*` | `p9350` |  |
| - | `void*` | `p9358` |  |
| - | `void*` | `p9360` |  |
| - | `void*` | `p9368` |  |
| - | `void*` | `p9370` |  |
| - | `void*` | `p9378` |  |
| - | `void*` | `p9380` |  |
| - | `void*` | `p9388` |  |
| - | `void*` | `p9390` |  |
| - | `void*` | `p9398` |  |
| - | `void*` | `p93a0` |  |
| - | `void*` | `p93a8` |  |
| - | `void*` | `p93b0` |  |
| - | `void*` | `p93b8` |  |
| - | `void*` | `p93c0` |  |
| - | `void*` | `p93c8` |  |
| - | `void*` | `p93d0` |  |
| - | `void*` | `p93d8` |  |
| - | `void*` | `p93e0` |  |
| - | `void*` | `p93e8` |  |
| - | `void*` | `p93f0` |  |
| - | `void*` | `p93f8` |  |
| - | `void*` | `p9400` |  |
| - | `void*` | `p9408` |  |
| - | `void*` | `p9410` |  |
| - | `void*` | `p9418` |  |
| - | `void*` | `p9420` |  |
| - | `void*` | `p9428` |  |
| - | `void*` | `p9430` |  |
| - | `void*` | `p9438` |  |
| - | `void*` | `p9440` |  |
| - | `void*` | `p9448` |  |
| - | `void*` | `p9450` |  |
| - | `void*` | `p9458` |  |
| - | `void*` | `p9460` |  |
| - | `void*` | `p9468` |  |
| - | `void*` | `p9470` |  |
| - | `void*` | `p9478` |  |
| - | `void*` | `p9480` |  |
| - | `void*` | `p9488` |  |
| - | `void*` | `p9490` |  |
| - | `void*` | `p9498` |  |
| - | `void*` | `p94a0` |  |
| - | `void*` | `p94a8` |  |
| - | `void*` | `p94b0` |  |
| - | `void*` | `p94b8` |  |
| - | `void*` | `p94c0` |  |
| - | `void*` | `p94c8` |  |
| - | `void*` | `p94d0` |  |
| - | `void*` | `p94d8` |  |
| - | `void*` | `p94e0` |  |
| - | `void*` | `p94e8` |  |
| - | `void*` | `p94f0` |  |
| - | `void*` | `p94f8` |  |
| - | `void*` | `p9500` |  |
| - | `void*` | `p9508` |  |
| - | `void*` | `p9510` |  |
| - | `void*` | `p9518` |  |
| - | `void*` | `p9520` |  |
| - | `void*` | `p9528` |  |
| - | `void*` | `p9530` |  |
| - | `void*` | `p9538` |  |
| - | `void*` | `p9540` |  |
| - | `void*` | `p9548` |  |
| - | `void*` | `p9550` |  |
| - | `void*` | `p9558` |  |
| - | `void*` | `p9560` |  |
| - | `void*` | `p9568` |  |
| - | `void*` | `p9570` |  |
| - | `void*` | `p9578` |  |
| - | `void*` | `p9580` |  |
| - | `void*` | `p9588` |  |
| - | `void*` | `p9590` |  |
| - | `void*` | `p9598` |  |
| - | `void*` | `p95a0` |  |
| - | `void*` | `p95a8` |  |
| - | `void*` | `p95b0` |  |
| - | `void*` | `p95b8` |  |
| - | `void*` | `p95c0` |  |
| - | `void*` | `p95c8` |  |
| - | `void*` | `p95d0` |  |
| - | `void*` | `p95d8` |  |
| - | `void*` | `p95e0` |  |
| - | `void*` | `p95e8` |  |
| - | `void*` | `p95f0` |  |
| - | `void*` | `p95f8` |  |
| - | `void*` | `p9600` |  |
| - | `void*` | `p9608` |  |
| - | `void*` | `p9610` |  |
| - | `void*` | `p9618` |  |
| - | `void*` | `p9620` |  |
| - | `void*` | `p9628` |  |
| - | `void*` | `p9630` |  |
| - | `void*` | `p9638` |  |
| - | `void*` | `p9640` |  |
| - | `void*` | `p9648` |  |
| - | `void*` | `p9650` |  |
| - | `void*` | `p9658` |  |
| - | `void*` | `p9660` |  |
| - | `void*` | `p9668` |  |
| - | `void*` | `p9670` |  |
| - | `void*` | `p9678` |  |
| - | `void*` | `p9680` |  |
| - | `void*` | `p9688` |  |
| - | `void*` | `p9690` |  |
| - | `void*` | `p9698` |  |
| - | `void*` | `p96a0` |  |
| - | `void*` | `p96a8` |  |
| - | `void*` | `p96b0` |  |
| - | `void*` | `p96b8` |  |
| - | `void*` | `p96c0` |  |
| - | `void*` | `p96c8` |  |
| - | `void*` | `p96d0` |  |
| - | `void*` | `p96d8` |  |
| - | `void*` | `p96e0` |  |
| - | `void*` | `p96e8` |  |
| - | `void*` | `p96f0` |  |
| - | `void*` | `p96f8` |  |
| - | `void*` | `p9700` |  |
| - | `void*` | `p9708` |  |
| - | `void*` | `p9710` |  |
| - | `void*` | `p9718` |  |
| - | `void*` | `p9720` |  |
| - | `void*` | `p9728` |  |
| - | `void*` | `p9730` |  |
| - | `void*` | `p9738` |  |
| - | `void*` | `p9740` |  |
| - | `void*` | `p9748` |  |
| - | `void*` | `p9750` |  |
| - | `void*` | `p9758` |  |
| - | `void*` | `p9760` |  |
| - | `void*` | `p9768` |  |
| - | `void*` | `p9770` |  |
| - | `void*` | `p9778` |  |
| - | `void*` | `p9780` |  |
| - | `void*` | `p9788` |  |
| - | `void*` | `p9790` |  |
| - | `void*` | `p9798` |  |
| - | `void*` | `p97a0` |  |
| - | `void*` | `p97a8` |  |
| - | `void*` | `p97b0` |  |
| - | `void*` | `p97b8` |  |
| - | `void*` | `p97c0` |  |
| - | `void*` | `p97c8` |  |
| - | `void*` | `p97d0` |  |
| - | `void*` | `p97d8` |  |
| - | `void*` | `p97e0` |  |
| - | `void*` | `p97e8` |  |
| - | `void*` | `p97f0` |  |
| - | `void*` | `p97f8` |  |
| - | `void*` | `p9800` |  |
| - | `void*` | `p9808` |  |
| - | `void*` | `p9810` |  |
| - | `void*` | `p9818` |  |
| - | `void*` | `p9820` |  |
| - | `void*` | `p9828` |  |
| - | `void*` | `p9830` |  |
| - | `void*` | `p9838` |  |
| - | `void*` | `p9840` |  |
| - | `void*` | `p9848` |  |
| - | `void*` | `p9850` |  |
| - | `void*` | `p9858` |  |
| - | `void*` | `p9860` |  |
| - | `void*` | `p9868` |  |
| - | `void*` | `p9870` |  |
| - | `void*` | `p9878` |  |
| - | `void*` | `p9880` |  |
| - | `void*` | `p9888` |  |
| - | `void*` | `p9890` |  |
| - | `void*` | `p9898` |  |
| - | `void*` | `p98a0` |  |
| - | `void*` | `p98a8` |  |
| - | `void*` | `p98b0` |  |
| - | `void*` | `p98b8` |  |
| - | `void*` | `p98c0` |  |
| - | `void*` | `p98c8` |  |
| - | `void*` | `p98d0` |  |
| - | `void*` | `p98d8` |  |
| - | `void*` | `p98e0` |  |
| - | `void*` | `p98e8` |  |
| - | `void*` | `p98f0` |  |
| - | `void*` | `p98f8` |  |
| - | `void*` | `p9900` |  |
| - | `void*` | `p9908` |  |
| - | `void*` | `p9910` |  |
| - | `void*` | `p9918` |  |
| - | `void*` | `p9920` |  |
| - | `void*` | `p9928` |  |
| - | `void*` | `p9930` |  |
| - | `void*` | `p9938` |  |
| - | `void*` | `p9940` |  |
| - | `void*` | `p9948` |  |
| - | `void*` | `p9950` |  |
| - | `void*` | `p9958` |  |
| - | `void*` | `p9960` |  |
| - | `void*` | `p9968` |  |
| - | `void*` | `p9970` |  |
| - | `void*` | `p9978` |  |
| - | `void*` | `p9980` |  |
| - | `void*` | `p9988` |  |
| - | `void*` | `p9990` |  |
| - | `void*` | `p9998` |  |
| - | `void*` | `p99a0` |  |
| - | `void*` | `p99a8` |  |
| - | `void*` | `p99b0` |  |
| - | `void*` | `p99b8` |  |
| - | `void*` | `p99c0` |  |
| - | `void*` | `p99c8` |  |
| - | `void*` | `p99d0` |  |
| - | `void*` | `p99d8` |  |
| - | `void*` | `p99e0` |  |
| - | `void*` | `p99e8` |  |
| - | `void*` | `p99f0` |  |
| - | `void*` | `p99f8` |  |
| - | `void*` | `p9a00` |  |
| - | `void*` | `p9a08` |  |
| - | `void*` | `p9a10` |  |
| - | `void*` | `p9a18` |  |
| - | `void*` | `p9a20` |  |
| - | `void*` | `p9a28` |  |
| - | `void*` | `p9a30` |  |
| - | `void*` | `p9a38` |  |
| - | `void*` | `p9a40` |  |
| - | `void*` | `p9a48` |  |
| - | `void*` | `p9a50` |  |
| - | `void*` | `p9a58` |  |
| - | `void*` | `p9a60` |  |
| - | `void*` | `p9a68` |  |
| - | `void*` | `p9a70` |  |
| - | `void*` | `p9a78` |  |
| - | `void*` | `p9a80` |  |
| - | `void*` | `p9a88` |  |
| - | `void*` | `p9a90` |  |
| - | `void*` | `p9a98` |  |
| - | `void*` | `p9aa0` |  |
| - | `void*` | `p9aa8` |  |
| - | `void*` | `p9ab0` |  |
| - | `void*` | `p9ab8` |  |
| - | `void*` | `p9ac0` |  |
| - | `void*` | `p9ac8` |  |
| - | `void*` | `p9ad0` |  |
| - | `void*` | `p9ad8` |  |
| - | `void*` | `p9ae0` |  |
| - | `void*` | `p9ae8` |  |
| - | `void*` | `p9af0` |  |
| - | `void*` | `p9af8` |  |
| - | `void*` | `p9b00` |  |
| - | `void*` | `p9b08` |  |
| - | `void*` | `p9b10` |  |
| - | `void*` | `p9b18` |  |
| - | `void*` | `p9b20` |  |
| - | `void*` | `p9b28` |  |
| - | `void*` | `p9b30` |  |
| - | `void*` | `p9b38` |  |
| - | `void*` | `p9b40` |  |
| - | `void*` | `p9b48` |  |
| - | `void*` | `p9b50` |  |
| - | `void*` | `p9b58` |  |
| - | `void*` | `p9b60` |  |
| - | `void*` | `p9b68` |  |
| - | `void*` | `p9b70` |  |
| - | `void*` | `p9b78` |  |
| - | `void*` | `p9b80` |  |
| - | `void*` | `p9b88` |  |
| - | `void*` | `p9b90` |  |
| - | `void*` | `p9b98` |  |
| - | `void*` | `p9ba0` |  |
| - | `void*` | `p9ba8` |  |
| - | `void*` | `p9bb0` |  |
| - | `void*` | `p9bb8` |  |
| - | `void*` | `p9bc0` |  |
| - | `void*` | `p9bc8` |  |
| - | `void*` | `p9bd0` |  |
| - | `void*` | `p9bd8` |  |
| - | `void*` | `p9be0` |  |
| - | `void*` | `p9be8` |  |
| - | `void*` | `p9bf0` |  |
| - | `void*` | `p9bf8` |  |
| - | `void*` | `p9c00` |  |
| - | `void*` | `p9c08` |  |
| - | `void*` | `p9c10` |  |
| - | `void*` | `p9c18` |  |
| - | `void*` | `p9c20` |  |
| - | `void*` | `p9c28` |  |
| - | `void*` | `p9c30` |  |
| - | `void*` | `p9c38` |  |
| - | `void*` | `p9c40` |  |
| - | `void*` | `p9c48` |  |
| - | `void*` | `p9c50` |  |
| - | `void*` | `p9c58` |  |
| - | `void*` | `p9c60` |  |
| - | `void*` | `p9c68` |  |
| - | `void*` | `p9c70` |  |
| - | `void*` | `p9c78` |  |
| - | `void*` | `p9c80` |  |
| - | `void*` | `p9c88` |  |
| - | `void*` | `p9c90` |  |
| - | `void*` | `p9c98` |  |
| - | `void*` | `p9ca0` |  |
| - | `void*` | `p9ca8` |  |
| - | `void*` | `p9cb0` |  |
| - | `void*` | `p9cb8` |  |
| - | `void*` | `p9cc0` |  |
| - | `void*` | `p9cc8` |  |
| - | `void*` | `p9cd0` |  |
| - | `void*` | `p9cd8` |  |
| - | `void*` | `p9ce0` |  |
| - | `void*` | `p9ce8` |  |
| - | `void*` | `p9cf0` |  |
| - | `void*` | `p9cf8` |  |
| - | `void*` | `p9d00` |  |
| - | `void*` | `p9d08` |  |
| - | `void*` | `p9d10` |  |
| - | `void*` | `p9d18` |  |
| - | `void*` | `p9d20` |  |
| - | `void*` | `p9d28` |  |
| - | `void*` | `p9d30` |  |
| - | `void*` | `p9d38` |  |
| - | `void*` | `p9d40` |  |
| - | `void*` | `p9d48` |  |
| - | `void*` | `p9d50` |  |
| - | `void*` | `p9d58` |  |
| - | `void*` | `p9d60` |  |
| - | `void*` | `p9d68` |  |
| - | `void*` | `p9d70` |  |
| - | `void*` | `p9d78` |  |
| - | `void*` | `p9d80` |  |
| - | `void*` | `p9d88` |  |
| - | `void*` | `p9d90` |  |
| - | `void*` | `p9d98` |  |
| - | `void*` | `p9da0` |  |
| - | `void*` | `p9da8` |  |
| - | `void*` | `p9db0` |  |
| - | `void*` | `p9db8` |  |
| - | `void*` | `p9dc0` |  |
| - | `void*` | `p9dc8` |  |
| - | `void*` | `p9dd0` |  |
| - | `void*` | `p9dd8` |  |
| - | `void*` | `p9de0` |  |
| - | `void*` | `p9de8` |  |
| - | `void*` | `p9df0` |  |
| - | `void*` | `p9df8` |  |
| - | `void*` | `p9e00` |  |
| - | `void*` | `p9e08` |  |
| - | `void*` | `p9e10` |  |
| - | `void*` | `p9e18` |  |
| - | `void*` | `p9e20` |  |
| - | `void*` | `p9e28` |  |
| - | `void*` | `p9e30` |  |
| - | `void*` | `p9e38` |  |
| - | `void*` | `p9e40` |  |
| - | `void*` | `p9e48` |  |
| - | `void*` | `p9e50` |  |
| - | `void*` | `p9e58` |  |
| - | `void*` | `p9e60` |  |
| - | `void*` | `p9e68` |  |
| - | `void*` | `p9e70` |  |
| - | `void*` | `p9e78` |  |
| - | `void*` | `p9e80` |  |
| - | `void*` | `p9e88` |  |
| - | `void*` | `p9e90` |  |
| - | `void*` | `p9e98` |  |
| - | `void*` | `p9ea0` |  |
| - | `void*` | `p9ea8` |  |
| - | `void*` | `p9eb0` |  |
| - | `void*` | `p9eb8` |  |
| +0x9ec0 | `Common::Constants::Value<int>` | `minLength` |  |
| +0x9f18 | `Common::Constants::Value<int>` | `maxLength` |  |

## Unk_BpUploadManager

**class** · size unknown · bases `CUgcManager` (source) · vftable unknown · source `src/ms2/client/ms2/uiitemblueprintcreatedialog.cpp:117` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_BpViewerBase

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiitemblueprintcreatedialog.cpp:48` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p0` |  |
| - | `void*` | `p8` |  |
| - | `void*` | `p10` |  |
| - | `void*` | `p18` |  |
| - | `void*` | `p20` |  |
| - | `void*` | `p28` |  |
| - | `__int64` | `m_30` |  |
| - | `__int64` | `m_38` |  |
| - | `int` | `m_40` |  |
| +0x48 | `CStringW` | `m_name` |  |
| - | `void*` | `p50` |  |
| - | `void*` | `p58` |  |
| - | `void*` | `p60` |  |
| - | `void*` | `p68` |  |
| - | `void*` | `p70` |  |
| - | `void*` | `p78` |  |
| - | `void*` | `p80` |  |
| - | `void*` | `p88` |  |
| - | `void*` | `p90` |  |
| - | `void*` | `p98` |  |
| - | `void*` | `pa0` |  |
| - | `void*` | `pa8` |  |
| - | `void*` | `pb0` |  |
| - | `void*` | `pb8` |  |
| - | `void*` | `pc0` |  |
| - | `void*` | `pc8` |  |
| - | `void*` | `pd0` |  |
| - | `void*` | `pd8` |  |
| - | `void*` | `pe0` |  |
| - | `void*` | `pe8` |  |

## Unk_BrAction

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/bonerotateinterpolator.h:22` · status partial

flags: placeholder-name, assumed-names, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | - | `virtual bool vfunc_1(int nOwnerId, int`<br>`nTargetId, int nParam)` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual bool vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6(double dTime)` |

## Unk_BreakSelected

**class** · size unknown · bases `CPetManager` (source) · vftable unknown · source `src/ms2/client/ms2/tabcontentspetcollect.cpp:103` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/commonfiles/itembreakmanager.cpp:110`

## Unk_BridgeEvent

**struct** · size 0x30 (pin) · vftable unknown · source `src/ms2/client/ms2/animationcallbackmanager.h:77` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `NiActorManager*` | `m_pManager` |  |
| +0x08 | `NiActorManager::`<br>`SequenceID` | `m_eSequenceID` |  |
| +0x10 | `NiFixedString` | `m_kTextKey` |  |
| +0x18 | `const NiTextKeyMatch*` | `m_pMatch` |  |
| +0x20 | `NiControllerSequence*` | `m_pSequence` |  |
| +0x28 | `float` | `m_fEventTime` |  |
| +0x2c | `int` | `m_eKind` | NiActorManager::EventType |

## Unk_BrmAS

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uibossrewardpreviewdialog.cpp:37` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_BrushHandle

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/editbrush.cpp:38` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_p` |  |

## Unk_BrushKeyTraits

**struct** · size unknown · bases `ATL::CElementTraits<int>` (source) · vftable unknown · source `src/ms2/client/ms2/decoeditservice.h:121` · status partial

flags: placeholder-name, size-unknown

## Unk_BrushParent

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/editbrush.cpp:39` · status partial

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
| 37 | own | `s37` | - | `virtual Unk_BrushHandle* s37(`<br>`Unk_BrushHandle* pOut, NiMeshHWInstance*`<br>`pInstance)` |
| 38 | own | `s38` | - | `virtual void s38()` |
| 39 | own | `s39` | - | `virtual void s39()` |
| 40 | own | `s40` | - | `virtual void s40()` |
| 41 | own | `s41` | - | `virtual void s41()` |
| 42 | own | `s42` | - | `virtual void s42()` |
| 43 | own | `s43` | - | `virtual void s43()` |
| 44 | own | `s44` | - | `virtual void s44()` |
| 45 | own | `s45` | - | `virtual void s45()` |
| 46 | own | `s46` | - | `virtual void s46()` |
| 47 | own | `s47` | - | `virtual void s47()` |
| 48 | own | `s48` | - | `virtual void s48()` |
| 49 | own | `s49` | - | `virtual void s49()` |
| 50 | own | `s50` | - | `virtual void s50()` |
| 51 | own | `s51` | - | `virtual void s51()` |
| 52 | own | `s52` | - | `virtual void s52()` |
| 53 | own | `s53` | - | `virtual void s53()` |
| 54 | own | `s54` | - | `virtual void s54()` |
| 55 | own | `s55` | - | `virtual void s55()` |
| 56 | own | `s56` | - | `virtual void s56()` |
| 57 | own | `s57` | - | `virtual void s57()` |
| 58 | own | `s58` | - | `virtual void s58()` |
| 59 | own | `s59` | - | `virtual void s59()` |
| 60 | own | `s60` | - | `virtual void s60()` |
| 61 | own | `s61` | - | `virtual void s61()` |
| 62 | own | `s62` | - | `virtual void s62()` |
| 63 | own | `s63` | - | `virtual void s63()` |
| 64 | own | `s64` | - | `virtual void s64()` |
| 65 | own | `s65` | - | `virtual void s65()` |
| 66 | own | `s66` | - | `virtual void s66()` |
| 67 | own | `s67` | - | `virtual void s67()` |
| 68 | own | `s68` | - | `virtual void s68()` |
| 69 | own | `s69` | - | `virtual void s69()` |
| 70 | own | `s70` | - | `virtual void s70()` |
| 71 | own | `s71` | - | `virtual void s71()` |
| 72 | own | `s72` | - | `virtual void s72()` |
| 73 | own | `s73` | - | `virtual void s73()` |
| 74 | own | `s74` | - | `virtual void s74()` |
| 75 | own | `s75` | - | `virtual void s75()` |
| 76 | own | `s76` | - | `virtual void s76()` |
| 77 | own | `s77` | - | `virtual void s77()` |
| 78 | own | `s78` | - | `virtual void s78()` |
| 79 | own | `s79` | - | `virtual void s79()` |
| 80 | own | `s80` | - | `virtual void s80()` |
| 81 | own | `s81` | - | `virtual void s81()` |
| 82 | own | `s82` | - | `virtual void s82()` |
| 83 | own | `s83` | - | `virtual void s83()` |
| 84 | own | `s84` | - | `virtual void s84()` |
| 85 | own | `s85` | - | `virtual void s85()` |
| 86 | own | `s86` | - | `virtual void s86()` |
| 87 | own | `s87` | - | `virtual void s87()` |
| 88 | own | `s88` | - | `virtual void s88()` |
| 89 | own | `s89` | - | `virtual void s89()` |
| 90 | own | `s90` | - | `virtual void s90()` |
| 91 | own | `s91` | - | `virtual void s91()` |
| 92 | own | `s92` | - | `virtual void s92()` |
| 93 | own | `s93` | - | `virtual void s93()` |
| 94 | own | `s94` | - | `virtual void s94()` |
| 95 | own | `s95` | - | `virtual void s95()` |
| 96 | own | `s96` | - | `virtual void s96()` |
| 97 | own | `s97` | - | `virtual void s97()` |
| 98 | own | `s98` | - | `virtual void s98()` |
| 99 | own | `s99` | - | `virtual void s99()` |
| 100 | own | `s100` | - | `virtual void s100()` |
| 101 | own | `s101` | - | `virtual void s101()` |
| 102 | own | `s102` | - | `virtual void s102()` |
| 103 | own | `s103` | - | `virtual void s103()` |
| 104 | own | `s104` | - | `virtual void s104()` |
| 105 | own | `s105` | - | `virtual void s105()` |
| 106 | own | `s106` | - | `virtual void s106()` |
| 107 | own | `s107` | - | `virtual void s107()` |
| 108 | own | `s108` | - | `virtual void s108()` |
| 109 | own | `s109` | - | `virtual void s109()` |
| 110 | own | `s110` | - | `virtual void s110()` |
| 111 | own | `s111` | - | `virtual void s111()` |
| 112 | own | `s112` | - | `virtual void s112()` |
| 113 | own | `s113` | - | `virtual void s113()` |
| 114 | own | `s114` | - | `virtual void s114()` |
| 115 | own | `s115` | - | `virtual void s115()` |
| 116 | own | `s116` | - | `virtual void s116()` |
| 117 | own | `s117` | - | `virtual void s117()` |
| 118 | own | `s118` | - | `virtual void s118()` |
| 119 | own | `s119` | - | `virtual void s119()` |
| 120 | own | `s120` | - | `virtual void s120()` |
| 121 | own | `s121` | - | `virtual void s121()` |
| 122 | own | `s122` | - | `virtual void s122()` |
| 123 | own | `s123` | - | `virtual void s123()` |
| 124 | own | `s124` | - | `virtual void s124()` |
| 125 | own | `s125` | - | `virtual void s125()` |
| 126 | own | `s126` | - | `virtual void s126()` |
| 127 | own | `s127` | - | `virtual void s127()` |
| 128 | own | `s128` | - | `virtual void s128()` |
| 129 | own | `s129` | - | `virtual void s129()` |
| 130 | own | `s130` | - | `virtual void s130()` |
| 131 | own | `s131` | - | `virtual void s131()` |
| 132 | own | `s132` | - | `virtual void s132()` |
| 133 | own | `s133` | - | `virtual void s133()` |
| 134 | own | `s134` | - | `virtual void s134()` |
| 135 | own | `s135` | - | `virtual void s135()` |
| 136 | own | `s136` | - | `virtual void s136()` |
| 137 | own | `s137` | - | `virtual void s137()` |
| 138 | own | `s138` | - | `virtual void s138()` |
| 139 | own | `s139` | - | `virtual void s139()` |
| 140 | own | `s140` | - | `virtual void s140()` |
| 141 | own | `s141` | - | `virtual void s141()` |
| 142 | own | `s142` | - | `virtual void s142()` |
| 143 | own | `s143` | - | `virtual void s143()` |
| 144 | own | `s144` | - | `virtual void s144()` |
| 145 | own | `s145` | - | `virtual void s145()` |
| 146 | own | `s146` | - | `virtual void s146()` |
| 147 | own | `s147` | - | `virtual void s147()` |
| 148 | own | `s148` | - | `virtual void s148()` |
| 149 | own | `s149` | - | `virtual void s149()` |

## Unk_BSCamera

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/uibeautyshopstyledialog.h:79` · status partial

flags: placeholder-name, size-unknown, no-fields

## Unk_BSCheckBox

**class** · size unknown · bases `ASDisplayObject` (source) · vftable unknown · source `src/ms2/client/ms2/uibeautyshopdialog.cpp:2295` · status partial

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
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24(bool b)` |

## Unk_BSColorList

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/uibeautyshopdialog.cpp:204` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/uibeautyshopstyledialog.cpp:164`

## Unk_BSColorRow

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/uibeautyshopdialog.cpp:194` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_18[0x24 - 0x18]` |  |
| +0x24 | `int` | `m_achieve` | achieve required to use the colour |
| +0x28 | `int` | `m_grade` | grade of that achieve |
| +0x2c | `int` | `m_nameId` | name string (0x48 table; 0x49:<br>description) |

*Other unit-local views:* `src/ms2/client/ms2/uibeautyshopstyledialog.cpp:154`

## Unk_BSConstants

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uibeautyshopdialog.cpp:351` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0[0x64b8]` |  |
| +0x64b8 | `Unk_BSConstI64` | `m_extendPrice` | merets per slot<br>extension |
| - | `char` | `m_pad_6510[0x6518 -`<br>`0x6510]` |  |
| +0x6518 | `Unk_BSConstInt` | `m_extendCount` | slots per extension |
| +0x6570 | `Unk_BSConstInt` | `m_baseSlots` | free slots |
| +0x65c8 | `Unk_BSConstUInt` | `m_maxExtend` | extra slots that can<br>be bought |
| - | `char` | `m_pad_6620[0xccb0 -`<br>`0x6620]` |  |
| +0xccb0 | `Unk_StringOptionEntry` | `m_hairGuide` | the hair guide movie |
| - | `char` | `m_pad_cd08[0xcd10 -`<br>`0xcd08]` |  |
| +0xcd10 | `Unk_StringOptionEntry` | `m_makeUpGuide` | the makeup guide movie |

*Other unit-local views:* `src/ms2/client/ms2/uibeautyshopstyledialog.cpp:281`

## Unk_BSConstI64

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uibeautyshopdialog.cpp:342` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x58]` |  |

*Other unit-local views:* `src/ms2/client/ms2/uibeautyshopstyledialog.cpp:277`

## Unk_BSConstInt

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uibeautyshopdialog.cpp:343` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x58]` |  |

*Other unit-local views:* `src/ms2/client/ms2/uibeautyshopstyledialog.cpp:278`

## Unk_BSConstUInt

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uibeautyshopdialog.cpp:344` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x58]` |  |

*Other unit-local views:* `src/ms2/client/ms2/uibeautyshopstyledialog.cpp:280`

## Unk_BSDevField

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uibeautyshopdevdialog.cpp:86` · status partial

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

## Unk_BSEffectPaths

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uibeautyshopdialog.cpp:379` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0[0x2e0]` |  |
| - | `CString` | `m_hairApply` |  |

*Other unit-local views:* `src/ms2/client/ms2/uibeautyshopstyledialog.cpp:294`

## Unk_BSEffectRequest

**struct** · size 0x78 (pin) · vftable unknown · source `src/ms2/client/ms2/uibeautyshopdialog.cpp:371` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CString` | `m_strName` | effect xml |
| +0x08 | `int` | `m_n08` |  |
| - | `char` | `m_pad_0c[0x78 - 0x0c]` |  |

## Unk_BSEquipSet

**class** · size unknown · bases `CEquipment` (source) · vftable unknown · source `src/ms2/client/ms2/uibeautyshopdialog.cpp:293` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_BSFee

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/uibeautyshopstyledialog.h:86` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CString` | `m_18` | currency name |
| - | `int` | `m_20` |  |
| - | `int` | `m_24` |  |
| - | `__int64` | `m_28` |  |
| - | `int` | `m_30` |  |

## Unk_BSField

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uibeautyshopdialog.cpp:306` · status partial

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

*Other unit-local views:* `src/ms2/client/ms2/uibeautyshopstyledialog.cpp:231`

## Unk_BSItemData

**class** · size unknown · bases `CItemData` (source) · vftable unknown · source `src/ms2/client/ms2/uibeautyshopdialog.cpp:242` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/uibeautyshopstyledialog.cpp:192`

## Unk_BSPlatform

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uibeautyshopdialog.cpp:329` · status partial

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

*Other unit-local views:* `src/ms2/client/ms2/uibeautyshopstyledialog.cpp:264`

## Unk_BSPlayer

**class** · size unknown · bases `PCBase` (source) · vftable unknown · source `src/ms2/client/ms2/uibeautyshopdialog.cpp:287` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/uibeautyshopstyledialog.cpp:214`

## Unk_BSPlayerCap

**class** · size unknown · bases `PCGemEquip` (source) · vftable unknown · source `src/ms2/client/ms2/uibeautyshopdialog.cpp:292` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/uibeautyshopstyledialog.cpp:218`

## Unk_BSPriceRow

**class** · size 0x68 (pin) · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/uibeautyshopdialog.cpp:221` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_id` | item id |
| - | `char` | `m_pad_1c[0x20 - 0x1c]` |  |
| +0x20 | `int` | `m_saleTag` | the sale tag |
| +0x24 | `unsigned short` | `m_level` | required level |
| +0x28 | `int` | `m_achieve` | achieve required |
| +0x2c | `int` | `m_grade` | grade of that achieve |
| +0x30 | `Unk_BSFee` | `m_fee` | the fee |

*Other unit-local views:* `src/ms2/client/ms2/uibeautyshopstyledialog.cpp:179`

## Unk_BSRootScript

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uibeautyshopdialog.cpp:172` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/uibeautyshopstyledialog.cpp:132`

## Unk_BSStyleEntity

**class** · size unknown · bases `ASGameEntity` (source) · vftable unknown · source `src/ms2/client/ms2/uibeautyshopdialog.cpp:167` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/uibeautyshopstyledialog.cpp:127`

## Unk_BuddyGuard

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/buddymanager.h:62` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p` |  |

## Unk_BuddyHandle

**class** · size 0x8 (pin) · vftable unknown · source `src/ms2/client/ms2/physxhelper.cpp:43` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_p` |  |

*Other unit-local views:* `src/ms2/client/ms2/beameffect.cpp:246`, `src/ms2/client/ms2/effectskipmgr.cpp:41`, `src/ms2/client/ms2/functioncubeobject.cpp:394`, `src/ms2/client/ms2/gameobjectcontrollerhitreport.cpp:12`, `src/ms2/client/ms2/gfxmoviebackground_statics.h:6`, `src/ms2/client/ms2/gfxmoviedamage_statics.h:6`, `src/ms2/client/ms2/lapenshardslotbag.cpp:56`, `src/ms2/client/ms2/lighteffectparam.cpp:140`, `src/ms2/client/ms2/lightningeffectparam.cpp:100`, `src/ms2/client/ms2/lightunaffectednode.cpp:16`, `src/ms2/client/ms2/ms2animationservice.cpp:103`, `src/ms2/client/ms2/ms2clientplatformtencent.cpp:32`

## Unk_BuddyHandleBase

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/ms2flatmodelmanager.cpp:20` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `handle` |  |

*Other unit-local views:* `src/ms2/commonfiles/buddy.cpp:47`, `src/ms2/unnamed/unit_141803210.cpp:155`

## Unk_BuddyInput

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/buddymanager.cpp:73` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_BuddyStream` | `stream` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual unsigned vfunc_0()` |

*Other unit-local views:* `src/ms2/client/ms2/uibuddyeventlistener.cpp:128`, `src/ms2/client/ms2/uidungeonclosingphotodialog.cpp:189`, `src/ms2/commonfiles/buddy.cpp:26`

## Unk_BuddyNotifications

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/buddymanager.cpp:74` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1(__int64)` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2(__int64)` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3(__int64)` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4(__int64,int)` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5(__int64)` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6(__int64)` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7(__int64)` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8(__int64)` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9(__int64)` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10(__int64,int)` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11(__int64)` |

## Unk_BuddyOptions

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/buddymanager.cpp:22` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `pad_0` |  |
| - | `void*` | `pad_8` |  |
| - | `void*` | `pad_10` |  |
| - | `void*` | `pad_18` |  |
| - | `void*` | `pad_20` |  |
| - | `void*` | `pad_28` |  |
| - | `void*` | `pad_30` |  |
| - | `void*` | `pad_38` |  |
| - | `void*` | `pad_40` |  |
| - | `void*` | `pad_48` |  |
| - | `void*` | `pad_50` |  |
| - | `void*` | `pad_58` |  |
| - | `void*` | `pad_60` |  |
| - | `void*` | `pad_68` |  |
| - | `void*` | `pad_70` |  |
| - | `void*` | `pad_78` |  |
| - | `void*` | `pad_80` |  |
| - | `void*` | `pad_88` |  |
| - | `void*` | `pad_90` |  |
| - | `void*` | `pad_98` |  |
| - | `void*` | `pad_a0` |  |
| - | `void*` | `pad_a8` |  |
| - | `void*` | `pad_b0` |  |
| - | `void*` | `pad_b8` |  |
| - | `void*` | `pad_c0` |  |
| - | `void*` | `pad_c8` |  |
| - | `void*` | `pad_d0` |  |
| - | `void*` | `pad_d8` |  |
| - | `void*` | `pad_e0` |  |
| - | `void*` | `pad_e8` |  |
| - | `void*` | `pad_f0` |  |
| - | `void*` | `pad_f8` |  |
| - | `void*` | `pad_100` |  |
| - | `void*` | `pad_108` |  |
| - | `void*` | `pad_110` |  |
| - | `void*` | `pad_118` |  |
| - | `void*` | `pad_120` |  |
| - | `void*` | `pad_128` |  |
| - | `void*` | `pad_130` |  |
| - | `void*` | `pad_138` |  |
| - | `Unk_BuddySettings` | `settings` |  |

## Unk_BuddyPtr

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/buddymanager.h:63` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `pad` |  |
| - | `T*` | `p` |  |

## Unk_BuddyRequest

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/buddymanager.h:73` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `protocol` |  |
| - | `__int64` | `id` |  |

## Unk_BuddyResponse

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/buddymanager.h:78` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `protocol` |  |
| - | `unsigned char` | `flag` |  |
| - | `int` | `result` |  |
| - | `__int64` | `unknown30` |  |

## Unk_BuddySettings

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/buddymanager.cpp:21` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `unknown` |  |
| - | `bool` | `autoReject` |  |

## Unk_BuddyStream

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/buddymanager.cpp:69` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual unsigned char vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual unsigned vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual __int64 vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual CStringW vfunc_8()` |

## Unk_BuildBtnEntity

**class** · size unknown · bases `ASGameEntity` (source) · vftable unknown · source `src/ms2/client/ms2/uibuildbtnguide.cpp:17` · status partial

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

## Unk_BuildKeyTable

**class** · size unknown · bases `CKeyTable` (source) · vftable unknown · source `src/ms2/client/ms2/uibuildbtnguide.cpp:13` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_C2Config

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubecraft_2.cpp:67` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x1e8]` |  |
| +0x1e8 | `CString` | `m_strGuideBuild` |  |
| +0x1f0 | `CString` | `m_strGuideMove` |  |
| +0x1f8 | `CString` | `m_strGuideInventory` |  |

## Unk_C2ConstB

**class** · size 0x58 (comment) · vftable unknown · source `src/ms2/client/ms2/cubecraft_2.cpp:102` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x58]` |  |

## Unk_C2Consts

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubecraft_2.cpp:104` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x39f0]` |  |
| +0x39f0 | `Common::Constants::Value<int>` | `m_effectA` |  |
| +0x3a48 | `Unk_C2ConstB` | `m_effectB` |  |
| +0x3aa0 | `Unk_C2ConstB` | `m_effectC` |  |
| +0x3af8 | `Common::Constants::Value<int>` | `m_liftUp` |  |
| +0x3b50 | `Common::Constants::Value<int>` | `m_liftDown` |  |

## Unk_C2GuideSlots

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubecraft_2.cpp:179` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2(NiPoint3 kPos)` |
| 3 | own | `vfunc_3` | - | `virtual Vector3 vfunc_3()` |

## Unk_C2Lift

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubecraft_2.cpp:188` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~Unk_C2Lift` | - | `virtual ~Unk_C2Lift()` |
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
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | - | `virtual Vector3 vfunc_20()` |

## Unk_C2NodeOwner

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubecraft_2.cpp:233` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~Unk_C2NodeOwner` | - | `virtual ~Unk_C2NodeOwner(`<br>`)` |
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
| 37 | own | `vfunc_37` | `0x1405a85c0` | `virtual efd::`<br>`SmartPointer<NiAVObject>`<br>`vfunc_37(void* pNode)` |

## Unk_C2Reason

**class** · size 0x18 (comment) · vftable unknown · source `src/ms2/client/ms2/cubecraft_2.cpp:82` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad[3]` |  |

## Unk_C2UiMgr

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubecraft_2.cpp:124` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[10]` |  |
| +0x0a | `bool` | `m_bShift` |  |

## Unk_C2World

**class** · size unknown · bases `WorldService` (source) · vftable unknown · source `src/ms2/client/ms2/cubecraft_2.cpp:42` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_C9B8B0

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/scenestatemulti.cpp:198` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_0` |  |
| - | `void*` | `m_8` |  |

## Unk_CachePtrView

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/soundproperty.cpp:202` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad` |  |
| - | `CCacheData*` | `m_p` |  |

## Unk_CaConfig

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uicharacterabilitydialog.cpp:55` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0[0x6cb8]` |  |
| +0x6cb8 | `Unk_CaIntSlot` | `m_cooldown` | the reset cooldown in hours |
| +0x6d10 | `Unk_CaIntSlot` | `m_meso` | the reset price |
| +0x6dd0 | `Unk_CaIntSlot` | `m_quest` | the quest that opens the dialog |

## Unk_CadCheck

**class** · size unknown · bases `ASMovieClip` (source) · vftable unknown · source `src/ms2/client/ms2/uicashattenddialog.cpp:212` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_CadDay

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/uicashattenddialog.cpp:167` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `std::vector<MS2Ptr<ItemEntity> >` | `m_items` |  |

## Unk_CadGiftClip

**class** · size 0x88 (comment) · bases `ASUIComponent` (source) · vftable unknown · source `src/ms2/client/ms2/uiadpushlimiteddialog.cpp:63` · status full

flags: placeholder-name, unit-local-view, no-fields

*Other unit-local views:* `src/ms2/client/ms2/uicashattenddialog.cpp:189`

## Unk_CadNode

**class** · size 0x80 (comment) · bases `ASDisplayObjectContainer` (source) · vftable unknown · source `src/ms2/client/ms2/uicashattenddialog.cpp:193` · status full

flags: placeholder-name, unit-local-view, no-fields

## Unk_CadReader

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uicashattenddialog.cpp:146` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~Unk_CadReader` | - | `virtual ~Unk_CadReader()` |
| 1 | own | `vfunc_1` | - | `virtual unsigned char vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual short vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual int vfunc_3()` |

## Unk_CadScript

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uicashattenddialog.cpp:224` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/uidungeonroomdialog.cpp:152`, `src/ms2/client/ms2/uitimergaugedialog.cpp:17`

## Unk_CaIntSlot

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uicharacterabilitydialog.cpp:54` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[8]` |  |

## Unk_CameraActor

**class** · size unknown · bases `PCBase` (source) · vftable unknown · source `src/ms2/client/ms2/camera.cpp:197` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_CameraConsts

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/camera.cpp:218` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x1a80]` |  |
| +0x1a80 | `Unk_CameraConstValue` | `m_kCameraSpeed1` |  |
| +0x1ad8 | `Unk_CameraConstValue` | `m_kCameraSpeed2` |  |
| +0x1b30 | `Unk_CameraConstValue` | `m_kCameraSpeed3` |  |

## Unk_CameraConstValue

**class** · size 0x58 (comment) · vftable unknown · source `src/ms2/client/ms2/camera.cpp:213` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x58]` |  |

## Unk_CameraEffectState

**struct** · size 0x68 (pin) · vftable unknown · source `src/ms2/client/ms2/camera.h:127` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `double` | `m_fStart` |  |
| +0x08 | `Vector3` | `m_ptOffset` |  |
| +0x18 | `double` | `m_fMaxTime` |  |
| +0x20 | `float` | `m_20` |  |
| +0x24 | `int` | `m_24` |  |
| +0x28 | `int` | `m_28` |  |
| +0x30 | `NiAVObjectPtr` | `m_spScene` |  |
| +0x38 | `NiCamera*` | `m_pCamera` |  |
| +0x40 | `NiNodePtr` | `m_spCameraNode` |  |
| +0x48 | `NiFOVInterpolatorPtr` | `m_spFOV` |  |
| +0x50 | `float` | `m_fFOV` |  |
| +0x58 | `std::list<MS2Ptr<CCameraEffect>>` | `m_effects` |  |

## Unk_CameraFlyBy

**struct** · size 0x80 (pin) · vftable unknown · source `src/ms2/client/ms2/camera.h:113` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nKind` |  |
| +0x04 | `float` | `m_fDuration` |  |
| +0x08 | `Unk_CameraSetting` | `m_from` |  |
| +0x30 | `Unk_CameraSetting` | `m_to` |  |
| +0x58 | `Unk_CameraSetting` | `m_return` |  |

## Unk_CameraHousing

**class** · size unknown · bases `CubeMapInformationService` (source) · vftable unknown · source `src/ms2/client/ms2/camera.cpp:184` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_CameraListEntry

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/cameramode.cpp:28` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0xa4]` |  |
| - | `float` | `m_a4` |  |

---
[Class Atlas](Class-Atlas) · [Class Atlas - client-ms2](Class-Atlas---client-ms2)

