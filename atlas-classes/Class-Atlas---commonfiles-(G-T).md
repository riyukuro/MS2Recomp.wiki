# Shared game data (src/ms2/commonfiles) (G - T)

[Class Atlas](Class-Atlas) · [Class Atlas - commonfiles](Class-Atlas---commonfiles) · 222 classes.

The vftable tables are the exe RTTI slot tables, one per subobject offset. `In source` is yes when the target VA is an explicit source slot address or the symbol names a virtual declared by the source class. Source virtual declarations are kept on their own table; inherited slots are not repeated.

## GameEventSaleSkillUpgrade

**class** · size 0xf0 (pin) · bases `GameEvent` (source) · vftable `0x142d3fa58` · source `src/ms2/commonfiles/gameevent.h:1329` · status partial

RTTI `GameEventSaleSkillUpgrade` · TD `0x143a5a3b8` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CStringA` | `m_d0` | comma separated skill ids |
| - | `CStringA` | `m_d8` | ... levels |
| - | `CStringA` | `m_e0` | ... rates |
| - | `CStringW` | `m_e8` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403c15c0` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403c1a30` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403c16c0` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403c1770` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403c1840` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403c1d50` | `virtual void vfunc_6()` |

### Vftable `0x142d3fa58` · subobject +0x0 · 10 slots

COL `0x143233d50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eaed0` | `GameEventSaleSkillUpgrade::`<br>`~GameEventSaleSkillUpgrade` | - |
| 1 | `0x1403c15c0` | `GameEventSaleSkillUpgrade::GetTypeName` | yes |
| 2 | `0x1403c16c0` | `GameEventSaleSkillUpgrade::vfunc_2` | yes |
| 3 | `0x1403c1770` | `GameEventSaleSkillUpgrade::vfunc_3` | yes |
| 4 | `0x1403c1840` | `GameEventSaleSkillUpgrade::vfunc_4` | yes |
| 5 | `0x1403c1a30` | `GameEventSaleSkillUpgrade::OnStart` | yes |
| 6 | `0x1403c1d50` | `GameEventSaleSkillUpgrade::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventSaleSkillUpgrade@@6B@`

## GameEventSaleUGCDesign

**class** · size 0xd8 (pin) · bases `GameEventSale` (source) · vftable `0x142d3fb60` · source `src/ms2/commonfiles/gameevent.h:1344` · status partial

RTTI `GameEventSaleUGCDesign` · TD `0x143a5a448` · 1 RTTI vftables, 10 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEventSale` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403c2be0` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403c2c90` | `virtual void OnStart()` |
| 6 | own | `vfunc_6` | `0x1403c2cd0` | `virtual void vfunc_6()` |

### Vftable `0x142d3fb60` · subobject +0x0 · 10 slots

COL `0x143233f00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eaf10` | `GameEventSaleUGCDesign::`<br>`~GameEventSaleUGCDesign` | - |
| 1 | `0x1403c2be0` | `GameEventSaleUGCDesign::GetTypeName` | yes |
| 2 | `0x1403c1000` | `GameEventSale::vfunc_2` | yes |
| 3 | `0x1403c1030` | `GameEventSale::vfunc_3` | yes |
| 4 | `0x1403c1080` | `GameEventSale::vfunc_4` | yes |
| 5 | `0x1403c2c90` | `GameEventSaleUGCDesign::OnStart` | yes |
| 6 | `0x1403c2cd0` | `GameEventSaleUGCDesign::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventSaleUGCDesign@@6B@`

## GameEventShutdown

**class** · size 0xf8 (pin) · bases `GameEvent` (source) · vftable `0x142d453a0` · source `src/ms2/commonfiles/gameeventshutdown.h:16` · status partial

RTTI `GameEventShutdown` · TD `0x143a5bbb0` · 1 RTTI vftables, 10 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xd0 | `int` | `m_nId` | the object kind the ids<br>belong to |
| +0xd8 | `ATL::CAtlArray<unsigned>` | `m_items` | the object ids to shut down |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x14041d470` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x14041d580` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x14041d540` | `virtual void vfunc_2()` |
| 6 | own | `vfunc_6` | `0x14041d610` | `virtual void vfunc_6()` |

### Vftable `0x142d453a0` · subobject +0x0 · 10 slots

COL `0x143237f30` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14041e5f0` | `GameEventShutdown::~GameEventShutdown` | - |
| 1 | `0x14041d470` | `GameEventShutdown::GetTypeName` | yes |
| 2 | `0x14041d540` | `GameEventShutdown::vfunc_2` | yes |
| 3 | `0x1402e2190` | `GameEvent::vfunc_3` | yes |
| 4 | `0x1402e21d0` | `GameEvent::vfunc_4` | yes |
| 5 | `0x14041d580` | `GameEventShutdown::OnStart` | yes |
| 6 | `0x14041d610` | `GameEventShutdown::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventShutdown@@6B@`

## GameEventShutdownBillboard

**class** · size 0xd0 (pin) · bases `GameEvent` (source) · vftable `0x142d40df0` · source `src/ms2/commonfiles/gameevent.h:1352` · status partial

RTTI `GameEventShutdownBillboard` · TD `0x143a5aed8` · 1 RTTI vftables, 10 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403d12a0` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403d1360` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403d1350` | `virtual void vfunc_2()` |
| 6 | own | `vfunc_6` | `0x1403d13a0` | `virtual void vfunc_6()` |

### Vftable `0x142d40df0` · subobject +0x0 · 10 slots

COL `0x143235d70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eaf50` | `GameEventShutdownBillboard::`<br>`~GameEventShutdownBillboard` | - |
| 1 | `0x1403d12a0` | `GameEventShutdownBillboard::GetTypeName` | yes |
| 2 | `0x1403d1350` | `GameEventShutdownBillboard::vfunc_2` | yes |
| 3 | `0x1402e2190` | `GameEvent::vfunc_3` | yes |
| 4 | `0x1402e21d0` | `GameEvent::vfunc_4` | yes |
| 5 | `0x1403d1360` | `GameEventShutdownBillboard::OnStart` | yes |
| 6 | `0x1403d13a0` | `GameEventShutdownBillboard::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventShutdownBillboard@@6B@`

## GameEventShutdownDummy

**class** · size 0xd8 (pin) · bases `GameEvent` (source) · vftable `0x142d411b8` · source `src/ms2/commonfiles/gameevent.h:1361` · status partial

RTTI `GameEventShutdownDummy` · TD `0x143a5b110` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned` | `m_d0` | a long on the wire |
| - | `int` | `m_pad_d4` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403d4e90` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403d5040` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403d4f60` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403d4f90` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403d4fe0` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403d5050` | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | `0x1403d5080` | `virtual void vfunc_7(MS2Ptr<`<br>`GameEvent> spPrev)` |
| 9 | own | `vfunc_9` | `0x1403d5060` | `virtual bool vfunc_9(void*`<br>`other)` |

### Vftable `0x142d411b8` · subobject +0x0 · 10 slots

COL `0x1432363a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eaf90` | `GameEventShutdownDummy::`<br>`~GameEventShutdownDummy` | - |
| 1 | `0x1403d4e90` | `GameEventShutdownDummy::GetTypeName` | yes |
| 2 | `0x1403d4f60` | `GameEventShutdownDummy::vfunc_2` | yes |
| 3 | `0x1403d4f90` | `GameEventShutdownDummy::vfunc_3` | yes |
| 4 | `0x1403d4fe0` | `GameEventShutdownDummy::vfunc_4` | yes |
| 5 | `0x1403d5040` | `GameEventShutdownDummy::OnStart` | yes |
| 6 | `0x1403d5050` | `GameEventShutdownDummy::vfunc_6` | yes |
| 7 | `0x1403d5080` | `GameEventShutdownDummy::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1403d5060` | `GameEventShutdownDummy::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventShutdownDummy@@6B@`

## GameEventShutdownDungeonMatch

**class** · size 0xf8 (pin) · bases `GameEventShutdown` (source) · vftable `0x142d454a8` · source `src/ms2/commonfiles/gameeventshutdown.h:61` · status partial

RTTI `GameEventShutdownDungeonMatch` · TD `0x143a5bc38` · 1 RTTI vftables, 10 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEventShutdown` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x14041d960` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x14041d9f0` | `virtual void vfunc_2()` |

### Vftable `0x142d454a8` · subobject +0x0 · 10 slots

COL `0x1432380e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14041e670` | `GameEventShutdownDungeonMatch::`<br>`~GameEventShutdownDungeonMatch` | - |
| 1 | `0x14041d960` | `GameEventShutdownDungeonMatch::GetTypeName` | yes |
| 2 | `0x14041d9f0` | `GameEventShutdownDungeonMatch::vfunc_2` | yes |
| 3 | `0x1402e2190` | `GameEvent::vfunc_3` | yes |
| 4 | `0x1402e21d0` | `GameEvent::vfunc_4` | yes |
| 5 | `0x14041d580` | `GameEventShutdown::OnStart` | yes |
| 6 | `0x14041d610` | `GameEventShutdown::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventShutdownDungeonMatch@@6B@`

## GameEventShutdownFunctionItem

**class** · size 0xe0 (pin) · bases `GameEvent` (source) · vftable `0x142d407c0` · source `src/ms2/commonfiles/gameevent.h:1376` · status partial

RTTI `GameEventShutdownFunctionItem` · TD `0x143a5ab60` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `std::set<unsigned>` | `m_d0` | the <v itemId> ids of m_68 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403cb220` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403cb5b0` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403cb2e0` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403cb400` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403cb4e0` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403cb650` | `virtual void vfunc_6()` |

### Vftable `0x142d407c0` · subobject +0x0 · 10 slots

COL `0x143235350` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eafd0` | `GameEventShutdownFunctionItem::`<br>`~GameEventShutdownFunctionItem` | - |
| 1 | `0x1403cb220` | `GameEventShutdownFunctionItem::GetTypeName` | yes |
| 2 | `0x1403cb2e0` | `GameEventShutdownFunctionItem::vfunc_2` | yes |
| 3 | `0x1403cb400` | `GameEventShutdownFunctionItem::vfunc_3` | yes |
| 4 | `0x1403cb4e0` | `GameEventShutdownFunctionItem::vfunc_4` | yes |
| 5 | `0x1403cb5b0` | `GameEventShutdownFunctionItem::OnStart` | yes |
| 6 | `0x1403cb650` | `GameEventShutdownFunctionItem::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventShutdownFunctionItem@@6B@`

## GameEventShutdownInteractObjectId

**class** · size 0xe0 (pin) · bases `GameEvent` (source) · vftable `0x142d40768` · source `src/ms2/commonfiles/gameevent.h:1388` · status partial

RTTI `GameEventShutdownInteractObjectId` · TD `0x143a5ab28` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `std::set<std::pair<`<br>`unsigned, int> >` | `m_d0` | (field id, object id) of the <v<br>fieldId objectId> rows of m_68 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403cac50` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403cb060` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403cad10` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403cae60` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403caf60` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403cb110` | `virtual void vfunc_6()` |

### Vftable `0x142d40768` · subobject +0x0 · 10 slots

COL `0x1432352c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eb010` | `GameEventShutdownInteractObjectId::`<br>`~GameEventShutdownInteractObjectId` | - |
| 1 | `0x1403cac50` | `GameEventShutdownInteractObjectId::`<br>`GetTypeName` | yes |
| 2 | `0x1403cad10` | `GameEventShutdownInteractObjectId::vfunc_2` | yes |
| 3 | `0x1403cae60` | `GameEventShutdownInteractObjectId::vfunc_3` | yes |
| 4 | `0x1403caf60` | `GameEventShutdownInteractObjectId::vfunc_4` | yes |
| 5 | `0x1403cb060` | `GameEventShutdownInteractObjectId::OnStart` | yes |
| 6 | `0x1403cb110` | `GameEventShutdownInteractObjectId::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventShutdownInteractObjectId@@6B@`

## GameEventShutdownNoParam

**class** · size 0xf8 (pin) · bases `GameEvent` (source) · vftable `0x142d453f8` · source `src/ms2/commonfiles/gameeventshutdown.h:34` · status partial

RTTI `GameEventShutdownNoParam` · TD `0x143a5bbd8` · 1 RTTI vftables, 10 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xd0 | `int` | `m_nId` | the object kind |
| +0xd8 | `ATL::CAtlArray<unsigned>` | `m_items` | unused by this variant |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x14041d6b0` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x14041d790` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x14041d780` | `virtual void vfunc_2()` |
| 6 | own | `vfunc_6` | `0x14041d7d0` | `virtual void vfunc_6()` |

### Vftable `0x142d453f8` · subobject +0x0 · 10 slots

COL `0x143237fc0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14041e830` | `GameEventShutdownNoParam::`<br>`~GameEventShutdownNoParam` | - |
| 1 | `0x14041d6b0` | `GameEventShutdownNoParam::GetTypeName` | yes |
| 2 | `0x14041d780` | `GameEventShutdownNoParam::vfunc_2` | yes |
| 3 | `0x1402e2190` | `GameEvent::vfunc_3` | yes |
| 4 | `0x1402e21d0` | `GameEvent::vfunc_4` | yes |
| 5 | `0x14041d790` | `GameEventShutdownNoParam::OnStart` | yes |
| 6 | `0x14041d7d0` | `GameEventShutdownNoParam::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventShutdownNoParam@@6B@`

## GameEventShutdownSkillItem

**class** · size 0xe0 (pin) · bases `GameEvent` (source) · vftable `0x142d40818` · source `src/ms2/commonfiles/gameevent.h:1400` · status partial

RTTI `GameEventShutdownSkillItem` · TD `0x143a5ab98` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `std::set<unsigned>` | `m_d0` | the <v itemId> ids of m_68 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403cb750` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403cbad0` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403cb810` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403cb930` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403cba00` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403cbb60` | `virtual void vfunc_6()` |

### Vftable `0x142d40818` · subobject +0x0 · 10 slots

COL `0x1432353e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eb050` | `GameEventShutdownSkillItem::`<br>`~GameEventShutdownSkillItem` | - |
| 1 | `0x1403cb750` | `GameEventShutdownSkillItem::GetTypeName` | yes |
| 2 | `0x1403cb810` | `GameEventShutdownSkillItem::vfunc_2` | yes |
| 3 | `0x1403cb930` | `GameEventShutdownSkillItem::vfunc_3` | yes |
| 4 | `0x1403cba00` | `GameEventShutdownSkillItem::vfunc_4` | yes |
| 5 | `0x1403cbad0` | `GameEventShutdownSkillItem::OnStart` | yes |
| 6 | `0x1403cbb60` | `GameEventShutdownSkillItem::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventShutdownSkillItem@@6B@`

## GameEventShutdownUGCBanner

**class** · size 0xd0 (pin) · bases `GameEvent` (source) · vftable `0x142d40e48` · source `src/ms2/commonfiles/gameevent.h:1412` · status partial

RTTI `GameEventShutdownUGCBanner` · TD `0x143a5af10` · 1 RTTI vftables, 10 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403d1440` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403d1500` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403d14f0` | `virtual void vfunc_2()` |
| 6 | own | `vfunc_6` | `0x1403d1540` | `virtual void vfunc_6()` |

### Vftable `0x142d40e48` · subobject +0x0 · 10 slots

COL `0x143235e00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eb090` | `GameEventShutdownUGCBanner::`<br>`~GameEventShutdownUGCBanner` | - |
| 1 | `0x1403d1440` | `GameEventShutdownUGCBanner::GetTypeName` | yes |
| 2 | `0x1403d14f0` | `GameEventShutdownUGCBanner::vfunc_2` | yes |
| 3 | `0x1402e2190` | `GameEvent::vfunc_3` | yes |
| 4 | `0x1402e21d0` | `GameEvent::vfunc_4` | yes |
| 5 | `0x1403d1500` | `GameEventShutdownUGCBanner::OnStart` | yes |
| 6 | `0x1403d1540` | `GameEventShutdownUGCBanner::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventShutdownUGCBanner@@6B@`

## GameEventShutdownUGCDownload

**class** · size 0xf8 (pin) · bases `GameEventShutdown` (source) · vftable `0x142d457c0` · source `src/ms2/commonfiles/gameeventshutdown.h:82` · status partial

RTTI `GameEventShutdownUGCDownload` · TD `0x143a5be30` · 1 RTTI vftables, 10 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEventShutdown` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x14041e290` | `virtual CStringW GetTypeName(`<br>`)` |
| 3 | own | `vfunc_3` | `0x14041e340` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x14041e390` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |

### Vftable `0x142d457c0` · subobject +0x0 · 10 slots

COL `0x143238640` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14041e8f0` | `GameEventShutdownUGCDownload::`<br>`~GameEventShutdownUGCDownload` | - |
| 1 | `0x14041e290` | `GameEventShutdownUGCDownload::GetTypeName` | yes |
| 2 | `0x14041d540` | `GameEventShutdown::vfunc_2` | yes |
| 3 | `0x14041e340` | `GameEventShutdownUGCDownload::vfunc_3` | yes |
| 4 | `0x14041e390` | `GameEventShutdownUGCDownload::vfunc_4` | yes |
| 5 | `0x14041d580` | `GameEventShutdown::OnStart` | yes |
| 6 | `0x14041d610` | `GameEventShutdown::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventShutdownUGCDownload@@6B@`

## GameEventShutdownUGCUpload

**class** · size 0xf8 (pin) · bases `GameEvent` (source) · vftable `0x142d40870` · source `src/ms2/commonfiles/gameevent.h:1421` · status partial

RTTI `GameEventShutdownUGCUpload` · TD `0x143a5abd0` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `ATL::CAtlArray<`<br>`unsigned>` | `m_d0` | the comma separated ids of<br>m_68 |
| - | `BOOL` | `m_f0` | m_70 as a bool |
| - | `char` | `m_pad_f4[4]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403cbc50` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403cbdb0` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403cbd20` | `virtual void vfunc_2()` |
| 6 | own | `vfunc_6` | `0x1403cbe90` | `virtual void vfunc_6()` |

### Vftable `0x142d40870` · subobject +0x0 · 10 slots

COL `0x143235470` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eb0d0` | `GameEventShutdownUGCUpload::`<br>`~GameEventShutdownUGCUpload` | - |
| 1 | `0x1403cbc50` | `GameEventShutdownUGCUpload::GetTypeName` | yes |
| 2 | `0x1403cbd20` | `GameEventShutdownUGCUpload::vfunc_2` | yes |
| 3 | `0x1402e2190` | `GameEvent::vfunc_3` | yes |
| 4 | `0x1402e21d0` | `GameEvent::vfunc_4` | yes |
| 5 | `0x1403cbdb0` | `GameEventShutdownUGCUpload::OnStart` | yes |
| 6 | `0x1403cbe90` | `GameEventShutdownUGCUpload::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventShutdownUGCUpload@@6B@`

## GameEventSnowman

**class** · size 0xe8 (pin) · bases `GameEvent` (source) · vftable `0x142d40b30` · source `src/ms2/commonfiles/gameevent.h:1434` · status partial

RTTI `GameEventSnowman` · TD `0x143a5ad60` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `MS2Ptr<SnowmanContext>` | `m_d0` |  |
| - | `CStringW` | `m_e0` | m_70 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403cdc40` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403cdf10` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403cdd50` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403cdfe0` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403ce070` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403cdf80` | `virtual void vfunc_6()` |

### Vftable `0x142d40b30` · subobject +0x0 · 10 slots

COL `0x1432358f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eb110` | `GameEventSnowman::~GameEventSnowman` | - |
| 1 | `0x1403cdc40` | `GameEventSnowman::GetTypeName` | yes |
| 2 | `0x1403cdd50` | `GameEventSnowman::vfunc_2` | yes |
| 3 | `0x1403cdfe0` | `GameEventSnowman::vfunc_3` | yes |
| 4 | `0x1403ce070` | `GameEventSnowman::vfunc_4` | yes |
| 5 | `0x1403cdf10` | `GameEventSnowman::OnStart` | yes |
| 6 | `0x1403cdf80` | `GameEventSnowman::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventSnowman@@6B@`

## GameEventStampEvent

**class** · size 0xe8 (pin) · bases `GameEvent` (source) · vftable `0x142d3fdc8` · source `src/ms2/commonfiles/gameevent.h:1449` · status partial

RTTI `GameEventStampEvent` · TD `0x143a5a5a8` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `bool` | `m_d0` | copied to the context<br>(+0x9c);<br>GameEventStampEventChar<br>clears it |
| - | `char` | `m_pad_d1[7]` |  |
| - | `MS2Ptr<`<br>`StampEventContext>` | `m_d8` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403c46e0` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403c4eb0` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403c47c0` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403c4fa0` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403c5010` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403c4f20` | `virtual void vfunc_6()` |

### Vftable `0x142d3fdc8` · subobject +0x0 · 10 slots

COL `0x1432342f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eb150` | `GameEventStampEvent::~GameEventStampEvent` | - |
| 1 | `0x1403c46e0` | `GameEventStampEvent::GetTypeName` | yes |
| 2 | `0x1403c47c0` | `GameEventStampEvent::vfunc_2` | yes |
| 3 | `0x1403c4fa0` | `GameEventStampEvent::vfunc_3` | yes |
| 4 | `0x1403c5010` | `GameEventStampEvent::vfunc_4` | yes |
| 5 | `0x1403c4eb0` | `GameEventStampEvent::OnStart` | yes |
| 6 | `0x1403c4f20` | `GameEventStampEvent::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventStampEvent@@6B@`

## GameEventStampEventChar

**class** · size 0xe8 (pin) · bases `GameEventStampEvent` (source) · vftable `0x142d3fe20` · source `src/ms2/commonfiles/gameevent.h:1463` · status partial

RTTI `GameEventStampEventChar` · TD `0x143a5a5d8` · 1 RTTI vftables, 10 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEventStampEvent` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403c5120` | `virtual CStringW GetTypeName(`<br>`)` |

### Vftable `0x142d3fe20` · subobject +0x0 · 10 slots

COL `0x143234388` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eb190` | `GameEventStampEventChar::`<br>`~GameEventStampEventChar` | - |
| 1 | `0x1403c5120` | `GameEventStampEventChar::GetTypeName` | yes |
| 2 | `0x1403c47c0` | `GameEventStampEvent::vfunc_2` | yes |
| 3 | `0x1403c4fa0` | `GameEventStampEvent::vfunc_3` | yes |
| 4 | `0x1403c5010` | `GameEventStampEvent::vfunc_4` | yes |
| 5 | `0x1403c4eb0` | `GameEventStampEvent::OnStart` | yes |
| 6 | `0x1403c4f20` | `GameEventStampEvent::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventStampEventChar@@6B@`

## GameEventStarShop

**class** · size 0xd8 (pin) · bases `GameEvent` (source) · vftable `0x142d40ad8` · source `src/ms2/commonfiles/gameevent.h:1469` · status partial

RTTI `GameEventStarShop` · TD `0x143a5ad38` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_d0` |  |
| - | `int` | `m_pad_d4` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403cd9d0` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403cdb70` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403cda90` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403cdac0` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403cdb10` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403cdbb0` | `virtual void vfunc_6()` |

### Vftable `0x142d40ad8` · subobject +0x0 · 10 slots

COL `0x143235860` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eb1d0` | `GameEventStarShop::~GameEventStarShop` | - |
| 1 | `0x1403cd9d0` | `GameEventStarShop::GetTypeName` | yes |
| 2 | `0x1403cda90` | `GameEventStarShop::vfunc_2` | yes |
| 3 | `0x1403cdac0` | `GameEventStarShop::vfunc_3` | yes |
| 4 | `0x1403cdb10` | `GameEventStarShop::vfunc_4` | yes |
| 5 | `0x1403cdb70` | `GameEventStarShop::OnStart` | yes |
| 6 | `0x1403cdbb0` | `GameEventStarShop::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventStarShop@@6B@`

## GameEventStringBoard

**class** · size 0xd8 (pin) · bases `GameEvent` (source) · vftable `0x142d459d8` · source `src/ms2/commonfiles/gameeventstringboard.h:12` · status partial

RTTI `GameEventStringBoard` · TD `0x143a5be68` · 1 RTTI vftables, 10 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xd0 | `int` | `m_nId` | the string id FUN_140718200 derives from m_68 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~GameEventStringBoard` | `0x14041edf0` | `virtual`<br>`~GameEventStringBoard(`<br>`) = default` |
| 1 | own | `GetTypeName` | `0x14041e990` | `virtual CStringW`<br>`GetTypeName()` |
| 2 | own | `vfunc_2` | `0x14041ea50` | `virtual void vfunc_2(`<br>`)` |
| 3 | own | `vfunc_3` | `0x14041eaa0` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x14041eb00` | `virtual void vfunc_4(`<br>`Unk_GEIn* in)` |
| 5 | own | `OnStart` | `0x14041eb60` | `virtual void OnStart(`<br>`)` |
| 6 | own | `vfunc_6` | `0x14041eb70` | `virtual void vfunc_6(`<br>`)` |

### Vftable `0x142d459d8` · subobject +0x0 · 10 slots

COL `0x1432386d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14041ee30` | `GameEventStringBoard::~GameEventStringBoard` | yes |
| 1 | `0x14041e990` | `GameEventStringBoard::GetTypeName` | yes |
| 2 | `0x14041ea50` | `GameEventStringBoard::vfunc_2` | yes |
| 3 | `0x14041eaa0` | `GameEventStringBoard::vfunc_3` | yes |
| 4 | `0x14041eb00` | `GameEventStringBoard::vfunc_4` | yes |
| 5 | `0x14041eb60` | `GameEventStringBoard::OnStart` | yes |
| 6 | `0x14041eb70` | `GameEventStringBoard::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventStringBoard@@6B@`

## GameEventStringBoardLink

**class** · size 0xd0 (pin) · bases `GameEvent` (source) · vftable `0x142d45a30` · source `src/ms2/commonfiles/gameeventstringboard.h:32` · status partial

RTTI `GameEventStringBoardLink` · TD `0x143a5be98` · 1 RTTI vftables, 10 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~GameEventStringBoardLink` | `0x14041ee10` | `virtual`<br>`~GameEventStringBoardLink(`<br>`) = default` |
| 1 | own | `GetTypeName` | `0x14041ebe0` | `virtual CStringW`<br>`GetTypeName()` |
| 2 | own | `vfunc_2` | `0x14041ec90` | `virtual void vfunc_2(`<br>`)` |
| 3 | own | `vfunc_3` | `0x14041eca0` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x14041ece0` | `virtual void vfunc_4(`<br>`Unk_GEIn* in)` |
| 5 | own | `OnStart` | `0x14041ed30` | `virtual void OnStart(`<br>`)` |
| 6 | own | `vfunc_6` | `0x14041ed90` | `virtual void vfunc_6(`<br>`)` |

### Vftable `0x142d45a30` · subobject +0x0 · 10 slots

COL `0x143238768` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14041ee70` | `GameEventStringBoardLink::`<br>`~GameEventStringBoardLink` | yes |
| 1 | `0x14041ebe0` | `GameEventStringBoardLink::GetTypeName` | yes |
| 2 | `0x14041ec90` | `GameEventStringBoardLink::vfunc_2` | yes |
| 3 | `0x14041eca0` | `GameEventStringBoardLink::vfunc_3` | yes |
| 4 | `0x14041ece0` | `GameEventStringBoardLink::vfunc_4` | yes |
| 5 | `0x14041ed30` | `GameEventStringBoardLink::OnStart` | yes |
| 6 | `0x14041ed90` | `GameEventStringBoardLink::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventStringBoardLink@@6B@`

## GameEventTimeRunEvent

**class** · size 0xe0 (pin) · bases `GameEvent` (source) · vftable `0x142d3fe78` · source `src/ms2/commonfiles/gameevent.h:1482` · status partial

RTTI `GameEventTimeRunEvent` · TD `0x143a5a608` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `MS2Ptr<TimeRunEventContext>` | `m_d0` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403c5210` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403c5480` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403c52f0` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403c5550` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403c55c0` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403c54f0` | `virtual void vfunc_6()` |

### Vftable `0x142d3fe78` · subobject +0x0 · 10 slots

COL `0x143234420` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eb210` | `GameEventTimeRunEvent::`<br>`~GameEventTimeRunEvent` | - |
| 1 | `0x1403c5210` | `GameEventTimeRunEvent::GetTypeName` | yes |
| 2 | `0x1403c52f0` | `GameEventTimeRunEvent::vfunc_2` | yes |
| 3 | `0x1403c5550` | `GameEventTimeRunEvent::vfunc_3` | yes |
| 4 | `0x1403c55c0` | `GameEventTimeRunEvent::vfunc_4` | yes |
| 5 | `0x1403c5480` | `GameEventTimeRunEvent::OnStart` | yes |
| 6 | `0x1403c54f0` | `GameEventTimeRunEvent::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventTimeRunEvent@@6B@`

