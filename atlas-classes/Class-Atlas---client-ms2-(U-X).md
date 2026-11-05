# Client gameplay (src/ms2/client/ms2) (U - X)

[Class Atlas](Class-Atlas) · [Class Atlas - client-ms2](Class-Atlas---client-ms2) · 137 classes.

The vftable tables are the exe RTTI slot tables, one per subobject offset. `In source` is yes when the target VA is an explicit source slot address or the symbol names a virtual declared by the source class. Source virtual declarations are kept on their own table; inherited slots are not repeated.

## Unk_WsH_Ref

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2867` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `Unk_Slot0` | - | `virtual void Unk_Slot0()` |
| 1 | own | `IncRefCount` | - | `virtual void IncRefCount()` |
| 2 | own | `DecRefCount` | - | `virtual void DecRefCount()` |

## Unk_WsH_StateListener

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2875` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `Unk_Slot0` | - | `virtual void Unk_Slot0()` |
| 1 | own | `Unk_Slot1` | - | `virtual void Unk_Slot1()` |
| 2 | own | `Unk_Slot2` | - | `virtual void Unk_Slot2()` |
| 3 | own | `OnWorldStateChange` | - | `virtual void`<br>`OnWorldStateChange(int arg)` |

## Unk_WsI_AttachObj

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:3003` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `GetDefinition` | - | `virtual unsigned* GetDefinition(`<br>`)` |

## Unk_WsI_Bound

**class** · size 0x38 (comment) · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2978` · status partial

flags: placeholder-name, unit-local-view, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `InitFromEntity` | - | `virtual int InitFromEntity(`<br>`egf::Entity* pEntity)` |

## Unk_WsI_CameraSetup

**struct** · size 0x70 (pin) · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2947` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float` | `m_00` | prop 0x88b558f6 |
| - | `float` | `m_04` | prop 0xd2c672d5 |
| - | `float` | `m_08` | prop 0x04b35f1d |
| +0x0c | `Vector3` | `m_pos` | prop 0xfd95ca52 |
| +0x18 | `Vector3` | `m_look` | prop 0x68c7c29d |
| - | `int` | `m_24` |  |
| - | `int` | `m_28` | prop 0xce9df0b0 |
| - | `int` | `m_2c` | prop 0x85247390 |
| - | `float` | `m_30` | prop 0x70e9c3f7 |
| - | `unsigned` | `m_34` | prop 0x5a75483a |
| - | `float` | `m_38` | prop 0xe52cd1c1 |
| - | `float` | `m_3c` | prop 0xfb3975ef |
| - | `Vector3` | `m_40` | prop 0xa7387736 |
| +0x4c | `Vector3` | `m_4c` | prop 0xeb55d7a2 |
| +0x58 | `bool` | `m_58` | prop 0xeed7f03c |
| - | `bool` | `m_59` | prop 0xb6a50805 |
| - | `int` | `m_5c` | prop 0xc8cafec9 |
| - | `int` | `m_60` | prop 0x544859df |
| - | `unsigned` | `m_64` | prop 0x89454de0 |
| - | `unsigned` | `m_68` | prop 0x893b4dd8 |
| +0x6c | `unsigned` | `m_6c` | prop 0xfe55f2fe |

## Unk_WsI_CameraTarget

**struct** · size 0x28 (pin) · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2933` · status full

flags: placeholder-name, unit-local-view

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `float` | `m_00` | prop 0x88b558f6 (ctor writes 0) |
| +0x04 | `float` | `m_near` | = 250.0f |
| +0x08 | `float` | `m_far` | = 18000.0f |
| +0x0c | `Vector3` | `m_pos` |  |
| +0x18 | `Vector3` | `m_look` | (pad to +0x24) |
| +0x24 | `bool` | `m_flag` | (byte at +0x24 in the exe) |

## Unk_WsI_DebugTooltip

**class** · size 0xa0 (comment) · bases `UIDebugTooltip` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2990` · status full

flags: placeholder-name, unit-local-view, no-fields

## Unk_WsI_GameObj

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2910` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `AddRef` | - | `virtual unsigned long AddRef(`<br>`)` |
| 2 | own | `Release` | - | `virtual unsigned long Release(`<br>`)` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `OnEntityAdded` | - | `virtual void OnEntityAdded()` |
| 11 | own | `OnEntityAddedPost` | - | `virtual void OnEntityAddedPost(`<br>`)` |

## Unk_WsI_IdValue

**struct** · size 0x10 (comment) · vftable unknown · source `src/ms2/client/ms2/worldservice_3.cpp:597` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `std::pair<egf::EntityID, unsigned>` | `m_pair` |  |

*Other unit-local views:* `src/ms2/client/ms2/worldservice_1.cpp:2999`

## Unk_WsI_Instancing

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:2924` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `AddRef` | - | `virtual unsigned long AddRef()` |
| 2 | own | `Release` | - | `virtual unsigned long Release()` |

## Unk_WsI_Iter

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:3001` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_node` |  |

## Unk_WsI_Visible

**struct** · size unknown · bases `Unk_WsV1d8` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:10164` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_WsK_InteractDisplayImage

**class** · size unknown · bases `Unk_WsB_Prop` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:10659` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_WsK_LockGuard

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:10669` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_lock` |  |

## Unk_WsK_Rank

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice.h:221` · status partial

flags: placeholder-name, size-unknown, no-fields

## Unk_WsK_Utf8

**struct** · size unknown · bases `efd::utf8string` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:10655` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_WsKindMsg

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:920` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_vtbl` |  |
| - | `Unk_WsKindStream` | `m_stream` |  |

## Unk_WsKindStream

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:914` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `ReadKind` | - | `virtual unsigned char ReadKind()` |

## Unk_WsLogPayload

**class** · size 0x10 (comment) · vftable unknown · source `src/ms2/client/ms2/worldservice_4.cpp:285` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_00` |  |
| - | `void*` | `m_p` |  |

## Unk_WsMapV10

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_tail.h:39` · status partial

flags: placeholder-name, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/worldservice_1.cpp:131`

## Unk_WsMapV11

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_tail.h:40` · status partial

flags: placeholder-name, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/worldservice_1.cpp:132`

## Unk_WsMapV2

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_tail.h:33` · status partial

flags: placeholder-name, size-unknown, no-fields

## Unk_WsMapV3

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_tail.h:34` · status partial

flags: placeholder-name, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/worldservice_1.cpp:127`

## Unk_WsMapV4

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_tail.h:35` · status partial

flags: placeholder-name, size-unknown, no-fields

## Unk_WsMapV6

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_tail.h:36` · status partial

flags: placeholder-name, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/worldservice_1.cpp:128`

## Unk_WsMapV7

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_tail.h:37` · status partial

flags: placeholder-name, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/worldservice_1.cpp:129`

## Unk_WsMapV8

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_tail.h:42` · status partial

flags: placeholder-name, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `DeleteThis` | - | `virtual void DeleteThis()` |
| 1 | own | `IncRefCount` | - | `virtual void IncRefCount()` |
| 2 | own | `DecRefCount` | - | `virtual void DecRefCount()` |

*Other unit-local views:* `src/ms2/client/ms2/worldservice_1.cpp:133`

## Unk_WsMapV9

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_tail.h:38` · status partial

flags: placeholder-name, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/worldservice_1.cpp:130`

## Unk_WsMarker

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_tail.h:31` · status partial

flags: placeholder-name, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/worldservice_1.cpp:152`

## Unk_WsME_FunctorPtr

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:3024` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p` |  |

## Unk_WsMover

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_tail.h:94` · status partial

flags: placeholder-name, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `DeleteThis` | - | `virtual void DeleteThis()` |
| 1 | own | `IncRefCount` | - | `virtual void IncRefCount()` |
| 2 | own | `DecRefCount` | - | `virtual void DecRefCount()` |