## GameEventTrafficOptimizer

**class** · size 0xd0 (pin) · bases `GameEvent` (source) · vftable `0x142d3f798` · source `src/ms2/commonfiles/gameevent.h:1496` · status partial

RTTI `GameEventTrafficOptimizer` · TD `0x143a5a220` · 1 RTTI vftables, 10 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403bfe70` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403bff30` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403bff20` | `virtual void vfunc_2()` |
| 6 | own | `vfunc_6` | `0x1403bff40` | `virtual void vfunc_6()` |
| 9 | own | `vfunc_9` | `0x1403bff50` | `virtual bool vfunc_9(void*`<br>`other)` |

### Vftable `0x142d3f798` · subobject +0x0 · 10 slots

COL `0x1432338c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eb250` | `GameEventTrafficOptimizer::`<br>`~GameEventTrafficOptimizer` | - |
| 1 | `0x1403bfe70` | `GameEventTrafficOptimizer::GetTypeName` | yes |
| 2 | `0x1403bff20` | `GameEventTrafficOptimizer::vfunc_2` | yes |
| 3 | `0x1402e2190` | `GameEvent::vfunc_3` | yes |
| 4 | `0x1402e21d0` | `GameEvent::vfunc_4` | yes |
| 5 | `0x1403bff30` | `GameEventTrafficOptimizer::OnStart` | yes |
| 6 | `0x1403bff40` | `GameEventTrafficOptimizer::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1403bff50` | `GameEventTrafficOptimizer::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventTrafficOptimizer@@6B@`

## GameEventTransferItemBound

**class** · size 0xd8 (pin) · bases `GameEvent` (source) · vftable `0x142d404a8` · source `src/ms2/commonfiles/gameevent.h:1506` · status partial

RTTI `GameEventTransferItemBound` · TD `0x143a5a998` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `bool` | `m_d0` | m_68 (true when unset) |
| - | `char` | `m_pad_d1[7]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403c91f0` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403c93b0` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403c92b0` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403c9300` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403c9350` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403c93e0` | `virtual void vfunc_6()` |

### Vftable `0x142d404a8` · subobject +0x0 · 10 slots

COL `0x143234e40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eb290` | `GameEventTransferItemBound::`<br>`~GameEventTransferItemBound` | - |
| 1 | `0x1403c91f0` | `GameEventTransferItemBound::GetTypeName` | yes |
| 2 | `0x1403c92b0` | `GameEventTransferItemBound::vfunc_2` | yes |
| 3 | `0x1403c9300` | `GameEventTransferItemBound::vfunc_3` | yes |
| 4 | `0x1403c9350` | `GameEventTransferItemBound::vfunc_4` | yes |
| 5 | `0x1403c93b0` | `GameEventTransferItemBound::OnStart` | yes |
| 6 | `0x1403c93e0` | `GameEventTransferItemBound::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventTransferItemBound@@6B@`

## GameEventTreeWatering

**class** · size 0xf8 (pin) · bases `GameEvent` (source) · vftable `0x142d40d98` · source `src/ms2/commonfiles/gameevent.h:1519` · status partial

RTTI `GameEventTreeWatering` · TD `0x143a5aea8` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `MS2Ptr<TreeWateringContext>` | `m_d0` |  |
| - | `MS2Ptr<TreeWatering_TreeStep>` | `m_e0` |  |
| - | `bool` | `m_f0` |  |
| - | `char` | `m_pad_f1[7]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403d0450` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403d06a0` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403d0550` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403d07a0` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403d0810` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403d0720` | `virtual void vfunc_6()` |
| 8 | own | `vfunc_8` | `0x1403d08c0` | `virtual int vfunc_8()` |

### Vftable `0x142d40d98` · subobject +0x0 · 10 slots

COL `0x143235ce0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eb2d0` | `GameEventTreeWatering::`<br>`~GameEventTreeWatering` | - |
| 1 | `0x1403d0450` | `GameEventTreeWatering::GetTypeName` | yes |
| 2 | `0x1403d0550` | `GameEventTreeWatering::vfunc_2` | yes |
| 3 | `0x1403d07a0` | `GameEventTreeWatering::vfunc_3` | yes |
| 4 | `0x1403d0810` | `GameEventTreeWatering::vfunc_4` | yes |
| 5 | `0x1403d06a0` | `GameEventTreeWatering::OnStart` | yes |
| 6 | `0x1403d0720` | `GameEventTreeWatering::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1403d08c0` | `GameEventTreeWatering::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventTreeWatering@@6B@`

## GameEventUgcMapCommendationGM

**class** · size 0xe8 (pin) · bases `GameEvent` (source) · vftable `0x142d40558` · source `src/ms2/commonfiles/gameevent.h:1575` · status partial

RTTI `GameEventUgcMapCommendationGM` · TD `0x143a5aa08` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_d0` | m_68 |
| - | `int` | `m_pad_d4` |  |
| - | `__int64` | `m_d8` | m_70 |
| - | `CStringW` | `m_e0` | m_78 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403c9780` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403c9a70` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403c9880` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403c98f0` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403c9980` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403c9af0` | `virtual void vfunc_6()` |

### Vftable `0x142d40558` · subobject +0x0 · 10 slots

COL `0x143234f60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eb3d0` | `GameEventUgcMapCommendationGM::`<br>`~GameEventUgcMapCommendationGM` | - |
| 1 | `0x1403c9780` | `GameEventUgcMapCommendationGM::GetTypeName` | yes |
| 2 | `0x1403c9880` | `GameEventUgcMapCommendationGM::vfunc_2` | yes |
| 3 | `0x1403c98f0` | `GameEventUgcMapCommendationGM::vfunc_3` | yes |
| 4 | `0x1403c9980` | `GameEventUgcMapCommendationGM::vfunc_4` | yes |
| 5 | `0x1403c9a70` | `GameEventUgcMapCommendationGM::OnStart` | yes |
| 6 | `0x1403c9af0` | `GameEventUgcMapCommendationGM::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventUgcMapCommendationGM@@6B@`

## GameEventUGCMapContractSale

**class** · size 0xd8 (pin) · bases `GameEvent` (source) · vftable `0x142d403a0` · source `src/ms2/commonfiles/gameevent.h:1536` · status partial

RTTI `GameEventUGCMapContractSale` · TD `0x143a5a8f0` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_d0` | the rate (m_68) |
| - | `int` | `m_pad_d4` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403c86c0` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403c8860` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403c8780` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403c87b0` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403c8800` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403c88a0` | `virtual void vfunc_6()` |

### Vftable `0x142d403a0` · subobject +0x0 · 10 slots

COL `0x143234c90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eb310` | `GameEventUGCMapContractSale::`<br>`~GameEventUGCMapContractSale` | - |
| 1 | `0x1403c86c0` | `GameEventUGCMapContractSale::GetTypeName` | yes |
| 2 | `0x1403c8780` | `GameEventUGCMapContractSale::vfunc_2` | yes |
| 3 | `0x1403c87b0` | `GameEventUGCMapContractSale::vfunc_3` | yes |
| 4 | `0x1403c8800` | `GameEventUGCMapContractSale::vfunc_4` | yes |
| 5 | `0x1403c8860` | `GameEventUGCMapContractSale::OnStart` | yes |
| 6 | `0x1403c88a0` | `GameEventUGCMapContractSale::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventUGCMapContractSale@@6B@`

## GameEventUGCMapExtensionSale

**class** · size 0xd8 (pin) · bases `GameEvent` (source) · vftable `0x142d403f8` · source `src/ms2/commonfiles/gameevent.h:1549` · status partial

RTTI `GameEventUGCMapExtensionSale` · TD `0x143a5a928` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_d0` | the rate (m_68) |
| - | `int` | `m_pad_d4` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403c8930` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403c8ad0` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403c89f0` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403c8a20` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403c8a70` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403c8b10` | `virtual void vfunc_6()` |

### Vftable `0x142d403f8` · subobject +0x0 · 10 slots

COL `0x143234d20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eb350` | `GameEventUGCMapExtensionSale::`<br>`~GameEventUGCMapExtensionSale` | - |
| 1 | `0x1403c8930` | `GameEventUGCMapExtensionSale::GetTypeName` | yes |
| 2 | `0x1403c89f0` | `GameEventUGCMapExtensionSale::vfunc_2` | yes |
| 3 | `0x1403c8a20` | `GameEventUGCMapExtensionSale::vfunc_3` | yes |
| 4 | `0x1403c8a70` | `GameEventUGCMapExtensionSale::vfunc_4` | yes |
| 5 | `0x1403c8ad0` | `GameEventUGCMapExtensionSale::OnStart` | yes |
| 6 | `0x1403c8b10` | `GameEventUGCMapExtensionSale::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventUGCMapExtensionSale@@6B@`

## GameEventUGCMapSaleCoupon

**class** · size 0xd8 (pin) · bases `GameEvent` (source) · vftable `0x142d3f588` · source `src/ms2/commonfiles/gameevent.h:1562` · status partial

RTTI `GameEventUGCMapSaleCoupon` · TD `0x143a5a0f0` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_d0` |  |
| - | `int` | `m_pad_d4` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403bea20` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403bebc0` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403beae0` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403beb10` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403beb60` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403bebf0` | `virtual void vfunc_6()` |

### Vftable `0x142d3f588` · subobject +0x0 · 10 slots

COL `0x143233568` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eb390` | `GameEventUGCMapSaleCoupon::`<br>`~GameEventUGCMapSaleCoupon` | - |
| 1 | `0x1403bea20` | `GameEventUGCMapSaleCoupon::GetTypeName` | yes |
| 2 | `0x1403beae0` | `GameEventUGCMapSaleCoupon::vfunc_2` | yes |
| 3 | `0x1403beb10` | `GameEventUGCMapSaleCoupon::vfunc_3` | yes |
| 4 | `0x1403beb60` | `GameEventUGCMapSaleCoupon::vfunc_4` | yes |
| 5 | `0x1403bebc0` | `GameEventUGCMapSaleCoupon::OnStart` | yes |
| 6 | `0x1403bebf0` | `GameEventUGCMapSaleCoupon::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventUGCMapSaleCoupon@@6B@`

## GameEventUpdateString

**class** · size 0xd8 (pin) · bases `GameEvent` (source) · vftable `0x142d3fd70` · source `src/ms2/commonfiles/gameevent.h:1590` · status partial

RTTI `GameEventUpdateString` · TD `0x143a5a578` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CStringW` | `m_d0` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403c4470` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403c4580` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403c4540` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403c45a0` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403c45f0` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403c4590` | `virtual void vfunc_6()` |

### Vftable `0x142d3fd70` · subobject +0x0 · 10 slots

COL `0x143234268` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eb410` | `GameEventUpdateString::`<br>`~GameEventUpdateString` | - |
| 1 | `0x1403c4470` | `GameEventUpdateString::GetTypeName` | yes |
| 2 | `0x1403c4540` | `GameEventUpdateString::vfunc_2` | yes |
| 3 | `0x1403c45a0` | `GameEventUpdateString::vfunc_3` | yes |
| 4 | `0x1403c45f0` | `GameEventUpdateString::vfunc_4` | yes |
| 5 | `0x1403c4580` | `GameEventUpdateString::OnStart` | yes |
| 6 | `0x1403c4590` | `GameEventUpdateString::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventUpdateString@@6B@`

## GameEventUserCondition

**class** · size 0xe0 (pin) · bases `GameEvent` (source) · vftable `0x142d3f270` · source `src/ms2/commonfiles/gameevent.h:1602` · status partial

RTTI `GameEventUserCondition` · TD `0x143a59f48` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_d0` |  |
| - | `int` | `m_pad_d4` |  |
| - | `CStringW` | `m_d8` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403bc620` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403bc870` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403bc6f0` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403bc740` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403bc7b0` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403bc8f0` | `virtual void vfunc_6()` |

### Vftable `0x142d3f270` · subobject +0x0 · 10 slots

COL `0x143233058` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eb450` | `GameEventUserCondition::`<br>`~GameEventUserCondition` | - |
| 1 | `0x1403bc620` | `GameEventUserCondition::GetTypeName` | yes |
| 2 | `0x1403bc6f0` | `GameEventUserCondition::vfunc_2` | yes |
| 3 | `0x1403bc740` | `GameEventUserCondition::vfunc_3` | yes |
| 4 | `0x1403bc7b0` | `GameEventUserCondition::vfunc_4` | yes |
| 5 | `0x1403bc870` | `GameEventUserCondition::OnStart` | yes |
| 6 | `0x1403bc8f0` | `GameEventUserCondition::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventUserCondition@@6B@`

## GameEventUserValue

**class** · size 0x48 (pin) · bases `CPtred` (source) · vftable `0x142d45cd0` · source `src/ms2/commonfiles/gameeventuservalue.h:61` · status partial

RTTI `GameEventUserValue` · TD `0x143a5bef0` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `VariableMap` | `m_variables` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~GameEventUserValue` | `0x140420300` | `virtual`<br>`~GameEventUserValue()`<br>`= default` |
| 1 | own | `OnChanged` | `0x14041fbf0` | `virtual void OnChanged(`<br>`VariablePtr variable)` |

### Vftable `0x142d45cd0` · subobject +0x0 · 2 slots

COL `0x143238878` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1404204b0` | `GameEventUserValue::~GameEventUserValue` | yes |
| 1 | `0x14041fbf0` | `GameEventUserValue::OnChanged` | yes |

Vftable symbol(s): `??_7GameEventUserValue@@6B@`

## GameEventVariable

**class** · size 0x40 (pin) · bases `CPtred` (source) · vftable `0x142d45cc0` · source `src/ms2/commonfiles/gameeventuservalue.h:18` · status partial

RTTI `GameEventVariable` · TD `0x143a5bec8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `Key` | `m_key` |  |
| +0x20 | `CStringW` | `m_value` |  |
| +0x28 | `CMsTime` | `m_time` |  |
| +0x38 | `bool` | `m_dirty` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~GameEventVariable` | `0x140420330` | `virtual`<br>`~GameEventVariable() =`<br>`default` |

### Vftable `0x142d45cc0` · subobject +0x0 · 1 slots

COL `0x1432387f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1404204f0` | `GameEventVariable::~GameEventVariable` | yes |

Vftable symbol(s): `??_7GameEventVariable@@6B@`

*Nested types:* `Key`

## GameEventWorldmapIcon

**class** · size 0xd8 (pin) · bases `GameEvent` (source) · vftable `0x142d402f0` · source `src/ms2/commonfiles/gameevent.h:1616` · status partial

RTTI `GameEventWorldmapIcon` · TD `0x143a5a890` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CStringW` | `m_d0` | m_68 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403c8200` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403c8300` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403c82c0` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403c8320` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403c8370` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403c8310` | `virtual void vfunc_6()` |

### Vftable `0x142d402f0` · subobject +0x0 · 10 slots

COL `0x143234b70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eb490` | `GameEventWorldmapIcon::`<br>`~GameEventWorldmapIcon` | - |
| 1 | `0x1403c8200` | `GameEventWorldmapIcon::GetTypeName` | yes |
| 2 | `0x1403c82c0` | `GameEventWorldmapIcon::vfunc_2` | yes |
| 3 | `0x1403c8320` | `GameEventWorldmapIcon::vfunc_3` | yes |
| 4 | `0x1403c8370` | `GameEventWorldmapIcon::vfunc_4` | yes |
| 5 | `0x1403c8300` | `GameEventWorldmapIcon::OnStart` | yes |
| 6 | `0x1403c8310` | `GameEventWorldmapIcon::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventWorldmapIcon@@6B@`

## HideAndSeek::Info

**class** · size 0x38 (pin) · bases `CPtred` (source) · namespace `HideAndSeek` · vftable `0x142cf1fa0` · source `src/ms2/commonfiles/hideandseek.h:22` · status partial

RTTI `Info::HideAndSeek` · TD `0x143a5c980` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // The hide-and-seek mini game data: HideAndSeek::Info (RTTI .?AVInfo@HideAndSeek@@, 0x38 bytes: one player's round state,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `bool` | `m_18` |  |
| +0x19 | `bool` | `m_19` |  |
| +0x1a | `bool` | `m_1a` |  |
| +0x20 | `__int64` | `m_20` |  |
| +0x28 | `int` | `m_28` |  |
| +0x2c | `int` | `m_2c` | (1 = m_30 follows in the record) |
| +0x30 | `int` | `m_30` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~Info` | `0x14050a1a0` | `virtual ~Info()` |

### Vftable `0x142d52de8` · subobject +0x0 · 1 slots

COL `0x14323a1e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14050bfd0` | `Info::HideAndSeek::~HideAndSeek` | - |

Vftable symbol(s): `??_7Info@CCPetInfoPacket@@6B@`, `??_7Info@HideAndSeek@@6B@`

## HideAndSeek::ObjectData

**class** · size 0x28 (pin) · bases `CCacheData` (source) · namespace `HideAndSeek` · vftable `0x142d52df8` · source `src/ms2/commonfiles/hideandseek.h:54` · status partial

RTTI `ObjectData::HideAndSeek` · TD `0x143a5c9a8` · 1 RTTI vftables, 1 slots · flags: no-fields, rtti-vftables

> // sent and received as a packet record) and HideAndSeek::ObjectData (RTTI .?AVObjectData@HideAndSeek@@, a CCacheData).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CObjectCount<class`<br>`HideAndSeek::`<br>`ObjectData>` | 40 | -1 | 0 | 0 | 64 | - |
| 2 | `CCacheData` | 0 | -1 | 0 | 1 | 64 | yes |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ObjectData` | `0x14050a740` | `virtual ~ObjectData()` |

### Vftable `0x142d52df8` · subobject +0x0 · 1 slots

COL `0x14323a268` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14050c010` | `ObjectData::HideAndSeek::~HideAndSeek` | - |

Vftable symbol(s): `??_7ObjectData@HideAndSeek@@6B@`

## HomeBlockInfo

**class** · size 0x58 (pin) · bases `CPtred` (source) · vftable `0x142d15bc8` · source `src/ms2/commonfiles/commonstruct_wa.h:351` · status full

RTTI `HomeBlockInfo` · TD `0x143a557e0` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64 m_18, m_20,` | `m_28` |  |
| - | `CString` | `m_30` |  |
| - | `unsigned short` | `m_38` | home level (movzx in the exe readers) |
| - | `int m_3c,` | `m_40` |  |
| - | `CString m_48,` | `m_50` |  |

### Vftable `0x142d15bc8` · subobject +0x0 · 1 slots

COL `0x143229b48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14027fff0` | `Unk_ScalarDeletingDtor` | - |

Vftable symbol(s): `??_7HomeBlockInfo@@6B@`

## IBufferCrypter

**class** · size unknown · vftable `0x142cee440` · source `src/ms2/commonfiles/buffercryptmanager.h:15` · status partial

RTTI `IBufferCrypter` · TD `0x143a546c0` · 1 RTTI vftables, 3 slots · 3 recovered slots · flags: size-unknown, no-fields, rtti-vftables

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `Init` | - | `virtual void Init() = 0` |
| 1 | own | `Encrypt` | - | `virtual void Encrypt(BYTE* pBuffer,`<br>`UINT nSize, unsigned* pKey) = 0` |
| 2 | own | `Decrypt` | - | `virtual BOOL Decrypt(BYTE* pBuffer,`<br>`UINT nSize, unsigned* pKey) = 0` |

### Vftable `0x142cee440` · subobject +0x0 · 3 slots

COL `0x143226ce8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

Vftable symbol(s): `??_7IBufferCrypter@@6B@`

## ImageJsonAllocator

**class** · size 0x28 (pin) · vftable unknown · source `src/ms2/commonfiles/imagejson.h:29` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const bool` | `kNeedFree` |  |
| - | `Chunk*` | `m_head` |  |
| - | `size_t` | `m_chunkSize` |  |
| - | `void*` | `m_userBuffer` |  |
| - | `ImageJsonCrtAllocator*` | `m_allocator` |  |
| - | `ImageJsonCrtAllocator*` | `m_ownAllocator` |  |

*Nested types:* `Chunk`

## ImageJsonBuffer

**class** · size 0x30 (pin) · vftable unknown · source `src/ms2/commonfiles/imagejson.h:190` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `ImageJsonStack<ImageJsonCrtAllocator>` | `m_stack` |  |

## ImageJsonCrtAllocator

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/imagejson.h:19` · status partial

flags: size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const bool` | `kNeedFree` |  |

## ImageJsonDocument

**class** · size 0x58 (pin) · bases `ImageJsonValue` (source) · vftable unknown · source `src/ms2/commonfiles/imagejson.h:210` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `ImageJsonStack<ImageJsonAllocator>` | `m_stack` |  |
| - | `const char*` | `m_parseError` |  |
| - | `size_t` | `m_errorOffset` |  |

## ImageJsonReader

**class** · size 0x140 (pin) · vftable unknown · source `src/ms2/commonfiles/imagejson.h:242` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `ImageJsonStack<ImageJsonAllocator>` | `m_stack` |  |
| - | `jmp_buf` | `m_jump` |  |
| - | `const char*` | `m_parseError` |  |
| - | `size_t` | `m_errorOffset` |  |

*Nested types:* `StackStream`

## ImageJsonStack

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/imagejson.h:56` · status partial

flags: size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Allocator*` | `m_allocator` |  |
| - | `Allocator*` | `m_ownAllocator` |  |
| - | `char*` | `m_stack` |  |
| - | `char*` | `m_top` |  |
| - | `char*` | `m_end` |  |
| - | `size_t` | `m_capacity` |  |

## ImageJsonStringStream

**class** · size 0x10 (pin) · vftable unknown · source `src/ms2/commonfiles/imagejson.h:172` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `const char*` | `m_src` |  |
| - | `const char*` | `m_head` |  |

## ImageJsonValue

**class** · size 0x14 (pin) · vftable unknown · source `src/ms2/commonfiles/imagejson.h:106` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned` | `m_flags` |  |

*Nested types:* `Data`

## ImageJsonWriter

**class** · size 0x38 (pin) · vftable unknown · source `src/ms2/commonfiles/imagejson.h:277` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `ImageJsonBuffer&` | `m_output` |  |
| - | `ImageJsonStack<ImageJsonAllocator>` | `m_levels` |  |

*Nested types:* `Level`

## InteriorPointReward

**struct** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142d707f8` · source `src/ms2/commonfiles/masteryinteriortable.h:45` · status full

RTTI `InteriorPointReward` · TD `0x143a60788` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_nPoint` | "housingPoint" |
| - | `unsigned` | `m_nDropBox` | "individualDropBoxId" |
| - | `CStringA` | `m_strIcon` | "icon" |
| - | `CStringA` | `m_strKey` | "stringKey" |

### Vftable `0x142d707f8` · subobject +0x0 · 1 slots

COL `0x143241e38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140664fd0` | `InteriorPointReward::~InteriorPointReward` | - |

Vftable symbol(s): `??_7InteriorPointReward@@6B@`

## ItemAble

**struct** · size 0x8 (pin) · vftable `0x142cef880` · source `src/ms2/commonfiles/itemgift.h:7` · status partial

RTTI `ItemAble` · TD `0x143a549e0` · 1 RTTI vftables, 4 slots · flags: rtti-vftables

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_o18_0` | - | `virtual unsigned int vfunc_o18_0()`<br>`= 0` |
| 1 | own | `vfunc_o18_1` | - | `virtual int vfunc_o18_1() = 0` |
| 2 | own | `vfunc_o18_2` | - | `virtual unsigned int vfunc_o18_2()`<br>`= 0` |
| 3 | own | `vfunc_o18_3` | - | `virtual bool vfunc_o18_3() = 0` |

### Vftable `0x142cef880` · subobject +0x0 · 4 slots

COL `0x143227538` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

Vftable symbol(s): `??_7ItemAble@@6B@`

## ItemBoxEventContext

**class** · size 0x40 (pin) · bases `CPtred` (source) · vftable `0x142d44180` · source `src/ms2/commonfiles/gameeventcontext.h:131` · status full

RTTI `ItemBoxEventContext` · TD `0x143a5b728` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_fieldID` | "fieldID" |
| +0x20 | `CStringW` | `m_title` | "title" |
| +0x28 | `CStringW` | `m_desc` | "desc" |
| +0x30 | `CStringW` | `m_bannerPath` | "bannerPath" |
| +0x38 | `unsigned` | `m_boxItemID` | "boxItemID" |
| - | `int` | `m_3c` |  |

### Vftable `0x142d44180` · subobject +0x0 · 1 slots

COL `0x1432372c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140411e00` | `ItemBoxEventContext::~ItemBoxEventContext` | - |

Vftable symbol(s): `??_7ItemBoxEventContext@@6B@`

## ItemBreakCommon::BreakItem

**class** · size 0x28 (pin) · bases `CPtred` (source) · namespace `ItemBreakCommon` · vftable `0x142d58570` · source `src/ms2/commonfiles/itembreakmanager.h:29` · status partial

RTTI `BreakItem` · TD `0x143a5cf70` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `id` |  |
| - | `int` | `count` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~BreakItem` | - | `virtual ~BreakItem() = default` |

### Vftable `0x142d58570` · subobject +0x0 · 1 slots

COL `0x14323aec0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405350b0` | `BreakItem::ItemBreakCommon::`<br>`~ItemBreakCommon` | - |

Vftable symbol(s): `??_7BreakItem@ItemBreakCommon@@6B@`

## ItemBreakCommon::BreakPreview

**class** · size 0x20 (pin) · bases `CPtred` (source) · namespace `ItemBreakCommon` · vftable `0x142d58580` · source `src/ms2/commonfiles/itembreakmanager.h:36` · status partial

RTTI `BreakPreview` · TD `0x143a5cfa0` · 1 RTTI vftables, 1 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~BreakPreview` | - | `virtual ~BreakPreview() = default` |

### Vftable `0x142d58580` · subobject +0x0 · 1 slots

COL `0x14323af40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405350f0` | `BreakPreview::ItemBreakCommon::`<br>`~ItemBreakCommon` | - |

Vftable symbol(s): `??_7BreakPreview@ItemBreakCommon@@6B@`

## ItemBreakCommon::Unk_PreviewAmount

**struct** · size unknown · namespace `ItemBreakCommon` · vftable unknown · source `src/ms2/commonfiles/itembreakmanager.h:35` · status stub

flags: placeholder-name, size-unknown

## ItemColorEx

**class** · size 0x48 (pin) · bases `CPtred` (source) · vftable `0x142d5c038` · source `src/ms2/commonfiles/itemdata.h:304` · status partial

RTTI `ItemColorEx` · TD `0x143a5d2a8` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nId` |  |
| +0x1c | `int` | `m_nColor` | (default -1) |
| +0x20 | `bool` | `m_bFlag` |  |
| - | `int m_n24, m_n28, m_n2c, m_n30, m_n34,` | `m_n38` |  |
| +0x3c | `int` | `m_aValues[3]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ItemColorEx` | `0x1405524a0` | `virtual ~ItemColorEx() =`<br>`default` |

### Vftable `0x142d5c038` · subobject +0x0 · 1 slots

COL `0x14323b910` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140552ae0` | `ItemColorEx::~ItemColorEx` | yes |

Vftable symbol(s): `??_7ItemColorEx@@6B@`

## ItemDropContext

**struct** · size 0x38 (pin) · vftable unknown · source `src/ms2/commonfiles/itemdroptable.h:350` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_unk_00` |  |
| +0x04 | `int` | `m_job` |  |
| +0x08 | `int` | `m_gender` | (2: any) |
| +0x0c | `int` | `m_mapId` |  |
| +0x10 | `bool` | `m_isOwner` |  |
| +0x14 | `int` | `m_level` |  |
| +0x18 | `int` | `m_userLevel` |  |
| +0x1c | `int` | `m_rankArg` |  |
| +0x20 | `bool` | `m_isAssist` |  |
| +0x24 | `float` | `m_dropRate` |  |
| +0x28 | `bool` | `m_serverDrop` |  |
| +0x30 | `ItemDropFilter*` | `m_pFilter` |  |

## ItemDropCount

**struct** · size 0x8 (pin) · vftable unknown · source `src/ms2/commonfiles/itemdroptable.h:122` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned` | `m_min` |  |
| - | `unsigned` | `m_max` |  |