## Unk_WsNiPtr

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice.h:94` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `T*` | `m_p` |  |

## Unk_WsObjectEntry

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_tail.h:53` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `efd::SmartPointer<GameObject>` | `m_obj` |  |
| - | `egf::EntityID` | `m_id` |  |

*Other unit-local views:* `src/ms2/client/ms2/worldservice_1.cpp:158`

## Unk_WsObjEntry

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_4.cpp:236` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `efd::SmartPointer<GameObject>` | `m_obj` |  |
| +0x08 | `egf::EntityID` | `m_id` |  |

*Other unit-local views:* `src/ms2/client/ms2/worldservice_1.cpp:181`

## Unk_WsOptional

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice.h:111` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `bool` | `m_init` |  |
| - | `T` | `m_value` |  |

## Unk_WsP16

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice.h:130` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p0` |  |
| - | `void*` | `p1` |  |

## Unk_WsP8

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice.h:129` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p` |  |

## Unk_WsPod16

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice.h:132` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `raw[16]` |  |

## Unk_WsPod24

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice.h:133` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `raw[24]` |  |

## Unk_WsPod32

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice.h:134` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `raw[32]` |  |

## Unk_WsPod8

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice.h:131` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `raw[8]` |  |

## Unk_WsProp058

**class** · size 0x18 (comment) · bases `NiRefObject` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_tail.h:120` · status full

flags: placeholder-name, no-fields

*Other unit-local views:* `src/ms2/client/ms2/worldservice_1.cpp:3698`

## Unk_WsPropRef

**class** · size 0x8 (comment) · vftable unknown · source `src/ms2/client/ms2/worldservice_real.h:34` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_p` |  |

*Other unit-local views:* `src/ms2/client/ms2/worldservice_4.cpp:227`

## Unk_WsProxies

**class** · size 0x38 (comment) · vftable unknown · source `src/ms2/client/ms2/worldservice.h:139` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `ATL::CRBMap<egf::EntityID, efd::`<br>`SmartPointer<CProxyObject> >` | `m_proxies` |  |
| +0x30 | `int` | `m_nEnabled` |  |

## Unk_WsProxyMgr

**class** · size 0x38 (comment) · vftable unknown · source `src/ms2/client/ms2/worldservice_tail.h:106` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `ATL::CRBMap<egf::EntityID, efd::`<br>`SmartPointer<CProxyObject> >` | `m_proxies` |  |
| +0x30 | `int` | `m_nEnabled` |  |

## Unk_WsPtred

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice.h:231` · status partial

flags: placeholder-name, size-unknown, no-fields

## Unk_WsPtred298

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice.h:236` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_pad18[0x5c - 0x18]` |  |
| - | `int` | `m_5c` | 0: the map needs the<br>housing service's check<br>before a guild-house move<br>(CGuildManager::FUN_1413ba4b0 |
| - | `unsigned char` | `m_pad60[0x1c8 - 0x60]` |  |
| - | `int` | `m_1c8` | passed to a manager setter<br>by FUN_141bcda90 |
| - | `unsigned char` | `m_pad1cc[0x1e4 - 0x1cc]` |  |
| - | `int` | `m_1e4` | ditto |
| - | `unsigned char` | `m_pad1e8[0x1f0 - 0x1e8]` |  |
| - | `char` | `m_1f0` |  |
| - | `unsigned char` | `m_pad1f1[3]` |  |
| - | `float` | `m_1f4` | base value of a<br>speed/range scale<br>(FUN_141bcfc50) |
| - | `unsigned char` | `m_pad1f8[0x23c - 0x1f8]` |  |
| - | `float` | `m_23c` | camera distance (exe<br>0x141bbbdde movss xmm1) |
| - | `unsigned char` | `m_pad240[0x24c - 0x240]` |  |
| - | `char` | `m_24c` | flag tested at the end of<br>FUN_141bcda90 |
| - | `unsigned char` | `m_pad24d[0x254 - 0x24d]` |  |
| - | `int` | `m_254` | passed to FUN_1416105a0 |
| - | `int` | `m_258` |  |

*Other unit-local views:* `src/ms2/client/ms2/gemslot_2.cpp:46`

## Unk_WsPtreda80

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice.h:257` · status partial

flags: placeholder-name, size-unknown, no-fields

## Unk_WsPtredaa0

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice.h:258` · status partial

flags: placeholder-name, size-unknown, no-fields

## Unk_WsPtrT_141c1f500

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_3.cpp:410` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_WsPtrT_141c1f530

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_3.cpp:411` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_WsPtrT_141c1f560

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_3.cpp:412` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_WsPtrT_141c1f590

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_3.cpp:413` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_WsPtrT_141c1f5c0

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_3.cpp:414` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_WsPtrT_141c1f5f0

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_3.cpp:415` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_WsR3f0Key

**struct** · size unknown · bases `Unk_WsP16` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice.h:215` · status partial

flags: placeholder-name, size-unknown

## Unk_WsR3f0Val

**struct** · size unknown · bases `Unk_WsP16` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice.h:210` · status partial

flags: placeholder-name, size-unknown

## Unk_WsR980

**struct** · size unknown · bases `Unk_WsP8` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice.h:196` · status partial

flags: placeholder-name, size-unknown

## Unk_WsR990

**struct** · size unknown · bases `Unk_WsP8` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice.h:202` · status partial

flags: placeholder-name, size-unknown

## Unk_WsRec1f8

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_4.cpp:219` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_WsRec708

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:178` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/worldservice_4.cpp:218`

## Unk_WsT0

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_5.cpp:77` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `raw[16]` |  |

## Unk_WsT2

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_5.cpp:78` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `raw` |  |

## Unk_WsT3

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_5.cpp:79` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `raw` |  |

## Unk_WsT4

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_5.cpp:80` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `raw` |  |

## Unk_WsT5

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_5.cpp:81` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `raw` |  |

## Unk_WsT6

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_5.cpp:82` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `raw[32]` |  |

## Unk_WsT7

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_5.cpp:83` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `raw` |  |

## Unk_WsTagEnter

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_4.cpp:271` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CString` | `m_name` |  |
| +0x08 | `unsigned __int64` | `m_tagId` |  |
| - | `unsigned` | `m_10` |  |
| - | `unsigned short` | `m_14` |  |
| - | `unsigned` | `m_18` |  |
| - | `unsigned` | `m_1c` |  |
| - | `unsigned` | `m_20` |  |
| +0x24 | `D3DXVECTOR3` | `m_pos` |  |

## Unk_WsTagLeave

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_4.cpp:261` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CString` | `m_name` |  |
| +0x08 | `unsigned __int64` | `m_tagId` |  |
| - | `unsigned` | `m_10` |  |
| - | `unsigned short` | `m_14` |  |
| - | `unsigned` | `m_18` |  |
| - | `unsigned` | `m_1c` |  |

## Unk_WsTagPtr

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:305` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `raw[0x10]` |  |

## Unk_WsTargetF7

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice_tail.h:32` · status partial

flags: placeholder-name, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/worldservice_1.cpp:151`

## Unk_WsTreeAValue

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_3.cpp:525` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p` |  |

## Unk_WsTreeBValue

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_3.cpp:526` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p` |  |

## Unk_WsV058

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice.h:151` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p` |  |

## Unk_WsV0b8

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice.h:152` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p` |  |

## Unk_WsV0e8

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice.h:153` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p` |  |

## Unk_WsV118

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice.h:154` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `GameObject*` | `p` |  |

## Unk_WsV148

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice.h:155` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p` |  |

## Unk_WsV1a8

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice.h:156` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_obj` |  |
| - | `unsigned __int64` | `m_id` |  |

## Unk_WsV1d8

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice.h:157` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `void*` | `m_sceneNode` |  |
| +0x08 | `int` | `m_state` |  |
| - | `int` | `m_pad_0c` |  |
| +0x10 | `unsigned __int64` | `m_entityId` |  |
| +0x18 | `int` | `m_group` | (key of m_1e8) |
| - | `int` | `m_pad_1c` |  |

## Unk_WsV1f8

**struct** · size 0x38 (comment) · vftable unknown · source `src/ms2/client/ms2/worldservice.h:168` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned __int64` | `m_entityId` |  |
| - | `unsigned` | `m_grid` |  |

## Unk_WsV208

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice.h:169` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p0` |  |
| - | `void*` | `p1` |  |

## Unk_WsV2e8

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice.h:170` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p` |  |

## Unk_WsV2f8

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice.h:171` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p0` |  |
| - | `void*` | `p1` |  |

## Unk_WsV350

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice.h:172` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p0` |  |
| - | `void*` | `p1` |  |

## Unk_WsV3a0

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice.h:173` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p0` |  |
| - | `void*` | `p1` |  |

## Unk_WsV420

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice.h:174` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p0` |  |
| - | `void*` | `p1` |  |

## Unk_WsV468

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice.h:175` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p0` |  |
| - | `void*` | `p1` |  |

## Unk_WsV4b0

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice.h:176` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p0` |  |
| - | `void*` | `p1` |  |

## Unk_WsV4e0

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice.h:177` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p0` |  |
| - | `void*` | `p1` |  |

## Unk_WsV510

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice.h:178` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p0` |  |
| - | `void*` | `p1` |  |

## Unk_WsV540

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice.h:179` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p0` |  |
| - | `void*` | `p1` |  |

## Unk_WsV570

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice.h:180` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p0` |  |
| - | `void*` | `p1` |  |

## Unk_WsV5a0

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice.h:181` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p` |  |

## Unk_WsV5e8

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice.h:182` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p` |  |

## Unk_WsV678

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice.h:183` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p0` |  |
| - | `void*` | `p1` |  |

## Unk_WsV6a8

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice.h:184` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p0` |  |
| - | `void*` | `p1` |  |

## Unk_WsV6d8

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice.h:185` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p` |  |

## Unk_WsV708

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice.h:186` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p0` |  |
| - | `void*` | `p1` |  |

## Unk_WsV738

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice.h:187` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p` |  |

## Unk_WsV780

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice.h:188` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p0` |  |
| - | `void*` | `p1` |  |

## Unk_WsV7c8

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice.h:189` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p` |  |

## Unk_WsV848

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice.h:190` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p0` |  |
| - | `void*` | `p1` |  |

## Unk_WsV930

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice.h:191` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p0` |  |
| - | `void*` | `p1` |  |

## Unk_WsV980

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice.h:192` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p` |  |

## Unk_WsV990

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice.h:193` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p` |  |

## Unk_WsV9a0

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice.h:220` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p0` |  |
| - | `void*` | `p1` |  |

## Unk_WsVa00

**struct** · size unknown · bases `std::pair<CStringA, CStringW>` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice.h:225` · status partial

flags: placeholder-name, size-unknown

## Unk_WsVa18

**struct** · size unknown · bases `std::pair<CStringA, MS2Ptr<Unk_WsK_Rank> >` (source) · vftable unknown · source `src/ms2/client/ms2/worldservice.h:226` · status partial

flags: placeholder-name, size-unknown

## Unk_WsVab0

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice.h:227` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_expireTick` |  |

## Unk_WsVac0

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice.h:228` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p` |  |

## Unk_WsVad0

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice.h:229` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p0` |  |
| - | `void*` | `p1` |  |

## Unk_WsVisibleObject

**struct** · size 0x20 (pin) · vftable unknown · source `src/ms2/client/ms2/worldservice_4.cpp:243` · status full

flags: placeholder-name, unit-local-view

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `NiAVObject*` | `m_object` |  |
| +0x08 | `int` | `m_state` |  |
| +0x10 | `egf::EntityID` | `m_id` |  |
| +0x18 | `int` | `m_group` |  |