## ItemDropData

**class** · size 0x80 (pin) · bases `CPtred` (source) · vftable `0x142d24a60` · source `src/ms2/commonfiles/itemdroptable.h:161` · status partial

RTTI `ItemDropData` · TD `0x143a56798` · 1 RTTI vftables, 5 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_itemID` |  |
| +0x1c | `unsigned` | `m_itemID2` |  |
| +0x20 | `unsigned` | `m_weight` |  |
| +0x24 | `bool` | `m_assistBonus` |  |
| +0x28 | `int` | `m_uiItemRank` |  |
| +0x2c | `bool` | `m_constraintsQuest` |  |
| +0x30 | `int` | `m_enchantLevel` |  |
| +0x34 | `unsigned` | `m_socketDataID` |  |
| +0x38 | `bool` | `m_tradableCountDeduction` |  |
| +0x39 | `bool` | `m_isBindCharacter` |  |
| +0x3a | `bool` | `m_rePackingLimitCountDeduction` |  |
| +0x3b | `bool` | `m_disableBreak` |  |
| +0x3c | `bool` | `m_showIconOnGachaUI` |  |
| +0x40 | `std::set<unsigned>` | `m_mapDependency` |  |
| +0x50 | `ItemDropCount` | `m_count` | minCount/maxCount |
| +0x58 | `ItemDropPicker<`<br>`ItemDropGrade>` | `m_grade` | grade/gradeProbability |
| +0x70 | `MS2Ptr<`<br>`ItemDropItemLife>` | `m_itemLife` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `Load` | - | `virtual bool Load(Unk_140165cf0*`<br>`pElem)` |
| 1 | own | `GetTypeName` | - | `virtual CString GetTypeName()` |
| 2 | own | `GetDropRank` | - | `virtual int GetDropRank(int nArg,`<br>`int nLevel, bool bAssist)` |
| 3 | own | `PickGrade` | - | `virtual int PickGrade()` |

### Vftable `0x142d24a60` · subobject +0x0 · 5 slots

COL `0x14322ba70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403026e0` | `ItemDropData::~ItemDropData` | - |
| 1 | `0x1402e6d60` | `ItemDropData::Load` | yes |
| 2 | `0x1402e7180` | `ItemDropData::GetTypeName` | yes |
| 3 | `0x1402e75d0` | `ItemDropData::GetDropRank` | yes |
| 4 | `0x1402e7670` | `ItemDropData::PickGrade` | yes |

Vftable symbol(s): `??_7ItemDropData@@6B@`

## ItemDropDataGlobal

**class** · size 0x88 (pin) · bases `ItemDropData` (source) · vftable `0x142d24a90` · source `src/ms2/commonfiles/itemdroptable.h:219` · status partial

RTTI `ItemDropDataGlobal` · TD `0x143a567c0` · 1 RTTI vftables, 5 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ItemDropData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x80 | `unsigned` | `m_minLevel` |  |
| +0x84 | `unsigned` | `m_maxLevel` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `Load` | - | `virtual bool Load(Unk_140165cf0*`<br>`pElem)` |
| 1 | own | `GetTypeName` | - | `virtual CString GetTypeName()` |

### Vftable `0x142d24a90` · subobject +0x0 · 5 slots

COL `0x14322baf0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140302720` | `ItemDropDataGlobal::~ItemDropDataGlobal` | - |
| 1 | `0x1402e7750` | `ItemDropDataGlobal::Load` | yes |
| 2 | `0x1402e77d0` | `ItemDropDataGlobal::GetTypeName` | yes |
| 3 | `0x1402e75d0` | `ItemDropData::GetDropRank` | yes |
| 4 | `0x1402e7670` | `ItemDropData::PickGrade` | yes |

Vftable symbol(s): `??_7ItemDropDataGlobal@@6B@`

## ItemDropDataIndividual

**class** · size 0x90 (pin) · bases `ItemDropData` (source) · vftable `0x142d24ac0` · source `src/ms2/commonfiles/itemdroptable.h:233` · status partial

RTTI `ItemDropDataIndividual` · TD `0x143a567f0` · 1 RTTI vftables, 5 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ItemDropData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x80 | `unsigned` | `m_properJobWeight` |  |
| +0x84 | `unsigned` | `m_imProperJobWeight` |  |
| +0x88 | `bool` | `m_isAnnounce` |  |
| +0x8c | `ItemDropTooltip` | `m_showTooltip` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `Load` | - | `virtual bool Load(Unk_140165cf0*`<br>`pElem)` |
| 1 | own | `GetTypeName` | - | `virtual CString GetTypeName()` |

### Vftable `0x142d24ac0` · subobject +0x0 · 5 slots

COL `0x14322bb78` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140302760` | `ItemDropDataIndividual::`<br>`~ItemDropDataIndividual` | - |
| 1 | `0x1402e78f0` | `ItemDropDataIndividual::Load` | yes |
| 2 | `0x1402e79b0` | `ItemDropDataIndividual::GetTypeName` | yes |
| 3 | `0x1402e75d0` | `ItemDropData::GetDropRank` | yes |
| 4 | `0x1402e7670` | `ItemDropData::PickGrade` | yes |

Vftable symbol(s): `??_7ItemDropDataIndividual@@6B@`

## ItemDropEffect

**class** · size 0x88 (pin) · bases `CPtred` (source) · vftable `0x142d5c028` · source `src/ms2/commonfiles/itemdata.h:277` · status partial

RTTI `ItemDropEffect` · TD `0x143a5d280` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `typeID` |  |
| +0x1c | `float` | `unknown1c` | (default 50.0) |
| +0x20 | `float` | `scale` |  |
| +0x24 | `float` | `getAniSpeed` |  |
| +0x28 | `float` | `dropAniSpeed` |  |
| +0x2c | `float` | `beAniSpeed` |  |
| +0x30 | `float` | `shadowBias` |  |
| +0x34 | `float` | `shadowScale` |  |
| +0x38 | `float` | `bounceHeight` | (default 30.0) |
| +0x3c | `float` | `bouncePeriod` |  |
| +0x40 | `efd::Point3` | `getAni` |  |
| +0x4c | `efd::Point3` | `dropAni` |  |
| +0x58 | `efd::Point3` | `beAni` |  |
| - | `int` | `unknown64` |  |
| +0x68 | `CString` | `beEffect` |  |
| +0x70 | `CString` | `assetName` |  |
| +0x78 | `CString` | `dropSoundID` |  |
| +0x80 | `CString` | `getSoundID` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ItemDropEffect` | `0x1405524c0` | `virtual ~ItemDropEffect(`<br>`) = default` |

### Vftable `0x142d5c028` · subobject +0x0 · 1 slots

COL `0x14323b890` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140552b20` | `ItemDropEffect::~ItemDropEffect` | yes |

Vftable symbol(s): `??_7ItemDropEffect@@6B@`

## ItemDropFilter

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/itemdroptable.h:155` · status partial

flags: size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `Accept` | - | `virtual bool Accept(ItemDropData* pData)`<br>`= 0` |

## ItemDropGlobalBox

**class** · size 0x48 (pin) · bases `CPtred` (source) · vftable `0x142d24b00` · source `src/ms2/commonfiles/itemdroptable.h:267` · status full

RTTI `ItemDropGlobalBox` · TD `0x143a56850` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_unk_18` |  |
| +0x20 | `std::map<int,`<br>`ItemDropPicker<int>`<br>`>` | `m_dropCount` | keyed by the drop rate<br>in percent |
| +0x30 | `unsigned` | `m_dropGroupIDs` |  |
| +0x34 | `bool` | `m_isOwnerDrop` |  |
| +0x38 | `unsigned` | `m_minLevel` |  |
| +0x3c | `unsigned` | `m_maxLevel` |  |
| +0x40 | `int` | `m_continentCondition` |  |
| +0x44 | `ItemDropMapType` | `m_mapTypeCondition` |  |

### Vftable `0x142d24b00` · subobject +0x0 · 1 slots

COL `0x14322bc80` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403027a0` | `ItemDropGlobalBox::~ItemDropGlobalBox` | - |

Vftable symbol(s): `??_7ItemDropGlobalBox@@6B@`

## ItemDropGlobalBoxGroup

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142d24b10` · source `src/ms2/commonfiles/itemdroptable.h:293` · status full

RTTI `ItemDropGlobalBoxGroup` · TD `0x143a56878` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_dropBoxID` |  |
| +0x20 | `std::vector<MS2Ptr<ItemDropGlobalBox>>` | `m_boxes` |  |

### Vftable `0x142d24b10` · subobject +0x0 · 1 slots

COL `0x14322bd00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403027e0` | `ItemDropGlobalBoxGroup::`<br>`~ItemDropGlobalBoxGroup` | - |

Vftable symbol(s): `??_7ItemDropGlobalBoxGroup@@6B@`

## ItemDropGlobalGroup

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142d24af0` · source `src/ms2/commonfiles/itemdroptable.h:252` · status full

RTTI `ItemDropGlobalGroup` · TD `0x143a56820` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_dropGroupID` |  |
| +0x20 | `std::vector<MS2Ptr<ItemDropDataGlobal>`<br>`>` | `m_items` |  |

### Vftable `0x142d24af0` · subobject +0x0 · 1 slots

COL `0x14322bc00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140302820` | `ItemDropGlobalGroup::~ItemDropGlobalGroup` | - |

Vftable symbol(s): `??_7ItemDropGlobalGroup@@6B@`

## ItemDropIndividualBox

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142d24b30` · source `src/ms2/commonfiles/itemdroptable.h:334` · status full

RTTI `ItemDropIndividualBox` · TD `0x143a56948` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `std::vector<MS2Ptr<`<br>`ItemDropIndividualGroup>>` | `m_groups` |  |
| +0x30 | `unsigned` | `m_dropBoxID` |  |
| +0x34 | `unsigned` | `m_probVer` |  |

### Vftable `0x142d24b30` · subobject +0x0 · 1 slots

COL `0x14322bf78` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140302860` | `ItemDropIndividualBox::`<br>`~ItemDropIndividualBox` | - |

Vftable symbol(s): `??_7ItemDropIndividualBox@@6B@`

## ItemDropIndividualGroup

**class** · size 0x78 (pin) · bases `CPtred` (source) · vftable `0x142d24b20` · source `src/ms2/commonfiles/itemdroptable.h:307` · status partial

RTTI `ItemDropIndividualGroup` · TD `0x143a568a8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_dropGroupID` |  |
| +0x20 | `ItemDropPicker<int>` | `m_dropCount` | dropCount/dropCountProbability |
| +0x38 | `ItemDropPicker<`<br>`ItemDropDataIndividual*>` | `m_dataPicker` |  |
| +0x50 | `std::vector<`<br>`MS2Ptr<`<br>`ItemDropDataIndividual>`<br>`>` | `m_items` |  |
| +0x68 | `unsigned` | `m_dropGroupMinLevel` |  |
| +0x6c | `unsigned` | `m_smartDropRate` |  |
| +0x70 | `bool` | `m_isApplySmartGenderDrop` |  |
| +0x71 | `bool` | `m_serverDrop` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ItemDropIndividualGroup` | - | `virtual`<br>`~ItemDropIndividualGroup(`<br>`)` |

### Vftable `0x142d24b20` · subobject +0x0 · 1 slots

COL `0x14322bd80` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403028a0` | `ItemDropIndividualGroup::`<br>`~ItemDropIndividualGroup` | yes |

Vftable symbol(s): `??_7ItemDropIndividualGroup@@6B@`

## ItemDropItemLife

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142d15b70` · source `src/ms2/commonfiles/commonstruct_wa.h:254` · status full

RTTI `ItemDropItemLife` · TD `0x143a55720` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int m_type,` | `m_value` |  |
| - | `CMsTime` | `m_time` |  |

### Vftable `0x142d15b70` · subobject +0x0 · 1 slots

COL `0x143229948` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402800b0` | `FUN_1402800b0` | - |

Vftable symbol(s): `??_7ItemDropItemLife@@6B@`

## ItemDropPicker

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/itemdroptable.h:26` · status partial

flags: assumed-names, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `std::map<unsigned, Entry>` | `m_entries` |  |
| - | `unsigned` | `m_total` |  |

*Nested types:* `Entry`

## ItemDropResult

**class** · size 0x70 (pin) · bases `ItemAble`, `CPtred` (source) · vftable `0x142d24b40` (base subobject) · source `src/ms2/commonfiles/itemdroptable.h:371` · status partial

RTTI `ItemDropResult` · TD `0x143a56978` · 2 RTTI vftables, 5 slots · flags: vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ItemAble` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CPtred` | 8 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `unsigned` | `m_itemId` |  |
| +0x24 | `unsigned` | `m_count` |  |
| +0x28 | `unsigned` | `m_maxCount` |  |
| +0x2c | `bool` | `m_bAnnounce` |  |
| +0x30 | `int` | `m_enchant` |  |
| +0x34 | `unsigned` | `m_socketDataId` |  |
| +0x38 | `int` | `m_tooltip` |  |
| +0x3c | `bool` | `m_tradableCountDeduction` |  |
| +0x3d | `bool` | `m_rePackingLimitCountDeduction` |  |
| +0x3e | `bool` | `m_isBindCharacter` |  |
| +0x3f | `bool` | `m_disableBreak` |  |
| +0x40 | `bool` | `m_bServerDrop` |  |
| +0x41 | `bool` | `m_showIconOnGachaUI` |  |
| +0x44 | `unsigned` | `m_weight` |  |
| +0x48 | `unsigned` | `m_totalWeight` |  |
| +0x4c | `unsigned` | `m_groupId` |  |
| +0x50 | `bool` | `m_smartGender` |  |
| +0x58 | `MS2Ptr<ItemDropItemLife>` | `m_itemLife` |  |
| +0x68 | `int` | `m_rank` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_o18_0` | - | `virtual unsigned int vfunc_o18_0()` |
| 1 | own | `vfunc_o18_1` | - | `virtual int vfunc_o18_1()` |
| 2 | own | `vfunc_o18_2` | - | `virtual unsigned int vfunc_o18_2()` |
| 3 | own | `vfunc_o18_3` | - | `virtual bool vfunc_o18_3()` |

### Vftable `0x142d24b40` · subobject +0x0 · 4 slots

COL `0x14322bff8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402e9600` | `ItemDropResult::vfunc_o18_0` | yes |
| 1 | `0x1402e9620` | `ItemDropResult::vfunc_o18_1` | yes |
| 2 | `0x1402e9640` | `ItemDropResult::vfunc_o18_2` | yes |
| 3 | `0x1402e9660` | `ItemDropResult::vfunc_o18_3` | yes |

### Vftable `0x142d24b68` · subobject +0x8 · 1 slots

COL `0x14322c080` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140302328` | `ItemDropResult::~ItemDropResult` | - |

Vftable symbol(s): `??_7ItemDropResult@@6BItemAble@@@`, `??_7ItemDropResult@@6BCPtred@@@`

## ItemDropTable

**class** · size 0x110 (pin) · bases `TSingleton<ItemDropTable>`, `CValidData<ItemDropTable>` (source) · vftable `0x142d24b98` (base subobject) · source `src/ms2/commonfiles/itemdroptable.h:434` · status partial

RTTI `ItemDropTable` · TD `0x143a56770` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // itemdroptable.h - the item drop tables (RTTI .?AVItemDropTable@@ and the ItemDrop* data classes). The class names

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`ItemDropTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`ItemDropTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` |  |
| +0x10 | `std::unordered_map<unsigned,`<br>`MS2Ptr<ItemDropGlobalGroup>>` | `m_globalGroups` |  |
| +0x50 | `std::unordered_map<unsigned,`<br>`MS2Ptr<ItemDropGlobalBoxGroup>>` | `m_globalBoxes` |  |
| +0x90 | `std::unordered_map<unsigned,`<br>`MS2Ptr<ItemDropIndividualBox>>` | `m_individualBoxes` |  |
| +0xd0 | `CLockCriticalSection` | `m_lock` |  |
| - | `std::map<unsigned long, bool>` | `m_unk_100` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ItemDropTable` | - | `virtual ~ItemDropTable()` |

### Vftable `0x142d24b98` · subobject +0x0 · 1 slots

COL `0x14322be00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140302920` | `ItemDropTable::~ItemDropTable` | yes |

### Vftable `0x142d24ba8` · subobject +0x8 · 1 slots

COL `0x14322bf50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140302334` | `ItemDropTable::~ItemDropTable` | yes |

Vftable symbol(s): `??_7ItemDropTable@@6B?$TSingleton@VItemDropTable@@@@@`, `??_7ItemDropTable@@6B?$CValidData@VItemDropTable@@@@@`

## ItemDummyInfo

**struct** · size 0x38 (pin) · vftable unknown · source `src/ms2/commonfiles/dungeonmatch.h:13` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `gender` |  |
| +0x08 | `CString` | `sequence` |  |
| +0x10 | `CString` | `targetnode` |  |
| +0x18 | `efd::Point3` | `rotation` |  |
| +0x24 | `efd::Point3` | `translation` |  |
| +0x30 | `float` | `step` |  |
| +0x34 | `bool` | `worldmode` |  |
| +0x35 | `bool` | `worldlerp` |  |

## ItemEntity

**struct** · size 0x30 (pin) · bases `CPtred`, `ItemAble` (source) · vftable `0x142cef8a8` (base subobject) · source `src/ms2/commonfiles/itemgift.h:13` · status partial

RTTI `ItemEntity` · TD `0x143a54a00` · 2 RTTI vftables, 7 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `ItemAble` | 24 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `unsigned int` | `m_itemId` |  |
| +0x24 | `unsigned int` | `m_count` |  |
| - | `int` | `m_rank` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ItemEntity` | `0x1401dc170` | `virtual ~ItemEntity() =`<br>`default` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1(CStringW)` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2(void*)` |
| 3 | own | `vfunc_o18_0` | - | `virtual unsigned int`<br>`vfunc_o18_0()` |
| 4 | own | `vfunc_o18_1` | - | `virtual int vfunc_o18_1()` |
| 5 | own | `vfunc_o18_2` | - | `virtual unsigned int`<br>`vfunc_o18_2()` |
| 6 | own | `vfunc_o18_3` | - | `virtual bool vfunc_o18_3()` |

### Vftable `0x142cef8a8` · subobject +0x0 · 3 slots

COL `0x1432275b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401dc6b0` | `ItemEntity::~ItemEntity` | yes |
| 1 | `0x14026ad60` | `ItemEntity::vfunc_1` | yes |
| 2 | `0x14026ae40` | `ItemEntity::vfunc_2` | yes |

### Vftable `0x142cef8c8` · subobject +0x18 · 4 slots

COL `0x143227660` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14026af70` | `ItemEntity::vfunc_o18_0` | yes |
| 1 | `0x14026af90` | `ItemEntity::vfunc_o18_1` | yes |
| 2 | `0x14026afb0` | `ItemEntity::vfunc_o18_2` | yes |
| 3 | `0x14026afd0` | `ItemEntity::vfunc_o18_3` | yes |

Vftable symbol(s): `??_7ItemEntity@@6BCPtred@@@`, `??_7ItemEntity@@6BItemAble@@@`

## ItemGachaBoxTable

**class** · size 0x18 (pin) · bases `TSingleton<ItemGachaBoxTable>` (source) · vftable `0x142d61e10` · source `src/ms2/commonfiles/itemgachaboxtable.h:57` · status partial

RTTI `ItemGachaBoxTable` · TD `0x143a5e170` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // The table. RTTI ItemGachaBoxTable, 0x18 bytes; vftable 0x142d61e10; the map is cleared and refilled by the loader.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`ItemGachaBoxTable>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `std::map<int, GachaBoxDataPtr>` | `m_map` | randomBoxID -> box |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ItemGachaBoxTable` | `0x14059de60` | `virtual`<br>`~ItemGachaBoxTable()` |

### Vftable `0x142d61e10` · subobject +0x0 · 1 slots

COL `0x14323d3a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405a1f90` | `ItemGachaBoxTable::~ItemGachaBoxTable` | yes |

Vftable symbol(s): `??_7ItemGachaBoxTable@@6B@`

## ItemGift

**struct** · size 0x30 (pin) · bases `ItemEntity` (source) · vftable `0x142d63c10` (base subobject) · source `src/ms2/commonfiles/itemgift.h:38` · status partial

RTTI `ItemGift` · TD `0x143a57158` · 2 RTTI vftables, 8 slots · flags: vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ItemEntity` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `ItemAble` | 24 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `ValidateItem` | - | `virtual int ValidateItem(CString&)` |
| 1 | own | `vfunc_o18_1` | - | `virtual int vfunc_o18_1()` |

### Vftable `0x142d63c10` · subobject +0x0 · 4 slots

COL `0x14323e368` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405b3ea0` | `ItemGift::~ItemGift` | - |
| 1 | `0x14026ad60` | `ItemEntity::vfunc_1` | yes |
| 2 | `0x14026ae40` | `ItemEntity::vfunc_2` | yes |
| 3 | `0x1405b3930` | `ItemGift::ValidateItem` | yes |

### Vftable `0x142d63c38` · subobject +0x18 · 4 slots

COL `0x14323e390` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14026af70` | `ItemEntity::vfunc_o18_0` | yes |
| 1 | `0x1405b3ab0` | `ItemGift::vfunc_o18_1` | yes |
| 2 | `0x14026afb0` | `ItemEntity::vfunc_o18_2` | yes |
| 3 | `0x14026afd0` | `ItemEntity::vfunc_o18_3` | yes |

Vftable symbol(s): `??_7ItemGift@@6BCPtred@@@`, `??_7ItemGift@@6BItemAble@@@`

## ItemGiftPcBang

**struct** · size 0x38 (pin) · bases `ItemGift` (source) · vftable `0x142d63c60` (base subobject) · source `src/ms2/commonfiles/itemgift.h:44` · status partial

RTTI `ItemGiftPcBang` · TD `0x143a5e670` · 2 RTTI vftables, 11 slots · flags: vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ItemGift` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `ItemEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `ItemAble` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `unsigned int` | `m_giftId` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4(void*)` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5(Unk_GiftOutput&)` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6(Unk_GiftInput&)` |

### Vftable `0x142d63c60` · subobject +0x0 · 7 slots

COL `0x14323e3b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405b3ee0` | `ItemGiftPcBang::~ItemGiftPcBang` | - |
| 1 | `0x14026ad60` | `ItemEntity::vfunc_1` | yes |
| 2 | `0x14026ae40` | `ItemEntity::vfunc_2` | yes |
| 3 | `0x1405b3930` | `ItemGift::ValidateItem` | yes |
| 4 | `0x1405b3b70` | `ItemGiftPcBang::vfunc_4` | yes |
| 5 | `0x1405b3bc0` | `ItemGiftPcBang::vfunc_5` | yes |
| 6 | `0x1405b3c00` | `ItemGiftPcBang::vfunc_6` | yes |

### Vftable `0x142d63ca0` · subobject +0x18 · 4 slots

COL `0x14323e450` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14026af70` | `ItemEntity::vfunc_o18_0` | yes |
| 1 | `0x1405b3ab0` | `ItemGift::vfunc_o18_1` | yes |
| 2 | `0x14026afb0` | `ItemEntity::vfunc_o18_2` | yes |
| 3 | `0x14026afd0` | `ItemEntity::vfunc_o18_3` | yes |

Vftable symbol(s): `??_7ItemGiftPcBang@@6BCPtred@@@`, `??_7ItemGiftPcBang@@6BItemAble@@@`

## ItemModelData

**class** · size 0xe0 (pin) · bases `CCacheData` (source) · vftable `0x142d5c078` · source `src/ms2/commonfiles/itemdata.h:223` · status full

RTTI `ItemModelData` · TD `0x143a5d348` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CCacheData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_nUnk28` |  |
| +0x30 | `std::vector<ModelGroup>` | `groups` |  |
| +0x48 | `ItemModelHead` | `head` |  |
| +0x98 | `std::vector<CString>` | `names98` |  |
| +0xb0 | `std::vector<CString>` | `namesB0` |  |
| +0xc8 | `MS2Ptr<CharacterDecalData>` | `resource` |  |
| +0xd8 | `CStringW` | `name` |  |

### Vftable `0x142d5c078` · subobject +0x0 · 1 slots

COL `0x14323bb10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140552ba0` | `ItemModelData::~ItemModelData` | - |

Vftable symbol(s): `??_7ItemModelData@@6B@`

## ItemModelHead

**struct** · size 0x50 (pin) · vftable unknown · source `src/ms2/commonfiles/itemdata.h:191` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `MS2Ptr<MsTransform>` | `handle` | <capTransform> |
| +0x10 | `bool` | `flag10` | "color" |
| +0x11 | `bool` | `flag11` | more than one default colour<br>index |
| +0x14 | `unsigned` | `unknown14` | "colorPalette" |
| +0x18 | `std::vector<int>` | `ids` | "defaultColorIndex" |
| +0x30 | `std::vector<int>` | `unknown30` | "colorDelay" |
| +0x48 | `bool` | `scale` | "scale" |
| +0x49 | `bool` | `rotation` | "rotation" |
| +0x4a | `bool` | `translation` | "translation" |
| +0x4b | `bool` | `capAttach` | "capAttach" |
| - | `int` | `unknown4c` |  |

## ItemOptionConstant

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142d67708` · source `src/ms2/commonfiles/itemoptiondata.h:153` · status full

RTTI `ItemOptionConstant` · TD `0x143a5ebd0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_n18` |  |
| +0x1c | `int` | `m_nGrade` | "grade" |
| +0x20 | `std::vector<MS2Ptr<ItemOptionValue> >` | `m_vValues` |  |

### Vftable `0x142d67708` · subobject +0x0 · 1 slots

COL `0x14323f378` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405eb0a0` | `ItemOptionConstant::~ItemOptionConstant` | - |

Vftable symbol(s): `??_7ItemOptionConstant@@6B@`

## ItemOptionRandom

**class** · size 0x48 (pin) · bases `CPtred` (source) · vftable `0x142d67728` · source `src/ms2/commonfiles/itemoptiondata.h:268` · status full

RTTI `ItemOptionRandom` · TD `0x143a5ec30` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nCode` | "code" |
| +0x1c | `int` | `m_nProbVer` | "probVer" |
| +0x20 | `ItemOptionStatGroup` | `m_eStatGroup` | "statGroup" |
| +0x24 | `int` | `m_nLevelGroupId` | "levelGroupID" |
| +0x28 | `bool` | `m_bRarePickOne` | "isRarePickOne" |
| +0x2c | `int` | `m_nPickCount` | "pickCount" |
| +0x30 | `std::vector<MS2Ptr<`<br>`ItemOptionValueRandom> >` | `m_vValues` |  |

### Vftable `0x142d67728` · subobject +0x0 · 1 slots

COL `0x14323f478` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405eb0e0` | `ItemOptionRandom::~ItemOptionRandom` | - |

Vftable symbol(s): `??_7ItemOptionRandom@@6B@`

## ItemOptionRandomContext

**class** · size 0x58 (pin) · bases `CPtred` (source) · vftable `0x142d67738` · source `src/ms2/commonfiles/itemoptiondata.h:103` · status full

RTTI `ItemOptionRandomContext` · TD `0x143a5eb48` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nType` | which table value<br>FUN_1405d2800 reads (1, 2<br>or other) |
| +0x20 | `MS2Ptr<CItemOption>` | `m_spOption` |  |
| +0x30 | `MS2Ptr<Unk_1405e74c0>` | `m_spTarget` |  |
| +0x40 | `MS2Ptr<ItemOptionRandom>` | `m_spRandom` |  |
| +0x50 | `int` | `m_n50` |  |

### Vftable `0x142d67738` · subobject +0x0 · 1 slots

COL `0x14323f1f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405eb120` | `ItemOptionRandomContext::`<br>`~ItemOptionRandomContext` | - |

Vftable symbol(s): `??_7ItemOptionRandomContext@@6B@`