## Unk_WsVtbl4a0

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_1.cpp:694` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `WS_VSLOT10` | - | `WS_VSLOT10() WS_VSLOT10(1)`<br>`WS_VSLOT10(2) WS_VSLOT10(3)`<br>`WS_VSLOT10(4) WS_VSLOT10(5)`<br>`WS_VSLOT10(6) WS_VSLOT10(7)`<br>`WS_VSLOT10(8) WS_VSLOT10(9)`<br>`WS_VSLOT10(10) WS_VSLOT10(11)`<br>`WS_VSLOT10(` |

## Unk_XmlDeclLocal

**struct** · size 0x90 (comment) · bases `Unk_XmlNodeBuf` (source) · vftable unknown · source `src/ms2/client/ms2/tableexporter.cpp:303` · status full

flags: placeholder-name, unit-local-view

## Unk_XmlElemLocal

**struct** · size unknown · bases `Unk_XmlNodeBuf` (source) · vftable unknown · source `src/ms2/client/ms2/tableexporter.cpp:304` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_XmlFiles

**class** · size unknown · bases `CFileSystem` (source) · vftable unknown · source `src/ms2/client/ms2/uiindividualpvpdialog.cpp:108` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/string/stringidinterface.cpp:65`

## Unk_XmlNodeBuf

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/tableexporter.cpp:244` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_raw[0x90]` |  |

## Unk_ZeroInt

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/soundservice.h:43` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_n` |  |

## UpdateAffectsFunctor

**class** · size 0x10 (scan) · bases `ecr::SceneGraphService::EntitySceneGraphFunctor`, `ecr::SceneGraphService::HandleSceneGraphFunctor` (source) · vftable `0x142db5b80` (base subobject) · source `src/ms2/client/ms2/applyeffect.cpp:574` · status partial

RTTI `UpdateAffectsFunctor` · TD `0x143a69498` · 2 RTTI vftables, 4 slots · flags: unit-local-view, vtable-base-only, no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ecr::`<br>`SceneGraphService::`<br>`EntitySceneGraphFunctor` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `ecr::`<br>`SceneGraphService::`<br>`HandleSceneGraphFunctor` | 8 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UpdateAffectsFunctor` | `0x1409a7d30` | `virtual`<br>`~UpdateAffectsFunctor(`<br>`)` |
| 1 | own | `operator` | `0x1409a84d0` | `virtual efd::Bool`<br>`operator()(const`<br>`egf::Entity* pEntity,`<br>`const efd::vector<`<br>`NiObjectPtr>&`<br>`objects)` |
| 2 | own | `operator` | `0x1409a8470` | `virtual efd::Bool`<br>`operator()(const`<br>`ecr::`<br>`SceneGraphService::`<br>`SceneGraphHandle`<br>`handle, const efd::`<br>`vector<NiObjectPtr>`<br>`& objects)` |

### Vftable `0x142db5b80` · subobject +0x0 · 2 slots

COL `0x143256068` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409a84d0` | `RUpdateAffectsFunctor` | yes |
| 1 | `0x1409a8770` | `UpdateAffectsFunctor::~UpdateAffectsFunctor` | yes |

### Vftable `0x142db5b98` · subobject +0x8 · 2 slots

COL `0x143256118` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409a8470` | `RUpdateAffectsFunctor` | yes |
| 1 | `0x1409a8524` | `UpdateAffectsFunctor::~UpdateAffectsFunctor` | yes |

Vftable symbol(s): `??_7UpdateAffectsFunctor@@6BEntitySceneGraphFunctor@SceneGraphService@ecr@@@`, `??_7UpdateAffectsFunctor@@6BHandleSceneGraphFunctor@SceneGraphService@ecr@@@`

*Other unit-local views:* `src/ms2/unnamed/unit_141448b90.cpp:50`

## UpdateSceneTProc

**class** · size 0x78 (pin) · bases `efd::LoopedThreadProcedure` (source) · vftable `0x142e340b8` · source `src/ms2/client/ms2/multisceneupdater.h:16` · status partial

RTTI `UpdateSceneTProc` · TD `0x143a776d8` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::`<br>`LoopedThreadProcedure` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `efd::ThreadFunctor` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `unsigned int` | `m_nFirst` |  |
| +0x0c | `unsigned int` | `m_nCount` |  |
| +0x10 | `int` | `m_eOrder` | , eSU_Max (6) until<br>assigned |
| +0x18 | `NiSPWorkflowManager` | `m_kWorkflow` |  |
| +0x50 | `NiBatchedUpdateProcess` | `m_kProcess` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UpdateSceneTProc` | `0x140d9ec30` | `virtual`<br>`~UpdateSceneTProc()` |
| 1 | own | `LoopedProcedure` | `0x140d9e650` | `virtual bool`<br>`LoopedProcedure(efd::`<br>`Thread* pArg)` |

### Vftable `0x142e340b8` · subobject +0x0 · 3 slots

COL `0x143272988` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d9ec30` | `UpdateSceneTProc::~UpdateSceneTProc` | yes |
| 1 | `0x1420afb80` | `efd::LoopedThreadProcedure::Execute` | - |
| 2 | `0x140d9e650` | `UpdateSceneTProc::LoopedProcedure` | yes |

Vftable symbol(s): `??_7UpdateSceneTProc@@6B@`

## UpperHpBarEntity

**class** · size 0xd0 (pin) · vftable unknown · source `src/ms2/client/ms2/uiupperhpbar.h:9` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_id` |  |
| - | `__int64` | `m_hp` |  |
| - | `int` | `m_kind` |  |
| - | `bool` | `m_visible` |  |
| - | `CString` | `m_name` |  |
| - | `MS2Ptr<ASUIComponent>` | `m_clip` |  |
| - | `MS2Ptr<ASMovieClip>` | `m_gauge` |  |
| +0x40 | `ATL::CAtlMap<int,MS2Ptr<AdditionalCli> >` | `m_pending` |  |
| +0x88 | `ATL::CAtlMap<unsigned,MS2Ptr<`<br>`ASEffectManager> >` | `m_buffs` |  |

## ViewCubeMapProfileAction

**class** · size 0x20 (pin) · bases `ActionKeyObject` (source) · vftable `0x142db0568` · source `src/ms2/client/ms2/actionkeyobject.h:240` · status full

RTTI `ViewCubeMapProfileAction` · TD `0x143a683d0` · 1 RTTI vftables, 13 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ActionKeyObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nMapId` | never initialised (new is 0x20) |

### Vftable `0x142db0568` · subobject +0x0 · 13 slots

COL `0x143253270` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140966540` | `ViewCubeMapProfileAction::`<br>`~ViewCubeMapProfileAction` | - |
| 1 | `0x140959710` | `ViewCubeMapProfileAction::vfunc_1` | - |
| 2 | `0x140959720` | `ViewCubeMapProfileAction::vfunc_2` | - |
| 3 | `0x140954ff0` | `ActionKeyObject::vfunc_3` | yes |
| 4 | `0x140955000` | `ActionKeyObject::vfunc_4` | yes |
| 5 | `0x1409597b0` | `ViewCubeMapProfileAction::vfunc_5` | - |
| 6 | `0x1409597d0` | `ViewCubeMapProfileAction::vfunc_6` | - |
| 7 | `0x140955090` | `ActionKeyObject::vfunc_7` | yes |
| 8 | `0x1409550e0` | `ActionKeyObject::vfunc_8` | yes |
| 9 | `0x140955130` | `ActionKeyObject::vfunc_9` | yes |
| 10 | `0x140955140` | `ActionKeyObject::vfunc_10` | yes |
| 11 | `0x140954140` | `ActionKeyObject::vfunc_11` | yes |
| 12 | `0x140955150` | `ActionKeyObject::vfunc_12` | yes |

Vftable symbol(s): `??_7ViewCubeMapProfileAction@@6B@`

## WeaponAttachTransformNode

**class** · size 0x188 (pin) · bases `LightUnaffectedNode` (source) · vftable `0x142ff47d8` · source `src/ms2/client/ms2/weaponattachtransformnode.h:16` · status partial

RTTI `WeaponAttachTransformNode` · TD `0x143a9e420` · 1 RTTI vftables, 42 slots · flags: offsets-incomplete, rtti-vftables

> // weaponattachtransformnode.h - WeaponAttachTransformNode (ms_RTTI 0x143af77a8, base LightUnaffectedNode; 0x188 bytes): the

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `LightUnaffectedNode` | 0 | -1 | 0 | 6 | 64 | yes |
| 2 | `NiNode` | 0 | -1 | 0 | 5 | 64 | - |
| 3 | `NiAVObject` | 0 | -1 | 0 | 4 | 64 | - |
| 4 | `NiObjectNET` | 0 | -1 | 0 | 3 | 64 | - |
| 5 | `NiObject` | 0 | -1 | 0 | 2 | 64 | - |
| 6 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 7 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const NiRTTI` | `ms_RTTI` | (constructed in<br>unit_14011fb10) |
| +0x138 | `NiAVObject*` | `m_pFollow` | the node whose world<br>rotation turns the base<br>offset |
| +0x140 | `MS2Ptr<INodeMovement>` | `m_spMovement` |  |
| +0x150 | `int` | `m_nMode` | 0 = plain child node |
| +0x154 | `int` | `m_bUseMovement` |  |
| +0x158 | `NiPoint3` | `m_kBasePos` |  |
| +0x164 | `NiMatrix3` | `m_kBaseRotate` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~WeaponAttachTransformNode` | `0x141b76d50` | `virtual`<br>`~WeaponAttachTransformNode(`<br>`)` |
| 1 | own | `GetRTTI` | `0x141b77240` | `virtual const NiRTTI*`<br>`GetRTTI() const` |
| 2 | own | `CreateClone` | `0x141b76a90` | `virtual NiObject*`<br>`CreateClone(`<br>`NiCloningProcess&`<br>`kCloning)` |
| 3 | own | `UpdateWorldData` | `0x141b76dc0` | `virtual void`<br>`UpdateWorldData()` |

### Vftable `0x142ff47d8` · subobject +0x0 · 42 slots

COL `0x1432cb388` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b771e0` | `WeaponAttachTransformNode::`<br>`~WeaponAttachTransformNode` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x141b77240` | `WeaponAttachTransformNode::GetRTTI` | yes |
| 3 | `0x141b76a90` | `WeaponAttachTransformNode::CreateClone` | yes |
| 4 | `0x141d1aeb0` | `NiNode::LoadBinary` | - |
| 5 | `0x141d1ad80` | `NiNode::LinkObject` | - |
| 6 | `0x141d1b710` | `NiNode::RegisterStreamables` | - |
| 7 | `0x141d1b9f0` | `NiNode::SaveBinary` | - |
| 8 | `0x141d1abe0` | `NiNode::IsEqual` | - |
| 9 | `0x141d1aa90` | `NiNode::GetViewerStrings` | - |
| 10 | `0x1409801d0` | `NiObject::AddViewerStrings` | - |
| 11 | `0x141d1b080` | `NiNode::ProcessClone` | - |
| 12 | `0x141d183b0` | `NiObjectNET::PostLinkObject` | - |
| 13 | `0x141d17340` | `NiObject::StreamCanSkip` | - |
| 14 | `0x141d17090` | `NiObject::GetStreamableRTTIName` | - |
| 15 | `0x141d17070` | `NiObject::GetBlockAllocationSize` | - |
| 16 | `0x141d17080` | `NiObject::GetGroup` | - |
| 17 | `0x141d17330` | `NiObject::SetGroup` | - |
| 18 | `0x141d1c1e0` | `NiNode::UpdateControllers` | - |
| 19 | `0x141d1c550` | `NiNode::UpdateNodeBound` | - |
| 20 | `0x141d1a8e0` | `NiNode::GetObjectByName` | - |
| 21 | `0x141d1a960` | `NiNode::GetObjectByNameExcluding` | - |
| 22 | `0x141d1aa00` | `NiNode::GetObjectsByType` | - |
| 23 | `0x141d1bdb0` | `NiNode::SetSelectiveUpdateFlags` | - |
| 24 | `0x141d16150` | `NiAVObject::UpdateDownwardPass` | - |
| 25 | `0x141d1c2b0` | `NiNode::UpdateDownwardPass` | - |
| 26 | `0x141d165b0` | `NiAVObject::UpdateSelectedDownwardPass` | - |
| 27 | `0x141d1c900` | `NiNode::UpdateSelectedDownwardPass` | - |
| 28 | `0x141d16460` | `NiAVObject::UpdateRigidDownwardPass` | - |
| 29 | `0x141d1c840` | `NiNode::UpdateRigidDownwardPass` | - |
| 30 | `0x141d1c6b0` | `NiNode::UpdatePropertiesDownward` | - |
| 31 | `0x14144e210` | `LightUnaffectedNode::UpdateEffectsDownward` | yes |
| 32 | `0x141b76dc0` | `WeaponAttachTransformNode::UpdateWorldData` | yes |
| 33 | `0x141d1ca50` | `NiNode::UpdateWorldBound` | - |
| 34 | `0x141d1b010` | `NiNode::OnVisible` | - |
| 35 | `0x141d1b240` | `NiNode::PurgeRendererData` | - |
| 36 | `0x141d19de0` | `NiNode::AttachChild` | - |
| 37 | `0x141d1a590` | `NiNode::DetachChild` | - |
| 38 | `0x141d1a6b0` | `NiNode::DetachChildAt` | - |
| 39 | `0x141d1bbb0` | `NiNode::SetAt` | - |
| 40 | `0x141d1abb0` | `NiNode::GrowChildArray` | - |
| 41 | `0x141d1ca20` | `NiNode::UpdateUpwardPass` | - |

Vftable symbol(s): `??_7WeaponAttachTransformNode@@6B@`

## WeatherEffect

**class** · size 0x38 (pin) · bases `CEffect` (source) · vftable `0x142ff49c0` · source `src/ms2/client/ms2/weathereffectparam.h:21` · status partial

RTTI `WeatherEffect` · TD `0x143a9e480` · 1 RTTI vftables, 13 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CEffect` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `unsigned` | `m_nFallType` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 3 | own | `vfunc_3` | `0x141b773d0` | `virtual bool vfunc_3(const`<br>`CEffectParam* pParam,`<br>`Unk_EffectTarget* pTarget)` |
| 4 | own | `vfunc_4` | `0x141b77430` | `virtual void vfunc_4()` |
| 7 | own | `vfunc_7` | `0x141b77470` | `virtual void vfunc_7()` |
| 12 | own | `vfunc_12` | `0x141b774a0` | `virtual int vfunc_12()` |

### Vftable `0x142ff49c0` · subobject +0x0 · 13 slots

COL `0x1432cb4c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b774f0` | `WeatherEffect::~WeatherEffect` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x141b77590` | `WeatherEffect::GetRTTI` | - |
| 3 | `0x141b773d0` | `WeatherEffect::vfunc_3` | yes |
| 4 | `0x141b77430` | `WeatherEffect::vfunc_4` | yes |
| 5 | `0x14119f1b0` | `CEffect::vfunc_5` | yes |
| 6 | `0x14119f1d0` | `CEffect::vfunc_6` | yes |
| 7 | `0x141b77470` | `WeatherEffect::vfunc_7` | yes |
| 8 | `0x14119f220` | `CEffect::vfunc_8` | yes |
| 9 | `0x14119f240` | `CEffect::vfunc_9` | yes |
| 10 | `0x14119f2f0` | `CEffect::vfunc_10` | yes |
| 11 | `0x14119f300` | `CEffect::vfunc_11` | yes |
| 12 | `0x141b774a0` | `WeatherEffect::vfunc_12` | yes |

Vftable symbol(s): `??_7WeatherEffect@@6B@`

## WeatherEffectParam

**class** · size 0x50 (pin) · bases `CEffectParam` (source) · vftable `0x142ff4978` · source `src/ms2/client/ms2/weathereffectparam.h:8` · status partial

RTTI `WeatherEffectParam` · TD `0x143a9e450` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CEffectParam` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x48 | `unsigned` | `m_nFallType` | XML "fallType" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x141b772a0` | `virtual void vfunc_1(`<br>`Unk_140165cf0* pNode)` |
| 6 | own | `vfunc_6` | `0x141b772f0` | `virtual CEffectPtr vfunc_6()` |

### Vftable `0x142ff4978` · subobject +0x0 · 8 slots

COL `0x1432cb440` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b77550` | `WeatherEffectParam::~WeatherEffectParam` | - |
| 1 | `0x141b772a0` | `WeatherEffectParam::vfunc_1` | yes |
| 2 | `0x1411a03d0` | `CEffectParam::vfunc_2` | yes |
| 3 | `0x14119e920` | `CEffectParam::vfunc_3` | yes |
| 4 | `0x14119e930` | `CEffectParam::vfunc_4` | yes |
| 5 | `0x1411a0480` | `CEffectParam::vfunc_5` | yes |
| 6 | `0x141b772f0` | `WeatherEffectParam::vfunc_6` | yes |
| 7 | `0x14119e940` | `CEffectParam::vfunc_7` | yes |

Vftable symbol(s): `??_7WeatherEffectParam@@6B@`

## WorldFadeOutRenderStep

**class** · size 0xa8 (pin) · bases `PostProcessEffect` (source) · vftable `0x142f53c98` · source `src/ms2/client/ms2/postprocessing/worldfadeoutrenderstep.h:6` · status partial

RTTI `name` · TD `0x143a942f0` · 1 RTTI vftables, 23 slots · flags: offsets-incomplete, rtti-vftables

> // WorldFadeOutRenderStep (RTTI name): fades the world out/in via the "FadeInOut" technique. 0xa8 bytes (PostProcessEffect + 1 helper).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `PostProcessEffect` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `NiDefaultClickRenderStep` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `NiClickRenderStep` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `NiRenderStep` | 0 | -1 | 0 | 2 | 64 | - |
| 5 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 6 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const NiRTTI` | `ms_RTTI` |  |
| - | `efd::SmartPointer<NiRenderedTexture>` | `m_a0` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~WorldFadeOutRenderStep` | `0x1416bada0` | `virtual`<br>`~WorldFadeOutRenderStep(`<br>`)` |
| 1 | own | `GetRTTI` | `0x1416bb2b0` | `virtual const NiRTTI*`<br>`GetRTTI() const` |
| 13 | own | `vfunc_13` | `0x1416bb2d0` | `virtual bool vfunc_13(`<br>`)` |
| 14 | own | `vfunc_14` | `0x1416bb2c0` | `virtual bool vfunc_14(`<br>`)` |
| 15 | own | `vfunc_15` | `0x1416bae20` | `virtual bool vfunc_15(`<br>`unsigned int a, void*`<br>`b)` |
| 19 | own | `vfunc_19` | `0x1416bb0a0` | `virtual void vfunc_19(`<br>`)` |

### Vftable `0x142f53c98` · subobject +0x0 · 23 slots

COL `0x1432b1570` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416bb250` | `WorldFadeOutRenderStep::`<br>`~WorldFadeOutRenderStep` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x1416bb2b0` | `WorldFadeOutRenderStep::GetRTTI` | yes |
| 3 | `0x141d44560` | `NiClickRenderStep::SetOutputRenderTargetGroup` | - |
| 4 | `0x141d44380` | `NiClickRenderStep::GetOutputRenderTargetGroup` | - |
| 5 | `0x141d44370` | `NiClickRenderStep::GetNumObjectsDrawn` | - |
| 6 | `0x141d44360` | `NiClickRenderStep::GetCullTime` | - |
| 7 | `0x141d443e0` | `NiClickRenderStep::GetRenderTime` | - |
| 8 | `0x141d44460` | `NiClickRenderStep::ReleaseCaches` | - |
| 9 | `0x141d443f0` | `NiClickRenderStep::PerformRendering` | - |
| 10 | `0x141d441d0` | `NiRenderStep::GetFrameID` | - |
| 11 | `0x141d2b3c0` | `NiDefaultClickRenderStep::GetRenderClicks` | - |
| 12 | `0x141d444a0` | `NiClickRenderStep::RenderClicks` | - |
| 13 | `0x1416bb2d0` | `WorldFadeOutRenderStep::vfunc_13` | yes |
| 14 | `0x1416bb2c0` | `WorldFadeOutRenderStep::vfunc_14` | yes |
| 15 | `0x1416bae20` | `WorldFadeOutRenderStep::vfunc_15` | yes |
| 16 | `0x1416a2b50` | `PostProcessEffect::vfunc_16` | yes |
| 17 | `0x140c8f840` | `PostProcessEffect::vfunc_17` | yes |
| 18 | `0x140c8f810` | `PostProcessEffect::vfunc_18` | yes |
| 19 | `0x1416bb0a0` | `WorldFadeOutRenderStep::vfunc_19` | yes |
| 20 | `0x140c8f930` | `PostProcessEffect::vfunc_20` | yes |
| 21 | `0x140c8f910` | `PostProcessEffect::vfunc_21` | yes |
| 22 | `0x140c8f940` | `PostProcessEffect::vfunc_22` | yes |

Vftable symbol(s): `??_7WorldFadeOutRenderStep@@6B@`

## WorldService

**class** · size 0xaf0 (pin) · bases `efd::ISystemService`, `TSingleton<WorldService>`, `IMessageListener` (source) · vftable `0x142ffeb98` (base subobject) · source `src/ms2/client/ms2/worldservice.h:260` · status partial

RTTI `WorldService` · TD `0x143a9ec68` · 3 RTTI vftables, 18 slots · flags: vtable-base-only, rtti-vftables

> // worldservice.h - WorldService (RTTI .?AVWorldService@@), the game's field/world system service: loads the xblock world

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::ISystemService` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 4 | `TSingleton<class`<br>`WorldService>` | 24 | -1 | 0 | 0 | 64 | yes |
| 5 | `IMessageListener` | 32 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `efd::Category` | `m_category` | own globally unique<br>category (OnInit) |
| +0x38 | `efd::Category` | `m_038` |  |
| +0x40 | `int` | `m_040` |  |
| +0x48 | `std::set<void*>` | `m_048` | ctor 0x141bf32d0 /<br>dtor 0x141bf5ed0 TYPE? |
| +0x58 | `ATL::CAtlList<`<br>`Unk_WsV058>` | `m_058` | 0x141bef200 /<br>0x141bf4960 |
| +0x88 | `std::list<`<br>`Unk_WsElem>` | `m_088` | 0x141bf2fa0 /<br>0x141bf5c60 TYPE? |
| +0x98 | `std::list<`<br>`Unk_WsElem>` | `m_098` | same type as m_088 |
| +0xa8 | `Vector3` | `m_0a8` | copy of DAT_143b01a60<br>(a point constant) |
| +0xb4 | `float` | `m_0b4` | 3000.0f |
| +0xb8 | `ATL::CRBMap<`<br>`unsigned __int64,`<br>`Unk_WsV0b8>` | `m_0b8` | 0x141beff50 /<br>0x141bf4d50 |
| +0xe8 | `ATL::CRBMap<`<br>`unsigned, Unk_WsV0e8>` | `m_0e8` | 0x141befd10 /<br>0x141bf4bd0 |
| +0x118 | `ATL::CRBMap<`<br>`unsigned, Unk_WsV118>` | `m_118` | 0x141befd40 /<br>0x141bf4bf0 |
| +0x148 | `ATL::CRBMap<`<br>`unsigned, Unk_WsV148>` | `m_148` | 0x141befce0 /<br>0x141bf4bb0 |
| +0x178 | `ATL::CAtlList<efd::`<br>`SmartPointer<`<br>`GameObject> >` | `m_178` | 0x140963ae0 /<br>0x1409647c0 (shared;<br>the dtor releases the<br>objects) |
| +0x1a8 | `ATL::CRBMap<`<br>`unsigned, Unk_WsV1a8>` | `m_1a8` | 0x141befcb0 /<br>0x141bf4b90 |
| +0x1d8 | `std::map<unsigned`<br>`__int64, Unk_WsV1d8>` | `m_1d8` | 0x141bf30e0 /<br>0x141bf5d50 |
| +0x1e8 | `std::map<int, std::`<br>`set<unsigned`<br>`__int64> >` | `m_1e8` | 0x141bf2ff0 /<br>0x141bf5cb0 |
| +0x1f8 | `std::map<int,`<br>`Unk_WsV1f8>` | `m_1f8` | 0x141bf2fc0 /<br>0x141bf5c90 |
| +0x208 | `ATL::CAtlMap<`<br>`unsigned, Unk_WsV208>` | `m_208` | 0x141bef530 /<br>0x141bf4a10 |
| +0x250 | `CString` | `m_250` |  |
| +0x258 | `CString` | `m_258` |  |
| +0x260 | `int` | `m_state` | = 7 |
| +0x264 | `int` | `m_prevState` | = 7 |
| +0x268 | `efd::SmartPointer<`<br>`egf::EntityManager>` | `m_268` | GetSystemServiceAs<EntityManager><br>(OnInit, 0x07001000) |
| +0x270 | `efd::SmartPointer<`<br>`efd::MessageService>` | `m_spMessageService` |  |
| +0x278 | `egf::Scheduler*` | `m_278` | GetSystemServiceAs<Scheduler><br>(OnInit, 0x07001002),<br>not ref-counted |
| +0x280 | `bool` | `m_280` |  |
| +0x284 | `int` | `m_284` |  |
| +0x288 | `int` | `m_288` |  |
| +0x28c | `int` | `m_28c` | = 1 |
| +0x290 | `CStringW` | `m_290` |  |
| +0x298 | `MS2Ptr<`<br>`CFieldDataCli>` | `m_298` | the current field<br>(CFieldDataCli::Find);<br>WorldService views it<br>as Unk_WsPtred298 |
| +0x2a8 | `int` | `m_2a8` | = 1 |
| +0x2ac | `int` | `m_2ac` |  |
| +0x2b0 | `int` | `m_2b0` |  |
| +0x2b4 | `int` | `m_2b4` |  |
| +0x2b8 | `int` | `m_2b8` |  |
| +0x2bc | `int` | `m_2bc` |  |
| +0x2c0 | `int` | `m_2c0` |  |
| +0x2c8 | `void*` | `m_2c8` |  |
| +0x2d0 | `int` | `m_2d0` |  |
| +0x2d8 | `efd::SmartPointer<`<br>`efd::ISystemService>` | `m_2d8` | dtor 0x140dc13f0 TYPE? |
| +0x2e0 | `bool` | `m_2e0` |  |
| +0x2e8 | `std::map<unsigned`<br>`__int64, Unk_WsV2e8>` | `m_2e8` | 0x141bf30b0 /<br>0x141bf5d30 |
| +0x2f8 | `ATL::CAtlMap<`<br>`unsigned __int64,`<br>`Unk_WsV2f8>` | `m_2f8` | 0x141befad0 /<br>0x141bf4b30 |
| +0x340 | `Unk_WsNiPtr<`<br>`CWireframeManager>` | `m_340` | 0x141bf1020 /<br>0x141bf54e0 (OnInit:<br>new CWireframeManager) |
| +0x348 | `Unk_WsNiPtr<`<br>`Unk_WsElem>` | `m_348` | 0x141bf0f90 /<br>0x141bf5470 TYPE? |
| +0x350 | `ATL::CAtlMap<`<br>`unsigned, Unk_WsV350>` | `m_350` | 0x141bef260 /<br>0x141bf4980 |
| +0x398 | `int` | `m_398` |  |
| +0x3a0 | `ATL::CAtlMap<`<br>`unsigned, Unk_WsV3a0>` | `m_3a0` | 0x141bef710 /<br>0x141bf4a70 |
| +0x3e8 | `CGlobalKeyTextCallback` | `m_3e8` |  |
| +0x3f0 | `ATL::CRBMap<`<br>`Unk_WsP16, Unk_WsP16>` | `m_3f0` | 0x141234580 /<br>0x141234d30 (shared) |
| +0x420 | `ATL::CAtlMap<`<br>`unsigned __int64,`<br>`Unk_WsV420>` | `m_420` | 0x141bef9e0 /<br>0x141bf4b00 |
| +0x468 | `ATL::CAtlMap<`<br>`unsigned __int64,`<br>`Unk_WsV468>` | `m_468` | 0x141befbc0 /<br>0x141bf4b60 |
| +0x4b0 | `ATL::CRBMap<`<br>`CString, Unk_WsV4b0>` | `m_4b0` | 0x141befe60 /<br>0x141bf4cb0 |
| +0x4e0 | `ATL::CRBMap<`<br>`unsigned __int64,`<br>`Unk_WsV4e0>` | `m_4e0` | 0x141befdd0 /<br>0x141bf4c50 |
| +0x510 | `ATL::CRBMap<`<br>`CString, Unk_WsV510>` | `m_510` | 0x141befec0 /<br>0x141bf4cf0 |
| +0x540 | `ATL::CRBMap<int,`<br>`Unk_WsV540>` | `m_540` | 0x141beff80 /<br>0x141bf4d70 |
| +0x570 | `ATL::CRBMap<int,`<br>`Unk_WsV570>` | `m_570` | 0x141beffb0 /<br>0x141bf4d90 |
| +0x5a0 | `ATL::CAtlMap<`<br>`unsigned __int64,`<br>`Unk_WsV5a0>` | `m_5a0` | 0x141bef8f0 /<br>0x141bf4ad0 |
| +0x5e8 | `ATL::CRBMap<`<br>`CString, Unk_WsV5e8>` | `m_5e8` | 0x141befe30 /<br>0x141bf4c90 |
| +0x618 | `ATL::CRBMap<`<br>`CString, Unk_WsV5e8>` | `m_618` | same type as m_5e8 |
| +0x648 | `ATL::CRBMap<`<br>`unsigned __int64,`<br>`Unk_WsPod8>` | `m_648` | 0x140cb6ab0 /<br>0x140cb6cd0 (shared) |
| +0x678 | `ATL::CRBMap<`<br>`CString, Unk_WsV678>` | `m_678` | 0x141befe90 /<br>0x141bf4cd0 |
| +0x6a8 | `ATL::CRBMap<`<br>`unsigned __int64,`<br>`Unk_WsV6a8>` | `m_6a8` | 0x141befef0 /<br>0x141bf4d10 |
| +0x6d8 | `ATL::CRBMap<`<br>`unsigned __int64,`<br>`Unk_WsV6d8>` | `m_6d8` | 0x141befda0 /<br>0x141bf4c30 |
| +0x708 | `ATL::CRBMap<`<br>`unsigned, Unk_WsV708>` | `m_708` | 0x141befd70 /<br>0x141bf4c10 |
| +0x738 | `ATL::CAtlMap<`<br>`unsigned, Unk_WsV738>` | `m_738` | 0x141bef350 /<br>0x141bf49b0 |
| +0x780 | `ATL::CAtlMap<`<br>`unsigned, Unk_WsV780>` | `m_780` | 0x141bef800 /<br>0x141bf4aa0 |
| +0x7c8 | `ATL::CRBMap<`<br>`CString, Unk_WsV7c8>` | `m_7c8` | 0x141befe00 /<br>0x141bf4c70 |
| +0x7f8 | `__int64` | `m_7f8` | never touched by the<br>CU (padding or unused) |
| +0x800 | `int` | `m_800` |  |
| +0x804 | `int` | `m_804` |  |
| +0x808 | `int` | `m_808` |  |
| +0x810 | `Unk_WsNiPtr<`<br>`TextureLayerManager>` | `m_spTextureLayerManager` | 0x141bf1130 /<br>0x141bf5540 |
| +0x818 | `Unk_WsNiPtr<`<br>`ChaosLightEffectLayerManager>` | `m_spChaosLightEffectLayerManager` | 0x141bf1060 /<br>0x141bf5510 |
| +0x820 | `Vector3` | `m_boundsMin` | (FLT_MAX x3) |
| +0x82c | `Vector3` | `m_boundsMax` | (-FLT_MAX x3) |
| +0x838 | `std::set<egf::`<br>`EntityID>` | `m_838` | 0x140a15e30 /<br>0x140a16650 (shared) |
| +0x848 | `ATL::CAtlMap<`<br>`unsigned, Unk_WsV848>` | `m_848` | 0x141bef440 /<br>0x141bf49e0 |
| +0x890 | `Unk_WsProxies` | `m_890` | (0x38) ctor<br>0x1416c3150, dtor<br>0x1416c3190 |
| +0x8c8 | `Unk_WsDeletable*` | `m_8c8` | owned, deleted in<br>OnShutdown |
| +0x8d0 | `Unk_WsDeletable*` | `m_8d0` | owned, deleted in<br>OnShutdown |
| +0x8d8 | `Vector3` | `m_8d8` | (0,0,0) |
| +0x8e4 | `Vector3` | `m_8e4` | (0,0,0) |
| +0x8f0 | `bool` | `m_8f0` | = true |
| +0x8f4 | `int` | `m_8f4` |  |
| +0x8f8 | `int` | `m_8f8` |  |
| +0x900 | `std::map<unsigned`<br>`__int64, int>` | `m_900` | 0x1413e86d0 /<br>0x1413e91c0 (shared);<br>value = flag word<br>(insert(make_pair(id,<br>0))) |
| +0x910 | `int` | `m_910` |  |
| +0x914 | `bool` | `m_914` |  |
| +0x915 | `bool` | `m_915` |  |
| +0x918 | `int` | `m_918` |  |
| +0x91c | `bool` | `m_91c` | = true |
| +0x920 | `CString` | `m_920` |  |
| +0x928 | `int` | `m_928` |  |
| +0x930 | `ATL::CAtlMap<`<br>`unsigned, Unk_WsV930>` | `m_930` | 0x141bef620 /<br>0x141bf4a40 |
| +0x978 | `int` | `m_978` |  |
| +0x97c | `int` | `m_97c` |  |
| +0x980 | `std::map<unsigned`<br>`__int64, Unk_WsV980>` | `m_980` | 0x141bf3080 /<br>0x141bf5d10 |
| +0x990 | `std::map<unsigned`<br>`__int64, Unk_WsV990>` | `m_990` | 0x141bf3050 /<br>0x141bf5cf0 |
| +0x9a0 | `std::vector<`<br>`Unk_WsV9a0>` | `m_9a0` | 0x141bf3390 /<br>0x141bf5f80 |
| +0x9b8 | `int` | `m_9b8` |  |
| +0x9bc | `int` | `m_9bc` |  |
| +0x9c0 | `float` | `m_9c0` | = 1.0f |
| +0x9c4 | `float` | `m_9c4` | = 1.0f |
| +0x9c8 | `int` | `m_9c8` |  |
| +0x9d0 | `ATL::CRBMap<int,`<br>`int>` | `m_9d0` | 0x141beff20 /<br>0x141bf4d30 |
| +0xa00 | `std::vector<`<br>`Unk_WsVa00>` | `m_a00` | 0x141bf3330 /<br>0x141bf5f20 |
| +0xa18 | `std::vector<`<br>`Unk_WsVa18>` | `m_a18` | 0x141bf3360 /<br>0x141bf5f50 |
| +0xa30 | `CLockCriticalSection` | `m_lock` |  |
| +0xa60 | `CString` | `m_a60` | = "" |
| +0xa68 | `CString` | `m_a68` |  |
| +0xa70 | `int` | `m_a70` | interval (ms) for the<br>0xa5 packet toggle |
| +0xa74 | `int` | `m_a74` | next tick |
| +0xa78 | `bool` | `m_a78` |  |
| +0xa80 | `MS2Ptr<`<br>`Unk_WsPtreda80>` | `m_a80` | 0x141bf1750 /<br>0x141bf5600 TYPE? |
| +0xa90 | `Unk_WsOptional<`<br>`float>` | `m_a90` | ctor 0x141bf0e70,<br>reset 0x141c2ed00, set<br>0x141bf68b0 |
| +0xa98 | `bool` | `m_a98` |  |
| +0xaa0 | `MS2Ptr<`<br>`Unk_WsPtredaa0>` | `m_aa0` | 0x141bf1650(0) /<br>0x141bf55d0 TYPE? |
| +0xab0 | `std::map<unsigned`<br>`__int64, Unk_WsVab0>` | `m_ab0` | 0x141bf3110 /<br>0x141bf5d70 |
| +0xac0 | `std::map<unsigned,`<br>`Unk_WsVac0>` | `m_ac0` | 0x141bf3020 /<br>0x141bf5cd0 |
| +0xad0 | `std::map<unsigned`<br>`__int64, Unk_WsVad0>` | `m_ad0` | 0x141bf3140 /<br>0x141bf5d90 |
| +0xae0 | `int` | `m_ae0` |  |
| +0xae4 | `int` | `m_ae4` |  |
| +0xae8 | `int` | `m_ae8` |  |
| +0xaec | `int` | `m_aec` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~WorldService` | `0x141bba870` | `virtual ~WorldService()` |

### Vftable `0x142ffeb98` · subobject +0x0 · 16 slots

COL `0x1432cc7e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141bfb5b0` | `WorldService::DeleteThis` | - |
| 1 | `0x141c03190` | `WorldService::IncRefCount` | - |
| 2 | `0x141bfb570` | `WorldService::DecRefCount` | - |
| 3 | `0x141bffe20` | `WorldService::GetRefCount` | - |
| 4 | `0x141c1eab0` | `WorldService::TypeCast` | - |
| 5 | `0x141c1ea60` | `WorldService::TypeCast` | - |
| 6 | `0x141bfe670` | `WorldService::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x141bfaad0` | `Unk_WsScalarDeletingDtor` | - |
| 9 | `0x14209cf70` | `efd::ISystemService::OnServiceRegistered` | - |
| 10 | `0x14209cf50` | `efd::ISystemService::OnPreInit` | - |
| 11 | `0x141bcb2a0` | `WorldService::OnPreInit` | - |
| 12 | `0x141bcb370` | `WorldService::OnInit` | - |
| 13 | `0x141bcb830` | `WorldService::OnTick` | - |
| 14 | `0x141bcd5a0` | `WorldService::OnShutdown` | - |
| 15 | `0x141bbae20` | `WorldService::GetDisplayName` | - |

### Vftable `0x142ffec20` · subobject +0x18 · 1 slots

COL `0x1432cc928` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141bf99b8` | `WorldService::~WorldService` | yes |

### Vftable `0x142ffec30` · subobject +0x20 · 1 slots

COL `0x1432cc950` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141bc8230` | `WorldService::OnMessage` | - |

Vftable symbol(s): `??_7WorldService@@6BISystemService@efd@@@`, `??_7WorldService@@6B?$TSingleton@VWorldService@@@@@`, `??_7WorldService@@6BIMessageListener@@@`

*Other unit-local views:* `src/ms2/unnamed/unit_1413a9df0.h:104`

## WsReal::Ent738

**class** · size 0x4 (comment) · namespace `WsReal` · vftable unknown · source `src/ms2/client/ms2/worldservice_real.h:75` · status partial

flags: no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `DeleteThis` | - | `virtual void DeleteThis()` |
| 1 | own | `IncRefCount` | - | `virtual void IncRefCount()` |
| 2 | own | `DecRefCount` | - | `virtual void DecRefCount()` |

## WsReal::Rec058

**class** · size unknown · bases `CPtred` (source) · namespace `WsReal` · vftable unknown · source `src/ms2/client/ms2/worldservice_real.h:66` · status partial

flags: size-unknown, no-fields

## WsReal::Rec1f8

**class** · size unknown · bases `CPtred` (source) · namespace `WsReal` · vftable unknown · source `src/ms2/client/ms2/worldservice_real.h:59` · status partial

flags: size-unknown, no-fields

## WsReal::Recad0

**class** · size unknown · bases `CPtred` (source) · namespace `WsReal` · vftable unknown · source `src/ms2/client/ms2/worldservice_real.h:60` · status partial

flags: size-unknown, no-fields

## WsReal::RecPtrA

**class** · size unknown · bases `CPtred` (source) · namespace `WsReal` · vftable unknown · source `src/ms2/client/ms2/worldservice_real.h:67` · status partial

flags: size-unknown, no-fields

## WsReal::RecPtrB

**class** · size unknown · bases `CPtred` (source) · namespace `WsReal` · vftable unknown · source `src/ms2/client/ms2/worldservice_real.h:68` · status partial

flags: size-unknown, no-fields

## WsReal::VisibleObjectRecord

**class** · size 0x20 (pin) · namespace `WsReal` · vftable unknown · source `src/ms2/client/ms2/worldservice_real.h:45` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `NiAVObject*` | `object` |  |
| +0x08 | `int` | `value8` |  |
| +0x10 | `egf::EntityID` | `entityId` |  |
| +0x18 | `int` | `value18` |  |

## XBindStatusCallback

**class** · size 0x8 (pin) · vftable `0x142f8a900` · source `src/ms2/client/ms2/httpdownloadcallback.h:23` · status full

RTTI `XBindStatusCallback` · TD `0x143a977c0` · 1 RTTI vftables, 8 slots · flags: no-fields, rtti-vftables

> // httpdownloadcallback.h - the URLMON download callback of the client UGC downloads (RTTI .?AVXBindStatusCallback@@,

### Vftable `0x142f8a900` · subobject +0x0 · 8 slots

COL `0x1432bb340` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14187ca30` | `XBindStatusCallback::OnStartBinding` | - |
| 1 | `0x14187c9b0` | `XBindStatusCallback::GetPriority` | - |
| 2 | `0x14187c9e0` | `XBindStatusCallback::OnLowResource` | - |
| 3 | `0x14187ca10` | `XBindStatusCallback::OnProgress` | - |
| 4 | `0x14187ca50` | `XBindStatusCallback::OnStopBinding` | - |
| 5 | `0x14187c990` | `XBindStatusCallback::GetBindInfo` | - |
| 6 | `0x14187c9c0` | `XBindStatusCallback::OnDataAvailable` | - |
| 7 | `0x14187c9f0` | `XBindStatusCallback::OnObjectAvailable` | - |

Vftable symbol(s): `??_7XBindStatusCallback@@6B@`

---
[Class Atlas](Class-Atlas) · [Class Atlas - client-ms2](Class-Atlas---client-ms2)