## ItemOptionValue

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142d676c8` · source `src/ms2/commonfiles/itemoptiondata.h:28` · status partial

RTTI `ItemOptionValue` · TD `0x143a5eb78` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nValue` | "value" |
| +0x1c | `int` | `m_nStat` |  |
| +0x20 | `unsigned` | `m_nSpecial` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | - | `virtual int vfunc_1(unsigned nItemId,`<br>`int nRank)` |

### Vftable `0x142d676c8` · subobject +0x0 · 2 slots

COL `0x14323f270` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405eb160` | `ItemOptionValue::~ItemOptionValue` | - |
| 1 | `0x1405ce570` | `ItemOptionValue::vfunc_1` | yes |

Vftable symbol(s): `??_7ItemOptionValue@@6B@`

## ItemOptionValueRandom

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142d676f8` · source `src/ms2/commonfiles/itemoptiondata.h:130` · status full

RTTI `ItemOptionValueRandom` · TD `0x143a5eb18` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nStat` |  |
| +0x1c | `unsigned` | `m_nSpecial` |  |
| +0x20 | `int` | `m_nStatId` | "statID" |
| +0x24 | `int` | `m_nWeight` | "weight" |

### Vftable `0x142d676f8` · subobject +0x0 · 1 slots

COL `0x14323f170` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405eb1a0` | `ItemOptionValueRandom::`<br>`~ItemOptionValueRandom` | - |

Vftable symbol(s): `??_7ItemOptionValueRandom@@6B@`

## ItemOptionValueRef

**class** · size 0x30 (pin) · bases `ItemOptionValue` (source) · vftable `0x142d676e0` · source `src/ms2/commonfiles/itemoptiondata.h:51` · status partial

RTTI `ItemOptionValueRef` · TD `0x143a5eba0` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ItemOptionValue` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `unsigned` | `m_nLuaIndex` | "luaIndex" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | - | `virtual int vfunc_1(unsigned nItemId,`<br>`int nRank)` |

### Vftable `0x142d676e0` · subobject +0x0 · 2 slots

COL `0x14323f2f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405eb1e0` | `ItemOptionValueRef::~ItemOptionValueRef` | - |
| 1 | `0x1405cf1e0` | `ItemOptionValueRef::vfunc_1` | yes |

Vftable symbol(s): `??_7ItemOptionValueRef@@6B@`

## ItemOptionVariationData

**class** · size 0x58 (pin) · bases `CPtred` (source) · vftable `0x142d67718` · source `src/ms2/commonfiles/itemoptiondata.h:245` · status full

RTTI `ItemOptionVariationData` · TD `0x143a5ec00` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nId` | "id" |
| +0x1c | `int` | `m_nProbVer` | "probVer" |
| +0x20 | `SAType` | `m_eName` | "name" |
| +0x24 | `int` | `m_nHighStat` | "highStat" |
| +0x28 | `std::vector<std::pair<int,`<br>`unsigned> >` | `m_vStats` | <v stat weight> |
| +0x40 | `Unk_ItemOptionStatPicker` | `m_picker` |  |

### Vftable `0x142d67718` · subobject +0x0 · 1 slots

COL `0x14323f3f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405eb220` | `ItemOptionVariationData::`<br>`~ItemOptionVariationData` | - |

Vftable symbol(s): `??_7ItemOptionVariationData@@6B@`

## IUgcProxy

**class** · size 0x18 (pin) · bases `CPtred` (source) · vftable `0x142d9fc28` · source `src/ms2/commonfiles/ugcdef.h:28` · status partial

RTTI `names` · TD `0x143a66a80` · 1 RTTI vftables, 5 slots · flags: assumed-names, no-fields, rtti-vftables

> // ugcdef.h - the UGC proxy records of commonfiles\ugcdef.cpp (RTTI names; header name assumed). IUgcProxy (vftable

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `Clear` | - | `virtual void Clear() = 0` |
| 2 | own | `CopyFrom` | - | `virtual int CopyFrom(const`<br>`IUgcProxy* pOther) = 0` |
| 3 | own | `Write` | `0x14089abe0` | `virtual void Write(COutputStream&`<br>`stream) const` |
| 4 | own | `Read` | `0x14089abd0` | `virtual void Read(CInPacket&`<br>`packet)` |

### Vftable `0x142d9fc28` · subobject +0x0 · 5 slots

COL `0x14324ed98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14089a6d0` | `IUgcProxy::~IUgcProxy` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x14089abe0` | `IUgcProxy::Write` | yes |
| 4 | `0x14089abd0` | `IUgcProxy::Read` | yes |

Vftable symbol(s): `??_7IUgcProxy@@6B@`

## JobData

**class** · size 0x78 (pin) · bases `CPtred` (source) · vftable `0x142d6e078` · source `src/ms2/commonfiles/jobtable.h:63` · status full

RTTI `JobData` · TD `0x143a60480` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // JobData      (RTTI .?AVJobData@@, 0x78): one <job jobGroupID=..> row.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `ATL::CAtlMap<`<br>`unsigned, unsigned`<br>`short>` | `s_skillMaxLevel` | maxLevel by skill id<br>(all jobs) |
| +0x18 | `CString` | `m_characterVoice` |  |
| +0x20 | `int` | `m_defaultWeaponSlot` |  |
| +0x28 | `std::vector<`<br>`unsigned>` | `m_startItems` |  |
| +0x40 | `Unk_JobGroupID` | `m_jobGroupID` |  |
| +0x44 | `unsigned` | `m_characterBGM` |  |
| +0x48 | `unsigned` | `m_startField` |  |
| +0x50 | `SkillMap` | `m_skills` | by skill id |
| +0x60 | `SkillMap` | `m_subSkills` | sub skill id -> owning<br>skill |
| +0x70 | `Unk_JobCode` | `m_subJob1` |  |
| +0x74 | `Unk_JobCode` | `m_subJob2` |  |

### Vftable `0x142d6e078` · subobject +0x0 · 1 slots

COL `0x1432414b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140648b30` | `JobData::~JobData` | - |

Vftable symbol(s): `??_7JobData@@6B@`

## JobSkill

**class** · size 0x48 (pin) · bases `CPtred` (source) · vftable `0x142d6d458` · source `src/ms2/commonfiles/jobsystem.h:22` · status full

RTTI `JobSkill` · TD `0x143a603f8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // JobSkill  (RTTI .?AVJobSkill@@, 0x48): one skill of the tree.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_nId` |  |
| +0x1c | `unsigned short` | `m_nLevel` |  |
| +0x1e | `bool` | `m_bChanged` |  |
| +0x1f | `bool` | `m_bLearned` |  |
| +0x20 | `bool` | `m_bExtra` | granted outside the job tree<br>(JobSystem::vfunc_3) |
| +0x28 | `JobSkillDataPtr` | `m_spData` |  |
| +0x38 | `MS2Ptr<SkillData>` | `m_spSkill` |  |

### Vftable `0x142d6d458` · subobject +0x0 · 1 slots

COL `0x143241338` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14063f220` | `JobSkill::~JobSkill` | - |

Vftable symbol(s): `??_7JobSkill@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/asitemslot.cpp:614`, `src/ms2/client/ms2/bookslot.cpp:22`

## JobSkillData

**class** · size 0xb0 (pin) · bases `CPtred` (source) · vftable `0x142d6e068` · source `src/ms2/commonfiles/jobtable.h:34` · status full

RTTI `JobSkillData` · TD `0x143a60458` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // JobSkillData (RTTI .?AVJobSkillData@@, 0xb0): one <skills><v ...> row of a job.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_skillID` |  |
| +0x1c | `CPoint` | `m_uiPosition` |  |
| +0x24 | `bool` | `m_uiHighlight` |  |
| +0x28 | `unsigned` | `m_quickSlotPriority` |  |
| +0x2c | `int` | `m_jobLevel` |  |
| +0x30 | `std::vector<`<br>`unsigned>` | `m_subSkillIDs` |  |
| +0x48 | `bool` | `m_isLearn` | learnt from the start |
| +0x50 | `std::vector<`<br>`unsigned short>` | `m_requireLevel` | per skill level |
| +0x68 | `ATL::CAtlArray<`<br>`unsigned>` | `m_requireSkillIDs` |  |
| +0x88 | `ATL::CAtlArray<`<br>`unsigned short>` | `m_requireSkillLevels` |  |
| +0xa8 | `unsigned` | `m_requireQuestID` |  |

### Vftable `0x142d6e068` · subobject +0x0 · 1 slots

COL `0x143241438` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140648b70` | `JobSkillData::~JobSkillData` | - |

Vftable symbol(s): `??_7JobSkillData@@6B@`

## JobSystem

**class** · size 0xb0 (pin) · bases `CPtred` (source) · vftable `0x142d6d468` · source `src/ms2/commonfiles/jobsystem.h:53` · status partial

RTTI `class` · TD `0x143a60418` · 1 RTTI vftables, 8 slots · flags: assumed-names, rtti-vftables

> // its range); method and member names are invented except the RTTI class names. JobSystemCli (client) derives from

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CLockCriticalSection` | `m_lock` |  |
| +0x48 | `std::map<int, long>` | `m_usedPoints` | by job level (not<br>map<int,int>: the exe has a<br>separate copy of |
| +0x58 | `int` | `m_nTotalPoint` |  |
| +0x5c | `int` | `m_nRank` |  |
| +0x60 | `JobDataPtr` | `m_spJob` |  |
| +0x70 | `SkillMap` | `m_skills` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~JobSystem` | `0x140638180` | `virtual ~JobSystem()` |
| 1 | own | `vfunc_1` | `0x140638690` | `virtual MS2Ptr<SkillLevelData>`<br>`vfunc_1(unsigned nSkillId)` |
| 2 | own | `vfunc_2` | `0x140638980` | `virtual bool vfunc_2(unsigned`<br>`nSkillId)` |
| 3 | own | `vfunc_3` | `0x140638a30` | `virtual void vfunc_3(int`<br>`nJobGroup, unsigned nSkillId,`<br>`unsigned short nLevel)` |
| 4 | own | `vfunc_4` | `0x140638c70` | `virtual void vfunc_4(unsigned`<br>`short nLevel)` |
| 5 | own | `vfunc_5` | `0x140638c90` | `virtual unsigned short vfunc_5(`<br>`unsigned nSkillId)` |
| 6 | own | `vfunc_6` | `0x140638cb0` | `virtual void vfunc_6(`<br>`COutputStream& os)` |
| 7 | own | `vfunc_7` | `0x140638f10` | `virtual void vfunc_7(`<br>`CByteBuffer& buf)` |

### Vftable `0x142d6d468` · subobject +0x0 · 8 slots

COL `0x1432413b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14063f260` | `JobSystem::~JobSystem` | yes |
| 1 | `0x140638690` | `JobSystem::vfunc_1` | yes |
| 2 | `0x140638980` | `JobSystem::vfunc_2` | yes |
| 3 | `0x140638a30` | `JobSystem::vfunc_3` | yes |
| 4 | `0x140638c70` | `JobSystem::vfunc_4` | yes |
| 5 | `0x140638c90` | `JobSystem::vfunc_5` | yes |
| 6 | `0x140638cb0` | `JobSystem::vfunc_6` | yes |
| 7 | `0x140638f10` | `JobSystem::vfunc_7` | yes |

Vftable symbol(s): `??_7JobSystem@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/mypc.cpp:590`

## JobTable

**class** · size 0x50 (pin) · bases `TSingleton<JobTable>`, `CValidData<JobTable>` (source) · vftable `0x142d6e0a8` (base subobject) · source `src/ms2/commonfiles/jobtable.h:106` · status partial

RTTI `JobTable` · TD `0x143a60438` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // JobTable     (RTTI .?AVJobTable@@, 0x50): TSingleton<JobTable> +0x0, CValidData<JobTable> +0x8, the jobs by group +0x10.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`JobTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`JobTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` |  |
| +0x10 | `JobMap` | `m_jobs` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~JobTable` | `0x1406444e0` | `virtual ~JobTable()` |

### Vftable `0x142d6e0a8` · subobject +0x0 · 1 slots

COL `0x143241538` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140648bb0` | `JobTable::~JobTable` | yes |

### Vftable `0x142d6e0b8` · subobject +0x8 · 1 slots

COL `0x143241688` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140648a1c` | `JobTable::~JobTable` | yes |

Vftable symbol(s): `??_7JobTable@@6B?$TSingleton@VJobTable@@@@@`, `??_7JobTable@@6B?$CValidData@VJobTable@@@@@`

## LimitedQuantityContext

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142d44230` · source `src/ms2/commonfiles/gameeventcontext.h:413` · status full

RTTI `LimitedQuantityContext` · TD `0x143a5b8c8` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_eventId` | (unsigned:<br>CGameEventValueLimitedQuantity::Add<br>indexes its map<unsigned><br>with it) |
| - | `unsigned` | `m_1c` | key of<br>CGameEventValueLimitedQuantity::m_keys |
| - | `int` | `m_20` |  |
| - | `int` | `m_pad_24` |  |
| +0x28 | `std::map<unsigned long,`<br>`int>` | `m_items` | item id -> quantity |

### Vftable `0x142d44230` · subobject +0x0 · 1 slots

COL `0x143237850` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140411e40` | `LimitedQuantityContext::`<br>`~LimitedQuantityContext` | - |

Vftable symbol(s): `??_7LimitedQuantityContext@@6B@`

## LinearCalculator

**class** · size unknown · bases `IDistanceCalculator` (source) · vftable `0x142d17598` · source `src/ms2/commonfiles/commonutil.cpp:139` · status partial

RTTI `LinearCalculator` · TD `0x143a55928` · 1 RTTI vftables, 1 slots · flags: unit-local-view, size-unknown, no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `IDistanceCalculator` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual float vfunc_0(float fDelta,`<br>`float fTime, float fDuration, float`<br>`fDistance)` |

### Vftable `0x142d17598` · subobject +0x0 · 1 slots

COL `0x143229d40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140292110` | `LinearCalculator::vfunc_0` | yes |

Vftable symbol(s): `??_7LinearCalculator@@6B@`

## LoginBgBgmData

**class** · size 0x40 (pin) · bases `CPtred` (source) · vftable `0x142dcc290` · source `src/ms2/commonfiles/loginbgbgmdata.h:16` · status partial

RTTI `LoginBgBgmData` · TD `0x143a6b0d8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CStringA` | `m_strBgDay` | "clientPropertyBgDay" |
| +0x20 | `std::vector<std::pair<`<br>`unsigned, unsigned> >` | `m_bgm` | (bgmID, bgmParam) pairs |
| +0x38 | `unsigned` | `m_nPriority` | "priority" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~LoginBgBgmData` | `0x140a71f20` | `virtual ~LoginBgBgmData(`<br>`)` |

### Vftable `0x142dcc290` · subobject +0x0 · 1 slots

COL `0x14325a8f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a76b20` | `LoginBgBgmData::~LoginBgBgmData` | yes |

Vftable symbol(s): `??_7LoginBgBgmData@@6B@`

## LoginBgBgmTable

**class** · size 0x30 (pin) · bases `TSingleton<LoginBgBgmTable>`, `CValidData<LoginBgBgmTable>` (source) · vftable `0x142dcc2c0` (base subobject) · source `src/ms2/commonfiles/loginbgbgmdata.h:33` · status partial

RTTI `LoginBgBgmTable` · TD `0x143a6b100` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // RTTI LoginBgBgmTable (TSingleton at +0, CValidData at +8), 0x30 bytes.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`LoginBgBgmTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`LoginBgBgmTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` | DAT_143ab8310 |
| +0x10 | `MonthMap` | `m_byMonth` | month (0..12) -> its rows |
| +0x20 | `LoginBgBgmDataPtr` | `m_spCurrent` | the row SelectCurrent picked |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~LoginBgBgmTable` | `0x140a720e0` | `virtual ~LoginBgBgmTable(`<br>`)` |

### Vftable `0x142dcc2c0` · subobject +0x0 · 1 slots

COL `0x14325a978` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a76b60` | `LoginBgBgmTable::~LoginBgBgmTable` | yes |

### Vftable `0x142dcc2d0` · subobject +0x8 · 1 slots

COL `0x14325aac8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a76a08` | `LoginBgBgmTable::~LoginBgBgmTable` | yes |

Vftable symbol(s): `??_7LoginBgBgmTable@@6B?$TSingleton@VLoginBgBgmTable@@@@@`, `??_7LoginBgBgmTable@@6B?$CValidData@VLoginBgBgmTable@@@@@`

*Other unit-local views:* `src/ms2/placeholder/loginbgbgmtable.h:11`

## LongTermAttendGiftContext

**class** · size 0x88 (pin) · bases `CPtred` (source) · vftable `0x142d44250` · source `src/ms2/commonfiles/gameevent.h:1941` · status full

RTTI `LongTermAttendGiftContext` · TD `0x143a5b928` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_eventId` |  |
| - | `int` | `m_pad_1c` |  |
| +0x20 | `ATL::CAtlArray<MS2Ptr<Reward> >` | `m_rewards` |  |
| - | `__int64` | `m_40` |  |
| - | `int` | `m_48` |  |
| - | `bool` | `m_4c` |  |
| +0x50 | `CMsTime` | `m_beginTime` |  |
| +0x60 | `CMsTime` | `m_endTime` |  |
| +0x70 | `CStringW` | `m_eventTag` |  |
| +0x78 | `CStringW` | `m_title` |  |
| +0x80 | `unsigned` | `m_maxAttendance` |  |
| +0x84 | `unsigned` | `m_merat` |  |

### Vftable `0x142d44250` · subobject +0x0 · 1 slots

COL `0x143237950` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140411e80` | `LongTermAttendGiftContext::`<br>`~LongTermAttendGiftContext` | - |

Vftable symbol(s): `??_7LongTermAttendGiftContext@@6B@`

*Nested types:* `Reward`

## MaidDesc

**struct** · size 0x80 (pin) · vftable unknown · source `src/ms2/commonfiles/maid.h:109` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `maidId` | "MaidID" |
| +0x08 | `CStringW` | `title` | "Title" |
| +0x10 | `CStringW` | `specialty` | "Specialty" |
| +0x18 | `CStringW` | `name` | "Name" |
| +0x20 | `CStringW` | `birthDay` | "BirthDay" |
| +0x28 | `CStringW` | `constellation` | "Constellation" |
| +0x30 | `CStringW` | `height` | "Height" |
| +0x38 | `CStringW` | `weight` | "Weight" |
| +0x40 | `CStringW` | `specialDetail` | "SpecialDetail" |
| +0x48 | `CStringW` | `like` | "Like" |
| +0x50 | `CStringW` | `hate` | "Hate" |
| +0x58 | `CStringW` | `hobby` | "Hobby" |
| +0x60 | `CStringW` | `ownerName` | "OwnerName" |
| +0x68 | `CStringW` | `belongTo` | "BelongTo" |
| +0x70 | `CStringW` | `specialTitle` | "SpecialTitle" |
| +0x78 | `CStringW` | `background` | "Background" |

## MaidInfo

**struct** · size 0x14 (pin) · vftable unknown · source `src/ms2/commonfiles/maid.h:96` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `maidId` | "MaidID" |
| +0x04 | `int` | `recipeGroupId` | "RecipeGroupID" |
| +0x08 | `unsigned` | `npcId` | "NPCID" |
| +0x0c | `int` | `salaryType` | from the item price table |
| +0x10 | `int` | `salary` |  |

## MaidIngredient

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/commonfiles/maidgradejockpottable.h:18` · status full

flags: assumed-names, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `unsigned` | `count` | "FirstIngredientCount" |
| - | `unsigned` | `field04` |  |
| +0x08 | `unsigned` | `itemId` |  |
| +0x0c | `int` | `itemStringId` |  |

## MaidManufactureMsg

**struct** · size 0x40 (pin) · vftable unknown · source `src/ms2/commonfiles/maid.h:132` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `maidId` | "MaidID" |
| +0x08 | `CStringW` | `selectItem` | "SelectItem" |
| +0x10 | `CStringW` | `craftRequest` | "CraftRequest" |
| +0x18 | `CStringW` | `receiveItem` | "RecieveItem" |
| +0x20 | `CStringW` | `receiveJackpot` | "RecieveJackpot" |
| +0x28 | `CStringW` | `craftCancel` | "CraftCancel" |
| +0x30 | `CStringW` | `notEnoughIgd` | "NotEnoughIgd" |
| +0x38 | `CStringW` | `expired` | "Expired" |

## MaidProfile

**struct** · size 0x68 (pin) · vftable unknown · source `src/ms2/commonfiles/maid.h:22` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CStringW` | `title` |  |
| +0x08 | `CStringW` | `name` | (guess) |
| +0x10 | `CStringW` | `birthDay` |  |
| +0x18 | `CStringW` | `constellation` |  |
| +0x20 | `CStringW` | `height` |  |
| +0x28 | `CStringW` | `weight` |  |
| +0x30 | `CStringW` | `specialty` | (guess) |
| +0x38 | `CStringW` | `specialDetail` |  |
| +0x40 | `CStringW` | `like` |  |
| +0x48 | `CStringW` | `hate` |  |
| +0x50 | `CStringW` | `hobby` |  |
| +0x58 | `CStringW` | `ownerName` |  |
| +0x60 | `CStringW` | `belongTo` |  |

## MailText

**class** · size 0x40 (pin) · vftable unknown · source `src/ms2/commonfiles/mailtextutil.h:72` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_code` |  |
| +0x04 | `int` | `m_number` |  |
| +0x08 | `MailTextValue` | `m_title` |  |
| +0x20 | `ATL::CAtlArray<MailTextParagraph>` | `m_paragraphs` |  |

## MailTextParagraph

**class** · size 0x38 (pin) · vftable unknown · source `src/ms2/commonfiles/mailtextutil.h:42` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `MailTextValue` | `m_value` |  |
| +0x18 | `ATL::CAtlArray<MailTextValue>` | `m_children` |  |

## MailTextValue

**class** · size 0x18 (pin) · vftable unknown · source `src/ms2/commonfiles/mailtextutil.h:19` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_kind` |  |
| +0x08 | `CStringW` | `m_value` |  |
| +0x10 | `CStringW` | `m_auxiliary` |  |

## MasteryInteriorInfo

**struct** · size 0x40 (pin) · bases `CPtred` (source) · vftable `0x142d707c8` · source `src/ms2/commonfiles/masteryinteriortable.h:15` · status full

RTTI `MasteryInteriorInfo` · TD `0x143a60708` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_nGrade` | "grade" |
| - | `unsigned` | `m_nValue` | "value" |
| - | `ATL::CAtlArray<MS2Ptr<`<br>`ItemEntity> >` | `m_items` | rewardJobItemID / Rank /<br>Count |

### Vftable `0x142d707c8` · subobject +0x0 · 1 slots

COL `0x143241cb8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140665010` | `MasteryInteriorInfo::~MasteryInteriorInfo` | - |

Vftable symbol(s): `??_7MasteryInteriorInfo@@6B@`

## MentoringContext

**class** · size 0x50 (pin) · bases `CPtred` (source) · vftable `0x142d44a70` · source `src/ms2/commonfiles/gameeventcontext.h:160` · status full

RTTI `MentoringContext` · TD `0x143a5bb58` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_18` |  |
| - | `int` | `m_pad_1c` |  |
| - | `__int64` | `m_20` |  |
| - | `__int64` | `m_28` |  |
| +0x30 | `ATL::CAtlArray<unsigned>` | `m_ids` |  |

### Vftable `0x142d44a70` · subobject +0x0 · 1 slots

COL `0x143237e20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14041d120` | `MentoringContext::~MentoringContext` | - |

Vftable symbol(s): `??_7MentoringContext@@6B@`

## MesoRevivalEventContext

**struct** · size 0x20 (pin) · bases `CPtred` (source) · vftable `0x142d41488` · source `src/ms2/commonfiles/gameevent.h:1628` · status full

RTTI `MesoRevivalEventContext` · TD `0x143a5b2d0` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_18` | GameEventMesoRevival's flag |
| - | `int` | `m_pad_1c` |  |

### Vftable `0x142d41488` · subobject +0x0 · 1 slots

COL `0x1432368a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eb510` | `MesoRevivalEventContext::`<br>`~MesoRevivalEventContext` | - |

Vftable symbol(s): `??_7MesoRevivalEventContext@@6B@`

## ModelFloatList

**struct** · size 0x28 (pin) · vftable unknown · source `src/ms2/commonfiles/itemdata.h:92` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `float` | `maxValue` | "max" (default 1.0) |
| +0x04 | `float` | `minValue` | "min" |
| +0x08 | `int` | `reverse` | "reverse" |
| +0x10 | `std::vector<float>` | `values` | "value" |

## ModelGroup

**struct** · size 0x38 (pin) · vftable unknown · source `src/ms2/commonfiles/itemdata.h:158` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `std::vector<ModelPart>` | `parts` |  |
| +0x18 | `std::vector<ModelFloatList>` | `floats` |  |
| +0x30 | `int` | `type` | "name" |

## ModelNamedColor

**struct** · size 0x18 (pin) · vftable unknown · source `src/ms2/commonfiles/itemdata.h:106` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CString` | `name` | "name" |
| +0x08 | `float` | `soft` | "soft" (default 0.01) |
| +0x0c | `float` | `posz` | "posz" |
| +0x10 | `float` | `zero` | "zero" |
| +0x14 | `float` | `negz` | "negz" |

## ModelNameEntry

**struct** · size 0x38 (pin) · vftable unknown · source `src/ms2/commonfiles/itemdata.h:76` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `gender` | "gender": 0, 1 or 2 (both lists; the<br>ctor's default) |
| +0x08 | `CString` | `sequence` | "sequence" |
| +0x10 | `CString` | `targetNode` | "targetnode" (the part's target node<br>when empty) |
| +0x18 | `efd::Point3` | `rotation` | "rotation" |
| +0x24 | `efd::Point3` | `translation` | "translation" |
| +0x30 | `float` | `step` | "step" |
| +0x34 | `bool` | `worldMode` | "worldmode" |
| +0x35 | `bool` | `worldLerp` | "worldlerp" |

## ModelPart

**struct** · size 0x158 (pin) · vftable unknown · source `src/ms2/commonfiles/itemdata.h:118` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CString` | `name0` | "name" |
| +0x08 | `CString` | `name8` | "selfnode" |
| +0x10 | `CString` | `name10` | "targetnode" |
| +0x18 | `CString` | `name18` | "attachnode" |
| +0x20 | `int` | `isNif` | the name ends in ".nif"<br>(otherwise an animation<br>urn) |
| +0x24 | `int` | `pony` | "pony" |
| +0x28 | `unsigned` | `zalign` | "zalign" |
| +0x2c | `int` | `replace` | "replace" |
| +0x30 | `int` | `earfold` | "earfold" |
| +0x34 | `int` | `ani` | "ani" |
| +0x38 | `int` | `emotionhide` | "emotionhide" |
| +0x3c | `unsigned` | `gender` | "gender" (default 2 = both) |
| +0x40 | `float` | `capscale` | "capscale" (default 1.0) |
| +0x44 | `float` | `mantlescale` | "mantlescale" (default 1.0) |
| +0x48 | `int` | `ponyIndex` | running index of the pony<br>parts of a group |
| +0x4c | `int` | `weapon` | "weapon" |
| +0x50 | `int` | `placeable` | "placeable" |
| +0x58 | `std::vector<MS2Ptr<`<br>`ItemCustom> >` | `customs` | <custom> children |
| +0x70 | `efd::Point3` | `rotationMin` | <userrotation axis> "min" |
| +0x7c | `efd::Point3` | `rotationMax` | <userrotation axis> "max" |
| +0x88 | `std::vector<efd::`<br>`Point3>` | `points` | <userrotation axis><br>"default" lists |
| +0xa0 | `std::vector<CString>` | `names` | <physx action> |
| +0xb8 | `ModelNamedColor` | `colors[4]` | <jointangle> |
| +0x118 | `std::map<CString,`<br>`CString>` | `properties` | "capHair" values keyed "B",<br>"C", ... |
| +0x128 | `std::vector<`<br>`ModelNameEntry>` | `entries[2]` | <dummy> |

## MsTransform

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142d5c048` · source `src/ms2/commonfiles/itemdata.h:179` · status full

RTTI `MsTransform` · TD `0x143a5d2d0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI MsTransform (0x38): the <capTransform> of an item's <customize> block (ctor and readers in

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `NiPoint3` | `position` | (NiPoint3() COMDAT 0x1405522f0) |
| +0x24 | `NiPoint3` | `rotation` |  |
| +0x30 | `float` | `scale` | (default 1.0) |

### Vftable `0x142d5c048` · subobject +0x0 · 1 slots

COL `0x14323b990` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140552c20` | `MsTransform::~MsTransform` | - |

Vftable symbol(s): `??_7MsTransform@@6B@`

## NoticeCubeInfo

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142da1c28` · source `src/ms2/commonfiles/ugcmapoptions.h:117` · status partial

RTTI `NoticeCubeInfo` · TD `0x143a67308` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI NoticeCubeInfo, 0x28 bytes: the notice text of a cube.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CStringW` | `m_strText` |  |
| +0x20 | `int` | `m_n20` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~NoticeCubeInfo` | `0x1408b48a0` | `virtual ~NoticeCubeInfo(`<br>`)` |

### Vftable `0x142da1c28` · subobject +0x0 · 1 slots

COL `0x143250830` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1408b7570` | `NoticeCubeInfo::~NoticeCubeInfo` | yes |

Vftable symbol(s): `??_7NoticeCubeInfo@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:8178`

## NpcEventDropEventContext

**struct** · size 0x60 (pin) · bases `CPtred` (source) · vftable `0x142d414b8` · source `src/ms2/commonfiles/gameevent.h:1636` · status full

RTTI `NpcEventDropEventContext` · TD `0x143a59ca8` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned short` | `m_minLevel` | "minLevel" |
| +0x1a | `unsigned short` | `m_maxLevel` | "maxLevel" |
| +0x1c | `unsigned` | `m_fieldId` | "fieldId" |
| +0x20 | `Unk_NpcRank` | `m_npcRank` | "npcRank" |
| +0x24 | `Unk_NpcEventTag` | `m_eventTag` | "eventTags" |
| - | `char` | `m_pad_28[8]` |  |
| +0x30 | `std::set<unsigned>` | `m_customNpcIds` | "customNpcId" |
| +0x40 | `std::vector<unsigned>` | `m_dropIds` | "dropId" |
| +0x58 | `bool` | `m_isShow` | "isShow" |

### Vftable `0x142d414b8` · subobject +0x0 · 1 slots

COL `0x143232890` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eb550` | `NpcEventDropEventContext::`<br>`~NpcEventDropEventContext` | - |

Vftable symbol(s): `??_7NpcEventDropEventContext@@6B@`

## NpcShopItemLife

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142d15b60` · source `src/ms2/commonfiles/commonstruct_wa.h:233` · status full

RTTI `NpcShopItemLife` · TD `0x143a556f8` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int m_type,` | `m_value` |  |
| +0x20 | `CMsTime` | `m_time` |  |
| - | `bool` | `m_onlyVisible` |  |

### Vftable `0x142d15b60` · subobject +0x0 · 1 slots

COL `0x1432298c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402800f0` | `Unk_ScalarDeletingDtor` | - |

Vftable symbol(s): `??_7NpcShopItemLife@@6B@`

*Other unit-local views:* `src/ms2/commonfiles/item.cpp:81`

## ObjectWeaponInfo

**class** · size 0x58 (pin) · bases `CPtred` (source) · vftable `0x142da1c18` · source `src/ms2/commonfiles/ugcmapoptions.h:96` · status partial

RTTI `ObjectWeaponInfo` · TD `0x143a672e0` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // RTTI ObjectWeaponInfo, 0x58 bytes: the weapon a function cube hands out.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_n18` |  |
| - | `int` | `m_n1c` |  |
| - | `int` | `m_n20` |  |
| - | `int` | `m_n24` | (default 1) |
| - | `int` | `m_n28` |  |
| - | `float` | `m_f2c` | (default 1) |
| - | `CStringA` | `m_str30` |  |
| +0x38 | `ATL::CAtlArray<unsigned int>` | `m_ids` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ObjectWeaponInfo` | `0x1408b4660` | `virtual`<br>`~ObjectWeaponInfo()` |

### Vftable `0x142da1c18` · subobject +0x0 · 1 slots

COL `0x1432507b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1408b75b0` | `ObjectWeaponInfo::~ObjectWeaponInfo` | yes |

Vftable symbol(s): `??_7ObjectWeaponInfo@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/cubemapinformationservice_3.cpp:4030`, `src/ms2/client/ms2/scenestategame.cpp:9801`

## OntimeEventContext

**struct** · size 0x60 (pin) · bases `CPtred` (source) · vftable `0x142d41498` · source `src/ms2/commonfiles/gameevent.h:1651` · status full

RTTI `OntimeEventContext` · TD `0x143a59c78` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_18` |  |
| - | `bool` | `m_1c` |  |
| - | `int` | `m_20` |  |
| - | `Condition` | `m_24` |  |
| +0x40 | `Condition` | `m_40` |  |

### Vftable `0x142d41498` · subobject +0x0 · 1 slots

COL `0x143232810` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eb590` | `OntimeEventContext::~OntimeEventContext` | - |

Vftable symbol(s): `??_7OntimeEventContext@@6B@`

*Nested types:* `Condition`

## PackFileHeader

**class** · size unknown · bases `CPackFileHeaderVerBase`, `T` (source) · vftable unknown · source `src/ms2/commonfiles/ms2filestring.h:223` · status partial

flags: size-unknown, no-fields

## PackFileStream

**class** · size unknown · bases `CPackStreamVerBase`, `T` (source) · vftable unknown · source `src/ms2/commonfiles/ms2filestring.h:117` · status partial

flags: size-unknown, no-fields

## PetGroupInfo

**class** · size 0x20 (pin) · bases `CPtred` (source) · vftable `0x142d827f8` · source `src/ms2/commonfiles/petgroupinfo.h:14` · status partial

RTTI `PetGroupInfo` · TD `0x143a62350` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nGroupId` | "groupId" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~PetGroupInfo` | `0x140721040` | `virtual ~PetGroupInfo()` |

### Vftable `0x142d827f8` · subobject +0x0 · 1 slots

COL `0x143246918` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407259b0` | `PetGroupInfo::~PetGroupInfo` | yes |

Vftable symbol(s): `??_7PetGroupInfo@@6B@`

## PlayBonusItemGift

**struct** · size 0x48 (pin) · bases `ItemGiftPcBang` (source) · vftable `0x142d63cc8` (base subobject) · source `src/ms2/commonfiles/itemgift.h:51` · status partial

RTTI `PlayBonusItemGift` · TD `0x143a5e698` · 2 RTTI vftables, 11 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ItemGiftPcBang` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `ItemGift` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `ItemEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `ItemAble` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x38 | `unsigned int` | `m_requiredTime` |  |
| - | `unsigned int` | `m_3c` |  |
| +0x40 | `unsigned int` | `m_systemMailId` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4(void*)` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5(Unk_GiftOutput&)` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6(Unk_GiftInput&)` |

### Vftable `0x142d63cc8` · subobject +0x0 · 7 slots

COL `0x14323e478` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405b3f20` | `PlayBonusItemGift::~PlayBonusItemGift` | - |
| 1 | `0x14026ad60` | `ItemEntity::vfunc_1` | yes |
| 2 | `0x14026ae40` | `ItemEntity::vfunc_2` | yes |
| 3 | `0x1405b3930` | `ItemGift::ValidateItem` | yes |
| 4 | `0x1405b3c90` | `PlayBonusItemGift::vfunc_4` | yes |
| 5 | `0x1405b3d10` | `PlayBonusItemGift::vfunc_5` | yes |
| 6 | `0x1405b3d70` | `PlayBonusItemGift::vfunc_6` | yes |

### Vftable `0x142d63d08` · subobject +0x18 · 4 slots

COL `0x14323e518` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14026af70` | `ItemEntity::vfunc_o18_0` | yes |
| 1 | `0x1405b3ab0` | `ItemGift::vfunc_o18_1` | yes |
| 2 | `0x14026afb0` | `ItemEntity::vfunc_o18_2` | yes |
| 3 | `0x14026afd0` | `ItemEntity::vfunc_o18_3` | yes |

Vftable symbol(s): `??_7PlayBonusItemGift@@6BCPtred@@@`, `??_7PlayBonusItemGift@@6BItemAble@@@`

## PortalRandomTarget

**struct** · size 0xc (pin) · vftable unknown · source `src/ms2/commonfiles/portaltable.h:15` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `nTargetFieldId` | +0 "targetFieldID" |
| - | `int` | `nTargetPortalId` | +4 "targetPortalID" |
| - | `int` | `nWeight` | +8 "weight" |

## PortalRandomTargetData

**class** · size 0x40 (pin) · bases `CPtred` (source) · vftable `0x142d83cd0` · source `src/ms2/commonfiles/portaltable.h:25` · status full

RTTI `PortalRandomTargetData` · TD `0x143a625b8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI PortalRandomTargetData, 0x40 bytes; vftable 0x142d83cd0 (deleting dtor only).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nFieldId` | "fieldID" |
| +0x1c | `int` | `m_nPortalId` | "portalID" |
| +0x20 | `int` | `m_nTotalWeight` | sum of the targets'<br>weights |
| +0x28 | `std::vector<`<br>`PortalRandomTarget>` | `m_targets` |  |

### Vftable `0x142d83cd0` · subobject +0x0 · 1 slots

COL `0x1432470a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140735b40` | `PortalRandomTargetData::`<br>`~PortalRandomTargetData` | - |

Vftable symbol(s): `??_7PortalRandomTargetData@@6B@`

## PreminmMarketSaleEventContext

**struct** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142d41620` · source `src/ms2/commonfiles/gameevent.h:1678` · status full

RTTI `PreminmMarketSaleEventContext` · TD `0x143a5b520` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_18` | GameEventPremiumMarketSale::m_d0 |
| - | `int` | `m_pad_1c` |  |
| - | `std::set<int>` | `m_20` | GameEventPremiumMarketSale::m_d8 |
| - | `int` | `m_30` | GameEventPremiumMarketSale::m_e8 |
| - | `int` | `m_pad_34` |  |

### Vftable `0x142d41620` · subobject +0x0 · 1 slots

COL `0x143236ea8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eb5d0` | `PreminmMarketSaleEventContext::`<br>`~PreminmMarketSaleEventContext` | - |

Vftable symbol(s): `??_7PreminmMarketSaleEventContext@@6B@`

## Probability::LogContext

**class** · size 0x38 (pin) · bases `CPtred` (source) · namespace `Probability` · vftable `0x142d84358` · source `src/ms2/commonfiles/probability.h:15` · status full

RTTI `LogContext::Probability` · TD `0x143a626e0` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // probability.h - Probability::LogContext (RTTI .?AVLogContext@Probability@@) and its nested TrialResult (RTTI

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CString` | `m_strName` | the log name<br>("ItemOptionRandom_Option",<br>...) |
| +0x20 | `std::vector<MS2Ptr<`<br>`TrialResult> >` | `m_vTrials` |  |

### Vftable `0x142d84358` · subobject +0x0 · 1 slots

COL `0x143247448` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14073d900` | `LogContext::Probability::~Probability` | - |

Vftable symbol(s): `??_7LogContext@Probability@@6B@`

*Other unit-local views:* `src/ms2/commonfiles/itemoptiondata_3.cpp:141`

*Nested types:* `TrialResult`

## QuestAdditionalRewardContext

**class** · size 0x80 (pin) · bases `CPtred` (source) · vftable `0x142d441a0` · source `src/ms2/commonfiles/gameeventcontext.h:148` · status full

RTTI `QuestAdditionalRewardContext` · TD `0x143a5b788` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_rates[8]` | exp, meso, guild_fund,<br>guild_exp, guild_coin, lu,<br>karma, menteeCoin |
| +0x38 | `ATL::CAtlMap<unsigned,`<br>`unsigned>` | `m_itemRates` | item id -> rate |

### Vftable `0x142d441a0` · subobject +0x0 · 1 slots

COL `0x1432373c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140411ec0` | `QuestAdditionalRewardContext::`<br>`~QuestAdditionalRewardContext` | - |

Vftable symbol(s): `??_7QuestAdditionalRewardContext@@6B@`

## QuestDataTable

**class** · size 0x440 (pin) · bases `TSingleton<QuestDataTable>`, `CValidData<QuestDataTable>` (source) · vftable `0x142d87198` (base subobject) · source `src/ms2/commonfiles/questdatatable.h:18` · status partial

RTTI `name` · TD `0x143a62770` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // questdatatable.h - QuestDataTable (RTTI name): the quest table read from Table/QuestData.xml; one CQuestData row per

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`QuestDataTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`QuestDataTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` |  |
| +0x10 | `CLockCriticalSection` | `m_lock` |  |
| +0x40 | `std::map<unsigned,`<br>`MS2Ptr<CQuestData> >` | `m_quests` | by quest id |
| +0x50 | `ATL::CAtlMap<int,`<br>`IdsPtr>` | `m_chapter` | chapter -> quest ids |
| +0x98 | `ATL::CAtlMap<int,`<br>`unsigned>` | `m_98` | chapter -> value |
| +0xe0 | `ATL::CAtlMap<int,`<br>`unsigned>` | `m_e0` | chapter -> value |
| +0x128 | `ATL::CAtlArray<unsigned>` | `m_128` | auto-start quests |
| +0x148 | `ATL::CAtlMap<unsigned,`<br>`IdsPtr>` | `m_148[2]` | item id -> quest ids (0<br>accept, 1 complete) |
| +0x1d8 | `ATL::CAtlArray<unsigned>` | `m_1d8` |  |
| +0x1f8 | `ATL::CAtlMap<unsigned,`<br>`IdsPtr>` | `m_1f8` |  |
| +0x240 | `ATL::CAtlMap<unsigned,`<br>`IdsPtr>` | `m_240` |  |
| +0x288 | `ATL::CAtlMap<unsigned,`<br>`unsigned>` | `m_288` |  |
| +0x2d0 | `ATL::CAtlMap<unsigned,`<br>`int>` | `m_2d0` | quest id -> 0/1<br>(finished-dependency cache) |
| +0x318 | `ATL::CAtlMap<`<br>`Unk_FameAlliance, IdsPtr>` | `m_318` | alliance -> quest ids |
| +0x360 | `std::vector<unsigned>` | `m_360` |  |
| +0x378 | `std::vector<MS2Ptr<`<br>`CQuestData> >` | `m_378` | sorted by level |
| +0x390 | `ATL::CAtlMap<int,`<br>`IdsPtr>` | `m_390` | group id -> quest ids |
| +0x3d8 | `ATL::CAtlMap<int,`<br>`Unk_SocketPtr<CQuestData:`<br>`:GroupPickData> >` | `m_3d8` | group id -> pick data |
| +0x420 | `std::map<int, unsigned>` | `m_420` |  |
| +0x430 | `std::map<unsigned, std:`<br>`:vector<unsigned> >` | `m_430` | npc id -> quest ids |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~QuestDataTable` | `0x14074c130` | `virtual ~QuestDataTable(`<br>`)` |

### Vftable `0x142d87198` · subobject +0x0 · 1 slots

COL `0x143247848` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140759f60` | `QuestDataTable::~QuestDataTable` | yes |

### Vftable `0x142d871a8` · subobject +0x8 · 1 slots

COL `0x143247998` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140759b78` | `QuestDataTable::~QuestDataTable` | yes |

Vftable symbol(s): `??_7QuestDataTable@@6B?$TSingleton@VQuestDataTable@@@@@`, `??_7QuestDataTable@@6B?$CValidData@VQuestDataTable@@@@@`

## QuestMask

**struct** · size 0x40 (pin) · bases `CPtred` (source) · vftable `0x142d159e8` · source `src/ms2/commonfiles/questmasktable.h:20` · status full

RTTI `QuestMask` · TD `0x143a55350` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // RTTI QuestMask (a struct: .?AUQuestMask@@), 0x40 bytes: whether the mask is enabled (1 by default) and the quest

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nEnable` | the "enableInMask" flag |
| - | `int` | `m_pad_1c` |  |
| +0x20 | `ATL::CAtlArray<Unk_Z16i>` | `m_aRanges` |  |

### Vftable `0x142d159e8` · subobject +0x0 · 1 slots

COL `0x143228e48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140280130` | `Unk_ScalarDeletingDtor` | - |

Vftable symbol(s): `??_7QuestMask@@6B@`

*Other unit-local views:* `src/ms2/commonfiles/portaldata.h:12`

## RankingArenaData

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142d87d50` · source `src/ms2/commonfiles/rankugcmarketbuy.h:45` · status partial

RTTI `RankingArenaData` · TD `0x143a62a50` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // RTTI RankingArenaData, 0x38 bytes: one gradeInfo row of pvpRankingDuelMode.xml.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nGrade` | grade |
| +0x1c | `int` | `m_nGradeRating` | gradeRating (the lowest rating of the<br>grade) |
| +0x20 | `int` | `m_nWinnerReward` | winnerReward |
| +0x24 | `int` | `m_nLoserReward` | loserReward |
| +0x28 | `int` | `m_nWeeklyRewardMax` | weeklyRewardMax |
| +0x2c | `int` | `m_nWinnerRating` | winnerRating |
| +0x30 | `int` | `m_nLoserRating` | loserRating |
| - | `int` | `m_pad_34` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~RankingArenaData` | `0x140768b50` | `virtual`<br>`~RankingArenaData()` |

### Vftable `0x142d87d50` · subobject +0x0 · 1 slots

COL `0x143247c08` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407692a0` | `RankingArenaData::~RankingArenaData` | yes |

Vftable symbol(s): `??_7RankingArenaData@@6B@`

## ReactorCondition

**class** · size 0x20 (pin) · bases `CPtred` (source) · vftable `0x142d88830` · source `src/ms2/commonfiles/reactordata.h:22` · status partial

RTTI `ReactorCondition` · TD `0x143a62b80` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `long` | `m_nType` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ReactorCondition` | `0x14076cda0` | `virtual`<br>`~ReactorCondition() =`<br>`default` |

### Vftable `0x142d88830` · subobject +0x0 · 1 slots

COL `0x143247f48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14076d240` | `ReactorCondition::~ReactorCondition` | yes |

Vftable symbol(s): `??_7ReactorCondition@@6B@`

## ReactorConditionItem

**class** · size 0x30 (pin) · bases `ReactorCondition` (source) · vftable `0x142d88840` · source `src/ms2/commonfiles/reactordata.h:33` · status partial

RTTI `ReactorConditionItem` · TD `0x143a62ba8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ReactorCondition` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `int` | `m_nCode` | "code" (item id) |
| +0x24 | `int` | `m_nRank` | "rank" (default 1) |
| +0x28 | `int` | `m_nConsume` | "consume" |
| +0x2c | `int` | `m_nCheckCount` | "checkCount" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ReactorConditionItem` | `0x14076cdc0` | `virtual`<br>`~ReactorConditionItem(`<br>`) = default` |

### Vftable `0x142d88840` · subobject +0x0 · 1 slots

COL `0x143247fc8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14076d280` | `ReactorConditionItem::~ReactorConditionItem` | yes |

Vftable symbol(s): `??_7ReactorConditionItem@@6B@`

## ReactorContext

**class** · size 0x50 (pin) · bases `CPtred` (source) · vftable `0x142d415b0` · source `src/ms2/commonfiles/gameevent.h:1690` · status full

RTTI `ReactorContext` · TD `0x143a59da8` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_eventId` |  |
| - | `int` | `m_pad_1c` |  |
| +0x20 | `__int64` | `m_endTime` |  |
| - | `int` | `m_28` |  |
| - | `int` | `m_pad_2c` |  |
| +0x30 | `ATL::CAtlArray<unsigned>` | `m_30` |  |

### Vftable `0x142d415b0` · subobject +0x0 · 1 slots

COL `0x143232b90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eb650` | `ReactorContext::~ReactorContext` | - |

Vftable symbol(s): `??_7ReactorContext@@6B@`

## ReactorData

**class** · size 0xb8 (pin) · bases `CPtred` (source) · vftable `0x142d88860` · source `src/ms2/commonfiles/reactordata.h:76` · status partial

RTTI `ReactorData` · TD `0x143a62b58` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `ATL::CAtlArray<`<br>`CStringA>` | `m_createAnims` | "createAnimation" |
| +0x38 | `ATL::CAtlArray<`<br>`CStringA>` | `m_reactAnims` | "reactAnimation" |
| +0x58 | `int` | `m_nId` | "id" |
| +0x5c | `float` | `m_fReactDistance` | "reactDistance" |
| +0x60 | `int` | `m_nReactTimeMSec` | "reactTimeMSec"<br>(15000) |
| +0x68 | `CStringA` | `m_strConnectedEffect` | "connectedEffect" |
| +0x70 | `int` | `m_nGameEventId` | "gameEventId" |
| +0x78 | `ATL::CAtlArray<`<br>`StatePtr>` | `m_states` | "reactorStateList"<br>(ids resolved through<br>the state table) |
| +0x98 | `ATL::CAtlArray<`<br>`ItemEntity>` | `m_rewards` | "rewardItemListXml" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ReactorData` | `0x14076aab0` | `virtual ~ReactorData()` |

### Vftable `0x142d88860` · subobject +0x0 · 1 slots

COL `0x1432480d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14076d2c0` | `ReactorData::~ReactorData` | yes |

Vftable symbol(s): `??_7ReactorData@@6B@`

## ReactorStateData

**class** · size 0x80 (pin) · bases `CPtred` (source) · vftable `0x142d88850` · source `src/ms2/commonfiles/reactordata.h:48` · status partial

RTTI `ReactorStateData` · TD `0x143a62bd8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nType` | "type" (1 connect, 2 sleep,<br>3 reward) |
| +0x1c | `int` | `m_nId` | "id" |
| +0x20 | `int` | `m_nNextTimeSec` | "nextTimeSec" |
| +0x24 | `int` | `m_nExpireTimeSec` | "expireTimeSec" |
| +0x28 | `CStringA` | `m_strKfmName` | "kfmName" |
| +0x30 | `CStringA` | `m_strStartAni` | "startAni" |
| +0x38 | `CStringA` | `m_strIdleAni` | "idleAni" |
| +0x40 | `CStringA` | `m_str40` | (not loaded here) |
| +0x48 | `CStringW` | `m_strActionStringKey` | "actionStringKey" |
| +0x50 | `ConditionList` | `m_conditions` | <condItem> children |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ReactorStateData` | `0x14076a4b0` | `virtual`<br>`~ReactorStateData()` |

### Vftable `0x142d88850` · subobject +0x0 · 1 slots

COL `0x143248050` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14076d300` | `ReactorStateData::~ReactorStateData` | yes |

Vftable symbol(s): `??_7ReactorStateData@@6B@`

## RecipeLevel

**struct** · size 0x8 (pin) · vftable unknown · source `src/ms2/commonfiles/maidgradejockpottable.h:32` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `recipeId` |  |
| +0x04 | `int` | `requireLevel` |  |

## ReserveBannerInfo

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/commonfiles/ugcdef.h:594` · status full

RTTI `name`

> // One reserved hour of a banner (RTTI name from TPtredDummy<CRBMap<unsigned __int64, ReserveBannerInfo>>, the per

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CStringW` | `m_strName` |  |
| +0x08 | `int` | `m_nState` | written as a byte |

## RewardContents

**class** · size 0x40 (pin) · bases `CPtred` (source) · vftable `0x142d89638` · source `src/ms2/commonfiles/rewardcontentstable.h:58` · status partial

RTTI `RewardContents` · TD `0x143a62c90` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_nRewardId` | "rewardID" |
| +0x1c | `unsigned` | `m_nMesoTableId` | "mesoTableID" |
| +0x20 | `double` | `m_dMesoFactor` | "mesoFactor" |
| +0x28 | `unsigned` | `m_nExpTableId` | "expTableID" |
| +0x30 | `double` | `m_dExpFactor` | "expFactor" |
| +0x38 | `unsigned` | `m_nItemTableId` | "itemTableID" |
| +0x3c | `unsigned` | `m_nAdventureExpTableId` | "adventureExpTableID" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~RewardContents` | `0x140778240` | `virtual ~RewardContents(`<br>`) = default` |

### Vftable `0x142d89638` · subobject +0x0 · 1 slots

COL `0x143248308` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140778f60` | `RewardContents::~RewardContents` | yes |

Vftable symbol(s): `??_7RewardContents@@6B@`

## RewardContentsItem

**class** · size 0x38 (pin) · bases `ItemEntity` (source) · vftable `0x142d895d0` (base subobject) · source `src/ms2/commonfiles/rewardcontentstable.h:18` · status partial

RTTI `RewardContentsItem` · TD `0x143a62c00` · 2 RTTI vftables, 7 slots · flags: vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ItemEntity` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `ItemAble` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_nProb` | "prob" (0 = always) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~RewardContentsItem` | `0x140778260` | `virtual`<br>`~RewardContentsItem()`<br>`= default` |
| 2 | own | `vfunc_2` | `0x1407703f0` | `virtual void vfunc_2(`<br>`void* pNode)` |

### Vftable `0x142d895d0` · subobject +0x0 · 3 slots

COL `0x143248150` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140778fa0` | `RewardContentsItem::~RewardContentsItem` | yes |
| 1 | `0x14026ad60` | `ItemEntity::vfunc_1` | yes |
| 2 | `0x1407703f0` | `RewardContentsItem::vfunc_2` | yes |

### Vftable `0x142d895f0` · subobject +0x18 · 4 slots

COL `0x1432481e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14026af70` | `ItemEntity::vfunc_o18_0` | yes |
| 1 | `0x14026af90` | `ItemEntity::vfunc_o18_1` | yes |
| 2 | `0x14026afb0` | `ItemEntity::vfunc_o18_2` | yes |
| 3 | `0x14026afd0` | `ItemEntity::vfunc_o18_3` | yes |

Vftable symbol(s): `??_7RewardContentsItem@@6BCPtred@@@`, `??_7RewardContentsItem@@6BItemAble@@@`

## RewardContentsItemGroup

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142d89618` · source `src/ms2/commonfiles/rewardcontentstable.h:30` · status partial

RTTI `RewardContentsItemGroup` · TD `0x143a62c30` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `Unk_DcLevelRange` | `m_levelRange` | "minLevel" / "maxLevel" |
| +0x20 | `std::vector<MS2Ptr<`<br>`RewardContentsItem> >` | `m_items` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~RewardContentsItemGroup` | `0x140778280` | `virtual`<br>`~RewardContentsItemGroup(`<br>`) = default` |

### Vftable `0x142d89618` · subobject +0x0 · 1 slots

COL `0x143248208` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140778fe0` | `RewardContentsItemGroup::`<br>`~RewardContentsItemGroup` | yes |

Vftable symbol(s): `??_7RewardContentsItemGroup@@6B@`

## RewardContentsItemTable

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142d89628` · source `src/ms2/commonfiles/rewardcontentstable.h:44` · status partial

RTTI `RewardContentsItemTable` · TD `0x143a62c60` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_nItemTableId` | "itemTableID" |
| +0x20 | `std::vector<MS2Ptr<`<br>`RewardContentsItemGroup> >` | `m_groups` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~RewardContentsItemTable` | `0x1407782b0` | `virtual`<br>`~RewardContentsItemTable(`<br>`) = default` |

### Vftable `0x142d89628` · subobject +0x0 · 1 slots

COL `0x143248288` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140779020` | `RewardContentsItemTable::`<br>`~RewardContentsItemTable` | yes |

Vftable symbol(s): `??_7RewardContentsItemTable@@6B@`

## RewardContentsTable

**class** · size 0x38 (pin) · bases `TSingleton<RewardContentsTable>` (source) · vftable `0x142d89658` · source `src/ms2/commonfiles/rewardcontentstable.h:76` · status partial

RTTI `RewardContentsTable` · TD `0x143a62cb8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI RewardContentsTable, 0x38 bytes.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`RewardContentsTable>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `std::map<unsigned,`<br>`std::vector<__int64>`<br>`>` | `m_mesoTables` | meso table id -> meso by<br>level |
| +0x18 | `std::map<unsigned,`<br>`MS2Ptr<`<br>`RewardContentsItemTable>`<br>`>` | `m_itemTables` |  |
| +0x28 | `std::map<unsigned,`<br>`MS2Ptr<RewardContents>`<br>`>` | `m_rewards` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~RewardContentsTable` | `0x140770cd0` | `virtual`<br>`~RewardContentsTable(`<br>`)` |

### Vftable `0x142d89658` · subobject +0x0 · 1 slots

COL `0x143248388` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140779060` | `RewardContentsTable::~RewardContentsTable` | yes |

Vftable symbol(s): `??_7RewardContentsTable@@6B@`

*Nested types:* `Result`

## RideeItemInfo

**class** · size 0x90 (pin) · bases `CPtred` (source) · vftable `0x142d9fff8` · source `src/ms2/commonfiles/ugcdef.h:570` · status partial

RTTI `RideeItemInfo` · TD `0x143a66f48` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nId` |  |
| +0x20 | `__int64` | `m_nUid` |  |
| +0x28 | `CUgcItemLook` | `m_look` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~RideeItemInfo` | `0x1408971f0` | `virtual ~RideeItemInfo()` |

### Vftable `0x142d9fff8` · subobject +0x0 · 1 slots

COL `0x14324fcb8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14089a710` | `RideeItemInfo::~RideeItemInfo` | yes |

Vftable symbol(s): `??_7RideeItemInfo@@6B@`

## RideOffAction

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142d89988` · source `src/ms2/commonfiles/rideonaction.h:61` · status partial

RTTI `of` · TD `0x143a62de8` · 1 RTTI vftables, 3 slots · flags: offsets-incomplete, rtti-vftables

> // NOT an original header: class names come from the RTTI of MapleStory2.exe (RideOnAction*, RideOffAction*); member names are

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nType` | (see the derived classes) |
| +0x1c | `unsigned int` | `m_nArg` |  |
| - | `int` | `m_n20` |  |
| - | `int` | `m_n24` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~RideOffAction` | `0x14077e4f0` | `virtual ~RideOffAction()` |
| 1 | own | `vfunc_1` | `0x14077e520` | `virtual void vfunc_1(`<br>`COutputStream* pStream)` |
| 2 | own | `vfunc_2` | `0x14077e570` | `virtual void vfunc_2(`<br>`CInputStream* pStream)` |

### Vftable `0x142d89988` · subobject +0x0 · 3 slots

COL `0x143248698` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140781280` | `RideOffAction::~RideOffAction` | yes |
| 1 | `0x14077e520` | `RideOffAction::vfunc_1` | yes |
| 2 | `0x14077e570` | `RideOffAction::vfunc_2` | yes |

Vftable symbol(s): `??_7RideOffAction@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/stateemotionidle.cpp:91`

## RideOffActionAdditionalEffect

**class** · size 0x28 (pin) · bases `RideOffAction` (source) · vftable `0x142d89b88` · source `src/ms2/commonfiles/rideonaction.h:216` · status full

RTTI `RideOffActionAdditionalEffect` · TD `0x143a630d8` · 1 RTTI vftables, 3 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `RideOffAction` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d89b88` · subobject +0x0 · 3 slots

COL `0x143248f10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407812c0` | `RideOffActionAdditionalEffect::`<br>`~RideOffActionAdditionalEffect` | - |
| 1 | `0x14077e520` | `RideOffAction::vfunc_1` | yes |
| 2 | `0x14077e570` | `RideOffAction::vfunc_2` | yes |

Vftable symbol(s): `??_7RideOffActionAdditionalEffect@@6B@`

## RideOffActionAutoClimb

**class** · size 0x28 (pin) · bases `RideOffAction` (source) · vftable `0x142d89aa8` · source `src/ms2/commonfiles/rideonaction.h:259` · status full

RTTI `RideOffActionAutoClimb` · TD `0x143a62f80` · 1 RTTI vftables, 3 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `RideOffAction` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d89aa8` · subobject +0x0 · 3 slots

COL `0x143248b58` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140781300` | `RideOffActionAutoClimb::`<br>`~RideOffActionAutoClimb` | - |
| 1 | `0x14077fc80` | `RideOffActionAutoClimb::vfunc_1` | - |
| 2 | `0x14077fcb0` | `RideOffActionAutoClimb::vfunc_2` | - |

Vftable symbol(s): `??_7RideOffActionAutoClimb@@6B@`

## RideOffActionAutoInteraction

**class** · size 0x38 (pin) · bases `RideOffAction` (source) · vftable `0x142d89c08` · source `src/ms2/commonfiles/rideonaction.h:246` · status full

RTTI `RideOffActionAutoInteraction` · TD `0x143a631a0` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `RideOffAction` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_n28` |  |
| +0x2c | `unsigned int` | `m_n2c` |  |
| +0x30 | `int` | `m_n30` |  |

### Vftable `0x142d89c08` · subobject +0x0 · 3 slots

COL `0x143249130` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140781340` | `RideOffActionAutoInteraction::`<br>`~RideOffActionAutoInteraction` | - |
| 1 | `0x140780890` | `RideOffActionAutoInteraction::vfunc_1` | - |
| 2 | `0x140780910` | `RideOffActionAutoInteraction::vfunc_2` | - |

Vftable symbol(s): `??_7RideOffActionAutoInteraction@@6B@`

## RideOffActionBeautyShop

**class** · size 0x28 (pin) · bases `RideOffAction` (source) · vftable `0x142d899a8` · source `src/ms2/commonfiles/rideonaction.h:123` · status full

RTTI `RideOffActionBeautyShop` · TD `0x143a62e10` · 1 RTTI vftables, 3 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `RideOffAction` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d899a8` · subobject +0x0 · 3 slots

COL `0x143248718` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140781380` | `RideOffActionBeautyShop::`<br>`~RideOffActionBeautyShop` | - |
| 1 | `0x14077f1f0` | `RideOffActionBeautyShop::vfunc_1` | - |
| 2 | `0x14077f220` | `RideOffActionBeautyShop::vfunc_2` | - |

Vftable symbol(s): `??_7RideOffActionBeautyShop@@6B@`

## RideOffActionCashCall

**class** · size 0x38 (pin) · bases `RideOffAction` (source) · vftable `0x142d89a48` · source `src/ms2/commonfiles/rideonaction.h:110` · status full

RTTI `RideOffActionCashCall` · TD `0x143a62ef8` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `RideOffAction` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_n28` |  |
| +0x2c | `unsigned int` | `m_n2c` |  |
| +0x30 | `__int64` | `m_n30` |  |

### Vftable `0x142d89a48` · subobject +0x0 · 3 slots

COL `0x1432489c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407813c0` | `RideOffActionCashCall::`<br>`~RideOffActionCashCall` | - |
| 1 | `0x14077f8d0` | `RideOffActionCashCall::vfunc_1` | - |
| 2 | `0x14077f950` | `RideOffActionCashCall::vfunc_2` | - |

Vftable symbol(s): `??_7RideOffActionCashCall@@6B@`

## RideOffActionCoupleEmotion

**class** · size 0x38 (pin) · bases `RideOffAction` (source) · vftable `0x142d89c28` · source `src/ms2/commonfiles/rideonaction.h:269` · status full

RTTI `RideOffActionCoupleEmotion` · TD `0x143a631d8` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `RideOffAction` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_n28` |  |
| +0x30 | `__int64` | `m_n30` |  |

### Vftable `0x142d89c28` · subobject +0x0 · 3 slots

COL `0x1432491b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140781400` | `RideOffActionCoupleEmotion::`<br>`~RideOffActionCoupleEmotion` | - |
| 1 | `0x140780a20` | `RideOffActionCoupleEmotion::vfunc_1` | - |
| 2 | `0x140780a80` | `RideOffActionCoupleEmotion::vfunc_2` | - |

Vftable symbol(s): `??_7RideOffActionCoupleEmotion@@6B@`

## RideOffActionDead

**class** · size 0x28 (pin) · bases `RideOffAction` (source) · vftable `0x142d89b68` · source `src/ms2/commonfiles/rideonaction.h:208` · status full

RTTI `RideOffActionDead` · TD `0x143a630b0` · 1 RTTI vftables, 3 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `RideOffAction` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d89b68` · subobject +0x0 · 3 slots

COL `0x143248e88` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140781440` | `RideOffActionDead::~RideOffActionDead` | - |
| 1 | `0x14077e520` | `RideOffAction::vfunc_1` | yes |
| 2 | `0x14077e570` | `RideOffAction::vfunc_2` | yes |

Vftable symbol(s): `??_7RideOffActionDead@@6B@`

## RideOffActionDisableField

**class** · size 0x28 (pin) · bases `RideOffAction` (source) · vftable `0x142d89b48` · source `src/ms2/commonfiles/rideonaction.h:200` · status full

RTTI `RideOffActionDisableField` · TD `0x143a63080` · 1 RTTI vftables, 3 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `RideOffAction` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d89b48` · subobject +0x0 · 3 slots

COL `0x143248e00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140781480` | `RideOffActionDisableField::`<br>`~RideOffActionDisableField` | - |
| 1 | `0x14077e520` | `RideOffAction::vfunc_1` | yes |
| 2 | `0x14077e570` | `RideOffAction::vfunc_2` | yes |

Vftable symbol(s): `??_7RideOffActionDisableField@@6B@`

## RideOffActionGroggy

**class** · size 0x28 (pin) · bases `RideOffAction` (source) · vftable `0x142d89c88` · source `src/ms2/commonfiles/rideonaction.h:317` · status full

RTTI `RideOffActionGroggy` · TD `0x143a63278` · 1 RTTI vftables, 3 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `RideOffAction` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d89c88` · subobject +0x0 · 3 slots

COL `0x143249350` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407814c0` | `RideOffActionGroggy::~RideOffActionGroggy` | - |
| 1 | `0x14077e520` | `RideOffAction::vfunc_1` | yes |
| 2 | `0x14077e570` | `RideOffAction::vfunc_2` | yes |

Vftable symbol(s): `??_7RideOffActionGroggy@@6B@`

## RideOffActionHideAndSeek

**class** · size 0x28 (pin) · bases `RideOffAction` (source) · vftable `0x142d89cc8` · source `src/ms2/commonfiles/rideonaction.h:346` · status full

RTTI `RideOffActionHideAndSeek` · TD `0x143a632d8` · 1 RTTI vftables, 3 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `RideOffAction` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d89cc8` · subobject +0x0 · 3 slots

COL `0x143249460` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140781500` | `RideOffActionHideAndSeek::`<br>`~RideOffActionHideAndSeek` | - |
| 1 | `0x14077e520` | `RideOffAction::vfunc_1` | yes |
| 2 | `0x14077e570` | `RideOffAction::vfunc_2` | yes |

Vftable symbol(s): `??_7RideOffActionHideAndSeek@@6B@`

## RideOffActionHold

**class** · size 0x28 (pin) · bases `RideOffAction` (source) · vftable `0x142d89a88` · source `src/ms2/commonfiles/rideonaction.h:145` · status full

RTTI `RideOffActionHold` · TD `0x143a62f58` · 1 RTTI vftables, 3 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `RideOffAction` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d89a88` · subobject +0x0 · 3 slots

COL `0x143248ad0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140781540` | `RideOffActionHold::~RideOffActionHold` | - |
| 1 | `0x14077fba0` | `RideOffActionHold::vfunc_1` | - |
| 2 | `0x14077fbd0` | `RideOffActionHold::vfunc_2` | - |

Vftable symbol(s): `??_7RideOffActionHold@@6B@`

## RideOffActionHomeConvenient

**class** · size 0x30 (pin) · bases `RideOffAction` (source) · vftable `0x142d89b28` · source `src/ms2/commonfiles/rideonaction.h:189` · status full

RTTI `RideOffActionHomeConvenient` · TD `0x143a63048` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `RideOffAction` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `unsigned int` | `m_n28` |  |

### Vftable `0x142d89b28` · subobject +0x0 · 3 slots

COL `0x143248d78` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140781580` | `RideOffActionHomeConvenient::`<br>`~RideOffActionHomeConvenient` | - |
| 1 | `0x140780110` | `RideOffActionHomeConvenient::vfunc_1` | - |
| 2 | `0x140780160` | `RideOffActionHomeConvenient::vfunc_2` | - |

Vftable symbol(s): `??_7RideOffActionHomeConvenient@@6B@`

## RideOffActionHomemade

**class** · size 0x40 (pin) · bases `RideOffAction` (source) · vftable `0x142d89bc8` · source `src/ms2/commonfiles/rideonaction.h:232` · status full

RTTI `RideOffActionHomemade` · TD `0x143a63140` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `RideOffAction` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `CString` | `m_s28` |  |
| +0x30 | `int` | `m_n30` |  |
| +0x34 | `unsigned int` | `m_n34` |  |
| +0x38 | `int` | `m_n38` |  |

### Vftable `0x142d89bc8` · subobject +0x0 · 3 slots

COL `0x143249020` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407815c0` | `RideOffActionHomemade::`<br>`~RideOffActionHomemade` | - |
| 1 | `0x1407804c0` | `RideOffActionHomemade::vfunc_1` | - |
| 2 | `0x140780560` | `RideOffActionHomemade::vfunc_2` | - |

Vftable symbol(s): `??_7RideOffActionHomemade@@6B@`

## RideOffActionInteract

**class** · size 0x38 (pin) · bases `RideOffAction` (source) · vftable `0x142d89a08` · source `src/ms2/commonfiles/rideonaction.h:87` · status full

RTTI `RideOffActionInteract` · TD `0x143a62ea0` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `RideOffAction` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_n28` |  |
| +0x30 | `CString` | `m_s30` |  |

### Vftable `0x142d89a08` · subobject +0x0 · 3 slots

COL `0x1432488b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140781600` | `RideOffActionInteract::`<br>`~RideOffActionInteract` | - |
| 1 | `0x14077f620` | `RideOffActionInteract::vfunc_1` | - |
| 2 | `0x14077f690` | `RideOffActionInteract::vfunc_2` | - |

Vftable symbol(s): `??_7RideOffActionInteract@@6B@`

## RideOffActionNurturing

**class** · size 0x38 (pin) · bases `RideOffAction` (source) · vftable `0x142d89be8` · source `src/ms2/commonfiles/rideonaction.h:305` · status full

RTTI `RideOffActionNurturing` · TD `0x143a63170` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `RideOffAction` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `CString` | `m_s28` |  |
| +0x30 | `int` | `m_n30` |  |

### Vftable `0x142d89be8` · subobject +0x0 · 3 slots

COL `0x1432490a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140781640` | `RideOffActionNurturing::`<br>`~RideOffActionNurturing` | - |
| 1 | `0x1407806f0` | `RideOffActionNurturing::vfunc_1` | - |
| 2 | `0x140780760` | `RideOffActionNurturing::vfunc_2` | - |

Vftable symbol(s): `??_7RideOffActionNurturing@@6B@`

## RideOffActionReact

**class** · size 0x38 (pin) · bases `RideOffAction` (source) · vftable `0x142d89c48` · source `src/ms2/commonfiles/rideonaction.h:281` · status full

RTTI `RideOffActionReact` · TD `0x143a63210` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `RideOffAction` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_n28` |  |
| +0x30 | `CString` | `m_s30` |  |

### Vftable `0x142d89c48` · subobject +0x0 · 3 slots

COL `0x143249240` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140781680` | `RideOffActionReact::~RideOffActionReact` | - |
| 1 | `0x140780ba0` | `RideOffActionReact::vfunc_1` | - |
| 2 | `0x140780c10` | `RideOffActionReact::vfunc_2` | - |

Vftable symbol(s): `??_7RideOffActionReact@@6B@`

## RideOffActionRecall

**class** · size 0x30 (pin) · bases `RideOffAction` (source) · vftable `0x142d89ac8` · source `src/ms2/commonfiles/rideonaction.h:155` · status full

RTTI `RideOffActionRecall` · TD `0x143a62fb0` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `RideOffAction` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `__int64` | `m_n28` |  |

### Vftable `0x142d89ac8` · subobject +0x0 · 3 slots

COL `0x143248be0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407816c0` | `RideOffActionRecall::~RideOffActionRecall` | - |
| 1 | `0x14077fd70` | `RideOffActionRecall::vfunc_1` | - |
| 2 | `0x14077fdc0` | `RideOffActionRecall::vfunc_2` | - |

Vftable symbol(s): `??_7RideOffActionRecall@@6B@`

## RideOffActionRidingUI

**class** · size 0x28 (pin) · bases `RideOffAction` (source) · vftable `0x142d89ba8` · source `src/ms2/commonfiles/rideonaction.h:224` · status full

RTTI `RideOffActionRidingUI` · TD `0x143a63110` · 1 RTTI vftables, 3 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `RideOffAction` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d89ba8` · subobject +0x0 · 3 slots

COL `0x143248f98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140781700` | `RideOffActionRidingUI::`<br>`~RideOffActionRidingUI` | - |
| 1 | `0x14077e520` | `RideOffAction::vfunc_1` | yes |
| 2 | `0x14077e570` | `RideOffAction::vfunc_2` | yes |

Vftable symbol(s): `??_7RideOffActionRidingUI@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/uimainplayerinfo.cpp:231`

## RideOffActionSummonPetOn

**class** · size 0x38 (pin) · bases `RideOffAction` (source) · vftable `0x142d89ae8` · source `src/ms2/commonfiles/rideonaction.h:166` · status full

RTTI `RideOffActionSummonPetOn` · TD `0x143a62fe0` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `RideOffAction` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `__int64` | `m_n28` |  |
| +0x30 | `unsigned int` | `m_n30` |  |

### Vftable `0x142d89ae8` · subobject +0x0 · 3 slots

COL `0x143248c68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140781740` | `RideOffActionSummonPetOn::`<br>`~RideOffActionSummonPetOn` | - |
| 1 | `0x14077fea0` | `RideOffActionSummonPetOn::vfunc_1` | - |
| 2 | `0x14077ff00` | `RideOffActionSummonPetOn::vfunc_2` | - |

Vftable symbol(s): `??_7RideOffActionSummonPetOn@@6B@`

## RideOffActionSummonPetTransfer

**class** · size 0x30 (pin) · bases `RideOffAction` (source) · vftable `0x142d89b08` · source `src/ms2/commonfiles/rideonaction.h:178` · status full

RTTI `RideOffActionSummonPetTransfer` · TD `0x143a63010` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `RideOffAction` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `__int64` | `m_n28` |  |

### Vftable `0x142d89b08` · subobject +0x0 · 3 slots

COL `0x143248cf0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140781780` | `RideOffActionSummonPetTransfer::`<br>`~RideOffActionSummonPetTransfer` | - |
| 1 | `0x14077fff0` | `RideOffActionSummonPetTransfer::vfunc_1` | - |
| 2 | `0x140780040` | `RideOffActionSummonPetTransfer::vfunc_2` | - |

Vftable symbol(s): `??_7RideOffActionSummonPetTransfer@@6B@`

## RideOffActionTakeLR

**class** · size 0x30 (pin) · bases `RideOffAction` (source) · vftable `0x142d89a68` · source `src/ms2/commonfiles/rideonaction.h:133` · status full

RTTI `RideOffActionTakeLR` · TD `0x143a62f28` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `RideOffAction` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `unsigned int` | `m_n28` |  |
| +0x2c | `int` | `m_n2c` |  |

### Vftable `0x142d89a68` · subobject +0x0 · 3 slots

COL `0x143248a48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407817c0` | `RideOffActionTakeLR::~RideOffActionTakeLR` | - |
| 1 | `0x14077fa60` | `RideOffActionTakeLR::vfunc_1` | - |
| 2 | `0x14077fac0` | `RideOffActionTakeLR::vfunc_2` | - |

Vftable symbol(s): `??_7RideOffActionTakeLR@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/stateemotionidle.cpp:98`

## RideOffActionTaxi

**class** · size 0x30 (pin) · bases `RideOffAction` (source) · vftable `0x142d89a28` · source `src/ms2/commonfiles/rideonaction.h:99` · status full

RTTI `RideOffActionTaxi` · TD `0x143a62ed0` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `RideOffAction` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_n28` |  |

### Vftable `0x142d89a28` · subobject +0x0 · 3 slots

COL `0x143248938` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140781800` | `RideOffActionTaxi::~RideOffActionTaxi` | - |
| 1 | `0x14077f7b0` | `RideOffActionTaxi::vfunc_1` | - |
| 2 | `0x14077f7f0` | `RideOffActionTaxi::vfunc_2` | - |

Vftable symbol(s): `??_7RideOffActionTaxi@@6B@`

## RideOffActionUnRideSkill

**class** · size 0x28 (pin) · bases `RideOffAction` (source) · vftable `0x142d89ca8` · source `src/ms2/commonfiles/rideonaction.h:325` · status full

RTTI `RideOffActionUnRideSkill` · TD `0x143a632a8` · 1 RTTI vftables, 3 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `RideOffAction` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d89ca8` · subobject +0x0 · 3 slots

COL `0x1432493d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140781840` | `RideOffActionUnRideSkill::`<br>`~RideOffActionUnRideSkill` | - |
| 1 | `0x14077e520` | `RideOffAction::vfunc_1` | yes |
| 2 | `0x14077e570` | `RideOffAction::vfunc_2` | yes |

Vftable symbol(s): `??_7RideOffActionUnRideSkill@@6B@`

## RideOffActionUseFunctionItem

**class** · size 0x38 (pin) · bases `RideOffAction` (source) · vftable `0x142d89c68` · source `src/ms2/commonfiles/rideonaction.h:293` · status full

RTTI `RideOffActionUseFunctionItem` · TD `0x143a63240` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `RideOffAction` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `__int64` | `m_n28` |  |
| +0x30 | `CStringW` | `m_s30` |  |

### Vftable `0x142d89c68` · subobject +0x0 · 3 slots

COL `0x1432492c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140781880` | `RideOffActionUseFunctionItem::`<br>`~RideOffActionUseFunctionItem` | - |
| 1 | `0x140780d50` | `RideOffActionUseFunctionItem::vfunc_1` | - |
| 2 | `0x140780dc0` | `RideOffActionUseFunctionItem::vfunc_2` | - |

Vftable symbol(s): `??_7RideOffActionUseFunctionItem@@6B@`

## RideOffActionUseGlideItem

**class** · size 0x38 (pin) · bases `RideOffAction` (source) · vftable `0x142d899e8` · source `src/ms2/commonfiles/rideonaction.h:333` · status full

RTTI `RideOffActionUseGlideItem` · TD `0x143a62e70` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `RideOffAction` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `__int64` | `m_n28` |  |
| +0x30 | `bool` | `m_b30` |  |
| +0x34 | `int` | `m_n34` |  |

### Vftable `0x142d899e8` · subobject +0x0 · 3 slots

COL `0x143248828` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407818c0` | `RideOffActionUseGlideItem::`<br>`~RideOffActionUseGlideItem` | - |
| 1 | `0x14077f470` | `RideOffActionUseGlideItem::vfunc_1` | - |
| 2 | `0x14077f4f0` | `RideOffActionUseGlideItem::vfunc_2` | - |

Vftable symbol(s): `??_7RideOffActionUseGlideItem@@6B@`

## RideOffActionUseSkill

**class** · size 0x38 (pin) · bases `RideOffAction` (source) · vftable `0x142d899c8` · source `src/ms2/commonfiles/rideonaction.h:74` · status full

RTTI `RideOffActionUseSkill` · TD `0x143a62e40` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `RideOffAction` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_n28` |  |
| +0x2c | `bool` | `m_b2c` |  |
| +0x30 | `int` | `m_n30` |  |

### Vftable `0x142d899c8` · subobject +0x0 · 3 slots

COL `0x1432487a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140781900` | `RideOffActionUseSkill::`<br>`~RideOffActionUseSkill` | - |
| 1 | `0x14077f2f0` | `RideOffActionUseSkill::vfunc_1` | - |
| 2 | `0x14077f360` | `RideOffActionUseSkill::vfunc_2` | - |

Vftable symbol(s): `??_7RideOffActionUseSkill@@6B@`

## RideOnAction

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142d89908` · source `src/ms2/commonfiles/rideonaction.h:13` · status partial

RTTI `of` · TD `0x143a62d28` · 1 RTTI vftables, 3 slots · flags: offsets-incomplete, rtti-vftables

> // NOT an original header: class names come from the RTTI of MapleStory2.exe (RideOnAction*, RideOffAction*); member names are

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nType` | (0 base, 1 UseItem, 2 AdditionalEffect, 3<br>HideAndSeek) |
| - | `int` | `m_n1c` |  |
| - | `int` | `m_n20` |  |
| - | `int` | `m_n24` |  |
| - | `bool` | `m_b28` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~RideOnAction` | `0x14077dd80` | `virtual ~RideOnAction()` |
| 1 | own | `vfunc_1` | `0x14077ddb0` | `virtual void vfunc_1(`<br>`COutputStream* pStream)` |
| 2 | own | `vfunc_2` | `0x14077de30` | `virtual void vfunc_2(`<br>`CInputStream* pStream)` |

### Vftable `0x142d89908` · subobject +0x0 · 3 slots

COL `0x143248480` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140781940` | `RideOnAction::~RideOnAction` | yes |
| 1 | `0x14077ddb0` | `RideOnAction::vfunc_1` | yes |
| 2 | `0x14077de30` | `RideOnAction::vfunc_2` | yes |

Vftable symbol(s): `??_7RideOnAction@@6B@`

## RideOnActionAdditionalEffect

**class** · size 0x38 (pin) · bases `RideOnAction` (source) · vftable `0x142d89948` · source `src/ms2/commonfiles/rideonaction.h:41` · status full

RTTI `RideOnActionAdditionalEffect` · TD `0x143a62d80` · 1 RTTI vftables, 3 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `RideOnAction` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_n30` |  |
| - | `short` | `m_s34` |  |

### Vftable `0x142d89948` · subobject +0x0 · 3 slots

COL `0x143248588` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140781980` | `RideOnActionAdditionalEffect::`<br>`~RideOnActionAdditionalEffect` | - |
| 1 | `0x14077e350` | `RideOnActionAdditionalEffect::vfunc_1` | - |
| 2 | `0x14077e3b0` | `RideOnActionAdditionalEffect::vfunc_2` | - |

Vftable symbol(s): `??_7RideOnActionAdditionalEffect@@6B@`

## RideOnActionHideAndSeek

**class** · size 0x30 (pin) · bases `RideOnAction` (source) · vftable `0x142d89968` · source `src/ms2/commonfiles/rideonaction.h:53` · status full

RTTI `RideOnActionHideAndSeek` · TD `0x143a62db8` · 1 RTTI vftables, 3 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `RideOnAction` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d89968` · subobject +0x0 · 3 slots

COL `0x143248610` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407819c0` | `RideOnActionHideAndSeek::`<br>`~RideOnActionHideAndSeek` | - |
| 1 | `0x14077ddb0` | `RideOnAction::vfunc_1` | yes |
| 2 | `0x14077de30` | `RideOnAction::vfunc_2` | yes |

Vftable symbol(s): `??_7RideOnActionHideAndSeek@@6B@`

## RideOnActionUseItem

**class** · size 0xa8 (pin) · bases `RideOnAction` (source) · vftable `0x142d89928` · source `src/ms2/commonfiles/rideonaction.h:28` · status full

RTTI `RideOnActionUseItem` · TD `0x143a62d50` · 1 RTTI vftables, 3 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `RideOnAction` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_n30` |  |
| - | `__int64` | `m_n38` |  |
| +0x40 | `CUgcItemLook` | `m_look` |  |

### Vftable `0x142d89928` · subobject +0x0 · 3 slots

COL `0x143248500` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140781a00` | `RideOnActionUseItem::~RideOnActionUseItem` | - |
| 1 | `0x14077e1d0` | `RideOnActionUseItem::vfunc_1` | - |
| 2 | `0x14077e240` | `RideOnActionUseItem::vfunc_2` | - |

Vftable symbol(s): `??_7RideOnActionUseItem@@6B@`

## RpsContext

**class** · size 0x68 (pin) · bases `CPtred` (source) · vftable `0x142d41590` · source `src/ms2/commonfiles/gameevent.h:1724` · status full

RTTI `RpsContext` · TD `0x143a59d80` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CStringW` | `m_strTitle` |  |
| - | `int` | `m_20` |  |
| - | `int` | `m_pad_24` |  |
| +0x28 | `ATL::CAtlArray<MS2Ptr<RewardData> >` | `m_rewards` |  |
| - | `int` | `m_48` |  |
| - | `int` | `m_pad_4c` |  |
| +0x50 | `__int64` | `m_endTime` |  |
| +0x58 | `MS2Ptr<RpsGameData>` | `m_spGameData` |  |

### Vftable `0x142d41590` · subobject +0x0 · 1 slots

COL `0x143232b10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eb750` | `RpsContext::~RpsContext` | - |

Vftable symbol(s): `??_7RpsContext@@6B@`

*Nested types:* `RewardData`

## RpsGameData

**class** · size 0x110 (pin) · bases `CPtred` (source) · vftable `0x142e20df8` · source `src/ms2/commonfiles/gameevent.h:1707` · status full

RTTI `RpsGameData` · TD `0x143a74df8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `Play` | `m_play` |  |
| +0x50 | `Result` | `m_results[3]` | result/draw, win, lose |

### Vftable `0x142e20df8` · subobject +0x0 · 1 slots

COL `0x14326db00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cea030` | `RpsGameData::~RpsGameData` | - |

Vftable symbol(s): `??_7RpsGameData@@6B@`

*Nested types:* `Result`, `Play`

## SAHotTimeEventContext

**struct** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142d41478` · source `src/ms2/commonfiles/gameevent.h:1748` · status full

RTTI `SAHotTimeEventContext` · TD `0x143a5b2a0` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `std::map<int, int>` | `m_18` | GameEventSAHotTime's SA values |
| - | `CStringW` | `m_28` | the notice |
| - | `int` | `m_30` | 1 for the PC bang variant |
| - | `int` | `m_pad_34` |  |

### Vftable `0x142d41478` · subobject +0x0 · 1 slots

COL `0x143236828` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eb790` | `SAHotTimeEventContext::`<br>`~SAHotTimeEventContext` | - |

Vftable symbol(s): `??_7SAHotTimeEventContext@@6B@`

## SaleCube

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142d3f098` · source `src/ms2/commonfiles/gameevent.h:1756` · status full

RTTI `SaleCube` · TD `0x143a59c08` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_SaleHousingKey` | `m_18` | GameEventSaleHousing: the m_68 list<br>(the map key) |
| - | `unsigned` | `m_1c` | the m_70 list |
| - | `int` | `m_20` | the m_78 list |
| - | `int` | `m_pad_24` |  |

### Vftable `0x142d3f098` · subobject +0x0 · 1 slots

COL `0x143232790` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eb7d0` | `SaleCube::~SaleCube` | - |

Vftable symbol(s): `??_7SaleCube@@6B@`

## SetItemInfo

**class** · size 0x88 (pin) · bases `CPtred` (source) · vftable `0x142d8c998` · source `src/ms2/commonfiles/setiteminfo.h:15` · status partial

RTTI `SetItemInfo` · TD `0x143a639d0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // setiteminfo.h - SetItemInfo (RTTI .?AVSetItemInfo@@, 0x88 bytes, base CPtred): one <set> row of Table/SetItemInfo.xml

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_nId` | "id" |
| +0x20 | `std::vector<`<br>`unsigned>` | `m_items` | "itemIDs", the item ids<br>of the pieces |
| +0x38 | `ATL::CAtlMap<`<br>`unsigned, MS2Ptr<`<br>`SetItemOptionPart> >` | `m_parts` | the <part>s by piece<br>count |
| +0x80 | `bool` | `m_bShowEffect` | "showEffectIfItsSetItemMotion" |
| +0x81 | `bool` | `m_bDisableTooltip` | "isDisableTooltip" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~SetItemInfo` | `0x1407adff0` | `virtual ~SetItemInfo() =`<br>`default` |

### Vftable `0x142d8c998` · subobject +0x0 · 1 slots

COL `0x14324a360` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407ae0f0` | `SetItemInfo::~SetItemInfo` | yes |

Vftable symbol(s): `??_7SetItemInfo@@6B@`

## SetItemOptionPart

**class** · size 0xf8 (pin) · bases `CPtred` (source) · vftable `0x142d8dc08` · source `src/ms2/commonfiles/setitemoptionpart.h:13` · status full

RTTI `name` · TD `0x143a64040` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // setitemoptionpart.h - SetItemOptionPart (RTTI name), one part of a set item: the pieces needed for the set bonus

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_nCount` |  |
| +0x20 | `ATL::CAtlArray<int>` | `m_effectIds` |  |
| +0x40 | `ATL::CAtlArray<unsigned short>` | `m_effectLevels` |  |
| +0x60 | `CStringA` | `m_animationPrefix` |  |
| +0x68 | `CStringA` | `m_setEffect` |  |
| +0x70 | `CStringA` | `m_groundAttribute` |  |
| +0x78 | `StatMap` | `m_stats` |  |
| +0xb8 | `SpecialMap` | `m_specials` |  |

### Vftable `0x142d8dc08` · subobject +0x0 · 1 slots

COL `0x14324a880` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407c0660` | `SetItemOptionPart::~SetItemOptionPart` | - |

Vftable symbol(s): `??_7SetItemOptionPart@@6B@`

## SFileStringInfo

**class** · size 0x28 (pin) · vftable unknown · source `src/ms2/commonfiles/ms2filestring.h:248` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_index` |  |
| - | `std::string` | `m_archive` |  |

## SingletonObject

**class** · size 0x8 (scan) · vftable `0x142d8fbc0` · source `src/ms2/commonfiles/singletonobject.cpp:15` · status partial

RTTI `SingletonObject` · TD `0x143a644f8` · 1 RTTI vftables, 2 slots · flags: unit-local-view, no-fields, rtti-vftables

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~SingletonObject` | `0x1407dc970` | `virtual ~SingletonObject(`<br>`)` |
| 1 | own | `vfunc_1` | `0x1407dc990` | `virtual bool vfunc_1()` |

### Vftable `0x142d8fbc0` · subobject +0x0 · 2 slots

COL `0x14324b3c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407dd960` | `SingletonObject::~SingletonObject` | yes |
| 1 | `0x1407dc990` | `SingletonObject::vfunc_1` | yes |

Vftable symbol(s): `??_7SingletonObject@@6B@`

## SkillActionAdditional

**class** · size 0x70 (pin) · bases `CPtred` (source) · vftable `0x142d93710` · source `src/ms2/commonfiles/skillactionadditional.h:10` · status full

RTTI `SkillActionAdditional` · TD `0x143a65528` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // skillactionadditional.h - SkillActionAdditional (RTTI .?AVSkillActionAdditional@@, 0x70 bytes): one

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_nAdditionalID` | "additionalID" |
| +0x1c | `unsigned short` | `m_nLevel` | "level" |
| +0x20 | `unsigned` | `m_nLinkSkillID` |  |
| +0x24 | `unsigned` | `m_nOverlapCount` |  |
| +0x28 | `int` | `m_nSkillTarget` |  |
| +0x2c | `int` | `m_nSkillOwner` |  |
| +0x30 | `int` | `m_nDependOnDamageCount` |  |
| +0x34 | `SkillBeginCondition` | `m_beginCondition` |  |

### Vftable `0x142d93710` · subobject +0x0 · 1 slots

COL `0x14324bd40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140802470` | `SkillActionAdditional::`<br>`~SkillActionAdditional` | - |

Vftable symbol(s): `??_7SkillActionAdditional@@6B@`

## SkillActionSkill

**class** · size 0xb0 (pin) · bases `CPtred` (source) · vftable `0x142d93700` · source `src/ms2/commonfiles/skillactionskill.h:9` · status full

RTTI `SkillActionSkill` · TD `0x143a65500` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // skillactionskill.h - SkillActionSkill (RTTI .?AVSkillActionSkill@@, 0xb0 bytes): one <actionSkill> record of a skill

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `ATL::CAtlArray<unsigned`<br>`short>` | `m_arrLevel` | "level" |
| +0x38 | `ATL::CAtlArray<int>` | `m_arrSkillID` | "skillID" |
| +0x58 | `ATL::CAtlArray<int>` | `m_arrLinkSkillID` | "linkSkillID" |
| +0x78 | `unsigned` | `m_nOverlapCount` |  |
| +0x7c | `unsigned` | `m_nDelay` |  |
| +0x80 | `unsigned` | `m_nInterval` |  |
| +0x84 | `unsigned` | `m_nRemoveDelay` |  |
| +0x88 | `int` | `m_nImmediateActive` |  |
| +0x8c | `int` | `m_nFireCount` |  |
| +0x90 | `int` | `m_nNonTargetActive` |  |
| +0x94 | `int` | `m_nUseDirection` |  |
| +0x98 | `int` | `m_nOnlySensingActive` |  |
| +0x9c | `int` | `m_nActiveByIntervalTick` |  |
| +0xa0 | `int` | `m_nDependOnCasterState` |  |
| +0xa4 | `int` | `m_nIndependent` |  |
| +0xa8 | `int` | `m_nChain` |  |
| +0xac | `float` | `m_fChainDistance` |  |

### Vftable `0x142d93700` · subobject +0x0 · 1 slots

COL `0x14324bcc0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1408024b0` | `SkillActionSkill::~SkillActionSkill` | - |

Vftable symbol(s): `??_7SkillActionSkill@@6B@`

## SkillArrow

**struct** · size 0x68 (pin) · vftable unknown · source `src/ms2/commonfiles/skillattackdata.h:29` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nOverlap` |  |
| +0x04 | `int` | `m_nExplosion` |  |
| +0x08 | `SkillNonTarget` | `m_eNonTarget` |  |
| +0x0c | `int` | `m_nBounceType` |  |
| +0x10 | `int` | `m_nBounceCount` |  |
| +0x14 | `float` | `m_fBounceRadius` |  |
| +0x18 | `int` | `m_nBounceOverlap` |  |
| +0x1c | `int` | `m_nRayType` |  |
| +0x20 | `int` | `m_nRayPhysxTest` |  |
| +0x24 | `efd::Point3` | `m_collision` |  |
| +0x30 | `efd::Point3` | `m_collisionAdd` |  |
| +0x40 | `CString` | `m_strEffect` |  |
| +0x48 | `CString` | `m_strEffectRemain` |  |
| +0x50 | `CString` | `m_strEffectDestroy` |  |
| +0x58 | `CString` | `m_strTargetKeepEffect` |  |
| +0x60 | `CString` | `m_strEffectInvoke` |  |

## SkillAttackData

**class** · size 0x280 (pin) · bases `CPtred` (source) · vftable `0x142d90d90` · source `src/ms2/commonfiles/skillattackdata.h:129` · status full

RTTI `SkillAttackData` · TD `0x143a64520` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // skillattackdata.h - SkillAttackData (RTTI .?AVSkillAttackData@@, 0x280 bytes): one <attack> of a skill motion and its

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `SkillAttackType` | `m_eAttackType` | "attacktype" |
| - | `int` | `m_unk1c` |  |
| +0x20 | `CString` | `m_strPoint` |  |
| +0x28 | `unsigned` | `m_nPointGroupID` |  |
| +0x2c | `int` | `m_nTargetCount` |  |
| +0x30 | `int` | `m_nMagicPathID` |  |
| +0x34 | `int` | `m_nCubeMagicPathID` |  |
| +0x38 | `int` | `m_nDirection` |  |
| +0x3c | `int` | `m_nHitImmuneBreak` |  |
| +0x40 | `int` | `m_nBrokenOffence` |  |
| +0x44 | `float` | `m_fBrokenForce` |  |
| +0x48 | `SkillGrabTargetType` | `m_eGrabTargetType` |  |
| +0x50 | `ATL::CAtlArray<`<br>`CString>` | `m_arrGrabNodeCategory` |  |
| +0x70 | `CString` | `m_strCompulsionType` | (only compared and<br>saved) |
| +0x78 | `std::bitset<5>` | `m_compulsionType` |  |
| +0x7c | `SkillUnrideOnHit` | `m_eUnrideOnHit` |  |
| +0x80 | `int` | `m_nReleaseObjectWeaponOnHit` |  |
| +0x88 | `Unk_RangeProperty` | `m_range` |  |
| +0x100 | `SkillArrow` | `m_arrow` |  |
| +0x168 | `SkillDamage` | `m_damage` |  |
| +0x218 | `std::vector<`<br>`MS2Ptr<`<br>`SkillActionAdditional>`<br>`>` | `m_vAdditional` |  |
| +0x230 | `std::vector<`<br>`MS2Ptr<`<br>`SkillActionSkill> >` | `m_vSkill` |  |
| +0x248 | `SkillPause` | `m_pause` |  |
| +0x258 | `std::vector<`<br>`unsigned>` | `m_vSplashActiveSkillID` |  |
| +0x270 | `SkillChain` | `m_chain` |  |
| +0x278 | `SkillAttackMethodType` | `m_eAttackMethodType` |  |

### Vftable `0x142d90d90` · subobject +0x0 · 1 slots

COL `0x14324b440` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407e4810` | `SkillAttackData::~SkillAttackData` | - |

Vftable symbol(s): `??_7SkillAttackData@@6B@`

## SkillBeginCondition

**struct** · size 0x38 (pin) · vftable unknown · source `src/ms2/commonfiles/skillbegincondition.h:26` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `float` | `m_fProbability` |  |
| +0x04 | `int` | `m_nUseTargetCountFactor` |  |
| +0x08 | `int` | `m_nAllowBattleRidingState` |  |
| +0x0c | `int` | `m_nOnlyBattleRidingState` |  |
| +0x10 | `SkillHasBuffCondition` | `m_caster` |  |
| +0x24 | `SkillHasBuffCondition` | `m_target` |  |

## SkillChain

**struct** · size 0x8 (pin) · vftable unknown · source `src/ms2/commonfiles/skillattackdata.h:117` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CString` | `m_strEffect` |  |

## SkillCondition

**struct** · size 0xa0 (pin) · vftable unknown · source `src/ms2/commonfiles/skilloverlapcompare.h:71` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `float` | `m_fDefaultRechargingCooldownTime` |  |
| +0x04 | `int` | `m_nUseCoolDownShowUI` |  |
| +0x08 | `int` | `m_nOnlyShadowWorld` |  |
| +0x0c | `int` | `m_nOnlyFlyableMap` |  |
| +0x10 | `int` | `m_nAllowBattleRidingState` |  |
| +0x14 | `int` | `m_nOnlyBattleRidingState` |  |
| +0x18 | `int` | `m_nSp` | "sp" |
| +0x1c | `float` | `m_fInvokeEffectFactor` |  |
| +0x20 | `ATL::CAtlArray<`<br>`Unk_SkillWeapon>` | `m_arrWeapon` |  |
| +0x40 | `ATL::CAtlArray<unsigned>` | `m_arrRequireEffect` |  |
| +0x60 | `ATL::CAtlArray<unsigned>` | `m_arrRequireMapCodes` |  |
| +0x80 | `ATL::CAtlArray<int>` | `m_arrHasNotAdditionalEffectGroup` |  |

## SkillDamage

**struct** · size 0xb0 (pin) · vftable unknown · source `src/ms2/commonfiles/skillattackdata.h:56` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nCount` |  |
| +0x04 | `int` | `m_nHand` |  |
| +0x08 | `float` | `m_fRate` |  |
| +0x10 | `__int64` | `m_nValue` |  |
| +0x18 | `int` | `m_nNameIndex` | numbered by<br>SkillDataTable from<br>m_strEffectHit |
| +0x20 | `CString` | `m_strEffectHit` |  |
| +0x28 | `CString` | `m_strEffectRemain` |  |
| +0x30 | `int` | `m_nIsConstDamageValue` |  |
| +0x34 | `bool` | `m_bIgnoreOptimalHideDa`<br>`mageHitEffect` |  |
| +0x35 | `bool` | `m_bIgnoreOptimalHideDa`<br>`mageRemainEffect` |  |
| +0x38 | `int` | `m_nAttackMaterial` |  |
| +0x3c | `float` | `m_fHitSpeedRate` |  |
| +0x40 | `float` | `m_fHitPauseTime` |  |
| +0x44 | `float` | `m_fDamagedVibrateRatio` |  |
| +0x48 | `float` | `m_fDamageByTargetMaxHP` |  |
| +0x50 | `__int64` | `m_nConstDamageByTargetHP` |  |
| +0x58 | `__int64` | `m_nConstDamageByTargetSP` |  |
| +0x60 | `SkillPushType` | `m_ePush` |  |
| +0x64 | `float` | `m_fPushDistance` |  |
| +0x68 | `float` | `m_fPushDuration` |  |
| +0x6c | `float` | `m_fPushProb` |  |
| +0x70 | `SkillPushEaseType` | `m_ePushEaseType` |  |
| +0x74 | `SkillPushApplyField` | `m_ePushApplyField` |  |
| +0x78 | `float` | `m_fPushUpDistance` |  |
| +0x7c | `int` | `m_nPushDown` |  |
| +0x80 | `int` | `m_nPushFall` |  |
| +0x84 | `int` | `m_nPushPriority` |  |
| +0x88 | `int` | `m_nPushPriorityHitImmune` |  |
| +0x90 | `CString` | `m_strPushAnimation` |  |
| +0x98 | `SkillStateHit` | `m_eStateHitIgnore` |  |
| +0x9c | `SkillStateHit` | `m_eStateHitOnly` |  |
| +0xa0 | `int` | `m_nSuperArmorBreak` |  |
| +0xa4 | `int` | `m_nInvokeEffectDisable` |  |
| +0xa8 | `int` | `m_nDamageEventDisable` |  |

## SkillData

**class** · size 0x2d8 (pin) · bases `CCacheData` (source) · vftable `0x142d91e88` · source `src/ms2/commonfiles/skilloverlapcompare.h:334` · status partial

RTTI `SkillData` · TD `0x143a64578` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // (SkillData, RTTI .?AVSkillData@@) and its XML blocks (condition, beginCondition, overlap compare). Recovered from

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CObjectCount<class`<br>`SkillData>` | 40 | -1 | 0 | 0 | 64 | - |
| 2 | `CCacheData` | 0 | -1 | 0 | 1 | 64 | yes |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `SkillGroupType` | `m_eGroupType` | kinds "groupType" |
| +0x2c | `unsigned` | `m_nJump` | kinds "jump" |
| +0x30 | `int` | `m_nOffsetNameTag` |  |
| +0x34 | `bool` | `m_bContinue` |  |
| +0x35 | `bool` | `m_bUnrideOnUse` |  |
| +0x38 | `SkillImmediateActive` | `m_eImmediateActive` |  |
| +0x3c | `bool` | `m_bReleaseObjectWeapon` |  |
| +0x3d | `bool` | `m_bDisableWater` |  |
| +0x3e | `bool` | `m_bHoldAttack` |  |
| +0x40 | `unsigned` | `m_nGroupIDs` |  |
| +0x48 | `CString` | `m_strIcon` | ui "icon" |
| +0x50 | `DotDamageType` | `m_eAttackType` |  |
| +0x54 | `bool` | `m_bDisableChangeSkillIconEffect` |  |
| +0x55 | `bool` | `m_bShowCastingBar` |  |
| +0x58 | `int` | `m_nTooltip` |  |
| +0x60 | `MS2Ptr<CXmlData>` | `m_spParamCastingBar` |  |
| +0x70 | `bool` | `m_bBattle` | stateAttr |
| +0x74 | `int` | `m_nAutoTargeting` |  |
| +0x78 | `unsigned` | `m_nAutoTargetingType` |  |
| +0x7c | `bool` | `m_bNotKeepEffect` |  |
| +0x7d | `bool` | `m_bKeyIsDown` |  |
| +0x7e | `bool` | `m_bUseDefaultSkill` |  |
| +0x7f | `bool` | `m_bUseInGameTime` |  |
| +0x80 | `bool` | `m_bClearCooldownFromPVPZone` |  |
| +0x81 | `bool` | `m_bIgnoreReduceCooldown` |  |
| +0x82 | `bool` | `m_bMovingInMovekey` |  |
| +0x84 | `unsigned` | `m_nUseDefaultSkillID` |  |
| +0x88 | `int` | `m_nMoveType` |  |
| +0x8c | `int` | `m_nSuperArmor` |  |
| +0x90 | `ApplyFieldType` | `m_eSuperArmorApplyFieldType` |  |
| +0x94 | `unsigned` | `m_nCooldownGroupID` |  |
| +0x98 | `unsigned` | `m_nRechargeMaxCount` |  |
| +0x9c | `bool` | `m_bRechargeShareOrigin` |  |
| +0xa0 | `unsigned` | `m_nSplashMaxCount` |  |
| +0xa4 | `Unk_SkillBlockA4` | `m_blockA4` |  |
| +0xb0 | `Unk_SkillBlockB0` | `m_blockB0` |  |
| +0x150 | `Unk_SkillBlock150` | `m_block150` |  |
| +0x160 | `Unk_SkillBlock160` | `m_block160` |  |
| +0x170 | `Unk_SkillBlock170` | `m_block170` |  |
| +0x178 | `SkillCondition` | `m_condition` |  |
| +0x218 | `unsigned` | `m_nId` |  |
| +0x21c | `unsigned` | `m_nOriginId` |  |
| +0x220 | `unsigned short` | `m_nMaxLevel` |  |
| +0x224 | `SkillMainType` | `m_eMainType` |  |
| +0x228 | `SkillRangeType` | `m_eRangeType` |  |
| +0x22c | `ElementType` | `m_eElement` |  |
| +0x230 | `int` | `m_nParam1` |  |
| +0x238 | `CString` | `m_strParamStr` |  |
| +0x240 | `Unk_SkillSensor` | `m_sensor` |  |
| +0x2a0 | `bool` | `m_b2a0` |  |
| +0x2a8 | `LevelMap` | `m_levels` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~SkillData` | `0x1407e86e0` | `virtual ~SkillData()` |

### Vftable `0x142d91e88` · subobject +0x0 · 1 slots

COL `0x14324b540` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407ebc80` | `SkillData::~SkillData` | yes |

Vftable symbol(s): `??_7SkillData@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/asitemslot.cpp:573`, `src/ms2/client/ms2/scenestategame.cpp:1010`

## SkillDataTable

**class** · size 0x140 (pin) · vftable `0x142d92e48` · source `src/ms2/commonfiles/skilloverlapcompare.h:433` · status partial

RTTI `SkillDataTable` · TD `0x143a645d0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `CLockCriticalSection` | `m_cs` |  |
| +0x38 | `std::unordered_map<unsigned,`<br>`MS2Ptr<SkillData> >` | `m_skills` |  |
| +0x78 | `std::unordered_map<unsigned, std:`<br>`:set<unsigned> >` | `m_groups` |  |
| +0xb8 | `std::unordered_map<int, MS2Ptr<`<br>`SkillGlideData> >` | `m_glides` |  |
| +0xf8 | `std::vector<MS2Ptr<CCacheData> >` | `m_skillCaches` |  |
| +0x110 | `std::vector<MS2Ptr<CCacheData> >` | `m_additionalCaches` |  |
| +0x128 | `int` | `m_nSensorCount` |  |
| +0x130 | `std::map<CString, int>` | `m_sensorIndex` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `LoadAdditionalFile` | - | `virtual void`<br>`LoadAdditionalFile(CString`<br>`strPath) = 0` |

### Vftable `0x142d92e48` · subobject +0x0 · 1 slots

COL `0x14324b648` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

Vftable symbol(s): `??_7SkillDataTable@@6B@`

*Other unit-local views:* `src/ms2/placeholder/skilldatatable.h:7`

## SkillGlideData

**class** · size 0x80 (pin) · bases `CPtred` (source) · vftable `0x142d93880` · source `src/ms2/commonfiles/skilloverlapcompare.h:301` · status full

RTTI `SkillGlideData` · TD `0x143a65558` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // One <glide> of Table/glideData.xml (RTTI .?AVSkillGlideData@@, 0x80 bytes; the 0x1408011f0 unit).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_nId` | "id" |
| +0x1c | `float` | `m_fGravity` |  |
| +0x20 | `float` | `m_fHeightLimit` |  |
| +0x24 | `float` | `m_fHorizontalAccelerate` |  |
| +0x28 | `float` | `m_fHorizontalVelocity` |  |
| +0x2c | `float` | `m_fVerticalAccelerate` |  |
| +0x30 | `float` | `m_fVerticalVelocity` |  |
| +0x34 | `float` | `m_fVerticalVibrateAmplitude` |  |
| +0x38 | `float` | `m_fVerticalVibrateFrequency` |  |
| +0x3c | `float` | `m_fGlideVerticalAccelerateLimit` |  |
| +0x40 | `float` | `m_fGlideHorizontalAccelerateLimit` |  |
| +0x48 | `CString` | `m_strEffectRun` |  |
| +0x50 | `CString` | `m_strEffectIdle` |  |
| +0x58 | `CString` | `m_strAniIdle` |  |
| +0x60 | `CString` | `m_str60` |  |
| +0x68 | `CString` | `m_strAniRun` |  |
| +0x70 | `bool` | `m_bOnGroundDisable` |  |
| +0x74 | `int` | `m_nNameTagOffset` |  |
| +0x78 | `CStringW` | `m_str78` |  |

### Vftable `0x142d93880` · subobject +0x0 · 1 slots

COL `0x14324bdc0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140802b70` | `SkillGlideData::~SkillGlideData` | - |

Vftable symbol(s): `??_7SkillGlideData@@6B@`

## SkillHasBuffCondition

**struct** · size 0x14 (pin) · vftable unknown · source `src/ms2/commonfiles/skillbegincondition.h:9` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `unsigned` | `m_nHasBuffID` |  |
| +0x04 | `unsigned` | `m_nHasBuffCount` |  |
| +0x08 | `bool` | `m_bHasBuffOwner` |  |
| +0x0c | `unsigned` | `m_nHasNotBuffID` |  |
| +0x10 | `bool` | `m_bHasNotBuffOwner` |  |

## SkillLevelData

**class** · size 0xc0 (pin) · bases `CPtred` (source) · vftable `0x142d94008` · source `src/ms2/commonfiles/skilloverlapcompare.h:252` · status full

RTTI `SkillLevelData` · TD `0x143a65580` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // One <level> of a skill (RTTI .?AVSkillLevelData@@, 0xc0 bytes; the 0x1408011f0 unit).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nSp` | "sp" |
| +0x1c | `int` | `m_nEp` | "ep" |
| +0x20 | `int` | `m_nMeso` | "meso" |
| +0x24 | `unsigned` | `m_nCooldown` |  |
| +0x28 | `float` | `m_fHpRate` |  |
| +0x30 | `CStringW` | `m_strStringParam` |  |
| +0x38 | `int` | `m_nStanceDamageRate` |  |
| +0x40 | `Unk_RangeShape` | `m_detect` | "detectProperty" |
| +0x80 | `std::vector<MS2Ptr<`<br>`SkillMotionData> >` | `m_vMotion` |  |
| +0x98 | `std::vector<MS2Ptr<`<br>`SkillActionAdditional> >` | `m_vAdditional` |  |
| +0xb0 | `SkillData*` | `m_pSkill` |  |
| +0xb8 | `unsigned short` | `m_nLevel` |  |

### Vftable `0x142d94008` · subobject +0x0 · 1 slots

COL `0x14324be40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1408063e0` | `SkillLevelData::~SkillLevelData` | - |

Vftable symbol(s): `??_7SkillLevelData@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/asitemslot.cpp:568`

## SkillMotionData

**class** · size 0x110 (pin) · bases `CPtred` (source) · vftable `0x142d944b8` · source `src/ms2/commonfiles/skilloverlapcompare.h:193` · status full

RTTI `SkillMotionData` · TD `0x143a655a8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // One motion of a level (RTTI .?AVSkillMotionData@@, 0x110 bytes; the 0x1408011f0 unit).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CString` | `m_strSequenceName` | "sequenceName" |
| +0x20 | `float` | `m_fSequenceSpeed` |  |
| +0x24 | `int` | `m_n24` |  |
| +0x28 | `CString` | `m_strMotionEffect` |  |
| +0x30 | `CString` | `m_strSplashInvokeEffect` |  |
| +0x38 | `CString` | `m_strLoopEffect` |  |
| +0x40 | `CString` | `m_strEndEffect` |  |
| +0x48 | `CString` | `m_strSplashEndEffect` |  |
| +0x50 | `CString` | `m_strWeaponSequenceName` |  |
| +0x58 | `ATL::CRBMap<`<br>`CString, CString>` | `m_mapTagEffects` | "strTagEffects" |
| +0x88 | `CString` | `m_strLoopKeepEffect` |  |
| +0x90 | `CString` | `m_strLoopEndEffect` |  |
| +0x98 | `CString` | `m_strSplashDurationCastEffect` |  |
| +0xa0 | `bool` | `m_bA0` | "IgnoreOptimalHideCastEffect" |
| +0xa1 | `bool` | `m_bSplashCastEffectStartDelay` |  |
| +0xa4 | `unsigned` | `m_nSplashLifeTick` |  |
| +0xa8 | `unsigned` | `m_nSplashInvokeCoolTick` |  |
| +0xac | `float` | `m_fAC` | "keyMove" the default<br>cooldown |
| +0xb0 | `SkillMoveType` | `m_eMoveType` |  |
| +0xb4 | `float` | `m_fMoveAngle` |  |
| +0xb8 | `float` | `m_fB8` | "movedistance" the<br>cooldown (0: m_fAC) |
| +0xbc | `SkillPushEaseType` | `m_eMoveEaseType` |  |
| +0xc0 | `unsigned` | `m_nIgnoreCollisionGroups` |  |
| +0xc4 | `int` | `m_nHoldWeapon` |  |
| +0xc8 | `int` | `m_nLoopCount` |  |
| +0xcc | `float` | `m_fPushCylinderVelH` |  |
| +0xd0 | `float` | `m_fPushCylinderVelV` |  |
| +0xd4 | `float` | `m_fPushCylinderOuter` |  |
| +0xd8 | `float` | `m_fPushCylinderInner` |  |
| +0xdc | `float` | `m_fPushCylinderHeight` |  |
| +0xe0 | `CString` | `m_strSelfInputCombo` |  |
| +0xe8 | `bool` | `m_bDoesPlayIdleOnSkillEnd` |  |
| +0xec | `int` | `m_nFaceTarget` |  |
| +0xf0 | `int` | `m_nStartNoneBlendDelay` |  |
| +0xf4 | `float` | `m_fAniSkipTime` |  |
| +0xf8 | `std::vector<`<br>`MS2Ptr<`<br>`SkillAttackData> >` | `m_vAttack` |  |

### Vftable `0x142d944b8` · subobject +0x0 · 1 slots

COL `0x14324bec0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140808f50` | `SkillMotionData::~SkillMotionData` | - |

Vftable symbol(s): `??_7SkillMotionData@@6B@`

## SkillOverlapCompare

**class** · size 0x58 (pin) · bases `CPtred` (source) · vftable `0x142d914e8` · source `src/ms2/commonfiles/skilloverlapcompare.h:56` · status full

RTTI `SkillOverlapCompare` · TD `0x143a64548` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `ATL::CAtlArray<unsigned>` | `m_arrHasBuffCount` |  |
| +0x38 | `ATL::CAtlArray<`<br>`SkillCompareSign>` | `m_arrHasBuffCountCompare` |  |

### Vftable `0x142d914e8` · subobject +0x0 · 1 slots

COL `0x14324b4c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407e7da0` | `SkillOverlapCompare::~SkillOverlapCompare` | - |

Vftable symbol(s): `??_7SkillOverlapCompare@@6B@`

## SkillPause

**struct** · size 0xc (pin) · vftable unknown · source `src/ms2/commonfiles/skillattackdata.h:103` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `float` | `m_fDuration` |  |
| +0x04 | `float` | `m_fShakeDuration` |  |
| +0x08 | `float` | `m_fAmp` |  |

## SkillUpgradeSaleEventContext

**struct** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142d414a8` · source `src/ms2/commonfiles/gameevent.h:1766` · status full

RTTI `SkillUpgradeSaleEventContext` · TD `0x143a5b300` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned` | `m_18` | skill id |
| - | `unsigned` | `m_1c` | level |
| - | `unsigned` | `m_20` | rate |
| - | `int` | `m_pad_24` |  |

### Vftable `0x142d414a8` · subobject +0x0 · 1 slots

COL `0x143236928` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eb810` | `SkillUpgradeSaleEventContext::`<br>`~SkillUpgradeSaleEventContext` | - |

Vftable symbol(s): `??_7SkillUpgradeSaleEventContext@@6B@`

## SnowmanContext

**class** · size 0x50 (pin) · bases `CPtred` (source) · vftable `0x142d41558` · source `src/ms2/commonfiles/gameevent.h:1777` · status full

RTTI `SnowmanContext` · TD `0x143a59d58` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_eventId` |  |
| - | `int` | `m_pad_1c` |  |
| +0x20 | `ATL::CAtlArray<MS2Ptr<Snowman> >` | `m_snowmen` |  |
| +0x40 | `CStringW` | `m_strTitle` |  |
| +0x48 | `__int64` | `m_endTime` |  |

### Vftable `0x142d41558` · subobject +0x0 · 1 slots

COL `0x143232a90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eb890` | `SnowmanContext::~SnowmanContext` | - |

Vftable symbol(s): `??_7SnowmanContext@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:686`

*Nested types:* `Snowman`

## SocketReconnectionInfo

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142cf2920` · source `src/ms2/commonfiles/clientreconnectionstructs.h:14` · status full

RTTI `SocketReconnectionInfo` · TD `0x143a54e60` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int m_18, m_1c, m_20,` | `m_24` |  |

### Vftable `0x142cf2920` · subobject +0x0 · 1 slots

COL `0x143228160` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14020a970` | `SocketReconnectionInfo::`<br>`~SocketReconnectionInfo` | - |

Vftable symbol(s): `??_7SocketReconnectionInfo@@6B@`

## SpecialAbilityInfo

**struct** · size 0x20 (pin) · vftable unknown · source `src/ms2/commonfiles/specialability.h:17` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CStringA` | `m_strKey` | "option" |
| +0x08 | `int` | `m_nValueType` | eOptionValue (0 none, 1 number, 2 percent) |
| +0x10 | `CStringW` | `m_strFormat` | the value string |
| +0x18 | `CStringW` | `m_strName` | the common (name) string |

## StampEventContext

**class** · size 0xa8 (pin) · bases `CPtred` (source) · vftable `0x142d414f8` · source `src/ms2/commonfiles/gameevent.h:1808` · status full

RTTI `StampEventContext` · TD `0x143a59cd8` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_eventId` |  |
| - | `int` | `m_pad_1c` |  |
| +0x20 | `ATL::CAtlArray<MS2Ptr<Stamp> >` | `m_stamps` |  |
| +0x40 | `ATL::CAtlArray<MS2Ptr<Reward> >` | `m_rewards` |  |
| +0x60 | `ItemEntity` | `m_item` |  |
| +0x90 | `__int64` | `m_endTime` |  |
| - | `int` | `m_98` |  |
| - | `bool` | `m_b9c` |  |
| +0xa0 | `CStringW` | `m_strTitle` |  |

### Vftable `0x142d414f8` · subobject +0x0 · 1 slots

COL `0x143232910` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eb910` | `StampEventContext::~StampEventContext` | - |

Vftable symbol(s): `??_7StampEventContext@@6B@`

*Nested types:* `Reward`, `Stamp`

## StanceData

**class** · size 0x58 (pin) · bases `CPtred` (source) · vftable `0x142d96fa8` · source `src/ms2/commonfiles/stanceleveldata.h:32` · status partial

RTTI `StanceData` · TD `0x143a65bf8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_nStanceAdditionalID` | "stanceAdditionalID" |
| +0x1c | `unsigned` | `m_nHitCountAdditionalID` | "hitCountAdditinoalID"<br>(sic) |
| +0x20 | `std::set<unsigned>` | `m_damageSkillIDs` | "damageSkillIDs" |
| +0x30 | `std::set<unsigned>` | `m_finishStanceSkillIDs` | "finishStanceSkillIDs" |
| +0x40 | `std::vector<`<br>`MS2Ptr<`<br>`StanceLevelData> >` | `m_levels` | the <level> children |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StanceData` | `0x1408292d0` | `virtual ~StanceData()` |

### Vftable `0x142d96fa8` · subobject +0x0 · 1 slots

COL `0x14324cc58` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14082c3e0` | `StanceData::~StanceData` | yes |

Vftable symbol(s): `??_7StanceData@@6B@`

## StanceLevelData

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142d96f98` · source `src/ms2/commonfiles/stanceleveldata.h:16` · status partial

RTTI `StanceLevelData` · TD `0x143a65bd0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_nLevel` | "level" |
| +0x1c | `unsigned` | `m_nHitCount` | "hitCount" |
| +0x20 | `unsigned` | `m_nMultiplyDamageRate` | "multiplyDamageRate" |
| +0x24 | `unsigned` | `m_nMaxAccDamageRate` | "maxAccDamageRate" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StanceLevelData` | `0x140829120` | `virtual ~StanceLevelData(`<br>`)` |

### Vftable `0x142d96f98` · subobject +0x0 · 1 slots

COL `0x14324cbd8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14082c420` | `StanceLevelData::~StanceLevelData` | yes |

Vftable symbol(s): `??_7StanceLevelData@@6B@`

## StanceTable

**class** · size 0x38 (pin) · bases `TSingleton<StanceTable>` (source) · vftable `0x142d96fc8` · source `src/ms2/commonfiles/stanceleveldata.h:55` · status partial

RTTI `StanceTable` · TD `0x143a65c20` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI StanceTable, 0x38 bytes: TSingleton at +0.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`StanceTable>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `std::map<unsigned,`<br>`DataPtr>` | `m_stances` | by stanceAdditionalID |
| +0x18 | `std::map<unsigned,`<br>`DataPtr>` | `m_hitCountStances` | by hitCountAdditinoalID |
| +0x28 | `std::map<unsigned,`<br>`DataPtr>` | `m_finishSkills` | by each<br>finishStanceSkillID |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StanceTable` | `0x1408296d0` | `virtual ~StanceTable()` |

### Vftable `0x142d96fc8` · subobject +0x0 · 1 slots

COL `0x14324ccd8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14082c460` | `StanceTable::~StanceTable` | yes |

Vftable symbol(s): `??_7StanceTable@@6B@`

## StatDefinition

**struct** · size 0x28 (pin) · vftable unknown · source `src/ms2/commonfiles/stat.h:10` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nId` | "id" (-1 when unset) |
| +0x08 | `CStringA` | `m_strName` | "option" |
| +0x10 | `int` | `m_nValueType` | "valueType" (0 none, 1 and 2 are the<br>two value kinds) |
| +0x18 | `CStringW` | `m_strValueText` | string of "valueStringID" |
| +0x20 | `CStringW` | `m_strCommonText` | string of "commonStringID" |

## StateSyncObjectCoupleEmotion

**class** · size 0xe0 (pin) · bases `Unk_StateArg22` (source) · vftable `0x142d97a68` · source `src/ms2/commonfiles/statesyncobject.h:29` · status full

RTTI `StateSyncObjectCoupleEmotion` · TD `0x143a65d00` · 1 RTTI vftables, 3 slots · flags: placeholder-name, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `StateSyncObject` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xb8 | `int` | `m_nB8` |  |
| +0xbc | `int` | `m_nBC` |  |
| +0xc0 | `unsigned char` | `m_nC0` |  |
| +0xc4 | `efd::Point3` | `m_posC4` |  |
| +0xd0 | `efd::Point3` | `m_posD0` |  |

### Vftable `0x142d97a68` · subobject +0x0 · 3 slots

COL `0x14324ced8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1408372f0` | `StateSyncObjectCoupleEmotion::`<br>`~StateSyncObjectCoupleEmotion` | - |
| 1 | `0x1408369e0` | `StateSyncObjectCoupleEmotion::vfunc_1` | - |
| 2 | `0x140836ab0` | `StateSyncObjectCoupleEmotion::vfunc_2` | - |

Vftable symbol(s): `??_7StateSyncObjectCoupleEmotion@@6B@`

## StateSyncObjectMicroGameCoupleDance

**class** · size 0xc8 (pin) · bases `Unk_StateArg22` (source) · vftable `0x142d97a88` · source `src/ms2/commonfiles/statesyncobject.h:45` · status full

RTTI `StateSyncObjectMicroGameCoupleDance` · TD `0x143a65d38` · 1 RTTI vftables, 3 slots · flags: placeholder-name, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `StateSyncObject` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xb8 | `int` | `m_nB8` |  |
| +0xbc | `bool` | `m_bBC` |  |
| +0xc0 | `CStringA` | `m_strC0` |  |

### Vftable `0x142d97a88` · subobject +0x0 · 3 slots

COL `0x14324cf60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140837330` | `StateSyncObjectMicroGameCoupleDance::`<br>`~StateSyncObjectMicroGameCoupleDance` | - |
| 1 | `0x140836c50` | `StateSyncObjectMicroGameCoupleDance::`<br>`vfunc_1` | - |
| 2 | `0x140836ce0` | `StateSyncObjectMicroGameCoupleDance::`<br>`vfunc_2` | - |

Vftable symbol(s): `??_7StateSyncObjectMicroGameCoupleDance@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/state.cpp:183`

## StateSyncObjectMicroGameRps

**class** · size 0xd0 (pin) · bases `Unk_StateArg22` (source) · vftable `0x142d97a48` · source `src/ms2/commonfiles/statesyncobject.h:14` · status full

RTTI `StateSyncObjectMicroGameRps` · TD `0x143a65cc8` · 1 RTTI vftables, 3 slots · flags: placeholder-name, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `StateSyncObject` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xb8 | `int` | `m_nB8` |  |
| +0xbc | `int` | `m_nBC` | sent as a signed byte (-1 = none) |
| +0xc0 | `int` | `m_nC0` | sent as a signed byte (-1 = none) |
| +0xc8 | `CStringW` | `m_strC8` |  |

### Vftable `0x142d97a48` · subobject +0x0 · 3 slots

COL `0x14324ce50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140837370` | `StateSyncObjectMicroGameRps::`<br>`~StateSyncObjectMicroGameRps` | - |
| 1 | `0x140836760` | `StateSyncObjectMicroGameRps::vfunc_1` | - |
| 2 | `0x140836810` | `StateSyncObjectMicroGameRps::vfunc_2` | - |

Vftable symbol(s): `??_7StateSyncObjectMicroGameRps@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/state.cpp:174`

## StateSyncObjectWeddingEmotion

**class** · size 0xc8 (pin) · bases `Unk_StateArg22` (source) · vftable `0x142d97aa8` · source `src/ms2/commonfiles/statesyncobject.h:59` · status full

RTTI `StateSyncObjectWeddingEmotion` · TD `0x143a65d78` · 1 RTTI vftables, 3 slots · flags: placeholder-name, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `StateSyncObject` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xb8 | `bool` | `m_bB8` | m_nC0 and m_bC4 follow |
| +0xb9 | `bool` | `m_bB9` | m_nBC follows |
| +0xbc | `int` | `m_nBC` |  |
| +0xc0 | `int` | `m_nC0` |  |
| +0xc4 | `bool` | `m_bC4` |  |

### Vftable `0x142d97aa8` · subobject +0x0 · 3 slots

COL `0x14324cfe8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1408373b0` | `StateSyncObjectWeddingEmotion::`<br>`~StateSyncObjectWeddingEmotion` | - |
| 1 | `0x140836e50` | `StateSyncObjectWeddingEmotion::vfunc_1` | - |
| 2 | `0x140836f20` | `StateSyncObjectWeddingEmotion::vfunc_2` | - |

Vftable symbol(s): `??_7StateSyncObjectWeddingEmotion@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/stateweddingemotiondata.cpp:55`

## StatLevelValues

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/stat.h:27` · status stub

flags: size-unknown

## std::hash

**struct** · size unknown · namespace `std` · vftable unknown · source `src/ms2/commonfiles/gamerule.h:43` · status stub

flags: size-unknown

## TailEffectData

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142d9a0d8` · source `src/ms2/commonfiles/taileffectdatatable.h:14` · status full

RTTI `TailEffectData` · TD `0x143a66068` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nId` | "id" |
| +0x1c | `float` | `m_fDistance` | "distance" |
| +0x20 | `float` | `m_fSpeed` | "speed" |
| +0x28 | `CString` | `m_strEffectPath` | "effectPath" |
| +0x30 | `CString` | `m_strEndEffectPath` | "endEffectPath" |

### Vftable `0x142d9a0d8` · subobject +0x0 · 1 slots

COL `0x14324d6b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140853d30` | `TailEffectData::~TailEffectData` | - |

Vftable symbol(s): `??_7TailEffectData@@6B@`

## TextFilterUnit

**class** · size 0x78 (pin) · bases `CPtred` (source) · vftable `0x142d12978` · source `src/ms2/commonfiles/commonstringtable.h:20` · status full

RTTI `TextFilterUnit` · TD `0x143a551e8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `ATL::CAtlMap<wchar_t,`<br>`MS2Ptr<TextFilterUnit>`<br>`>` | `m_children` | keyed by the lower-cased<br>character |
| +0x60 | `wchar_t` | `m_ch` |  |
| +0x64 | `int` | `m_nDepth` |  |
| +0x68 | `int` | `m_bWordEnd` |  |
| +0x70 | `CStringW` | `m_replacement` |  |

### Vftable `0x142d12978` · subobject +0x0 · 1 slots

COL `0x143228a38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14025d630` | `TextFilterUnit::~TextFilterUnit` | - |

Vftable symbol(s): `??_7TextFilterUnit@@6B@`

## Timer

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142d9b318` · source `src/ms2/commonfiles/timer.h:16` · status partial

RTTI `of` · TD `0x143a66380` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // ?\timer.cpp (0x1408686b0-0x1408691c0). Header name assumed from the unit path; class names Timer (decompiler/RTTI of the

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nPeriod` |  |
| +0x1c | `int` | `m_nStart` |  |
| +0x20 | `int` | `m_nEnd` |  |
| +0x24 | `int` | `m_nPauseTime` |  |
| +0x28 | `float` | `m_fLastRatio` |  |
| +0x30 | `efd::IClock*` | `m_pClock` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~Timer` | `0x140868720` | `virtual ~Timer()` |

### Vftable `0x142d9b318` · subobject +0x0 · 1 slots

COL `0x14324dd78` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140868c90` | `Timer::~Timer` | yes |

Vftable symbol(s): `??_7Timer@@6B@`, `??_7Timer@fl_utils@Instances@AS3@GFx@Scaleform@@6B@`, `??_7Timer@fl_utils@InstanceTraits@AS3@GFx@Scaleform@@6B@`, `??_7Timer@fl_utils@ClassTraits@AS3@GFx@Scaleform@@6B@`

## TimeRange

**class** · size 0x20 (pin) · vftable unknown · source `src/ms2/commonfiles/timer.h:57` · status full

flags: assumed-names

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CMsTime` | `m_start` |  |
| +0x10 | `CMsTime` | `m_end` |  |

## TimeRunEventContext

**class** · size 0xd8 (pin) · bases `CPtred` (source) · vftable `0x142d44190` · source `src/ms2/commonfiles/gameevent.h:1917` · status full

RTTI `TimeRunEventContext` · TD `0x143a5b758` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_eventId` |  |
| - | `int` | `m_1c` |  |
| +0x20 | `int` | `m_value` |  |
| +0x28 | `__int64` | `m_endTime` |  |
| +0x30 | `ATL::CAtlMap<unsigned, MS2Ptr<QuestContext>`<br>`>` | `m_quests` |  |
| +0x78 | `ItemEntity` | `m_item` |  |
| +0xa8 | `ATL::CRBMap<unsigned, MS2Ptr<ItemEntity> >` | `m_rewards` |  |

### Vftable `0x142d44190` · subobject +0x0 · 1 slots

COL `0x143237348` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140411f00` | `TimeRunEventContext::~TimeRunEventContext` | - |

Vftable symbol(s): `??_7TimeRunEventContext@@6B@`

*Nested types:* `QuestContext`

## TiXmlAttribute

**class** · size 0x40 (scan) · bases `TiXmlBase` (source) · vftable `0x142d9c088` · source `src/ms2/commonfiles/tinyxml.h:764` · status partial

RTTI `TiXmlAttribute` · TD `0x143a66440` · 1 RTTI vftables, 3 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TiXmlBase` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `TiXmlDocument*` | `document` | A pointer back to a document, for<br>error reporting. |
| - | `TIXML_STRING` | `name` |  |
| - | `TIXML_STRING` | `value` |  |
| - | `TiXmlAttribute*` | `prev` |  |
| - | `TiXmlAttribute*` | `next` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `Parse` | - | `virtual const char* Parse( const char* p,`<br>`TiXmlParsingData* data, TiXmlEncoding`<br>`encoding )` |

### Vftable `0x142d9c088` · subobject +0x0 · 3 slots

COL `0x14324e000` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1408726c0` | `TiXmlAttribute::~TiXmlAttribute` | - |
| 1 | `0x140872ad0` | `TiXmlAttribute::Print` | - |
| 2 | `0x140877f40` | `TiXmlAttribute::Parse` | yes |

Vftable symbol(s): `??_7TiXmlAttribute@@6B@`

## TiXmlAttributeSet

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/tinyxml.h:888` · status partial

flags: size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `TiXmlAttribute` | `sentinel` |  |

## TiXmlBase

**class** · size 0x18 (scan) · vftable `0x142d9bfd8` · source `src/ms2/commonfiles/tinyxml.h:179` · status partial

RTTI `TiXmlBase` · TD `0x143a53960` · 1 RTTI vftables, 3 slots · flags: offsets-incomplete, rtti-vftables

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const int` | `utf8ByteTable[256]` |  |
| static | `const char*` | `errorString[ TIXML_ERROR_STRING_COUNT ]` |  |
| - | `TiXmlCursor` | `location` |  |
| - | `void*` | `userData` |  |
| static | `Entity` | `entity[ NUM_ENTITY ]` |  |
| static | `bool` | `condenseWhiteSpace` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `Print` | - | `virtual void Print( FILE* cfile, int depth`<br>`) const = 0` |
| 1 | own | `Parse` | - | `virtual const char* Parse( const char* p,`<br>`TiXmlParsingData* data, TiXmlEncoding`<br>`encoding ) = 0` |

### Vftable `0x142d9bfd8` · subobject +0x0 · 3 slots

COL `0x14324e108` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140872700` | `TiXmlBase::~TiXmlBase` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

Vftable symbol(s): `??_7TiXmlBase@@6B@`

*Nested types:* `Entity`

## TiXmlCursor

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/tinyxml.h:82` · status partial

flags: size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `row` | 0 based. |
| - | `int` | `col` | 0 based. |

## TiXmlDeclaration

**class** · size 0x68 (pin) · bases `TiXmlNode` (source) · vftable `0x142d95cd8` · source `src/ms2/commonfiles/sounddatatable.cpp:81` · status partial

RTTI `TiXmlDeclaration` · TD `0x143a65980` · 1 RTTI vftables, 18 slots · flags: unit-local-view, offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TiXmlNode` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `TiXmlBase` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_TiXmlString m_version, m_encoding,` | `m_standalone` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `Parse` | - | `virtual const char* Parse(const`<br>`char*, class TiXmlParsingData*, enum`<br>`TiXmlEncoding)` |
| 1 | own | `Clone` | - | `virtual TiXmlNode* Clone() const` |
| 2 | own | `Accept` | `0x140870920` | `virtual bool Accept(class`<br>`TiXmlVisitor*) const` |
| 3 | own | `Print` | `0x140870700` | `virtual void Print(FILE*, int, class`<br>`TiXmlString*) const` |

### Vftable `0x142d95cd8` · subobject +0x0 · 18 slots

COL `0x14324c758` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14081b290` | `TiXmlDeclaration::~TiXmlDeclaration` | - |
| 1 | `0x14081b2d0` | `TiXmlDeclaration::Print` | yes |
| 2 | `0x1408793b0` | `TiXmlDeclaration::Parse` | yes |
| 3 | `0x14081b350` | `TiXmlNode::ToDocument` | - |
| 4 | `0x14081b360` | `TiXmlNode::ToDocument` | - |
| 5 | `0x14016a5a0` | `TiXmlDocument::ToElement` | - |
| 6 | `0x14016a5b0` | `TiXmlDocument::ToElement` | - |
| 7 | `0x14016a540` | `TiXmlDocument::ToComment` | - |
| 8 | `0x14016a550` | `TiXmlDocument::ToComment` | - |
| 9 | `0x14016a880` | `TiXmlDocument::ToUnknown` | - |
| 10 | `0x14016a890` | `TiXmlDocument::ToUnknown` | - |
| 11 | `0x14016a860` | `TiXmlDocument::ToText` | - |
| 12 | `0x14016a870` | `TiXmlDocument::ToText` | - |
| 13 | `0x14081b330` | `TiXmlDeclaration::ToDeclaration` | - |
| 14 | `0x14081b340` | `TiXmlDeclaration::ToDeclaration` | - |
| 15 | `0x140870670` | `TiXmlDeclaration::Clone` | yes |
| 16 | `0x140870920` | `TiXmlDeclaration::Accept` | yes |
| 17 | `0x140870700` | `TiXmlDeclaration::Print` | yes |

Vftable symbol(s): `??_7TiXmlDeclaration@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/keytable.cpp:199`, `src/ms2/client/ms2/ms2.cpp:751`, `src/ms2/client/ms2/tableexporter.cpp:98`, `src/ms2/client/ms2/uilearningquestdialog.cpp:50`, `src/ms2/client/ms2/uimaidrecipelistdialog.cpp:1265`, `src/ms2/client/ms2/uiminimapeditdialog.cpp:61`, `src/ms2/client/ms2/uiwritemusicdialog.cpp:294`, `src/ms2/client/ms2/usercommandcli.cpp:389`, `src/ms2/commonfiles/tinyxml.h:1263`

## TiXmlElement

**class** · size 0x90 (pin) · bases `TiXmlNode`, `TiXmlBase` (RTTI) · vftable `0x142d9c0a8` · source `src/ms2/commonfiles/itemdatastruct.cpp:166` · status partial

RTTI `TiXmlElement` · TD `0x143a66488` · 1 RTTI vftables, 17 slots · flags: unit-local-view, offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TiXmlNode` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `TiXmlBase` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `unknown00[4]` | TiXmlBase, parent, type |
| +0x28 | `void*` | `firstChild` |  |
| - | `void*` | `unknown30[4]` | lastChild, value, prev,<br>next |
| +0x50 | `Unk_TiXmlAttributeSet` | `attributeSet` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~TiXmlElement` | `0x14086f450` | `virtual ~TiXmlElement()` |

### Vftable `0x142d9c0a8` · subobject +0x0 · 17 slots

COL `0x14324e130` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140872780` | `TiXmlElement::~TiXmlElement` | yes |
| 1 | `0x14086fbd0` | `TiXmlElement::Print` | - |
| 2 | `0x1408782b0` | `TiXmlElement::Parse` | - |
| 3 | `0x14081b350` | `TiXmlNode::ToDocument` | - |
| 4 | `0x14081b360` | `TiXmlNode::ToDocument` | - |
| 5 | `0x140872bb0` | `TiXmlElement::ToElement` | - |
| 6 | `0x140872bc0` | `TiXmlElement::ToElement` | - |
| 7 | `0x14016a540` | `TiXmlDocument::ToComment` | - |
| 8 | `0x14016a550` | `TiXmlDocument::ToComment` | - |
| 9 | `0x14016a880` | `TiXmlDocument::ToUnknown` | - |
| 10 | `0x14016a890` | `TiXmlDocument::ToUnknown` | - |
| 11 | `0x14016a860` | `TiXmlDocument::ToText` | - |
| 12 | `0x14016a870` | `TiXmlDocument::ToText` | - |
| 13 | `0x14016a560` | `TiXmlDocument::ToDeclaration` | - |
| 14 | `0x14016a570` | `TiXmlDocument::ToDeclaration` | - |
| 15 | `0x14086fb40` | `TiXmlElement::Clone` | - |
| 16 | `0x14086fe60` | `TiXmlElement::Accept` | - |

Vftable symbol(s): `??_7TiXmlElement@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/cubemapinformationservice_3.cpp:5342`, `src/ms2/client/ms2/decoeditservice.cpp:115`, `src/ms2/client/ms2/freecameramode.cpp:44`, `src/ms2/client/ms2/gameoption.cpp:1571`, `src/ms2/client/ms2/gameoptionstruct.cpp:3692`, `src/ms2/client/ms2/interactobject.cpp:1140`, `src/ms2/client/ms2/keytable.cpp:186`, `src/ms2/client/ms2/ms2.cpp:742`, `src/ms2/client/ms2/tableexporter.cpp:91`, `src/ms2/client/ms2/triggeractioncli.cpp:113`, `src/ms2/client/ms2/uiarcademaindialog.cpp:183`, `src/ms2/client/ms2/uidialog.cpp:168`

## TiXmlHandle

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/tinyxml.h:1622` · status partial

flags: size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `TiXmlNode*` | `node` |  |

---
[Class Atlas](Class-Atlas) · [Class Atlas - commonfiles](Class-Atlas---commonfiles)

