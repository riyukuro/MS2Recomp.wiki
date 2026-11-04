# Client gameplay (src/ms2/client/ms2) (T - U)

[Class Atlas](Class-Atlas) · [Class Atlas - client-ms2](Class-Atlas---client-ms2) · 89 classes.

The vftable tables are the exe RTTI slot tables, one per subobject offset. `In source` is yes when the target VA is an explicit source slot address or the symbol names a virtual declared by the source class. Source virtual declarations are kept on their own table; inherited slots are not repeated.

## TabContentsPetEvolution

**class** · size 0xc8 (pin) · bases `PetSystemTabContents` (source) · vftable `0x142dd3e18` · source `src/ms2/client/ms2/tabcontentspetevolution.h:86` · status partial

RTTI `TabContentsPetEvolution` · TD `0x143a6c288` · 1 RTTI vftables, 11 slots · flags: rtti-vftables

> // tabcontentspetevolution.h - the pet evolution tab of the pet system dialog: TabContentsPetEvolution (RTTI

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `PetSystemTabContents` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nState` |  |
| +0x20 | `unsigned __int64` | `m_uidPet` |  |
| +0x28 | `ATL::CAtlArray<unsigned __int64>` | `m_petCards` |  |
| +0x48 | `ATL::CAtlArray<IdCount>` | `m_pool` |  |
| +0x68 | `ATL::CAtlArray<IdCount>` | `m_selected` |  |
| +0x88 | `ATL::CAtlList<MS2Ptr<PetEvolutionBase> >` | `m_parts` |  |
| +0xb8 | `MS2Ptr<ASUIComponent>` | `m_ui` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x140aca700` | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | `0x140aca8f0` | `virtual void vfunc_2(int nTab)` |
| 3 | own | `vfunc_3` | `0x140acaa50` | `virtual void vfunc_3(MS2Ptr<`<br>`ASUIComponent> ui)` |
| 4 | own | `vfunc_4` | `0x140aca7e0` | `virtual void vfunc_4()` |
| 6 | own | `vfunc_6` | `0x140acabf0` | `virtual int vfunc_6(const char*`<br>`szEvent, const Scaleform::GFx::`<br>`Value* pArgs, unsigned nArgs)` |
| 8 | own | `vfunc_8` | `0x140acae80` | `virtual int vfunc_8()` |

### Vftable `0x142dd3e18` · subobject +0x0 · 11 slots

COL `0x14325cc18` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140acdb90` | `TabContentsPetEvolution::`<br>`~TabContentsPetEvolution` | - |
| 1 | `0x140aca700` | `TabContentsPetEvolution::vfunc_1` | yes |
| 2 | `0x140aca8f0` | `TabContentsPetEvolution::vfunc_2` | yes |
| 3 | `0x140acaa50` | `TabContentsPetEvolution::vfunc_3` | yes |
| 4 | `0x140aca7e0` | `TabContentsPetEvolution::vfunc_4` | yes |
| 5 | `0x140c8ef60` | `PetSystemTabContents::vfunc_5` | yes |
| 6 | `0x140acabf0` | `TabContentsPetEvolution::vfunc_6` | yes |
| 7 | `0x140c8efa0` | `PetSystemTabContents::vfunc_7` | yes |
| 8 | `0x140acae80` | `TabContentsPetEvolution::vfunc_8` | yes |
| 9 | `0x140ace4d0` | `PetSystemTabContents::vfunc_9` | yes |
| 10 | `0x140c8efd0` | `PetSystemTabContents::vfunc_10` | yes |

Vftable symbol(s): `??_7TabContentsPetEvolution@@6B@`

## TabContentsPetInfo

**class** · size 0x60 (pin) · bases `PetSystemTabContents` (source) · vftable `0x142e19a98` · source `src/ms2/client/ms2/tabcontentspetinfo.h:123` · status partial

RTTI `TabContentsPetInfo` · TD `0x143a73dc0` · 1 RTTI vftables, 11 slots · flags: rtti-vftables

> // tabcontentspetinfo.h - the pet info tab of the pet system dialog: TabContentsPetInfo (RTTI .?AVTabContentsPetInfo@@, 0x60

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `PetSystemTabContents` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nPet` |  |
| +0x20 | `ATL::CAtlList<MS2Ptr<`<br>`PetInfoBase> >` | `m_parts` | (0x30): block size 10 |
| +0x50 | `MS2Ptr<ASUIComponent>` | `m_ui` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x140cbd1e0` | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | `0x140cbd390` | `virtual void vfunc_2(int nTab)` |
| 3 | own | `vfunc_3` | `0x140cbd490` | `virtual void vfunc_3(MS2Ptr<`<br>`ASUIComponent> ui)` |
| 4 | own | `vfunc_4` | `0x140cbd2c0` | `virtual void vfunc_4()` |
| 6 | own | `vfunc_6` | `0x140cbd610` | `virtual int vfunc_6(const char*`<br>`szEvent, const Scaleform::GFx::`<br>`Value* pArgs, unsigned nArgs)` |
| 7 | own | `vfunc_7` | `0x140cbd720` | `virtual void vfunc_7(void* a1,`<br>`TPtr<Unk_UISwfEntity_25> a2, void*`<br>`a3, void* a4)` |
| 8 | own | `vfunc_8` | `0x140cbd860` | `virtual int vfunc_8()` |

### Vftable `0x142e19a98` · subobject +0x0 · 11 slots

COL `0x14326b9c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cbebe0` | `TabContentsPetInfo::~TabContentsPetInfo` | - |
| 1 | `0x140cbd1e0` | `TabContentsPetInfo::vfunc_1` | yes |
| 2 | `0x140cbd390` | `TabContentsPetInfo::vfunc_2` | yes |
| 3 | `0x140cbd490` | `TabContentsPetInfo::vfunc_3` | yes |
| 4 | `0x140cbd2c0` | `TabContentsPetInfo::vfunc_4` | yes |
| 5 | `0x140c8ef60` | `PetSystemTabContents::vfunc_5` | yes |
| 6 | `0x140cbd610` | `TabContentsPetInfo::vfunc_6` | yes |
| 7 | `0x140cbd720` | `TabContentsPetInfo::vfunc_7` | yes |
| 8 | `0x140cbd860` | `TabContentsPetInfo::vfunc_8` | yes |
| 9 | `0x140ace4d0` | `PetSystemTabContents::vfunc_9` | yes |
| 10 | `0x140c8efd0` | `PetSystemTabContents::vfunc_10` | yes |

Vftable symbol(s): `??_7TabContentsPetInfo@@6B@`

*Nested types:* `EquipSlot`, `EquipSlotBag`

## TabContentsPetRemakeOption

**class** · size 0xe8 (pin) · bases `PetSystemTabContents` (source) · vftable `0x142de9b78` · source `src/ms2/client/ms2/tabcontentspetremakeoption.h:98` · status partial

RTTI `TabContentsPetRemakeOption` · TD `0x143a6ea18` · 1 RTTI vftables, 11 slots · flags: rtti-vftables

> // tabcontentspetremakeoption.h - the pet option remake tab of the pet system dialog: TabContentsPetRemakeOption (RTTI

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `PetSystemTabContents` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned __int64` | `m_uidPet` | the selected pet card |
| +0x20 | `unsigned __int64` | `m_uidIngredient` | the selected<br>ingredient |
| +0x28 | `MS2Ptr<CItem>` | `m_pet` | the pet card item |
| +0x38 | `MS2Ptr<CItem>` | `m_petNext` | the remade copy |
| +0x48 | `int` | `m_nPetIndex` | index of the pet card<br>in m_petCards |
| +0x4c | `int` | `m_nIngredientIndex` | (-1) |
| +0x50 | `ATL::CAtlArray<`<br>`unsigned __int64>` | `m_petCards` |  |
| +0x70 | `ATL::CAtlArray<`<br>`IdCount>` | `m_ingredients` |  |
| +0x90 | `ATL::CAtlList<`<br>`MS2Ptr<`<br>`PetRemakeOptionBase>`<br>`>` | `m_parts` |  |
| +0xc0 | `int` | `m_nState` |  |
| +0xc8 | `MS2Ptr<`<br>`PetRemakeOptionBoard>` | `m_board` |  |
| +0xd8 | `MS2Ptr<ASUIComponent>` | `m_ui` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x140b94710` | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | `0x140b94980` | `virtual void vfunc_2(int nEvent)` |
| 3 | own | `vfunc_3` | `0x140b94aa0` | `virtual void vfunc_3(MS2Ptr<`<br>`ASUIComponent> ui)` |
| 4 | own | `vfunc_4` | `0x140b94860` | `virtual void vfunc_4()` |
| 6 | own | `vfunc_6` | `0x140b94c90` | `virtual int vfunc_6(const char*`<br>`szEvent, const Scaleform::GFx::`<br>`Value* pArgs, unsigned nArgs)` |
| 8 | own | `vfunc_8` | `0x140b94fa0` | `virtual int vfunc_8()` |
| 9 | own | `vfunc_9` | `0x140b94fc0` | `virtual void vfunc_9(void*`<br>`pPacket)` |
| 10 | own | `vfunc_10` | `0x140b950b0` | `virtual void vfunc_10(void*`<br>`pItem, bool b)` |

### Vftable `0x142de9b78` · subobject +0x0 · 11 slots

COL `0x143262c40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b9a9f0` | `TabContentsPetRemakeOption::`<br>`~TabContentsPetRemakeOption` | - |
| 1 | `0x140b94710` | `TabContentsPetRemakeOption::vfunc_1` | yes |
| 2 | `0x140b94980` | `TabContentsPetRemakeOption::vfunc_2` | yes |
| 3 | `0x140b94aa0` | `TabContentsPetRemakeOption::vfunc_3` | yes |
| 4 | `0x140b94860` | `TabContentsPetRemakeOption::vfunc_4` | yes |
| 5 | `0x140c8ef60` | `PetSystemTabContents::vfunc_5` | yes |
| 6 | `0x140b94c90` | `TabContentsPetRemakeOption::vfunc_6` | yes |
| 7 | `0x140c8efa0` | `PetSystemTabContents::vfunc_7` | yes |
| 8 | `0x140b94fa0` | `TabContentsPetRemakeOption::vfunc_8` | yes |
| 9 | `0x140b94fc0` | `TabContentsPetRemakeOption::vfunc_9` | yes |
| 10 | `0x140b950b0` | `TabContentsPetRemakeOption::vfunc_10` | yes |

Vftable symbol(s): `??_7TabContentsPetRemakeOption@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/uimessagebox.cpp:356`

## TalkAction

**class** · size 0x28 (pin) · bases `ActionKeyObject` (source) · vftable `0x142db0410` · source `src/ms2/client/ms2/actionkeyobject.h:183` · status full

RTTI `TalkAction` · TD `0x143a68358` · 1 RTTI vftables, 13 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ActionKeyObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_n18` |  |
| +0x1c | `int` | `m_nNpcId` |  |
| +0x20 | `CStringW` | `m_strName` |  |

### Vftable `0x142db0410` · subobject +0x0 · 13 slots

COL `0x1432530d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409664c0` | `TalkAction::~TalkAction` | - |
| 1 | `0x140957bb0` | `TalkAction::vfunc_1` | - |
| 2 | `0x140957e80` | `TalkAction::vfunc_2` | - |
| 3 | `0x140954ff0` | `ActionKeyObject::vfunc_3` | yes |
| 4 | `0x140955000` | `ActionKeyObject::vfunc_4` | yes |
| 5 | `0x140957f10` | `TalkAction::vfunc_5` | - |
| 6 | `0x140957f30` | `TalkAction::vfunc_6` | - |
| 7 | `0x140955090` | `ActionKeyObject::vfunc_7` | yes |
| 8 | `0x1409550e0` | `ActionKeyObject::vfunc_8` | yes |
| 9 | `0x140955130` | `ActionKeyObject::vfunc_9` | yes |
| 10 | `0x140955140` | `ActionKeyObject::vfunc_10` | yes |
| 11 | `0x140954140` | `ActionKeyObject::vfunc_11` | yes |
| 12 | `0x140955150` | `ActionKeyObject::vfunc_12` | yes |

Vftable symbol(s): `??_7TalkAction@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/mouseinteract.cpp:36`

## TaxiStationAction

**class** · size 0x18 (pin) · bases `ActionKeyObject` (source) · vftable `0x142dae780` · source `src/ms2/client/ms2/actionkeyobject.h:94` · status full

RTTI `TaxiStationAction` · TD `0x143a68078` · 1 RTTI vftables, 13 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ActionKeyObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142dae780` · subobject +0x0 · 13 slots

COL `0x143252db0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140953ca0` | `TaxiStationAction::~TaxiStationAction` | - |
| 1 | `0x14095bca0` | `TaxiStationAction::vfunc_1` | - |
| 2 | `0x14095bef0` | `TaxiStationAction::vfunc_2` | - |
| 3 | `0x140954ff0` | `ActionKeyObject::vfunc_3` | yes |
| 4 | `0x140955000` | `ActionKeyObject::vfunc_4` | yes |
| 5 | `0x14095bf90` | `TaxiStationAction::vfunc_5` | - |
| 6 | `0x14095bfb0` | `TaxiStationAction::vfunc_6` | - |
| 7 | `0x140955090` | `ActionKeyObject::vfunc_7` | yes |
| 8 | `0x1409550e0` | `ActionKeyObject::vfunc_8` | yes |
| 9 | `0x140955130` | `ActionKeyObject::vfunc_9` | yes |
| 10 | `0x140955140` | `ActionKeyObject::vfunc_10` | yes |
| 11 | `0x140954140` | `ActionKeyObject::vfunc_11` | yes |
| 12 | `0x140955150` | `ActionKeyObject::vfunc_12` | yes |

Vftable symbol(s): `??_7TaxiStationAction@@6B@`

## TCashShopBillDataParam

**class** · size 0xe0 (pin) · bases `TMarketBillDataParam` (source) · vftable `0x142ea23d8` · source `src/ms2/client/ms2/uicashshopdialog.h:64` · status full

RTTI `TCashShopBillDataParam` · TD `0x143a81588` · 1 RTTI vftables, 1 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TMarketBillDataParam` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ea23d8` · subobject +0x0 · 1 slots

COL `0x143285cd0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14103c420` | `TCashShopBillDataParam::`<br>`~TCashShopBillDataParam` | - |

Vftable symbol(s): `??_7TCashShopBillDataParam@@6B@`

## TCircleList

**class** · size 0x38 (comment) · vftable unknown · source `src/ms2/client/ms2/nifeffectparam.h:243` · status full

2 recovered slots

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `std::vector<T>` | `m_aItems` |  |
| +0x20 | `int` | `m_nWrite` | next slot |
| +0x24 | `int` | `m_nStart` | oldest slot |
| +0x28 | `int` | `m_nLast` | slot written last |
| +0x2c | `int` | `m_nCount` |  |
| +0x30 | `int` | `m_nCapacity` |  |

## TDebugCommand

**struct** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142fc6170` · source `src/ms2/client/ms2/uimessenger.h:54` · status partial

RTTI `TDebugCommand` · TD `0x143a9b218` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // TDebugCommand (RTTI .?AUTDebugCommand@@, 0x38 bytes): one <cmd> of DebugChatCommand.xml.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CStringW` | `m_strDesc` | "desc" |
| +0x20 | `CStringW` | `m_strArg` | "arg" |
| +0x28 | `CStringW` | `m_strName` | "cmd" |
| +0x30 | `CStringW` | `m_strEx` | "ex" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~TDebugCommand` | `0x141a1bb40` | `virtual ~TDebugCommand()`<br>`= default` |

### Vftable `0x142fc6170` · subobject +0x0 · 1 slots

COL `0x1432c42d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a1c690` | `TDebugCommand::~TDebugCommand` | yes |

Vftable symbol(s): `??_7TDebugCommand@@6B@`

## TencentUserReport::UITencentUserReportDialog

**class** · size 0x270 (pin) · bases `UIDialog` (source) · namespace `TencentUserReport` · vftable `0x142e68ed0` · source `src/ms2/client/ms2/uitencentuserreportdialog.h:61` · status partial

TD `0x143a73030` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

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
| +0x178 | `Unk_ReportOwner<UITencentUserReportPage>` | `m_page` |  |
| +0x188 | `Unk_ReportData` | `m_data` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UITencentUserReportDialog` | - | `virtual`<br>`~UITencentUserReportDialog(`<br>`)` |
| 1 | own | `OnLoadInit` | - | `virtual void OnLoadInit(`<br>`)` |
| 2 | own | `OnLoadComplete` | - | `virtual void`<br>`OnLoadComplete()` |
| 3 | own | `GetTypeName` | - | `virtual CString`<br>`GetTypeName()` |
| 26 | own | `vfunc_26` | - | `virtual void vfunc_26()` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(`<br>`const char*, const`<br>`Scaleform::GFx::`<br>`Value*, unsigned int)` |

### Vftable `0x142e68ed0` · subobject +0x0 · 84 slots

COL `0x14327d280` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ede780` | `UITencentUserReportDialog::`<br>`TencentUserReport::~TencentUserReport` | - |
| 1 | `0x140edb960` | `TencentUserReport::`<br>`UITencentUserReportDialog::GetTypeName` | yes |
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
| 20 | `0x140edb480` | `TencentUserReport::`<br>`UITencentUserReportDialog::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x140edb530` | `TencentUserReport::`<br>`UITencentUserReportDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x140edb910` | `TencentUserReport::`<br>`UITencentUserReportDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140edb9b0` | `TencentUserReport::`<br>`UITencentUserReportDialog::vfunc_28` | yes |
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
| 48 | `0x140ede800` | `TencentUserReport::`<br>`UITencentUserReportDialog::vfunc_48` | - |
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

### Vftable `0x142e69178` · subobject +0x18 · 1 slots

COL `0x14327d320` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2249`

## TencentUserReport::UITencentUserReportPage

**class** · size 0x148 (pin) · bases `CPtred` (source) · namespace `TencentUserReport` · vftable `0x142e69188` · source `src/ms2/client/ms2/uitencentuserreportdialog.h:85` · status partial

TD `0x143a7c9e0` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_itemKind` |  |
| +0x20 | `MS2Ptr<ASGameEntity>` | `m_entity` |  |
| - | `MS2Ptr<ASTextField>` | `m_text` |  |
| +0x40 | `MS2Ptr<ASCheckBox>` | `m_checks[16]` | real indexed checkbox array,<br>not padding |
| +0x140 | `int` | `m_type` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UITencentUserReportPage` | - | `virtual`<br>`~UITencentUserReportPage(`<br>`)` |

### Vftable `0x142e69188` · subobject +0x0 · 1 slots

COL `0x14327d348` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ede7c0` | `UITencentUserReportPage::TencentUserReport:`<br>`:~TencentUserReport` | - |

## TencentUserReport::Unk_ReportData

**struct** · size 0xe8 (pin) · namespace `TencentUserReport` · vftable unknown · source `src/ms2/client/ms2/uitencentuserreportdialog.h:43` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `type` |  |
| - | `int` | `reason` |  |
| - | `CStringW` | `name` |  |
| - | `CStringW` | `target` |  |
| - | `CStringW` | `itemName` |  |
| - | `__int64` | `m_20` |  |
| - | `int` | `m_28` |  |
| - | `int` | `m_2c` |  |
| - | `CStringW` | `content` |  |
| - | `__int64` | `m_38` |  |
| - | `__int64` | `m_40` |  |
| - | `__int64` | `itemId` |  |
| - | `__int64` | `guildId` |  |
| - | `int` | `guildNumber` |  |
| - | `int` | `m_5c` |  |
| - | `CString` | `m_60` |  |
| +0x68 | `CStringW` | `comment` |  |
| - | `CStringW` | `title` |  |
| - | `CString` | `path` |  |
| +0x80 | `int` | `itemKind` |  |
| - | `int` | `m_84` |  |
| - | `__int64` | `m_88` |  |
| - | `__int64` | `m_90` |  |
| - | `CStringW` | `m_98` |  |
| - | `CStringW` | `reportTitle` |  |
| - | `__int64` | `reportId` |  |
| - | `CString` | `reportPath` |  |
| +0xb8 | `CStringW` | `reportComment` |  |
| - | `__int64` | `m_c0` |  |
| - | `__int64` | `m_c8` |  |
| - | `CString` | `m_d0` |  |
| - | `int` | `m_d8` |  |
| - | `int` | `m_dc` |  |
| - | `__int64` | `m_e0` |  |

## TerrainExportScheduler

**class** · size 0x30 (pin) · bases `IWorldServiceCallback` (source) · vftable `0x142f82720` · source `src/ms2/client/ms2/terrainexportscheduler.h:9` · status partial

RTTI `name` · TD `0x143a97018` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

> // TerrainExportScheduler (RTTI name): walks the list of map ids and asks the world manager to export each in turn.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `IWorldServiceCallback` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `ATL::CAtlArray<unsigned>` | `m_maps` |  |
| +0x28 | `unsigned __int64` | `m_cur` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x14183e460` | `virtual void vfunc_1(int)` |

### Vftable `0x142f82720` · subobject +0x0 · 8 slots

COL `0x1432b9cf0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a184c0` | `IWorldServiceCallback::vfunc_0` | - |
| 1 | `0x14183e460` | `TerrainExportScheduler::vfunc_1` | yes |
| 2 | `0x140a184f0` | `IWorldServiceCallback::vfunc_2` | - |
| 3 | `0x140a18530` | `IWorldServiceCallback::vfunc_3` | - |
| 4 | `0x140a18540` | `IWorldServiceCallback::vfunc_4` | - |
| 5 | `0x140a184e0` | `IWorldServiceCallback::vfunc_5` | - |
| 6 | `0x140a18550` | `IWorldServiceCallback::vfunc_6` | - |
| 7 | `0x140a18520` | `IWorldServiceCallback::vfunc_7` | - |

Vftable symbol(s): `??_7TerrainExportScheduler@@6B@`

## TexCoordWriteMaterial

**class** · size unknown · bases `MS2StandardMaterial` (source) · vftable `0x1431d20b8` · source `src/ms2/client/ms2/material/ms2materials.h:278` · status partial

RTTI `TexCoordWriteMaterial` · flags: size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GenerateVertexShadeTree` | - | `virtual bool`<br>`GenerateVertexShadeTree(`<br>`Context& kContext,`<br>`NiGPUProgramDescriptor*`<br>`pkDesc)` |
| 1 | own | `GeneratePixelShadeTree` | - | `virtual bool`<br>`GeneratePixelShadeTree(`<br>`Context& kContext,`<br>`NiGPUProgramDescriptor*`<br>`pkDesc)` |
| 2 | own | `SetupTransformPipeline` | - | `virtual bool`<br>`SetupTransformPipeline(`<br>`Context& kContext,`<br>`NiMaterialResource*`<br>`pkOutProjPos,`<br>`NiStandardVertexProgramDescriptor*`<br>`pkVertexDesc, bool`<br>`bForceWorldView, bool`<br>`bForceViewPos,` |
| 3 | own | `HandleVertexUVSets` | - | `virtual bool`<br>`HandleVertexUVSets(`<br>`Context& kContext,`<br>`NiStandardVertexProgramDescriptor*`<br>`pkVertDesc,`<br>`NiMaterialResource*`<br>`pkWorldPos,`<br>`NiMaterialResource*`<br>`pkWorldNormal,`<br>`NiMaterialResou` |
| 4 | own | `HandleTexCoordOutput` | - | `virtual bool`<br>`HandleTexCoordOutput(`<br>`Context& kContext,`<br>`NiStandardPixelProgramDescriptor*`<br>`pkPixDesc,`<br>`NiMaterialResource**`<br>`apkUVSets)` |
| 5 | own | `ConvertFloat2ToFloat4` | - | `virtual bool`<br>`ConvertFloat2ToFloat4(`<br>`Context& kContext,`<br>`NiMaterialResource*`<br>`pkInput,`<br>`NiMaterialResource*&`<br>`pkOutput)` |

Vftable symbol(s): `??_7TexCoordWriteMaterial@@6B@`

## TExpInterpolator

**class** · size unknown · bases `TInterpolator<T>` (source) · vftable unknown · source `src/ms2/client/ms2/flybycameramode.h:76` · status partial

flags: size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x70 | `float` | `m_fElapsed` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~TExpInterpolator` | - | `virtual ~TExpInterpolator()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual T vfunc_2(float`<br>`fDelta)` |

## TextToHtml

**class** · size 0x10 (pin) · bases `NiRefObject` (source) · vftable `0x142f83480` · source `src/ms2/client/ms2/texttohtml.h:10` · status full

RTTI `TextToHtml` · TD `0x143a97048` · 1 RTTI vftables, 2 slots · flags: no-fields, rtti-vftables

> // texttohtml.h - the chat text to Scaleform HTML converter (RTTI TextToHtml, a bare NiRefObject: the constructor loads the chat

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f83480` · subobject +0x0 · 2 slots

COL `0x1432b9d70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141847340` | `TextToHtml::~TextToHtml` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |

Vftable symbol(s): `??_7TextToHtml@@6B@`

## TextureLayer

**class** · size 0x30 (pin) · bases `Layer` (source) · vftable `0x142f83d50` · source `src/ms2/client/ms2/textureanimationdata.h:123` · status partial

RTTI `TextureLayer` · TD `0x143a970f8` · 1 RTTI vftables, 21 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Layer` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `NiObject` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `efd::SmartPointer<`<br>`NiTexture>` | `m_spBase` | base texture |
| +0x20 | `efd::SmartPointer<`<br>`NiTexture>` | `m_spMap` | map texture (shader map<br>0) |
| +0x28 | `NiPointer<`<br>`NiTexturingProperty>` | `m_spTexturing` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~TextureLayer` | `0x14184b370` | `virtual ~TextureLayer() =`<br>`default` |
| 18 | own | `vfunc_18` | `0x14184b110` | `virtual NiAVObject* vfunc_18(`<br>`)` |
| 19 | own | `vfunc_19` | `0x14184b1a0` | `virtual void vfunc_19()` |

### Vftable `0x142f83d50` · subobject +0x0 · 21 slots

COL `0x1432b9fc0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14184b3c0` | `TextureLayer::~TextureLayer` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x141047bb0` | `NiObject::GetRTTI` | - |
| 3 | `0x141d16f20` | `NiObject::CreateClone` | - |
| 4 | `0x141d171c0` | `NiObject::LoadBinary` | - |
| 5 | `0x141d171b0` | `NiObject::LinkObject` | - |
| 6 | `0x141d17310` | `NiObject::RegisterStreamables` | - |
| 7 | `0x141d17320` | `NiObject::SaveBinary` | - |
| 8 | `0x141d17150` | `NiObject::IsEqual` | - |
| 9 | `0x141d170c0` | `NiObject::GetViewerStrings` | - |
| 10 | `0x1409801d0` | `NiObject::AddViewerStrings` | - |
| 11 | `0x141d17250` | `NiObject::ProcessClone` | - |
| 12 | `0x141d17240` | `NiObject::PostLinkObject` | - |
| 13 | `0x141d17340` | `NiObject::StreamCanSkip` | - |
| 14 | `0x141d17090` | `NiObject::GetStreamableRTTIName` | - |
| 15 | `0x141d17070` | `NiObject::GetBlockAllocationSize` | - |
| 16 | `0x141d17080` | `NiObject::GetGroup` | - |
| 17 | `0x141d17330` | `NiObject::SetGroup` | - |
| 18 | `0x14184b110` | `TextureLayer::vfunc_18` | yes |
| 19 | `0x14184b1a0` | `TextureLayer::vfunc_19` | yes |
| 20 | `0x1414435b0` | `Layer::vfunc_20` | yes |

Vftable symbol(s): `??_7TextureLayer@@6B@`

## TextureLayerManager

**class** · size 0x20 (pin) · bases `LayerManager` (source) · vftable `0x142ffec50` · source `src/ms2/client/ms2/textureanimationdata.h:142` · status partial

RTTI `TextureLayerManager` · TD `0x143a9ed28` · 1 RTTI vftables, 19 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `LayerManager` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `NiObject` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 18 | own | `vfunc_18` | `0x14184b230` | `virtual NiPointer<Layer>`<br>`vfunc_18(NiAVObject* pObject)` |

### Vftable `0x142ffec50` · subobject +0x0 · 19 slots

COL `0x1432ccab0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141bfaa70` | `Unk_WsTextureLayerManagerDeletingDtor` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x141047bb0` | `NiObject::GetRTTI` | - |
| 3 | `0x141d16f20` | `NiObject::CreateClone` | - |
| 4 | `0x141d171c0` | `NiObject::LoadBinary` | - |
| 5 | `0x141d171b0` | `NiObject::LinkObject` | - |
| 6 | `0x141d17310` | `NiObject::RegisterStreamables` | - |
| 7 | `0x141d17320` | `NiObject::SaveBinary` | - |
| 8 | `0x141d17150` | `NiObject::IsEqual` | - |
| 9 | `0x141d170c0` | `NiObject::GetViewerStrings` | - |
| 10 | `0x1409801d0` | `NiObject::AddViewerStrings` | - |
| 11 | `0x141d17250` | `NiObject::ProcessClone` | - |
| 12 | `0x141d17240` | `NiObject::PostLinkObject` | - |
| 13 | `0x141d17340` | `NiObject::StreamCanSkip` | - |
| 14 | `0x141d17090` | `NiObject::GetStreamableRTTIName` | - |
| 15 | `0x141d17070` | `NiObject::GetBlockAllocationSize` | - |
| 16 | `0x141d17080` | `NiObject::GetGroup` | - |
| 17 | `0x141d17330` | `NiObject::SetGroup` | - |
| 18 | `0x14184b230` | `TextureLayerManager::vfunc_18` | yes |

Vftable symbol(s): `??_7TextureLayerManager@@6B@`

## TextureOverrideEffect

**class** · size 0x70 (pin) · bases `CEffect` (source) · vftable `0x142f83fe8` · source `src/ms2/client/ms2/textureoverrideeffectparam.h:31` · status full

RTTI `TextureOverrideEffect` · TD `0x143a97158` · 1 RTTI vftables, 13 slots · 13 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CEffect` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `efd::vector<`<br>`NiAVObjectPtr>` | `m_vecNodes` | owner's nodes (GameObject<br>slot 44) |
| +0x48 | `ATL::CAtlArray<`<br>`TextureLayerPtr>` | `m_arrLayers` |  |
| +0x68 | `efd::SmartPointer<`<br>`NiTexture>` | `m_spTexture` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~TextureOverrideEffect` | `0x14184b7b0` | `virtual`<br>`~TextureOverrideEffect(`<br>`)` |
| 3 | own | `vfunc_3` | `0x14184b840` | `virtual bool vfunc_3(`<br>`const CEffectParam*`<br>`pParam,`<br>`Unk_EffectTarget*`<br>`pTarget)` |
| 4 | own | `vfunc_4` | `0x14184baa0` | `virtual void vfunc_4(`<br>`)` |
| 7 | own | `vfunc_7` | `0x14184bb80` | `virtual void vfunc_7(`<br>`)` |
| 12 | own | `vfunc_12` | `0x14184c290` | `virtual int vfunc_12(`<br>`)` |

### Vftable `0x142f83fe8` · subobject +0x0 · 13 slots

COL `0x1432ba0e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14184c050` | `TextureOverrideEffect::`<br>`~TextureOverrideEffect` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x14184c2a0` | `TextureOverrideEffect::GetRTTI` | - |
| 3 | `0x14184b840` | `TextureOverrideEffect::vfunc_3` | yes |
| 4 | `0x14184baa0` | `TextureOverrideEffect::vfunc_4` | yes |
| 5 | `0x14119f1b0` | `CEffect::vfunc_5` | yes |
| 6 | `0x14119f1d0` | `CEffect::vfunc_6` | yes |
| 7 | `0x14184bb80` | `TextureOverrideEffect::vfunc_7` | yes |
| 8 | `0x14119f220` | `CEffect::vfunc_8` | yes |
| 9 | `0x14119f240` | `CEffect::vfunc_9` | yes |
| 10 | `0x14119f2f0` | `CEffect::vfunc_10` | yes |
| 11 | `0x14119f300` | `CEffect::vfunc_11` | yes |
| 12 | `0x14184c290` | `TextureOverrideEffect::vfunc_12` | yes |

Vftable symbol(s): `??_7TextureOverrideEffect@@6B@`

## TextureOverrideEffectParam

**class** · size 0x50 (pin) · bases `CEffectParam` (source) · vftable `0x142f83fa0` · source `src/ms2/client/ms2/textureoverrideeffectparam.h:17` · status full

RTTI `TextureOverrideEffectParam` · TD `0x143a97120` · 1 RTTI vftables, 8 slots · 8 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CEffectParam` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x48 | `CString` | `m_strTexturePath` | "texturepath" (relative to the<br>resource root) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x14184b590` | `virtual void vfunc_1(`<br>`Unk_140165cf0* pNode)` |
| 5 | own | `vfunc_5` | `0x14184b5e0` | `virtual bool vfunc_5(int nFlags)` |
| 6 | own | `vfunc_6` | `0x14184b690` | `virtual CEffectPtr vfunc_6()` |

### Vftable `0x142f83fa0` · subobject +0x0 · 8 slots

COL `0x1432ba058` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14184c0b0` | `TextureOverrideEffectParam::`<br>`~TextureOverrideEffectParam` | - |
| 1 | `0x14184b590` | `TextureOverrideEffectParam::vfunc_1` | yes |
| 2 | `0x1411a03d0` | `CEffectParam::vfunc_2` | yes |
| 3 | `0x14119e920` | `CEffectParam::vfunc_3` | yes |
| 4 | `0x14119e930` | `CEffectParam::vfunc_4` | yes |
| 5 | `0x14184b5e0` | `TextureOverrideEffectParam::vfunc_5` | yes |
| 6 | `0x14184b690` | `TextureOverrideEffectParam::vfunc_6` | yes |
| 7 | `0x14119e940` | `CEffectParam::vfunc_7` | yes |

Vftable symbol(s): `??_7TextureOverrideEffectParam@@6B@`

## TGemStoneInEquip

**class** · size 0x40 (pin) · bases `CPtred` (source) · vftable `0x142e84b70` · source `src/ms2/client/ms2/itemsocketsystempagegemstoneupgrade.h:16` · status full

RTTI `TGemStoneInEquip` · TD `0x143a7f2f0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `MS2Ptr<CItem>` | `m_gem` |  |
| +0x28 | `MS2Ptr<CItem>` | `m_equipment` |  |
| +0x38 | `int` | `m_slot` |  |

### Vftable `0x142e84b70` · subobject +0x0 · 1 slots

COL `0x143281718` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f7b8d0` | `TGemStoneInEquip::~TGemStoneInEquip` | - |

Vftable symbol(s): `??_7TGemStoneInEquip@@6B@`

## TInterpolator

**class** · size 0x70 (comment) · vftable unknown · source `src/ms2/client/ms2/flybycameramode.h:35` · status partial

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `float` | `m_fDuration` |  |
| +0x0c | `T` | `m_from` |  |
| +0x34 | `T` | `m_to` |  |
| +0x60 | `TFunctor<void,`<br>`EmptyParam>` | `m_onComplete` |  |
| +0x68 | `TFunctor<T, ParamList<`<br>`T, EmptyParam> >` | `m_modifier` | (optional: rewrites the<br>end value every step) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~TInterpolator` | - | `virtual ~TInterpolator()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1() = 0` |
| 2 | own | `vfunc_2` | - | `virtual T vfunc_2(float fDelta)`<br>`= 0` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |

*Other unit-local views:* `src/ms2/client/ms2/alphaanimation.h:77`

## TiXmlComment

**class** · size 0x50 (pin) · bases `TiXmlNode`, `TiXmlBase` (RTTI) · vftable `0x142d9c138` · source `src/ms2/client/ms2/ms2.cpp:760` · status partial

RTTI `TiXmlComment` · TD `0x143a663f0` · 1 RTTI vftables, 17 slots · flags: unit-local-view, offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TiXmlNode` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `TiXmlBase` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_data[0x9]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~TiXmlComment` | `0x1408724d0` | `virtual ~TiXmlComment()` |

### Vftable `0x142d9c138` · subobject +0x0 · 17 slots

COL `0x14324def0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140872740` | `TiXmlComment::~TiXmlComment` | yes |
| 1 | `0x1408701e0` | `TiXmlComment::Print` | - |
| 2 | `0x140878df0` | `TiXmlComment::Parse` | - |
| 3 | `0x14081b350` | `TiXmlNode::ToDocument` | - |
| 4 | `0x14081b360` | `TiXmlNode::ToDocument` | - |
| 5 | `0x14016a5a0` | `TiXmlDocument::ToElement` | - |
| 6 | `0x14016a5b0` | `TiXmlDocument::ToElement` | - |
| 7 | `0x140872b90` | `TiXmlComment::ToComment` | - |
| 8 | `0x140872ba0` | `TiXmlComment::ToComment` | - |
| 9 | `0x14016a880` | `TiXmlDocument::ToUnknown` | - |
| 10 | `0x14016a890` | `TiXmlDocument::ToUnknown` | - |
| 11 | `0x14016a860` | `TiXmlDocument::ToText` | - |
| 12 | `0x14016a870` | `TiXmlDocument::ToText` | - |
| 13 | `0x14016a560` | `TiXmlDocument::ToDeclaration` | - |
| 14 | `0x14016a570` | `TiXmlDocument::ToDeclaration` | - |
| 15 | `0x140870150` | `TiXmlComment::Clone` | - |
| 16 | `0x140870270` | `TiXmlComment::Accept` | - |

Vftable symbol(s): `??_7TiXmlComment@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/cubemapinformationservice_3.cpp:5343`, `src/ms2/client/ms2/tableexporter.cpp:104`, `src/ms2/client/ms2/uimaidrecipelistdialog.cpp:1266`, `src/ms2/client/ms2/uiminimapeditdialog.cpp:69`, `src/ms2/commonfiles/tinyxml.h:1140`

## TLinearInterpolator

**class** · size unknown · bases `TInterpolator<T>` (source) · vftable unknown · source `src/ms2/client/ms2/flybycameramode.h:56` · status partial

flags: size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x70 | `float` | `m_fElapsed` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~TLinearInterpolator` | - | `virtual`<br>`~TLinearInterpolator()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual T vfunc_2(float`<br>`fDelta)` |

*Other unit-local views:* `src/ms2/client/ms2/alphaanimation.h:102`

## TLogInterpolator

**class** · size unknown · bases `TInterpolator<T>` (source) · vftable unknown · source `src/ms2/client/ms2/flybycameramode.h:66` · status partial

flags: size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x70 | `float` | `m_fElapsed` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~TLogInterpolator` | - | `virtual ~TLogInterpolator()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual T vfunc_2(float`<br>`fDelta)` |

## TMailAdBillDataParam

**class** · size 0xe8 (pin) · bases `TMarketBillDataParam` (source) · vftable `0x142fbef88` · source `src/ms2/client/ms2/uimaillistdialog.h:43` · status partial

RTTI `TMailAdBillDataParam` · TD `0x143a9abd0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // The bill dialog argument block of an ad mail (RTTI .?AVTMailAdBillDataParam@@, 0xe8 bytes; ctor 0x1419ea230).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TMarketBillDataParam` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xe0 | `__int64` | `m_nMailId` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~TMailAdBillDataParam` | `0x1419ea450` | `virtual`<br>`~TMailAdBillDataParam(`<br>`) = default` |

### Vftable `0x142fbef88` · subobject +0x0 · 1 slots

COL `0x1432c3a00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1419ea710` | `TMailAdBillDataParam::~TMailAdBillDataParam` | yes |

Vftable symbol(s): `??_7TMailAdBillDataParam@@6B@`

## TMarketBillDataParam

**class** · size 0xe0 (pin) · bases `CPtred` (source) · vftable `0x142deffa8` · source `src/ms2/client/ms2/tmarketbilldataparam.h:93` · status partial

RTTI `TMarketBillDataParam` · TD `0x143a6fab0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // tmarketbilldataparam.h - TMarketBillDataParam (RTTI .?AVTMarketBillDataParam@@, base CPtred; 0xe0 bytes): the argument

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nType` | (set by the caller, e.g. 3) |
| +0x1c | `int` | `m_nDialogId` | the dialog's vfunc_48 (UI<br>type id) |
| +0x20 | `CStringA` | `m_strMovie` | the movie name the bill<br>dialog opens over |
| +0x28 | `int` | `m_nCurrency` | 1 |
| +0x2c | `bool` | `m_b2c` |  |
| +0x2d | `bool` | `m_b2d` |  |
| +0x30 | `unsigned __int64` | `m_n30` |  |
| +0x38 | `int` | `m_n38` |  |
| +0x40 | `unsigned __int64` | `m_n40` |  |
| +0x48 | `ATL::CAtlArray<MS2Ptr<`<br>`ASBillData> >` | `m_bills` | the rows of the bill |
| +0x68 | `int` | `m_nShopId` |  |
| +0x70 | `CStringW` | `m_str70` |  |
| +0x78 | `ASData` | `m_data` |  |
| +0xc0 | `BuyCallback` | `m_dgBuy` | runs on "buy" (the payment<br>map) |
| +0xc8 | `GiftCallback` | `m_dgGift` | runs on "gift" (the payment<br>map, the recipient, the<br>message) |
| +0xd0 | `CancelCallback` | `m_dgCancel` | runs when the dialog is<br>left by the buy button in<br>basket mode |
| +0xd8 | `TooltipCallback` | `m_dgTooltip` | fills the bill dialog's<br>tooltip |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~TMarketBillDataParam` | - | `virtual`<br>`~TMarketBillDataParam()` |

### Vftable `0x142deffa8` · subobject +0x0 · 1 slots

COL `0x143264498` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140bc0840` | `TMarketBillDataParam::~TMarketBillDataParam` | yes |

Vftable symbol(s): `??_7TMarketBillDataParam@@6B@`

## TMeratMarketBillDataParam

**class** · size 0x118 (pin) · bases `TMarketBillDataParam` (source) · vftable `0x142deffb8` · source `src/ms2/client/ms2/tmeratmarketbilldataparam.h:10` · status full

RTTI `TMeratMarketBillDataParam` · TD `0x143a6fa80` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // tmeratmarketbilldataparam.h - TMeratMarketBillDataParam (RTTI .?AVTMeratMarketBillDataParam@@, base TMarketBillDataParam;

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TMarketBillDataParam` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xe0 | `bool` | `m_bGift` |  |
| +0xe4 | `int` | `m_nSourceKind` | where the purchase starts<br>(1 = the limited offer<br>dialog) |
| +0xe8 | `MS2Ptr<CPtred>` | `m_spE8` |  |
| +0xf8 | `MS2Ptr<`<br>`CMeratMarketProduct>` | `m_spF8` | (MS2Ptr<CMeratMarketProduct>::get<br>at 0x140ebded0) |
| +0x108 | `MS2Ptr<`<br>`CMeratMarketProduct>` | `m_sp108` |  |

### Vftable `0x142deffb8` · subobject +0x0 · 1 slots

COL `0x1432643b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140bc0880` | `TMeratMarketBillDataParam::`<br>`~TMeratMarketBillDataParam` | - |

Vftable symbol(s): `??_7TMeratMarketBillDataParam@@6B@`

## TradeSlot

**class** · size 0xa8 (pin) · bases `MS2DragSlot` (source) · vftable `0x142f87cc0` (base subobject) · source `src/ms2/client/ms2/trademanagerex.h:117` · status full

RTTI `TradeSlot` · TD `0x143a97430` · 2 RTTI vftables, 27 slots · 26 recovered slots · flags: vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `MS2DragSlot` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `DragSlot` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `NotifyContext::`<br>`BindData` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 6 | `ITooltip` | 120 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x90 | `MS2Ptr<CItem>` | `m_spItem` |  |
| +0xa0 | `bool` | `m_bMine` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | `0x14185df40` | `virtual int vfunc_0(void* p)` |
| 1 | own | `~TradeSlot` | `0x14185e6b0` | `virtual ~TradeSlot() = default` |
| 8 | own | `vfunc_8` | `0x14185e1b0` | `virtual int vfunc_8(void* p)` |
| 14 | own | `vfunc_14` | `0x14185dd50` | `virtual int vfunc_14()` |
| 15 | own | `vfunc_15` | `0x14185ddf0` | `virtual int vfunc_15()` |
| 18 | own | `vfunc_18` | `0x14185de60` | `virtual int vfunc_18(void* p)` |
| 20 | own | `vfunc_20` | `0x14185e2c0` | `virtual int vfunc_20()` |
| 22 | own | `vfunc_22` | `0x14185e670` | `virtual CStringW vfunc_22()` |
| 25 | own | `vfunc_25` | `0x14185e320` | `virtual MS2Ptr<CItem> vfunc_25(`<br>`)` |

### Vftable `0x142f87cc0` · subobject +0x0 · 26 slots

COL `0x1432baa78` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14185e6e0` | `TradeSlot::~TradeSlot` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x14185e740` | `TradeSlot::GetClassDesc` | - |
| 3 | `0x14185e7b0` | `TradeSlot::TypeCast` | - |
| 4 | `0x14185e800` | `TradeSlot::TypeCast` | - |
| 5 | `0x1422cc4c0` | `DragSlot::vfunc_5` | - |
| 6 | `0x1422c8d70` | `NotifyContext::BindData::vfunc_6` | - |
| 7 | `0x1422cc660` | `DragSlot::vfunc_7` | - |
| 8 | `0x14185e1b0` | `TradeSlot::vfunc_8` | yes |
| 9 | `0x1422c8dd0` | `NotifyContext::BindData::vfunc_9` | - |
| 10 | `0x1422cc430` | `DragSlot::vfunc_10` | - |
| 11 | `0x1422cc460` | `DragSlot::vfunc_11` | - |
| 12 | `0x1422cc490` | `DragSlot::vfunc_12` | - |
| 13 | `0x1422cc500` | `DragSlot::vfunc_13` | - |
| 14 | `0x14185dd50` | `TradeSlot::vfunc_14` | yes |
| 15 | `0x14185ddf0` | `TradeSlot::vfunc_15` | yes |
| 16 | `0x140a7bbd0` | `MS2DragSlot::vfunc_16` | yes |
| 17 | `0x1422cc5c0` | `DragSlot::vfunc_17` | - |
| 18 | `0x14185de60` | `TradeSlot::vfunc_18` | yes |
| 19 | `0x140a7bcc0` | `MS2DragSlot::vfunc_19` | yes |
| 20 | `0x14185e2c0` | `TradeSlot::vfunc_20` | yes |
| 21 | `0x1422cc640` | `DragSlot::vfunc_21` | - |
| 22 | `0x14185e670` | `TradeSlot::vfunc_22` | yes |
| 23 | `0x1422cc700` | `DragSlot::vfunc_23` | - |
| 24 | `0x1422cc720` | `DragSlot::vfunc_24` | - |
| 25 | `0x14185e320` | `TradeSlot::vfunc_25` | yes |

### Vftable `0x142f87d98` · subobject +0x78 · 1 slots

COL `0x1432bab20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14185df40` | `TradeSlot::vfunc_0` | yes |

Vftable symbol(s): `??_7TradeSlot@@6BBindData@NotifyContext@@@`, `??_7TradeSlot@@6BITooltip@@@`

## TradeSlotBag

**class** · size 0x98 (pin) · bases `DragSlotBag`, `UIItemEventListener` (source) · vftable `0x142f87ef0` (base subobject) · source `src/ms2/client/ms2/trademanagerex.h:153` · status full

RTTI `TradeSlotBag` · TD `0x143a97450` · 2 RTTI vftables, 52 slots · 17 recovered slots · flags: vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `DragSlotBag` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `NotifyContext::`<br>`BindData` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 5 | `UIItemEventListener` | 136 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x90 | `bool` | `m_bMine` | (passed to the TradeSlot ctor) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~TradeSlotBag` | `0x14185ea20` | `virtual`<br>`~TradeSlotBag()` |
| 16 | own | `vfunc_16` | `0x14185eb20` | `virtual DragSlot*`<br>`vfunc_16(int`<br>`nIndex)` |
| 19 | own | `vfunc_19` | - | `virtual void`<br>`vfunc_19(void* p)` |
| 20 | own | `vfunc_20` | - | `virtual void`<br>`vfunc_20(void* p)` |
| 18 | UIItemEventListener | `vfunc_18` | `0x14185eac0` | `virtual void`<br>`vfunc_18(void* p)` |

### Vftable `0x142f87ef0` · subobject +0x0 · 17 slots

COL `0x1432bab48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14185ee20` | `TradeSlotBag::~TradeSlotBag` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x14185ee80` | `TradeSlotBag::GetClassDesc` | - |
| 3 | `0x14185eef0` | `TradeSlotBag::TypeCast` | - |
| 4 | `0x14185ef40` | `TradeSlotBag::TypeCast` | - |
| 5 | `0x1422c8d60` | `NotifyContext::BindData::vfunc_5` | - |
| 6 | `0x1422c8d70` | `NotifyContext::BindData::vfunc_6` | - |
| 7 | `0x1422c8d90` | `NotifyContext::BindData::vfunc_7` | - |
| 8 | `0x1422c8db0` | `NotifyContext::BindData::vfunc_8` | - |
| 9 | `0x1422c8dd0` | `NotifyContext::BindData::vfunc_9` | - |
| 10 | `0x1422cc990` | `DragSlotBag::vfunc_10` | - |
| 11 | `0x1422ccd50` | `DragSlotBag::vfunc_11` | - |
| 12 | `0x1422cce30` | `DragSlotBag::vfunc_12` | - |
| 13 | `0x1422ccf10` | `DragSlotBag::vfunc_13` | - |
| 14 | `0x1422ccf60` | `DragSlotBag::vfunc_14` | - |
| 15 | `0x1422cd120` | `DragSlotBag::vfunc_15` | - |
| 16 | `0x14185eb20` | `TradeSlotBag::vfunc_16` | yes |

### Vftable `0x142f87f80` · subobject +0x88 · 35 slots

COL `0x1432babe8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14185ee0c` | `TradeSlotBag::~TradeSlotBag` | yes |
| 1 | `0x1419cad60` | `UIItemEventListener::vfunc_il1` | yes |
| 2 | `0x140be5490` | `UIItemEventListener::vfunc_2` | - |
| 3 | `0x140c255d0` | `UIItemEventListener::vfunc_3` | - |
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
| 18 | `0x14185eac0` | `TradeSlotBag::vfunc_18` | yes |
| 19 | `0x14185eae0` | `TradeSlotBag::vfunc_19` | yes |
| 20 | `0x14185eb00` | `TradeSlotBag::vfunc_20` | yes |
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

Vftable symbol(s): `??_7TradeSlotBag@@6BDragSlotBag@@@`, `??_7TradeSlotBag@@6BUIItemEventListener@@@`

## TransitionData

**class** · size 0x20 (pin) · bases `NiRefObject` (source) · vftable `0x142ea3300` · source `src/ms2/client/ms2/transitioneffectparam.h:15` · status full

RTTI `TransitionData` · TD `0x143a81c80` · 1 RTTI vftables, 2 slots · 2 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `int` | `m_nInterpolation` | 0 linear, 1/2 eases (0x140cd8c20 /<br>0x1410af700), 3 sine |
| +0x14 | `float` | `m_fDuration` |  |
| +0x18 | `float` | `m_fStartTime` | offset from the effect start |

### Vftable `0x142ea3300` · subobject +0x0 · 2 slots

COL `0x143286468` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1410477f0` | `TransitionData::~TransitionData` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |

Vftable symbol(s): `??_7TransitionData@@6B@`

## TransitionEffect

**class** · size 0x58 (pin) · bases `CEffect` (source) · vftable `0x142f881f8` · source `src/ms2/client/ms2/transitioneffectparam.h:45` · status full

RTTI `TransitionEffect` · TD `0x143a81c58` · 1 RTTI vftables, 14 slots · 13 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CEffect` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `TransitionDataArray` | `m_arrData` |  |
| +0x50 | `int` | `m_nLoopIndex` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~TransitionEffect` | `0x14185f2e0` | `virtual`<br>`~TransitionEffect()` |
| 3 | own | `vfunc_3` | `0x14185f390` | `virtual bool vfunc_3(`<br>`const CEffectParam*`<br>`pParam, Unk_EffectTarget*`<br>`pTarget)` |
| 9 | own | `vfunc_9` | `0x14185f410` | `virtual bool vfunc_9()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13(`<br>`TransitionData* pFrom,`<br>`TransitionData* pTo,`<br>`float fT) = 0` |

### Vftable `0x142f881f8` · subobject +0x0 · 14 slots

COL `0x1432bac38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14185fb90` | `TransitionEffect::~TransitionEffect` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x14185fdd0` | `TransitionEffect::GetRTTI` | - |
| 3 | `0x14185f390` | `TransitionEffect::vfunc_3` | yes |
| 4 | `0x14119f190` | `CEffect::vfunc_4` | yes |
| 5 | `0x14119f1b0` | `CEffect::vfunc_5` | yes |
| 6 | `0x14119f1d0` | `CEffect::vfunc_6` | yes |
| 7 | `0x14119f200` | `CEffect::vfunc_7` | yes |
| 8 | `0x14119f220` | `CEffect::vfunc_8` | yes |
| 9 | `0x14185f410` | `TransitionEffect::vfunc_9` | yes |
| 10 | `0x14119f2f0` | `CEffect::vfunc_10` | yes |
| 11 | `0x14119f300` | `CEffect::vfunc_11` | yes |
| 12 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 13 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

Vftable symbol(s): `??_7TransitionEffect@@6B@`

## TransitionEffectParam

**class** · size 0x70 (pin) · bases `CEffectParam` (source) · vftable `0x142f881b0` · source `src/ms2/client/ms2/transitioneffectparam.h:31` · status full

RTTI `TransitionEffectParam` · TD `0x143a81c00` · 1 RTTI vftables, 8 slots · 8 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CEffectParam` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x48 | `int` | `m_nLoopIndex` | keyframe the effect loops back<br>to after the last (-1: no<br>loop) |
| +0x50 | `TransitionDataArray` | `m_arrData` |  |

### Vftable `0x142f881b0` · subobject +0x0 · 8 slots

COL `0x1432bac10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14185fbf0` | `TransitionEffectParam::`<br>`~TransitionEffectParam` | - |
| 1 | `0x1411a0290` | `CEffectParam::vfunc_1` | yes |
| 2 | `0x1411a03d0` | `CEffectParam::vfunc_2` | yes |
| 3 | `0x14119e920` | `CEffectParam::vfunc_3` | yes |
| 4 | `0x14119e930` | `CEffectParam::vfunc_4` | yes |
| 5 | `0x1411a0480` | `CEffectParam::vfunc_5` | yes |
| 6 | `0x1411a04a0` | `CEffectParam::vfunc_6` | yes |
| 7 | `0x14119e940` | `CEffectParam::vfunc_7` | yes |

Vftable symbol(s): `??_7TransitionEffectParam@@6B@`

## TransparencyElement

**class** · size 0x60 (pin) · bases `NiRefObject` (source) · vftable `0x142dc3ac0` · source `src/ms2/client/ms2/bgtransparencymgr.h:34` · status full

RTTI `TransparencyElement` · TD `0x143a6a4a0` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `std::list<TransparencyStandardMaterial*>` | `m_materials` |  |
| +0x20 | `Timer` | `m_timer` |  |
| +0x58 | `float` | `m_fAlpha` |  |

### Vftable `0x142dc3ac0` · subobject +0x0 · 2 slots

COL `0x143258838` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a17880` | `TransparencyElement::~TransparencyElement` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |

Vftable symbol(s): `??_7TransparencyElement@@6B@`

## TreeWateringAction

**class** · size 0x20 (pin) · bases `ActionKeyObject` (source) · vftable `0x142db0c80` · source `src/ms2/client/ms2/actionkeyobject.h:513` · status full

RTTI `TreeWateringAction` · TD `0x143a68690` · 1 RTTI vftables, 13 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ActionKeyObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_n18` |  |
| +0x1c | `int` | `m_n1c` |  |

### Vftable `0x142db0c80` · subobject +0x0 · 13 slots

COL `0x143253b10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140966500` | `TreeWateringAction::~TreeWateringAction` | - |
| 1 | `0x1409602c0` | `TreeWateringAction::vfunc_1` | - |
| 2 | `0x1409606a0` | `TreeWateringAction::vfunc_2` | - |
| 3 | `0x140954ff0` | `ActionKeyObject::vfunc_3` | yes |
| 4 | `0x140955000` | `ActionKeyObject::vfunc_4` | yes |
| 5 | `0x1409609f0` | `TreeWateringAction::vfunc_5` | - |
| 6 | `0x140960a10` | `TreeWateringAction::vfunc_6` | - |
| 7 | `0x140955090` | `ActionKeyObject::vfunc_7` | yes |
| 8 | `0x1409550e0` | `ActionKeyObject::vfunc_8` | yes |
| 9 | `0x140955130` | `ActionKeyObject::vfunc_9` | yes |
| 10 | `0x140955140` | `ActionKeyObject::vfunc_10` | yes |
| 11 | `0x140954140` | `ActionKeyObject::vfunc_11` | yes |
| 12 | `0x140955150` | `ActionKeyObject::vfunc_12` | yes |

Vftable symbol(s): `??_7TreeWateringAction@@6B@`

## TriggerActionCli

**class** · size 0x40 (pin) · bases `ClassObject` (source) · vftable `0x142e3d1b0` · source `src/ms2/client/ms2/triggeractioncli.h:29` · status full

RTTI `TriggerActionCli` · TD `0x143a78af8` · 1 RTTI vftables, 3 slots · 3 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `ATL::CAtlArray<CStringW>` | `m_args` |  |
| +0x38 | `CStringW` | `m_strName` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~TriggerActionCli` | `0x140de5210` | `virtual`<br>`~TriggerActionCli() =`<br>`default` |
| 1 | own | `GetTypeName` | `0x140de4d10` | `virtual CStringW`<br>`GetTypeName()` |
| 2 | own | `vfunc_2` | `0x140de5010` | `virtual void vfunc_2(`<br>`void* pNode)` |

### Vftable `0x142e3d1b0` · subobject +0x0 · 3 slots

COL `0x1432758b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140de5260` | `TriggerActionCli::~TriggerActionCli` | yes |
| 1 | `0x140de4d10` | `TriggerActionCli::GetTypeName` | yes |
| 2 | `0x140de5010` | `TriggerActionCli::vfunc_2` | yes |

Vftable symbol(s): `??_7TriggerActionCli@@6B@`

## TriggerCli

**class** · size 0xf8 (pin) · bases `CPtred` (source) · vftable `0x142eb9918` · source `src/ms2/client/ms2/triggercli.h:62` · status full

RTTI `TriggerCli` · TD `0x143a83260` · 1 RTTI vftables, 2 slots · 2 recovered slots · flags: rtti-vftables

> // triggercli.h - TriggerCli (RTTI .?AVTriggerCli@@, vftable 0x142eb9918, 2 slots), the client's cube-trigger script

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `TextMap` | `m_mapText` | key -> display text ("#n#"<br>placeholders) |
| +0x48 | `TextMap` | `m_mapTooltip` | key -> tooltip text |
| +0x78 | `ArgsMap` | `m_mapArgs` | key -> default argument<br>list |
| +0xa8 | `StateMap` | `m_mapStates` | name -> state |
| +0xd8 | `ATL::CAtlArray<`<br>`StatePtr>` | `m_states` | states in load order |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~TriggerCli` | `0x141199310` | `virtual ~TriggerCli()` |
| 1 | own | `LoadState` | `0x14119b140` | `virtual void LoadState(`<br>`Unk_140165cf0* pNode)` |

### Vftable `0x142eb9918` · subobject +0x0 · 2 slots

COL `0x143289fe0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14119c8a0` | `TriggerCli::~TriggerCli` | yes |
| 1 | `0x14119b140` | `TriggerCli::LoadState` | yes |

Vftable symbol(s): `??_7TriggerCli@@6B@`

## TriggerConditionCli

**class** · size 0x48 (pin) · bases `ClassObject` (source) · vftable `0x142e3d2f8` · source `src/ms2/client/ms2/triggeractioncli.h:54` · status partial

RTTI `TriggerConditionCli` · TD `0x143a78b20` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CStringW` | `m_strName` |  |
| +0x20 | `int` | `m_bNot` | name started with '!' |
| +0x28 | `ATL::CAtlArray<CStringW>` | `m_args` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~TriggerConditionCli` | `0x140de5c30` | `virtual`<br>`~TriggerConditionCli(`<br>`) = default` |
| 1 | own | `GetTypeName` | `0x140de55d0` | `virtual CStringW`<br>`GetTypeName()` |
| 2 | own | `vfunc_2` | `0x140de5aa0` | `virtual void vfunc_2(`<br>`void* pNode)` |

### Vftable `0x142e3d2f8` · subobject +0x0 · 3 slots

COL `0x143275940` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140de5c80` | `TriggerConditionCli::~TriggerConditionCli` | yes |
| 1 | `0x140de55d0` | `TriggerConditionCli::GetTypeName` | yes |
| 2 | `0x140de5aa0` | `TriggerConditionCli::vfunc_2` | yes |

Vftable symbol(s): `??_7TriggerConditionCli@@6B@`

## TriggerDebugDialog

**class** · size 0x630 (pin) · bases `CDialog`, `CPtred` (source) · vftable `0x142dea0a8` (base subobject) · source `src/ms2/client/ms2/triggerdebugdialog.h:17` · status partial

RTTI `TriggerDebugDialog` · TD `0x143a6eb68` · 2 RTTI vftables, 102 slots · flags: vtable-base-only, rtti-vftables

> // triggerdebugdialog.h - TriggerDebugDialog (RTTI .?AVTriggerDebugDialog@@): the trigger-script debug tool dialog (resource 0xa7).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CDialog` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `CWnd` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `CCmdTarget` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CObject` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `CPtred` | 304 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x230 | `CListCtrl` | `m_listTrace` | DDX 0x4f5 |
| +0x318 | `CButton` | `m_btnFollow` | DDX 0x4b6: checked = drain<br>the queue into the list |
| +0x400 | `CButton` | `m_btnScroll` | DDX 0x4f6: checked = scroll<br>to each new row |
| +0x4e8 | `CButton` | `m_btnClear` | DDX 0x4f7 |
| +0x5d0 | `CString` | `m_strFile` | xml path |
| +0x5d8 | `std::vector<std::`<br>`pair<int, __int64> >` | `m_vecLines` | (line, time) queue |
| +0x5f0 | `CLockCriticalSection` | `m_lock` |  |
| +0x620 | `bool` | `m_bInit` |  |
| +0x628 | `UINT_PTR` | `m_nTimerId` | 0x66 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~TriggerDebugDialog` | `0x140b9b5c0` | `virtual`<br>`~TriggerDebugDialog()` |
| 66 | own | `DoDataExchange` | - | `virtual void`<br>`DoDataExchange(`<br>`CDataExchange* pDX)` |
| 69 | own | `PreTranslateMessage` | - | `virtual BOOL`<br>`PreTranslateMessage(`<br>`MSG* pMsg)` |
| 96 | own | `OnInitDialog` | - | `virtual BOOL`<br>`OnInitDialog()` |

### Vftable `0x142dea0a8` · subobject +0x0 · 101 slots

COL `0x143262ff0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b9b470` | `TriggerDebugDialog::GetRuntimeClass` | - |
| 1 | `0x140b9c580` | `TriggerDebugDialog::~TriggerDebugDialog` | yes |
| 2 | `0x14098a6a0` | `CObject::Serialize` | - |
| 3 | `0x14098a3e0` | `CObject::AssertValid` | - |
| 4 | `0x14098a450` | `CObject::Dump` | - |
| 5 | `0x142748b50` | `FUN_142748b50` | - |
| 6 | `0x142748ae4` | `FUN_142748ae4` | - |
| 7 | `0x142748904` | `FUN_142748904` | - |
| 8 | `0x14274890a` | `FUN_14274890a` | - |
| 9 | `0x142748910` | `FUN_142748910` | - |
| 10 | `0x142748916` | `FUN_142748916` | - |
| 11 | `0x14274891c` | `FUN_14274891c` | - |
| 12 | `0x140b9c3f0` | `TriggerDebugDialog::GetMessageMap` | - |
| 13 | `0x142748922` | `FUN_142748922` | - |
| 14 | `0x142748928` | `FUN_142748928` | - |
| 15 | `0x14274892e` | `FUN_14274892e` | - |
| 16 | `0x1427489ca` | `FUN_1427489ca` | - |
| 17 | `0x142748934` | `FUN_142748934` | - |
| 18 | `0x14274893a` | `FUN_14274893a` | - |
| 19 | `0x142748940` | `FUN_142748940` | - |
| 20 | `0x142748946` | `FUN_142748946` | - |
| 21 | `0x14274894c` | `FUN_14274894c` | - |
| 22 | `0x142748958` | `FUN_142748958` | - |
| 23 | `0x14274895e` | `FUN_14274895e` | - |
| 24 | `0x14274896a` | `FUN_14274896a` | - |
| 25 | `0x142748964` | `FUN_142748964` | - |
| 26 | `0x142748970` | `FUN_142748970` | - |
| 27 | `0x142748976` | `FUN_142748976` | - |
| 28 | `0x14274897c` | `FUN_14274897c` | - |
| 29 | `0x142748988` | `FUN_142748988` | - |
| 30 | `0x14274898e` | `FUN_14274898e` | - |
| 31 | `0x14274899a` | `FUN_14274899a` | - |
| 32 | `0x1427489a0` | `FUN_1427489a0` | - |
| 33 | `0x1427489a6` | `FUN_1427489a6` | - |
| 34 | `0x1427489ac` | `FUN_1427489ac` | - |
| 35 | `0x1427489b2` | `FUN_1427489b2` | - |
| 36 | `0x1427489b8` | `FUN_1427489b8` | - |
| 37 | `0x1427489be` | `FUN_1427489be` | - |
| 38 | `0x1427489c4` | `FUN_1427489c4` | - |
| 39 | `0x1427489d0` | `FUN_1427489d0` | - |
| 40 | `0x1427489d6` | `FUN_1427489d6` | - |
| 41 | `0x1427489dc` | `FUN_1427489dc` | - |
| 42 | `0x1427489e2` | `FUN_1427489e2` | - |
| 43 | `0x1427489e8` | `FUN_1427489e8` | - |
| 44 | `0x1427489ee` | `FUN_1427489ee` | - |
| 45 | `0x1427489f4` | `FUN_1427489f4` | - |
| 46 | `0x1427489fa` | `FUN_1427489fa` | - |
| 47 | `0x142748a00` | `FUN_142748a00` | - |
| 48 | `0x142748a06` | `FUN_142748a06` | - |
| 49 | `0x142748a0c` | `FUN_142748a0c` | - |
| 50 | `0x142748a12` | `FUN_142748a12` | - |
| 51 | `0x142748a18` | `FUN_142748a18` | - |
| 52 | `0x142748a1e` | `FUN_142748a1e` | - |
| 53 | `0x142748a24` | `FUN_142748a24` | - |
| 54 | `0x142748a2a` | `FUN_142748a2a` | - |
| 55 | `0x142748a30` | `FUN_142748a30` | - |
| 56 | `0x142748a36` | `FUN_142748a36` | - |
| 57 | `0x142748a3c` | `FUN_142748a3c` | - |
| 58 | `0x142748a42` | `FUN_142748a42` | - |
| 59 | `0x142748a48` | `FUN_142748a48` | - |
| 60 | `0x142748a4e` | `FUN_142748a4e` | - |
| 61 | `0x142748a54` | `FUN_142748a54` | - |
| 62 | `0x142748a5a` | `FUN_142748a5a` | - |
| 63 | `0x142748a60` | `FUN_142748a60` | - |
| 64 | `0x142748a66` | `FUN_142748a66` | - |
| 65 | `0x142748a6c` | `FUN_142748a6c` | - |
| 66 | `0x140b9beb0` | `TriggerDebugDialog::DoDataExchange` | yes |
| 67 | `0x14098a3f0` | `CWnd::BeginModalState` | - |
| 68 | `0x14098a460` | `CWnd::EndModalState` | - |
| 69 | `0x140b9b7c0` | `TriggerDebugDialog::PreTranslateMessage` | yes |
| 70 | `0x142748a78` | `FUN_142748a78` | - |
| 71 | `0x142748a7e` | `FUN_142748a7e` | - |
| 72 | `0x142748a84` | `FUN_142748a84` | - |
| 73 | `0x142748a90` | `FUN_142748a90` | - |
| 74 | `0x142748a96` | `FUN_142748a96` | - |
| 75 | `0x142748a9c` | `FUN_142748a9c` | - |
| 76 | `0x142748aa2` | `FUN_142748aa2` | - |
| 77 | `0x142748aa8` | `FUN_142748aa8` | - |
| 78 | `0x142748aae` | `FUN_142748aae` | - |
| 79 | `0x142748ab4` | `FUN_142748ab4` | - |
| 80 | `0x142748aba` | `FUN_142748aba` | - |
| 81 | `0x142748ac0` | `FUN_142748ac0` | - |
| 82 | `0x142748ac6` | `FUN_142748ac6` | - |
| 83 | `0x142748acc` | `FUN_142748acc` | - |
| 84 | `0x142748ad2` | `FUN_142748ad2` | - |
| 85 | `0x142748b56` | `FUN_142748b56` | - |
| 86 | `0x142748ade` | `FUN_142748ade` | - |
| 87 | `0x142748aea` | `FUN_142748aea` | - |
| 88 | `0x142748af0` | `FUN_142748af0` | - |
| 89 | `0x142748b5c` | `FUN_142748b5c` | - |
| 90 | `0x142748b62` | `FUN_142748b62` | - |
| 91 | `0x14098a410` | `CDialog::Create` | - |
| 92 | `0x142748b0e` | `FUN_142748b0e` | - |
| 93 | `0x142748b1a` | `FUN_142748b1a` | - |
| 94 | `0x142748b14` | `FUN_142748b14` | - |
| 95 | `0x142748b26` | `FUN_142748b26` | - |
| 96 | `0x140b9b6b0` | `TriggerDebugDialog::OnInitDialog` | yes |
| 97 | `0x142748b32` | `FUN_142748b32` | - |
| 98 | `0x142748b38` | `FUN_142748b38` | - |
| 99 | `0x142748b3e` | `FUN_142748b3e` | - |
| 100 | `0x142748b68` | `FUN_142748b68` | - |

### Vftable `0x142dea3d8` · subobject +0x130 · 1 slots

COL `0x143263090` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b9c50c` | `TriggerDebugDialog::~TriggerDebugDialog` | yes |

Vftable symbol(s): `??_7TriggerDebugDialog@@6BCDialog@@@`, `??_7TriggerDebugDialog@@6BCPtred@@@`

## TriggerObject

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142e3d650` · source `src/ms2/client/ms2/triggeractioncli.h:169` · status full

RTTI `TriggerObject` · TD `0x143a78b50` · 1 RTTI vftables, 5 slots · 5 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nId` |  |
| +0x20 | `egf::EntityPtr` | `m_spEntity` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~TriggerObject` | `0x140de5e30` | `virtual ~TriggerObject()` |
| 1 | own | `vfunc_1` | `0x140de6210` | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | `0x140de6220` | `virtual void vfunc_2(`<br>`Unk_TriggerEvent* pEvent,`<br>`bool bSkipFx)` |
| 3 | own | `vfunc_3` | `0x140de6240` | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | `0x140de6250` | `virtual void vfunc_4()` |

### Vftable `0x142e3d650` · subobject +0x0 · 5 slots

COL `0x1432759c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140de8ee0` | `TriggerObject::~TriggerObject` | yes |
| 1 | `0x140de6210` | `TriggerObject::vfunc_1` | yes |
| 2 | `0x140de6220` | `TriggerObject::vfunc_2` | yes |
| 3 | `0x140de6240` | `TriggerObject::vfunc_3` | yes |
| 4 | `0x140de6250` | `TriggerObject::vfunc_4` | yes |

Vftable symbol(s): `??_7TriggerObject@@6B@`

## TriggerObjectActor

**class** · size 0x28 (pin) · bases `TriggerObject` (source) · vftable `0x142e3d6e0` · source `src/ms2/client/ms2/triggeractioncli.h:210` · status partial

RTTI `TriggerObjectActor` · TD `0x143a78bd0` · 1 RTTI vftables, 5 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TriggerObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 2 | own | `vfunc_2` | `0x140de74b0` | `virtual void vfunc_2(`<br>`Unk_TriggerEvent* pEvent, bool`<br>`bSkipFx)` |

### Vftable `0x142e3d6e0` · subobject +0x0 · 5 slots

COL `0x143275b58` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140de8f20` | `TriggerObjectActor::~TriggerObjectActor` | - |
| 1 | `0x140de6210` | `TriggerObject::vfunc_1` | yes |
| 2 | `0x140de74b0` | `TriggerObjectActor::vfunc_2` | yes |
| 3 | `0x140de6240` | `TriggerObject::vfunc_3` | yes |
| 4 | `0x140de6250` | `TriggerObject::vfunc_4` | yes |

Vftable symbol(s): `??_7TriggerObjectActor@@6B@`

## TriggerObjectCamera

**class** · size 0x28 (pin) · bases `TriggerObject` (source) · vftable `0x142e3d7a0` · source `src/ms2/client/ms2/triggeractioncli.h:245` · status partial

RTTI `TriggerObjectCamera` · TD `0x143a78c80` · 1 RTTI vftables, 5 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TriggerObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 2 | own | `vfunc_2` | `0x140de7d80` | `virtual void vfunc_2(`<br>`Unk_TriggerEvent* pEvent, bool`<br>`bSkipFx)` |
| 3 | own | `vfunc_3` | `0x140de7e00` | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | `0x140de86b0` | `virtual void vfunc_4()` |

### Vftable `0x142e3d7a0` · subobject +0x0 · 5 slots

COL `0x143275d78` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140de8f60` | `TriggerObjectCamera::~TriggerObjectCamera` | - |
| 1 | `0x140de6210` | `TriggerObject::vfunc_1` | yes |
| 2 | `0x140de7d80` | `TriggerObjectCamera::vfunc_2` | yes |
| 3 | `0x140de7e00` | `TriggerObjectCamera::vfunc_3` | yes |
| 4 | `0x140de86b0` | `TriggerObjectCamera::vfunc_4` | yes |

Vftable symbol(s): `??_7TriggerObjectCamera@@6B@`

## TriggerObjectCube

**class** · size 0x28 (pin) · bases `TriggerObject` (source) · vftable `0x142e3d770` · source `src/ms2/client/ms2/triggeractioncli.h:237` · status partial

RTTI `TriggerObjectCube` · TD `0x143a78c58` · 1 RTTI vftables, 5 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TriggerObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 2 | own | `vfunc_2` | `0x140de7cd0` | `virtual void vfunc_2(`<br>`Unk_TriggerEvent* pEvent, bool`<br>`bSkipFx)` |

### Vftable `0x142e3d770` · subobject +0x0 · 5 slots

COL `0x143275cf0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140de8fa0` | `TriggerObjectCube::~TriggerObjectCube` | - |
| 1 | `0x140de6210` | `TriggerObject::vfunc_1` | yes |
| 2 | `0x140de7cd0` | `TriggerObjectCube::vfunc_2` | yes |
| 3 | `0x140de6240` | `TriggerObject::vfunc_3` | yes |
| 4 | `0x140de6250` | `TriggerObject::vfunc_4` | yes |

Vftable symbol(s): `??_7TriggerObjectCube@@6B@`

## TriggerObjectEffect

**class** · size 0x30 (pin) · bases `TriggerObject` (source) · vftable `0x142e3d740` · source `src/ms2/client/ms2/triggeractioncli.h:226` · status partial

RTTI `TriggerObjectEffect` · TD `0x143a78c28` · 1 RTTI vftables, 5 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TriggerObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_nHandle` | effect handle |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~TriggerObjectEffect` | `0x140de79a0` | `virtual`<br>`~TriggerObjectEffect(`<br>`)` |
| 2 | own | `vfunc_2` | `0x140de7a00` | `virtual void vfunc_2(`<br>`Unk_TriggerEvent*`<br>`pEvent, bool bSkipFx)` |

### Vftable `0x142e3d740` · subobject +0x0 · 5 slots

COL `0x143275c68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140de8fe0` | `TriggerObjectEffect::~TriggerObjectEffect` | yes |
| 1 | `0x140de6210` | `TriggerObject::vfunc_1` | yes |
| 2 | `0x140de7a00` | `TriggerObjectEffect::vfunc_2` | yes |
| 3 | `0x140de6240` | `TriggerObject::vfunc_3` | yes |
| 4 | `0x140de6250` | `TriggerObject::vfunc_4` | yes |

Vftable symbol(s): `??_7TriggerObjectEffect@@6B@`

## TriggerObjectMesh

**class** · size 0x28 (pin) · bases `TriggerObject` (source) · vftable `0x142e3d6b0` · source `src/ms2/client/ms2/triggeractioncli.h:202` · status partial

RTTI `TriggerObjectMesh` · TD `0x143a78ba8` · 1 RTTI vftables, 5 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TriggerObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 2 | own | `vfunc_2` | `0x140de6e00` | `virtual void vfunc_2(`<br>`Unk_TriggerEvent* pEvent, bool`<br>`bSkipFx)` |

### Vftable `0x142e3d6b0` · subobject +0x0 · 5 slots

COL `0x143275ad0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140de9020` | `TriggerObjectMesh::~TriggerObjectMesh` | - |
| 1 | `0x140de6210` | `TriggerObject::vfunc_1` | yes |
| 2 | `0x140de6e00` | `TriggerObjectMesh::vfunc_2` | yes |
| 3 | `0x140de6240` | `TriggerObject::vfunc_3` | yes |
| 4 | `0x140de6250` | `TriggerObject::vfunc_4` | yes |

Vftable symbol(s): `??_7TriggerObjectMesh@@6B@`

## TriggerObjectRope

**class** · size 0x28 (pin) · bases `TriggerObject` (source) · vftable `0x142e3d710` · source `src/ms2/client/ms2/triggeractioncli.h:218` · status partial

RTTI `TriggerObjectRope` · TD `0x143a78c00` · 1 RTTI vftables, 5 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TriggerObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 2 | own | `vfunc_2` | `0x140de7670` | `virtual void vfunc_2(`<br>`Unk_TriggerEvent* pEvent, bool`<br>`bSkipFx)` |

### Vftable `0x142e3d710` · subobject +0x0 · 5 slots

COL `0x143275be0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140de9060` | `TriggerObjectRope::~TriggerObjectRope` | - |
| 1 | `0x140de6210` | `TriggerObject::vfunc_1` | yes |
| 2 | `0x140de7670` | `TriggerObjectRope::vfunc_2` | yes |
| 3 | `0x140de6240` | `TriggerObject::vfunc_3` | yes |
| 4 | `0x140de6250` | `TriggerObject::vfunc_4` | yes |

Vftable symbol(s): `??_7TriggerObjectRope@@6B@`

## TriggerObjectSound

**class** · size 0x30 (pin) · bases `TriggerObject` (source) · vftable `0x142e3d680` · source `src/ms2/client/ms2/triggeractioncli.h:189` · status partial

RTTI `TriggerObjectSound` · TD `0x143a78b78` · 1 RTTI vftables, 5 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TriggerObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_nKind` | 1 BGM, 2 AMB, 3 effect |
| +0x2c | `int` | `m_nHandle` | sound / effect handle |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~TriggerObjectSound` | `0x140de67a0` | `virtual`<br>`~TriggerObjectSound()` |
| 1 | own | `vfunc_1` | `0x140de6800` | `virtual void vfunc_1(`<br>`)` |
| 2 | own | `vfunc_2` | `0x140de68f0` | `virtual void vfunc_2(`<br>`Unk_TriggerEvent*`<br>`pEvent, bool bSkipFx)` |

### Vftable `0x142e3d680` · subobject +0x0 · 5 slots

COL `0x143275a48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140de90a0` | `TriggerObjectSound::~TriggerObjectSound` | yes |
| 1 | `0x140de6800` | `TriggerObjectSound::vfunc_1` | yes |
| 2 | `0x140de68f0` | `TriggerObjectSound::vfunc_2` | yes |
| 3 | `0x140de6240` | `TriggerObject::vfunc_3` | yes |
| 4 | `0x140de6250` | `TriggerObject::vfunc_4` | yes |

Vftable symbol(s): `??_7TriggerObjectSound@@6B@`

## TriggerStateCli

**class** · size 0xb0 (pin) · bases `CPtred` (source) · vftable `0x142e3db40` · source `src/ms2/client/ms2/triggeractioncli.h:100` · status partial

RTTI `TriggerStateCli` · TD `0x143a78cb0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nPosX` | (-1) |
| +0x1c | `int` | `m_nPosY` | (-1) |
| +0x20 | `CStringW` | `m_strName` |  |
| +0x28 | `void*` | `m_pOwner` |  |
| +0x30 | `ATL::CAtlArray<TransitionPtr>` | `m_transitions` |  |
| +0x50 | `ATL::CAtlArray<ActionPtr>` | `m_onEnter` |  |
| +0x70 | `ATL::CAtlArray<ActionPtr>` | `m_onTick` |  |
| +0x90 | `ATL::CAtlArray<ActionPtr>` | `m_onExit` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~TriggerStateCli` | `0x140deb6d0` | `virtual ~TriggerStateCli(`<br>`) = default` |

### Vftable `0x142e3db40` · subobject +0x0 · 1 slots

COL `0x143275e00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140deb930` | `TriggerStateCli::~TriggerStateCli` | yes |

Vftable symbol(s): `??_7TriggerStateCli@@6B@`

## TriggerTransitionCli

**class** · size 0x50 (pin) · bases `CPtred` (source) · vftable `0x142e3dba0` · source `src/ms2/client/ms2/triggeractioncli.h:83` · status partial

RTTI `TriggerTransitionCli` · TD `0x143a78cd8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `MS2Ptr<`<br>`TriggerConditionCli>` | `m_spCond` |  |
| +0x28 | `ATL::CAtlArray<MS2Ptr<`<br>`TriggerActionCli> >` | `m_actions` | run when the transition<br>fires |
| +0x48 | `CStringW` | `m_strTarget` | name of the next state |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~TriggerTransitionCli` | `0x140dec9a0` | `virtual`<br>`~TriggerTransitionCli(`<br>`) = default` |

### Vftable `0x142e3dba0` · subobject +0x0 · 1 slots

COL `0x143275e80` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140deca30` | `TriggerTransitionCli::~TriggerTransitionCli` | yes |

Vftable symbol(s): `??_7TriggerTransitionCli@@6B@`

## TriggerVoiceProperty

**class** · size 0x88 (pin) · bases `CPtred` (source) · vftable `0x142f691f0` · source `src/ms2/client/ms2/soundproperty.h:73` · status full

RTTI `TriggerVoiceProperty` · TD `0x143a957c8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_bByGender` | "byGender" |
| +0x1c | `int` | `m_bByJob` | "byJob" |
| +0x20 | `ATL::CAtlArray<CString>` | `m_sounds` | "defaultSound" |
| +0x40 | `Unk_JobSoundMap` | `m_jobSounds` | "Job<code>" |

### Vftable `0x142f691f0` · subobject +0x0 · 1 slots

COL `0x1432b5050` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417a3820` | `TriggerVoiceProperty::~TriggerVoiceProperty` | - |

Vftable symbol(s): `??_7TriggerVoiceProperty@@6B@`

## TSingleton

**class** · size 0x38 (comment) · vftable unknown · source `src/ms2/client/ms2/npsman.h:15` · status partial

RTTI `CNPSMan` · flags: offsets-incomplete

> // npsman.h - CNPSMan (RTTI .?AVCNPSMan@@, 0x38 bytes, base TSingleton<class CNPSMan> at +0): the Nexon NPS survey

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `CNPSMan*` | `s_instance` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~TSingleton` | `0x140db91d0` | `virtual ~TSingleton()` |

*Other unit-local views:* `src/ms2/client/ms2/afterimageitem.h:123`, `src/ms2/client/ms2/animationcallbackmanager.h:37`, `src/ms2/client/ms2/applyeffect.cpp:184`, `src/ms2/client/ms2/avatarpc.cpp:215`, `src/ms2/client/ms2/bgtransparencymgr.h:69`, `src/ms2/client/ms2/camera.h:147`, `src/ms2/client/ms2/cubemapinformationservice_3.h:49`, `src/ms2/client/ms2/decoeditservice.h:125`, `src/ms2/client/ms2/effectservice.h:218`, `src/ms2/client/ms2/entityworldmanager.h:63`, `src/ms2/client/ms2/filepreload_1.h:10`, `src/ms2/client/ms2/filepreload_2.h:10`

## TToolHistory

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/soundeventmgr.h:165` · status partial

flags: size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `std::list<T>` | `m_list` |  |
| +0x18 | `unsigned` | `m_nPos` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~TToolHistory` | - | `virtual ~TToolHistory()` |

## TVIPGoodsBillDataParam

**class** · size 0xe8 (pin) · bases `TMarketBillDataParam` (source) · vftable `0x142e913b0` · source `src/ms2/client/ms2/uivipgoodsshopdialog.h:17` · status full

RTTI `TVIPGoodsBillDataParam` · TD `0x143a80090` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TMarketBillDataParam` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xe0 | `int` | `m_nGoodsId` |  |

### Vftable `0x142e913b0` · subobject +0x0 · 1 slots

COL `0x1432837c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140fbfa60` | `TVIPGoodsBillDataParam::`<br>`~TVIPGoodsBillDataParam` | - |

Vftable symbol(s): `??_7TVIPGoodsBillDataParam@@6B@`

## UgcBannerObject

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142dea500` · source `src/ms2/client/ms2/ugcbannerobject.h:11` · status partial

RTTI `UgcBannerObject` · TD `0x143a6eb98` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // ugcbannerobject.h - UgcBannerObject (RTTI .?AVUgcBannerObject@@, 0x28 bytes, base CPtred, vftable 0x142dea500 with

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `egf::EntityPtr` | `m_ent` |  |
| +0x20 | `unsigned int` | `m_nBannerId` |  |
| +0x24 | `unsigned char` | `m_bVisible` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UgcBannerObject` | `0x140b9c710` | `virtual ~UgcBannerObject(`<br>`)` |

### Vftable `0x142dea500` · subobject +0x0 · 1 slots

COL `0x1432630b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b9c8e0` | `UgcBannerObject::~UgcBannerObject` | yes |

Vftable symbol(s): `??_7UgcBannerObject@@6B@`

## UgcHomeBgData

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142ddff08` · source `src/ms2/client/ms2/ugchomebgdata.h:22` · status full

RTTI `UgcHomeBgData` · TD `0x143a6df88` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI UgcHomeBgData, 0x28 bytes: one background row (the string-table name and the map path).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CStringW` | `m_strName` | display name (string table 0x33) |
| +0x20 | `CString` | `m_strPath` | "path" |

### Vftable `0x142ddff08` · subobject +0x0 · 1 slots

COL `0x143261760` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b69a60` | `UgcHomeBgData::~UgcHomeBgData` | - |

Vftable symbol(s): `??_7UgcHomeBgData@@6B@`

## UgcHomeCameraData

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142ddff28` · source `src/ms2/client/ms2/ugchomebgdata.h:46` · status full

RTTI `UgcHomeCameraData` · TD `0x143a6dfd8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI UgcHomeCameraData, 0x38 bytes: one camera row.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CStringW` | `m_strName` |  |
| +0x20 | `NiPoint3` | `m_offset` | "offset" |
| +0x2c | `NiPoint3` | `m_upAxis` | "upAxis" |

### Vftable `0x142ddff28` · subobject +0x0 · 1 slots

COL `0x143261860` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b69aa0` | `UgcHomeCameraData::~UgcHomeCameraData` | - |

Vftable symbol(s): `??_7UgcHomeCameraData@@6B@`

## UgcHomeLightData

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142ddff18` · source `src/ms2/client/ms2/ugchomebgdata.h:34` · status full

RTTI `UgcHomeLightData` · TD `0x143a6dfb0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI UgcHomeLightData, 0x30 bytes: one ambient light row.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CStringW` | `m_strName` |  |
| +0x20 | `NiPoint3` | `m_color` | "ambientcolor" / 255 |

### Vftable `0x142ddff18` · subobject +0x0 · 1 slots

COL `0x1432617e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b69ae0` | `UgcHomeLightData::~UgcHomeLightData` | - |

Vftable symbol(s): `??_7UgcHomeLightData@@6B@`

## UgcHomeOptionData

**class** · size 0x98 (pin) · bases `TSingleton<UgcHomeOptionData>` (source) · vftable `0x142ddff48` · source `src/ms2/client/ms2/ugchomebgdata.h:72` · status full

RTTI `UgcHomeOptionData` · TD `0x143a6e000` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`UgcHomeOptionData>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `ATL::CRBMap<unsigned, MS2Ptr<`<br>`UgcHomeBgData> >` | `m_mapBg` |  |
| +0x38 | `ATL::CRBMap<unsigned, MS2Ptr<`<br>`UgcHomeLightData> >` | `m_mapLight` |  |
| +0x68 | `ATL::CRBMap<unsigned, MS2Ptr<`<br>`UgcHomeCameraData> >` | `m_mapCamera` |  |

### Vftable `0x142ddff48` · subobject +0x0 · 1 slots

COL `0x1432618e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b69b20` | `UgcHomeOptionData::~UgcHomeOptionData` | - |

Vftable symbol(s): `??_7UgcHomeOptionData@@6B@`

*Other unit-local views:* `src/ms2/placeholder/ugchomeoptiondata.h:10`

## UGCItemSlot

**class** · size 0xa0 (pin) · bases `MS2DragSlot` (source) · vftable `0x142f8b450` · source `src/ms2/client/ms2/ugcmanager.h:147` · status full

TD `0x143a97ba8` · 2 RTTI vftables, 28 slots · 27 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `MS2DragSlot` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `DragSlot` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `NotifyContext::`<br>`BindData` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 6 | `ITooltip` | 120 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x90 | `MS2Ptr<CItem>` | `m_spItem` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | `0x14187dc70` | `virtual int vfunc_0(void* p)` |
| 1 | own | `~UGCItemSlot` | `0x14187df70` | `virtual ~UGCItemSlot() =`<br>`default` |
| 8 | own | `vfunc_8` | `0x14187dd50` | `virtual int vfunc_8(void* p)` |
| 11 | own | `vfunc_11` | `0x14187d960` | `virtual int vfunc_11()` |
| 25 | own | `vfunc_25` | `0x14187d910` | `virtual MS2Ptr<CItem>`<br>`vfunc_25()` |
| 26 | own | `vfunc_26` | `0x14187d9a0` | `virtual int vfunc_26(ASObj&`<br>`obj)` |

### Vftable `0x142f8b450` · subobject +0x0 · 27 slots

COL `0x1432bc218` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14187dfa0` | `UGCItemSlot::~UGCItemSlot` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x14187e000` | `UGCItemSlot::GetClassDesc` | - |
| 3 | `0x14187e070` | `UGCItemSlot::TypeCast` | - |
| 4 | `0x14187e0c0` | `UGCItemSlot::TypeCast` | - |
| 5 | `0x1422cc4c0` | `DragSlot::vfunc_5` | - |
| 6 | `0x1422c8d70` | `NotifyContext::BindData::vfunc_6` | - |
| 7 | `0x1422cc660` | `DragSlot::vfunc_7` | - |
| 8 | `0x14187dd50` | `UGCItemSlot::vfunc_8` | yes |
| 9 | `0x1422c8dd0` | `NotifyContext::BindData::vfunc_9` | - |
| 10 | `0x1422cc430` | `DragSlot::vfunc_10` | - |
| 11 | `0x14187d960` | `UGCItemSlot::vfunc_11` | yes |
| 12 | `0x1422cc490` | `DragSlot::vfunc_12` | - |
| 13 | `0x1422cc500` | `DragSlot::vfunc_13` | - |
| 14 | `0x1422cc530` | `DragSlot::vfunc_14` | - |
| 15 | `0x1422cc560` | `DragSlot::vfunc_15` | - |
| 16 | `0x140a7bbd0` | `MS2DragSlot::vfunc_16` | yes |
| 17 | `0x1422cc5c0` | `DragSlot::vfunc_17` | - |
| 18 | `0x1422cc5f0` | `DragSlot::vfunc_18` | - |
| 19 | `0x140a7bcc0` | `MS2DragSlot::vfunc_19` | yes |
| 20 | `0x1422cc620` | `DragSlot::vfunc_20` | - |
| 21 | `0x1422cc640` | `DragSlot::vfunc_21` | - |
| 22 | `0x1422cc6b0` | `DragSlot::vfunc_22` | - |
| 23 | `0x1422cc700` | `DragSlot::vfunc_23` | - |
| 24 | `0x1422cc720` | `DragSlot::vfunc_24` | - |
| 25 | `0x14187d910` | `UGCItemSlot::vfunc_25` | yes |
| 26 | `0x14187d9a0` | `UGCItemSlot::vfunc_26` | yes |

### Vftable `0x142f8b530` · subobject +0x78 · 1 slots

COL `0x1432bc2c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14187dc70` | `UGCItemSlot::vfunc_0` | yes |

## UGCKeyController

**class** · size 0x18 (pin) · vftable `0x142e6c470` · source `src/ms2/client/ms2/uiugccubepalettedialog.h:69` · status partial

TD `0x143a7ccb0` · 1 RTTI vftables, 7 slots · flags: rtti-vftables

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `MS2Ptr<UGCKeyMode>` | `m_mode` | (pointer at +0x10) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | `0x140ef29c0` | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | `0x140ef2ba0` | `virtual void vfunc_1(void* p,`<br>`float x, float y)` |
| 2 | own | `vfunc_2` | `0x140ef2c30` | `virtual void vfunc_2(void* p,`<br>`float x, float y)` |
| 3 | own | `vfunc_3` | `0x140ef2ce0` | `virtual void vfunc_3(void* p,`<br>`float x, float y)` |
| 4 | own | `vfunc_4` | `0x140ef2d90` | `virtual void vfunc_4(void* p,`<br>`float x, float y)` |
| 5 | own | `vfunc_5` | `0x140ef2e40` | `virtual void vfunc_5(void* p,`<br>`float x, float y)` |
| 6 | own | `vfunc_6` | `0x140ef2ef0` | `virtual void vfunc_6(void* p,`<br>`float x, float y, float f)` |

### Vftable `0x142e6c470` · subobject +0x0 · 7 slots

COL `0x14327dcf8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ef29c0` | `UGCKeyController::vfunc_0` | yes |
| 1 | `0x140ef2ba0` | `UGCKeyController::vfunc_1` | yes |
| 2 | `0x140ef2c30` | `UGCKeyController::vfunc_2` | yes |
| 3 | `0x140ef2ce0` | `UGCKeyController::vfunc_3` | yes |
| 4 | `0x140ef2d90` | `UGCKeyController::vfunc_4` | yes |
| 5 | `0x140ef2e40` | `UGCKeyController::vfunc_5` | yes |
| 6 | `0x140ef2ef0` | `UGCKeyController::vfunc_6` | yes |

## UGCKeyMode

**class** · size 0x18 (pin) · bases `CPtred` (source) · vftable `0x142e6c398` · source `src/ms2/client/ms2/uiugccubepalettedialog.h:31` · status partial

TD `0x143a7cc38` · 1 RTTI vftables, 8 slots · flags: no-fields, rtti-vftables

> // to the current key mode (UGCKeyMode: 1 = place / pick cubes with a ray cast, 2 = a variant). RTTI

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x140ef1c00` | `virtual void vfunc_1()` |

### Vftable `0x142e6c398` · subobject +0x0 · 8 slots

COL `0x14327db68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ef4d90` | `UGCKeyMode::~UGCKeyMode` | - |
| 1 | `0x140ef1c00` | `UGCKeyMode::vfunc_1` | yes |
| 2 | `0x140ef4e30` | `UGCKeyMode::vfunc_2` | - |
| 3 | `0x140ef4e10` | `UGCKeyMode::vfunc_3` | - |
| 4 | `0x140ef4df0` | `UGCKeyMode::vfunc_4` | - |
| 5 | `0x140ef4e70` | `UGCKeyMode::vfunc_5` | - |
| 6 | `0x140ef4e50` | `UGCKeyMode::vfunc_6` | - |
| 7 | `0x140ef4e90` | `UGCKeyMode::vfunc_7` | - |

## UGCKeyMode1

**class** · size 0x18 (pin) · bases `UGCKeyMode` (source) · vftable `0x142e6c3e0` · source `src/ms2/client/ms2/uiugccubepalettedialog.h:46` · status partial

TD `0x143a7cc60` · 1 RTTI vftables, 8 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UGCKeyMode` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x140ef1c70` | `virtual void vfunc_1()` |
| 5 | own | `vfunc_5` | `0x140ef21c0` | `virtual void vfunc_5(void*, float,`<br>`float)` |
| 7 | own | `vfunc_7` | `0x140ef22d0` | `virtual void vfunc_7(void*, float,`<br>`float, float f)` |

### Vftable `0x142e6c3e0` · subobject +0x0 · 8 slots

COL `0x14327dbe8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ef4d10` | `UGCKeyMode1::~UGCKeyMode1` | - |
| 1 | `0x140ef1c70` | `UGCKeyMode1::vfunc_1` | yes |
| 2 | `0x140ef4e30` | `UGCKeyMode::vfunc_2` | - |
| 3 | `0x140ef4e10` | `UGCKeyMode::vfunc_3` | - |
| 4 | `0x140ef4df0` | `UGCKeyMode::vfunc_4` | - |
| 5 | `0x140ef21c0` | `UGCKeyMode1::vfunc_5` | yes |
| 6 | `0x140ef4e50` | `UGCKeyMode::vfunc_6` | - |
| 7 | `0x140ef22d0` | `UGCKeyMode1::vfunc_7` | yes |

## UGCKeyMode2

**class** · size 0x18 (pin) · bases `UGCKeyMode` (source) · vftable `0x142e6c428` · source `src/ms2/client/ms2/uiugccubepalettedialog.h:57` · status partial

TD `0x143a7cc88` · 1 RTTI vftables, 8 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UGCKeyMode` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x140ef2370` | `virtual void vfunc_1()` |
| 5 | own | `vfunc_5` | `0x140ef2810` | `virtual void vfunc_5(void*, float,`<br>`float)` |

### Vftable `0x142e6c428` · subobject +0x0 · 8 slots

COL `0x14327dc70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ef4d50` | `UGCKeyMode2::~UGCKeyMode2` | - |
| 1 | `0x140ef2370` | `UGCKeyMode2::vfunc_1` | yes |
| 2 | `0x140ef4e30` | `UGCKeyMode::vfunc_2` | - |
| 3 | `0x140ef4e10` | `UGCKeyMode::vfunc_3` | - |
| 4 | `0x140ef4df0` | `UGCKeyMode::vfunc_4` | - |
| 5 | `0x140ef2810` | `UGCKeyMode2::vfunc_5` | yes |
| 6 | `0x140ef4e50` | `UGCKeyMode::vfunc_6` | - |
| 7 | `0x140ef4e90` | `UGCKeyMode::vfunc_7` | - |

## UIAchieveDialog

**class** · size 0x228 (pin) · bases `UIDialog` (source) · vftable `0x142f90048` · source `src/ms2/client/ms2/uiachievedialog.h:25` · status partial

RTTI `UIAchieveDialog` · TD `0x143a85dd8` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // the GM build (packet 0x46, operation 5). RTTI .?AVUIAchieveDialog@@, 0x228 bytes.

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
| +0x178 | `int` | `m_178` | the selected tab |
| +0x17c | `int` | `m_17c` | the selected category id |
| +0x180 | `int` | `m_180` | the filter index |
| +0x184 | `int` | `m_184` |  |
| +0x188 | `CStringW` | `m_188` | the search text |
| +0x190 | `bool` | `m_190` | show every reward kind |
| +0x198 | `ATL::CAtlMap<int, int>` | `m_198` | reward kinds shown (17<br>buckets) |
| +0x1e0 | `ATL::CAtlMap<unsigned`<br>`int, int>` | `m_1e0` | expanded rows |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIAchieveDialog` | `0x1418a74b0` | `virtual ~UIAchieveDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x1418a7530` | `virtual CString`<br>`GetTypeName()` |
| 13 | own | `vfunc_13` | `0x1418a8430` | `virtual int vfunc_13()` |
| 15 | own | `vfunc_15` | `0x1418a8390` | `virtual void vfunc_15()` |
| 22 | own | `OnLoadComplete` | `0x1418a7580` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::GFx::`<br>`Value* pArgs, unsigned int`<br>`nArgs)` |
| 45 | own | `vfunc_45` | - | `virtual void vfunc_45(`<br>`Scaleform::GFx::Value*`<br>`pRetVal, const CString&`<br>`strMethod, ASData* pArgs)` |
| 49 | own | `vfunc_49` | `0x1418a8690` | `virtual void vfunc_49(`<br>`Scaleform::GFx::Value*`<br>`pRetVal, ASData* pArgs)` |
| 53 | own | `vfunc_53` | `0x1418a8760` | `virtual int vfunc_53(`<br>`void* pCfg)` |
| 54 | own | `vfunc_54` | `0x1418a88b0` | `virtual int vfunc_54(`<br>`void* pCfg)` |
| 65 | own | `vfunc_65` | `0x1418a8310` | `virtual int vfunc_65()` |
| 67 | own | `vfunc_67` | `0x1418a8330` | `virtual void vfunc_67()` |
| 80 | own | `vfunc_80` | `0x1418a8530` | `virtual void vfunc_80(`<br>`void* pRequest)` |

### Vftable `0x142f90048` · subobject +0x0 · 84 slots

COL `0x1432bcba8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418afda0` | `UIAchieveDialog::~UIAchieveDialog` | yes |
| 1 | `0x1418a7530` | `UIAchieveDialog::GetTypeName` | yes |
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
| 13 | `0x1418a8430` | `UIAchieveDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1418a8390` | `UIAchieveDialog::vfunc_15` | yes |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x1418a7580` | `UIAchieveDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x1418a7640` | `UIAchieveDialog::vfunc_28` | yes |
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
| 45 | `0x1418a89d0` | `UIAchieveDialog::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x1418b0010` | `UIAchieveDialog::vfunc_48` | - |
| 49 | `0x1418a8690` | `UIAchieveDialog::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |
| 52 | `0x141923530` | `UIDialog::vfunc_52` | yes |
| 53 | `0x1418a8760` | `UIAchieveDialog::vfunc_53` | yes |
| 54 | `0x1418a88b0` | `UIAchieveDialog::vfunc_54` | yes |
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
| 65 | `0x1418a8310` | `UIAchieveDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x1418a8330` | `UIAchieveDialog::vfunc_67` | yes |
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
| 80 | `0x1418a8530` | `UIAchieveDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |

### Vftable `0x142f902f0` · subobject +0x18 · 1 slots

COL `0x1432bcc48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2107`

*Nested types:* `ClearRecord`, `FilterOptions`

## UIActionTooltip

**class** · size 0x98 (pin) · bases `UIHeadUpDisplay` (source) · vftable `0x142f90460` · source `src/ms2/client/ms2/uiactiontooltip.h:17` · status partial

RTTI `UIActionTooltip` · TD `0x143a68050` · 2 RTTI vftables, 53 slots · flags: rtti-vftables

> // UIActionTooltip ("ActionTooltip", UI type 0x4e5c, RTTI .?AVUIActionTooltip@@, 0x98 bytes): the tooltip next to the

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
| +0x70 | `ActionKeyObject*` | `m_pAction` | the action shown (NULL: hidden) |
| +0x78 | `Unk_AkoTarget` | `m_kTarget` | the action's target point |
| +0x88 | `CStringW` | `m_strTitle` |  |
| +0x90 | `CStringW` | `m_strText` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIActionTooltip` | `0x1418b23f0` | `virtual ~UIActionTooltip(`<br>`) = default` |
| 1 | own | `GetTypeName` | `0x1418b15e0` | `virtual CString`<br>`GetTypeName()` |
| 2 | own | `vfunc_2` | `0x1418b16a0` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1418b16c0` | `virtual void vfunc_3()` |
| 15 | own | `vfunc_15` | `0x1418b1630` | `virtual void vfunc_15()` |
| 41 | own | `vfunc_41` | `0x1418b1890` | `virtual void vfunc_41(`<br>`const Scaleform::GFx::`<br>`Value& root)` |
| 43 | own | `vfunc_43` | `0x1418b1690` | `virtual void vfunc_43()` |

### Vftable `0x142f90460` · subobject +0x0 · 52 slots

COL `0x1432bcc70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418b2480` | `UIActionTooltip::~UIActionTooltip` | yes |
| 1 | `0x1418b15e0` | `UIActionTooltip::GetTypeName` | yes |
| 2 | `0x1418b16a0` | `UIActionTooltip::vfunc_2` | yes |
| 3 | `0x1418b16c0` | `UIActionTooltip::vfunc_3` | yes |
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
| 15 | `0x1418b1630` | `UIActionTooltip::vfunc_15` | yes |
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
| 41 | `0x1418b1890` | `UIActionTooltip::vfunc_41` | yes |
| 42 | `0x14131ee90` | `UIObject::vfunc_42` | yes |
| 43 | `0x1418b1690` | `UIActionTooltip::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x1418b24c0` | `UIActionTooltip::vfunc_48` | - |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |

### Vftable `0x142f90608` · subobject +0x18 · 1 slots

COL `0x1432bcd10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422dc790` | `UISwfEntity::OnMessage` | - |

*Other unit-local views:* `src/ms2/client/ms2/actionkeyobject.cpp:253`, `src/ms2/client/ms2/uiservice.cpp:1990`

## UIAdditionalControlDialog

**class** · size 0x188 (pin) · bases `UIDialog` (source) · vftable `0x142f90c20` · source `src/ms2/client/ms2/uiadditionalcontroldialog.h:20` · status partial

RTTI `UIAdditionalControlDialog` · TD `0x143a98118` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // UIAdditionalControlDialog ("AdditionalEffectControlDialog", UI type 0x4e8f, RTTI .?AVUIAdditionalControlDialog@@,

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
| +0x178 | `MS2Ptr<ASScrollingList>` | `m_pList` | the context menu list |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1418b2670` | `virtual CString GetTypeName()` |
| 13 | own | `vfunc_13` | `0x1418b2720` | `virtual int vfunc_13()` |
| 20 | own | `OnLoadInit` | `0x1418b26c0` | `virtual void OnLoadInit()` |
| 26 | own | `vfunc_26` | `0x1418b26f0` | `virtual void vfunc_26()` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(const`<br>`char* szMethod, const Scaleform:`<br>`:GFx::Value* pArgs, unsigned`<br>`int nArgs)` |

### Vftable `0x142f90c20` · subobject +0x0 · 84 slots

COL `0x1432bcd38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418b5260` | `UIAdditionalControlDialog::`<br>`~UIAdditionalControlDialog` | - |
| 1 | `0x1418b2670` | `UIAdditionalControlDialog::GetTypeName` | yes |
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
| 13 | `0x1418b2720` | `UIAdditionalControlDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1422dc520` | `UISwfEntity::vfunc_15` | - |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x1418b26c0` | `UIAdditionalControlDialog::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141925130` | `UIDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x1418b26f0` | `UIAdditionalControlDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x1418b2860` | `UIAdditionalControlDialog::vfunc_28` | yes |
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
| 48 | `0x1418b5400` | `UIAdditionalControlDialog::vfunc_48` | - |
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

### Vftable `0x142f90ec8` · subobject +0x18 · 1 slots

COL `0x1432bcdd8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2052`

## UIAdPushLimitedDialog

**class** · size 0x1c8 (pin) · bases `UIDialog` (source) · vftable `0x142e3fdc0` · source `src/ms2/client/ms2/uiadpushlimiteddialog.h:27` · status partial

RTTI `UIAdPushLimitedDialog` · TD `0x143a79180` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uiadpushlimiteddialog.h - UIAdPushLimitedDialog (RTTI .?AVUIAdPushLimitedDialog@@, base UIDialog; 0x1c8 bytes): the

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
| +0x178 | `MS2Ptr<ShopBannerInfo>` | `m_spBanner` | the running banner of the<br>offer |
| +0x188 | `bool` | `m_bBannerEmpty` | the banner had no image<br>yet |
| +0x190 | `MS2Ptr<`<br>`Unk_CadGiftClip>` | `m_spRenderer` | "m_limitedRenderer"<br>(inside m_maxComp; the<br>gift row clip class of<br>uicashattenddialog.cpp) |
| +0x1a0 | `MS2Ptr<ASUIComponent>` | `m_spMaxComp` | "m_maxComp" |
| +0x1b0 | `MS2Ptr<`<br>`AdPushEntityLimitedBundle>` | `m_spOwner` | the bundle that owns this<br>window |
| +0x1c0 | `bool` | `m_bFloating` | positioned by the owner<br>(maximized) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIAdPushLimitedDialog` | `0x140e02060` | `virtual`<br>`~UIAdPushLimitedDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140e020f0` | `virtual CString`<br>`GetTypeName()` |
| 5 | own | `vfunc_5` | `0x140e02ce0` | `virtual int`<br>`vfunc_5()` |
| 22 | own | `OnLoadComplete` | `0x140e02140` | `virtual void`<br>`OnLoadComplete(`<br>`)` |
| 26 | own | `vfunc_26` | `0x140e02590` | `virtual void`<br>`vfunc_26()` |
| 28 | own | `vfunc_28` | `0x140e02890` | `virtual int`<br>`vfunc_28(const`<br>`char* szMethod,`<br>`const Scaleform:`<br>`:GFx::Value*`<br>`pArgs, unsigned`<br>`int nArgs)` |
| 43 | own | `vfunc_43` | `0x140e03010` | `virtual void`<br>`vfunc_43()` |
| 48 | own | `vfunc_48` | `0x140e04dc0` | `virtual int`<br>`vfunc_48()` |
| 49 | own | `vfunc_49` | `0x140e02e90` | `virtual void`<br>`vfunc_49(`<br>`Scaleform::GFx:`<br>`:Value* pRetVal,`<br>`ASData* pArgs)` |
| 52 | own | `vfunc_52` | `0x140e02720` | `virtual int`<br>`vfunc_52()` |
| 54 | own | `vfunc_54` | `0x140e02c50` | `virtual int`<br>`vfunc_54(void*`<br>`pCfg)` |
| 67 | own | `vfunc_67` | `0x140e02740` | `virtual void`<br>`vfunc_67()` |
| 69 | own | `vfunc_69` | `0x140e02fc0` | `virtual void`<br>`vfunc_69()` |
| 77 | own | `vfunc_77` | `0x140e02620` | `virtual void`<br>`vfunc_77()` |
| 0 | IMessageListener | `OnMessage` | `0x140e02a10` | `virtual int`<br>`OnMessage(`<br>`UISwfEntity*`<br>`pSender, UIMsg*`<br>`pMsg)` |

### Vftable `0x142e3fdc0` · subobject +0x0 · 84 slots

COL `0x143276238` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e04d80` | `UIAdPushLimitedDialog::`<br>`~UIAdPushLimitedDialog` | yes |
| 1 | `0x140e020f0` | `UIAdPushLimitedDialog::GetTypeName` | yes |
| 2 | `0x1422db6c0` | `UISwfEntity::vfunc_2` | - |
| 3 | `0x1422db6d0` | `UISwfEntity::vfunc_3` | - |
| 4 | `0x1419237c0` | `UIDialog::vfunc_4` | yes |
| 5 | `0x140e02ce0` | `UIAdPushLimitedDialog::vfunc_5` | yes |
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
| 22 | `0x140e02140` | `UIAdPushLimitedDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x140e02590` | `UIAdPushLimitedDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140e02890` | `UIAdPushLimitedDialog::vfunc_28` | yes |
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
| 43 | `0x140e03010` | `UIAdPushLimitedDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x140e04dc0` | `UIAdPushLimitedDialog::vfunc_48` | yes |
| 49 | `0x140e02e90` | `UIAdPushLimitedDialog::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |
| 52 | `0x140e02720` | `UIAdPushLimitedDialog::vfunc_52` | yes |
| 53 | `0x141923c90` | `UIDialog::vfunc_53` | yes |
| 54 | `0x140e02c50` | `UIAdPushLimitedDialog::vfunc_54` | yes |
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
| 67 | `0x140e02740` | `UIAdPushLimitedDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x140e02fc0` | `UIAdPushLimitedDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x141925030` | `UIDialog::vfunc_72` | yes |
| 73 | `0x141925040` | `UIDialog::vfunc_73` | yes |
| 74 | `0x141925100` | `UIDialog::vfunc_74` | yes |
| 75 | `0x141925120` | `UIDialog::vfunc_75` | yes |
| 76 | `0x141925670` | `UIDialog::vfunc_76` | yes |
| 77 | `0x140e02620` | `UIAdPushLimitedDialog::vfunc_77` | yes |
| 78 | `0x141925720` | `UIDialog::vfunc_78` | yes |
| 79 | `0x1419259c0` | `UIDialog::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |

### Vftable `0x142e40068` · subobject +0x18 · 1 slots

COL `0x1432762d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e02a10` | `UIAdPushLimitedDialog::OnMessage` | yes |

## UIAdventureLevelDialog

**class** · size 0x1a0 (pin) · bases `UIDialog`, `UIStatusEventListener` (source) · vftable `0x142deb238` · source `src/ms2/client/ms2/uiadventureleveldialog.h:24` · status partial

RTTI `UIAdventureLevelDialog` · TD `0x143a6ece0` · 3 RTTI vftables, 117 slots · flags: rtti-vftables

> // 3 and 5). RTTI .?AVUIAdventureLevelDialog@@, 0x1a0 bytes, vftables 0x142deb238 (UIDialog), 0x142deb4e0 (+0x18) and

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |
| 6 | `UIStatusEventListener` | 376 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x180 | `ATL::CAtlArray<CString>` | `m_binds` | names of the bound item slots |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIAdventureLevelDialog` | `0x140ba2b20` | `virtual`<br>`~UIAdventureLevelDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140ba2ba0` | `virtual CString`<br>`GetTypeName()` |
| 2 | own | `vfunc_oa0_30` | `0x140ba30a0` | `virtual void`<br>`vfunc_oa0_30(int a1)` |
| 3 | own | `vfunc_oa0_31` | `0x140ba3140` | `virtual void`<br>`vfunc_oa0_31(void*`<br>`a1)` |
| 22 | own | `OnLoadComplete` | `0x140ba2d00` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 49 | own | `vfunc_49` | `0x140ba2ee0` | `virtual void vfunc_49(`<br>`Scaleform::GFx::`<br>`Value* pRetVal,`<br>`ASData* pArgs)` |
| 65 | own | `vfunc_65` | `0x140ba2bf0` | `virtual int vfunc_65(`<br>`)` |
| 67 | own | `vfunc_67` | `0x140ba2c50` | `virtual void vfunc_67(`<br>`)` |

### Vftable `0x142deb238` · subobject +0x0 · 84 slots

COL `0x143263608` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ba4f60` | `UIAdventureLevelDialog::`<br>`~UIAdventureLevelDialog` | yes |
| 1 | `0x140ba2ba0` | `UIAdventureLevelDialog::GetTypeName` | yes |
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
| 22 | `0x140ba2d00` | `UIAdventureLevelDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140ba2d70` | `UIAdventureLevelDialog::vfunc_28` | yes |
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
| 48 | `0x140ba4fb0` | `UIAdventureLevelDialog::vfunc_48` | - |
| 49 | `0x140ba2ee0` | `UIAdventureLevelDialog::vfunc_49` | yes |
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
| 65 | `0x140ba2bf0` | `UIAdventureLevelDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x140ba2c50` | `UIAdventureLevelDialog::vfunc_67` | yes |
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

### Vftable `0x142deb4e0` · subobject +0x18 · 1 slots

COL `0x143263748` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

### Vftable `0x142deb4f0` · subobject +0x178 · 32 slots

COL `0x143263770` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ba4f54` | `UIAdventureLevelDialog::`<br>`~UIAdventureLevelDialog` | yes |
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
| 30 | `0x140ba30a0` | `UIAdventureLevelDialog::vfunc_oa0_30` | yes |
| 31 | `0x140ba3140` | `UIAdventureLevelDialog::vfunc_oa0_31` | yes |

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:8812`, `src/ms2/client/ms2/uiservice.cpp:2287`

## UIAdventureLevelOldDialog

**class** · size 0x1c0 (pin) · bases `UIDialog`, `UIStatusEventListener` (source) · vftable `0x142deb988` · source `src/ms2/client/ms2/uiadventurelevelolddialog.h:23` · status partial

RTTI `UIAdventureLevelOldDialog` · TD `0x143a6ed30` · 3 RTTI vftables, 117 slots · flags: rtti-vftables

> // RTTI .?AVUIAdventureLevelOldDialog@@, 0x1c0 bytes, vftables 0x142deb988 (UIDialog), +0x18 and UIStatusEventListener at +0x178.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |
| 6 | `UIStatusEventListener` | 376 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x180 | `ATL::CAtlArray<void*>` | `m_unk180` |  |
| +0x1a0 | `ATL::CAtlArray<CString>` | `m_binds` | names of the bound item<br>slots |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIAdventureLevelOldDialog` | `0x140ba5460` | `virtual`<br>`~UIAdventureLevelOldDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140ba54f0` | `virtual CString`<br>`GetTypeName()` |
| 2 | own | `vfunc_oa0_30` | `0x140ba5950` | `virtual void`<br>`vfunc_oa0_30(int a1)` |
| 3 | own | `vfunc_oa0_31` | `0x140ba59f0` | `virtual void`<br>`vfunc_oa0_31(void*`<br>`a1)` |
| 22 | own | `OnLoadComplete` | `0x140ba5650` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 49 | own | `vfunc_49` | `0x140ba5790` | `virtual void vfunc_49(`<br>`Scaleform::GFx::`<br>`Value* pRetVal,`<br>`ASData* pArgs)` |
| 65 | own | `vfunc_65` | `0x140ba5540` | `virtual int vfunc_65(`<br>`)` |
| 67 | own | `vfunc_67` | `0x140ba55a0` | `virtual void vfunc_67(`<br>`)` |

### Vftable `0x142deb988` · subobject +0x0 · 84 slots

COL `0x143263798` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ba6ad0` | `UIAdventureLevelOldDialog::`<br>`~UIAdventureLevelOldDialog` | yes |
| 1 | `0x140ba54f0` | `UIAdventureLevelOldDialog::GetTypeName` | yes |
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
| 22 | `0x140ba5650` | `UIAdventureLevelOldDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140ba56b0` | `UIAdventureLevelOldDialog::vfunc_28` | yes |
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
| 48 | `0x140ba6b10` | `UIAdventureLevelOldDialog::vfunc_48` | - |
| 49 | `0x140ba5790` | `UIAdventureLevelOldDialog::vfunc_49` | yes |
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
| 65 | `0x140ba5540` | `UIAdventureLevelOldDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x140ba55a0` | `UIAdventureLevelOldDialog::vfunc_67` | yes |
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

### Vftable `0x142debc30` · subobject +0x18 · 1 slots

COL `0x143263840` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

### Vftable `0x142debc40` · subobject +0x178 · 32 slots

COL `0x143263868` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ba6ab8` | `UIAdventureLevelOldDialog::`<br>`~UIAdventureLevelOldDialog` | yes |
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
| 30 | `0x140ba5950` | `UIAdventureLevelOldDialog::vfunc_oa0_30` | yes |
| 31 | `0x140ba59f0` | `UIAdventureLevelOldDialog::vfunc_oa0_31` | yes |

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:8813`

## UIAllianceQuestDialog

**class** · size 0x200 (pin) · bases `UIDialog`, `UIQuestEventListener` (source) · vftable `0x142df8330` · source `src/ms2/client/ms2/uialliancequestdialog.h:17` · status partial

RTTI `UIAllianceQuestDialog` · TD `0x143a708f8` · 3 RTTI vftables, 98 slots · flags: rtti-vftables

> // uialliancequestdialog.h - UIAllianceQuestDialog (RTTI .?AVUIAllianceQuestDialog@@, 0x200 bytes, UIDialog +

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |
| 6 | `UIQuestEventListener` | 376 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x180 | `ItemSlotBinder` | `m_180` | the reward item slots |
| +0x1c0 | `ATL::CAtlArray<unsigned>` | `m_1c0` | quests "accept all" will<br>accept |
| +0x1e0 | `ATL::CAtlArray<unsigned>` | `m_1e0` | quests "complete all" will<br>complete |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIAllianceQuestDialog` | `0x140bf61f0` | `virtual`<br>`~UIAllianceQuestDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140bf6290` | `virtual CString`<br>`GetTypeName()` |
| 2 | own | `vfunc_o178_2` | `0x140bf6a90` | `virtual void`<br>`vfunc_o178_2(void*`<br>`pQuest)` |
| 22 | own | `OnLoadComplete` | `0x140bf6360` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | `0x140bf6520` | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 67 | own | `vfunc_67` | `0x140bf62e0` | `virtual void vfunc_67(`<br>`)` |

### Vftable `0x142df8330` · subobject +0x0 · 84 slots

COL `0x143265c70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140bfc3b0` | `UIAllianceQuestDialog::`<br>`~UIAllianceQuestDialog` | yes |
| 1 | `0x140bf6290` | `UIAllianceQuestDialog::GetTypeName` | yes |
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
| 22 | `0x140bf6360` | `UIAllianceQuestDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140bf6520` | `UIAllianceQuestDialog::vfunc_28` | yes |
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
| 48 | `0x140bfc630` | `UIAllianceQuestDialog::vfunc_48` | - |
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
| 67 | `0x140bf62e0` | `UIAllianceQuestDialog::vfunc_67` | yes |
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

### Vftable `0x142df85d8` · subobject +0x18 · 1 slots

COL `0x143265d90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

### Vftable `0x142df85e8` · subobject +0x178 · 13 slots

COL `0x143265db8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140bfc360` | `UIAllianceQuestDialog::`<br>`~UIAllianceQuestDialog` | yes |
| 1 | `0x140bfc720` | `UIQuestEventListener::vfunc_o178_1` | yes |
| 2 | `0x140bf6a90` | `UIAllianceQuestDialog::vfunc_o178_2` | yes |
| 3 | `0x140bfc750` | `UIQuestEventListener::vfunc_o178_3` | yes |
| 4 | `0x140bfc770` | `UIQuestEventListener::vfunc_o178_4` | yes |
| 5 | `0x140bfc730` | `UIQuestEventListener::vfunc_o178_5` | yes |
| 6 | `0x140bfc760` | `UIQuestEventListener::vfunc_o178_6` | yes |
| 7 | `0x140bfc740` | `UIQuestEventListener::vfunc_o178_7` | yes |
| 8 | `0x140bfc6e0` | `UIQuestEventListener::vfunc_o178_8` | yes |
| 9 | `0x140bfc700` | `UIQuestEventListener::vfunc_o178_9` | yes |
| 10 | `0x140bfc6f0` | `UIQuestEventListener::vfunc_o178_10` | yes |
| 11 | `0x140bfc710` | `UIQuestEventListener::vfunc_o178_11` | yes |
| 12 | `0x140bfc780` | `UIQuestEventListener::vfunc_o178_12` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2272`

## UIApartmentDialog

**class** · size 0x2a8 (pin) · bases `UIDialog`, `UIUGCEventListener` (source) · vftable `0x142f91330` · source `src/ms2/client/ms2/uiapartmentdialog.h:16` · status partial

RTTI `UIApartmentDialog` · TD `0x143a94b98` · 3 RTTI vftables, 93 slots · flags: rtti-vftables

> // uiapartmentdialog.h - UIApartmentDialog (RTTI .?AVUIApartmentDialog@@, 0x2a8 bytes, UIDialog + UIUGCEventListener at +0x178,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |
| 6 | `UIUGCEventListener` | 376 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x180 | `int` | `m_nStyle` | 0 normal, 1 merat<br>apartment |
| +0x184 | `int` | `m_nBrokerSaid` |  |
| +0x188 | `int` | `m_nA` |  |
| +0x18c | `int` | `m_nMapId` |  |
| +0x190 | `int` | `m_nGroup` |  |
| +0x194 | `int` | `m_nRoom` |  |
| +0x198 | `Unk_UGCGroup` | `m_group` |  |
| +0x258 | `MS2Ptr<Unk_140acd6e0>` | `m_broker` | "m_broker" |
| +0x268 | `MS2Ptr<Unk_140acd6e0>` | `m_door0` |  |
| +0x278 | `MS2Ptr<Unk_140acd6e0>` | `m_door1` |  |
| +0x288 | `MS2Ptr<Unk_140acd6e0>` | `m_door2` |  |
| +0x298 | `MS2Ptr<Unk_140acd6e0>` | `m_contract` | "m_contractButton" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIApartmentDialog` | `0x1418b5930` | `virtual`<br>`~UIApartmentDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x1418b5a10` | `virtual CString`<br>`GetTypeName()` |
| 5 | own | `vfunc_ugc_5` | `0x1418b6510` | `virtual void`<br>`vfunc_ugc_5()` |
| 6 | own | `vfunc_ugc_6` | `0x1418b6550` | `virtual void`<br>`vfunc_ugc_6()` |
| 13 | own | `vfunc_13` | `0x1418b63d0` | `virtual int`<br>`vfunc_13()` |
| 22 | own | `OnLoadComplete` | `0x1418b5a60` | `virtual void`<br>`OnLoadComplete(`<br>`)` |
| 26 | own | `vfunc_26` | `0x1418b62f0` | `virtual void`<br>`vfunc_26()` |
| 0 | IMessageListener | `OnMessage` | `0x1418b6480` | `virtual int`<br>`OnMessage(`<br>`UISwfEntity*`<br>`pSender, UIMsg*`<br>`pMsg)` |

### Vftable `0x142f91330` · subobject +0x0 · 84 slots

COL `0x1432bce80` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418b7770` | `UIApartmentDialog::~UIApartmentDialog` | yes |
| 1 | `0x1418b5a10` | `UIApartmentDialog::GetTypeName` | yes |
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
| 13 | `0x1418b63d0` | `UIApartmentDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1422dc520` | `UISwfEntity::vfunc_15` | - |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x1418b5a60` | `UIApartmentDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x1418b62f0` | `UIApartmentDialog::vfunc_26` | yes |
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
| 43 | `0x1419257b0` | `UIDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x1418b77b0` | `UIApartmentDialog::vfunc_48` | - |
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

### Vftable `0x142f915d8` · subobject +0x18 · 1 slots

COL `0x1432bcf28` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418b6480` | `UIApartmentDialog::OnMessage` | yes |

### Vftable `0x142f915e8` · subobject +0x178 · 8 slots

COL `0x1432bcf50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418b7718` | `UIApartmentDialog::~UIApartmentDialog` | yes |
| 1 | `0x140bc0ab0` | `UIUGCEventListener::vfunc_ugc_1` | - |
| 2 | `0x140bc0a80` | `UIUGCEventListener::vfunc_ugc_2` | - |
| 3 | `0x1413391e0` | `UIUGCEventListener::vfunc_ugc_3` | - |
| 4 | `0x140bc0ae0` | `UIUGCEventListener::vfunc_ugc_4` | - |
| 5 | `0x1418b6510` | `UIApartmentDialog::vfunc_ugc_5` | yes |
| 6 | `0x1418b6550` | `UIApartmentDialog::vfunc_ugc_6` | yes |
| 7 | `0x140bc0b00` | `UIUGCEventListener::vfunc_ugc_7` | - |

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:4544`

## UIArcadeLifeBar

**class** · size 0x190 (pin) · bases `UIDialog` (source) · vftable `0x142e6c520` · source `src/ms2/client/ms2/uiarcadelifebar.h:20` · status partial

RTTI `UIArcadeLifeBar` · TD `0x143a7ccd8` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uiarcadelifebar.h - UIArcadeLifeBar (RTTI .?AVUIArcadeLifeBar@@, 0x190 bytes: UIDialog + the life state), the arcade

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
| +0x178 | `int` | `m_nInit` | value for the swf's "init" (sent when the<br>movie finishes loading) |
| +0x17c | `int` | `m_nLife` |  |
| +0x180 | `int` | `m_nMaxLife` |  |
| +0x184 | `NiPoint2` | `m_pos` | position of the movie root |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIArcadeLifeBar` | `0x140ef4ff0` | `virtual ~UIArcadeLifeBar(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140ef5030` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140ef5160` | `virtual void`<br>`OnLoadComplete()` |
| 43 | own | `vfunc_43` | `0x140ef5080` | `virtual void vfunc_43()` |
| 48 | own | `vfunc_48` | `0x140ef5510` | `virtual int vfunc_48()` |

### Vftable `0x142e6c520` · subobject +0x0 · 84 slots

COL `0x14327dd70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ef54d0` | `UIArcadeLifeBar::~UIArcadeLifeBar` | yes |
| 1 | `0x140ef5030` | `UIArcadeLifeBar::GetTypeName` | yes |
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
| 22 | `0x140ef5160` | `UIArcadeLifeBar::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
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
| 43 | `0x140ef5080` | `UIArcadeLifeBar::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x140ef5510` | `UIArcadeLifeBar::vfunc_48` | yes |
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

### Vftable `0x142e6c7c8` · subobject +0x18 · 1 slots

COL `0x14327de10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:1077`, `src/ms2/client/ms2/uiservice.cpp:2199`

## UIArcadeMainDialog

**class** · size 0x2e8 (pin) · bases `UIDialog` (source) · vftable `0x142e6d1e0` · source `src/ms2/client/ms2/uiarcademaindialog.h:33` · status partial

RTTI `UIArcadeMainDialog` · TD `0x143a7ce50` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uiarcademaindialog.h - UIArcadeMainDialog (RTTI .?AVUIArcadeMainDialog@@, 0x2e8 bytes: UIDialog + the game buttons and the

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
| +0x178 | `MS2Ptr<Unk_140acd6e0>` | `m_buttons[9]` | "m_game1".."m_game9" |
| +0x208 | `MS2Ptr<ASMovieClip>` | `m_rankView` | "m_rankingInfo" |
| +0x218 | `MS2Ptr<ASMovieClip>` | `m_emptyView` | "m_rankingEmpty" |
| +0x228 | `MS2Ptr<Unk_140acd6e0>` | `m_enter` | "m_enter" |
| +0x238 | `std::vector<`<br>`MS2SvrPtr<`<br>`CArcadeMainData> >` | `m_games` | the games shown on the<br>buttons |
| +0x250 | `CStringW` | `m_bannerPath` | "./Data/Resource/Image/Map/Arcade/" |
| +0x258 | `int` | `m_nSelected` | the selected button (-1<br>none) |
| +0x260 | `std::map<int,`<br>`RankPage>` | `m_ranks` | by arcade id |
| +0x270 | `std::map<int, int>` | `m_scores` | own best score by arcade<br>id |
| +0x280 | `int` | `m_nRegion` | the region the scores<br>belong to |
| +0x284 | `unsigned` | `m_nRequestTick` | last request time |
| +0x288 | `CString` | `m_strUrl` | "api:/rank/arcade" |
| +0x290 | `CWinThread*` | `m_pWorker` | the ranking thread |
| +0x298 | `CStringW` | `m_strResponse` | the web answer |
| +0x2a0 | `RankingResults` | `m_results` | the in-game answer |
| +0x2b8 | `CLockCriticalSection` | `m_resultLock` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIArcadeMainDialog` | `0x140ef58d0` | `virtual`<br>`~UIArcadeMainDialog()` |
| 1 | own | `GetTypeName` | `0x140ef5af0` | `virtual CString`<br>`GetTypeName()` |
| 20 | own | `OnLoadInit` | `0x140ef5b40` | `virtual void`<br>`OnLoadInit()` |
| 22 | own | `OnLoadComplete` | `0x140ef5b60` | `virtual void`<br>`OnLoadComplete()` |
| 26 | own | `vfunc_26` | `0x140ef6750` | `virtual void vfunc_26(`<br>`)` |
| 48 | own | `vfunc_48` | `0x140efd620` | `virtual int vfunc_48(`<br>`)` |
| 72 | own | `vfunc_72` | `0x140ef65f0` | `virtual void vfunc_72(`<br>`)` |

### Vftable `0x142e6d1e0` · subobject +0x0 · 84 slots

COL `0x14327de38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140efd300` | `UIArcadeMainDialog::~UIArcadeMainDialog` | yes |
| 1 | `0x140ef5af0` | `UIArcadeMainDialog::GetTypeName` | yes |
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
| 20 | `0x140ef5b40` | `UIArcadeMainDialog::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x140ef5b60` | `UIArcadeMainDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x140ef6750` | `UIArcadeMainDialog::vfunc_26` | yes |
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
| 43 | `0x1419257b0` | `UIDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x140efd620` | `UIArcadeMainDialog::vfunc_48` | yes |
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
| 72 | `0x140ef65f0` | `UIArcadeMainDialog::vfunc_72` | yes |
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

### Vftable `0x142e6d488` · subobject +0x18 · 1 slots

COL `0x14327ded8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:1076`, `src/ms2/client/ms2/uiservice.cpp:2200`

*Nested types:* `RankPage`

## UIArcadeTextEffectDialog

**class** · size 0x180 (pin) · bases `UIDialog` (source) · vftable `0x142dec3e8` · source `src/ms2/client/ms2/uiarcadetexteffectdialog.h:19` · status full

RTTI `UIArcadeTextEffectDialog` · TD `0x143a6edb8` · 2 RTTI vftables, 85 slots · 84 recovered slots · flags: rtti-vftables

> // uiarcadetexteffectdialog.h - UIArcadeTextEffectDialog (RTTI .?AVUIArcadeTextEffectDialog@@, 0x180 bytes:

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
| +0x178 | `CStringW` | `m_strText` | the text the swf shows (empty hides it) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIArcadeTextEffectDialog` | `0x140ba7e20` | `virtual`<br>`~UIArcadeTextEffectDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140ba7e80` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140ba7fa0` | `virtual void`<br>`OnLoadComplete()` |
| 43 | own | `vfunc_43` | `0x140ba7ed0` | `virtual void vfunc_43(`<br>`)` |
| 48 | own | `vfunc_48` | `0x140ba8270` | `virtual int vfunc_48(`<br>`)` |

### Vftable `0x142dec3e8` · subobject +0x0 · 84 slots

COL `0x1432639b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ba8230` | `UIArcadeTextEffectDialog::`<br>`~UIArcadeTextEffectDialog` | yes |
| 1 | `0x140ba7e80` | `UIArcadeTextEffectDialog::GetTypeName` | yes |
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
| 22 | `0x140ba7fa0` | `UIArcadeTextEffectDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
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
| 43 | `0x140ba7ed0` | `UIArcadeTextEffectDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x140ba8270` | `UIArcadeTextEffectDialog::vfunc_48` | yes |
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

### Vftable `0x142dec690` · subobject +0x18 · 1 slots

COL `0x143263a50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:1082`, `src/ms2/client/ms2/uiservice.cpp:2201`

## UIAttendGiftDialog

**class** · size 0x230 (pin) · bases `UIDialog` (source) · vftable `0x142ea0198` · source `src/ms2/client/ms2/uiattendgiftdialog.h:38` · status partial

TD `0x143a70ad0` · 2 RTTI vftables, 85 slots · flags: offsets-incomplete, rtti-vftables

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
| - | `Unk_14102fe10<Unk_140bfc2e0>` | `m_giftList` |  |
| - | `MS2Ptr<Unk_140acd6e0>` | `m_detail` |  |
| - | `MS2Ptr<Unk_140acd6e0>` | `m_pay` |  |
| - | `MS2Ptr<Unk_140acd6e0>` | `m_usePoint` |  |
| +0x1b8 | `std::map<unsigned long,Unk_14102fe10<`<br>`Unk_140ce3510>>` | `m_events` |  |
| +0x1c8 | `ATL::CAtlArray<Unk_14102fe10<`<br>`Unk_140ce3510>>` | `m_activeEvents` |  |
| - | `ATL::CAtlArray<MS2Ptr<Unk_140acd6e0>`<br>`>` | `m_buttons` |  |
| +0x208 | `Unk_14102fe10<Unk_140ce3510>` | `m_selected` |  |
| - | `Unk_14102fe10<Unk_140ce3510>` | `m_requested` |  |
| +0x228 | `int` | `m_eventId` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIAttendGiftDialog` | - | `virtual ~UIAttendGiftDialog(`<br>`)` |
| 1 | own | `GetTypeName` | - | `virtual CString GetTypeName(`<br>`)` |
| 2 | own | `OnLoadComplete` | - | `virtual void OnLoadComplete(`<br>`)` |
| 26 | own | `vfunc_26` | - | `virtual void vfunc_26()` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(const`<br>`char*,const Scaleform::`<br>`GFx::Value*,unsigned int)` |

### Vftable `0x142ea0198` · subobject +0x0 · 84 slots

COL `0x143285618` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141030140` | `UIAttendGiftDialog::~UIAttendGiftDialog` | yes |
| 1 | `0x14102bab0` | `UIAttendGiftDialog::GetTypeName` | yes |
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
| 22 | `0x14102bb00` | `UIAttendGiftDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x14102c610` | `UIAttendGiftDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x14102c6d0` | `UIAttendGiftDialog::vfunc_28` | yes |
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
| 48 | `0x141030400` | `UIAttendGiftDialog::vfunc_48` | - |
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

### Vftable `0x142ea0440` · subobject +0x18 · 1 slots

COL `0x1432856b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2149`

## UIAutoReviveCountDownDialog

**class** · size 0x180 (pin) · bases `UIDialog` (source) · vftable `0x142ed0348` · source `src/ms2/client/ms2/uiautorevivecountdowndialog.h:17` · status full

RTTI `UIAutoReviveCountDownDialog` · TD `0x143a854e0` · 2 RTTI vftables, 85 slots · 84 recovered slots · flags: rtti-vftables

> // uiautorevivecountdowndialog.h - UIAutoReviveCountDownDialog (RTTI .?AVUIAutoReviveCountDownDialog@@, 0x180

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
| +0x178 | `unsigned int` | `m_nEndTime` | GetTickCountMs2() deadline; once<br>passed the dialog closes |
| +0x17c | `unsigned int` | `m_nRemainSec` | the remaining seconds last sent to the<br>swf (0xffffffff: none) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIAutoReviveCountDownDialog` | `0x141284b30` | `virtual`<br>`~UIAutoReviveCountDownDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x141284d00` | `virtual CString`<br>`GetTypeName()` |
| 43 | own | `vfunc_43` | `0x141284c50` | `virtual void vfunc_43(`<br>`)` |
| 48 | own | `vfunc_48` | `0x141284df0` | `virtual int vfunc_48(`<br>`)` |
| 67 | own | `vfunc_67` | `0x141284d50` | `virtual void vfunc_67(`<br>`)` |
| 72 | own | `vfunc_72` | `0x141284b70` | `virtual void vfunc_72(`<br>`)` |

### Vftable `0x142ed0348` · subobject +0x0 · 84 slots

COL `0x14328e9c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141284db0` | `UIAutoReviveCountDownDialog::`<br>`~UIAutoReviveCountDownDialog` | yes |
| 1 | `0x141284d00` | `UIAutoReviveCountDownDialog::GetTypeName` | yes |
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
| 22 | `0x141925130` | `UIDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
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
| 43 | `0x141284c50` | `UIAutoReviveCountDownDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x141284df0` | `UIAutoReviveCountDownDialog::vfunc_48` | yes |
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
| 67 | `0x141284d50` | `UIAutoReviveCountDownDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x141284b70` | `UIAutoReviveCountDownDialog::vfunc_72` | yes |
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

### Vftable `0x142ed05f0` · subobject +0x18 · 1 slots

COL `0x14328ea60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:911`, `src/ms2/client/ms2/uiservice.cpp:2147`

## UIAvatarBase

**class** · size 0xc0 (pin) · bases `CPtred`, `IAvatarObjectEventListener` (source) · vftable `0x142f92298` · source `src/ms2/client/ms2/uiavatarbase.h:66` · status partial

RTTI `UIAvatarBase` · TD `0x143a75b68` · 2 RTTI vftables, 35 slots · flags: offsets-incomplete, rtti-vftables

> // uiavatarbase.h - UIAvatarBase and its subclasses (RTTI .?AVUIAvatarBase@@ and friends): the UI-side owners of the

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `IAvatarObjectEventListener` | 24 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `int` | `m_nKind` | 1 PC, 2 cube, 3 ridee, 4<br>pet |
| +0x24 | `int` | `m_bLoaded` | the object's model<br>finished loading |
| +0x28 | `unsigned int` | `m_nObjectId` | object id in the world<br>(0 = none) |
| - | `int` | `m_pad_2c` |  |
| +0x30 | `efd::SmartPointer<`<br>`UIRenderView>` | `m_spView` |  |
| +0x38 | `Vector3` | `m_kAngle` | current angle (degrees) |
| +0x44 | `Vector3` | `m_kAngleBase` | angle before the drag |
| +0x50 | `Vector3` | `m_kPos` | current position |
| +0x5c | `Vector3` | `m_kPosBase` | position before the drag |
| +0x68 | `Vector3` | `m_kPivotBase` |  |
| +0x74 | `Vector3` | `m_kPivot` | framing pivot (centre<br>offset) |
| +0x80 | `Vector3` | `m_kScratch` | (NiPoint3 default<br>constructed) |
| +0x8c | `int` | `m_nMode` | drag mode (0 none, 1<br>rotate, 2 move, 3<br>camera) |
| +0x90 | `float` | `m_fMoveStep` | 0.7 |
| +0x94 | `float` | `m_fRotStep` | 0.2 |
| +0x98 | `float` | `m_fZoomStep` | 30.0 |
| +0x9c | `int` | `m_nState` | set by vfunc_29 (view<br>attached) |
| +0xa0 | `int` | `m_nLocked` | SetLocked |
| +0xa4 | `bool` | `m_bWheelCamera` |  |
| +0xa8 | `IUIAvatarEventListener*` | `m_pListener` |  |
| +0xb0 | `MS2Ptr<`<br>`ItemPreviewCommon::`<br>`CLimitCharRotate>` | `m_spRotLimit` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | `0x1418b9880` | `virtual int vfunc_0(`<br>`GameObject* pObj)` |
| 1 | own | `vfunc_1` | `0x1418b7cd0` | `virtual void vfunc_1(`<br>`IUIAvatarEventListener*`<br>`pListener)` |
| 2 | own | `vfunc_2` | `0x1418b7d00` | `virtual void vfunc_2()` |
| 2 | own | `vfunc_2` | `0x1418b9970` | `virtual int vfunc_2(`<br>`GameObject* pObj)` |
| 3 | own | `vfunc_3` | `0x1418b7d10` | `virtual void vfunc_3()` |
| 3 | own | `vfunc_3` | `0x1418b9a00` | `virtual int vfunc_3(`<br>`GameObject* pObj)` |
| 4 | own | `vfunc_4` | `0x1418b7d20` | `virtual void vfunc_4(__int64`<br>`nItemUid)` |
| 4 | own | `vfunc_4` | `0x1418b9a60` | `virtual int vfunc_4(`<br>`GameObject* pObj)` |
| 5 | own | `vfunc_5` | `0x1418b7d40` | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | `0x1418b7db0` | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | `0x1418b7e20` | `virtual void vfunc_7(float`<br>`f)` |
| 8 | own | `vfunc_8` | `0x1418b7e90` | `virtual void vfunc_8(float`<br>`f)` |
| 9 | own | `vfunc_9` | `0x1418b9140` | `virtual void vfunc_9(float`<br>`x, float y, float z, int`<br>`bUpdate)` |
| 10 | own | `vfunc_10` | `0x1418b7f00` | `virtual void vfunc_10(int`<br>`dx, int dy, int dz, int`<br>`bUpdate)` |
| 11 | own | `vfunc_11` | `0x1418b8300` | `virtual void vfunc_11(int`<br>`dx, int dy, int dz, int`<br>`bUpdate)` |
| 12 | own | `vfunc_12` | `0x1418b84c0` | `virtual void vfunc_12(const`<br>`Vector3& kDelta, Vector3&`<br>`kRot)` |
| 13 | own | `vfunc_13` | `0x1418b8750` | `virtual void vfunc_13(float`<br>`rx, float ry, float rz, const`<br>`Vector3* pPivot, const`<br>`Vector3* pPos, int bUpdate)` |
| 14 | own | `vfunc_14` | `0x1418b8560` | `virtual void vfunc_14(int`<br>`dx, int dy, int dz, int`<br>`bUpdate)` |
| 15 | own | `vfunc_15` | `0x1418b89f0` | `virtual void vfunc_15(float`<br>`rx, float ry, float rz, int`<br>`bUpdate)` |
| 16 | own | `vfunc_16` | `0x1418b8b00` | `virtual void vfunc_16(int n,`<br>`int bUpdate)` |
| 17 | own | `vfunc_17` | `0x1418b8c20` | `virtual void vfunc_17(float`<br>`f, int bUpdate)` |
| 18 | own | `vfunc_18` | `0x1418b8d00` | `virtual void vfunc_18(int n,`<br>`int bUpdate)` |
| 19 | own | `vfunc_19` | `0x1418b8e20` | `virtual void vfunc_19(float`<br>`f, int bUpdate)` |
| 20 | own | `vfunc_20` | `0x1418b8f00` | `virtual void vfunc_20(float`<br>`x, float y, float z, int`<br>`bUpdate)` |
| 21 | own | `vfunc_21` | `0x1418b9200` | `virtual void vfunc_21(`<br>`UIRenderView* pView)` |
| 22 | own | `vfunc_22` | `0x1418b9290` | `virtual void vfunc_22()` |
| 23 | own | `vfunc_23` | `0x1418b92a0` | `virtual GameObject* vfunc_23(`<br>`)` |
| 24 | own | `vfunc_24` | `0x1418b92d0` | `virtual GameObject* vfunc_24(`<br>`)` |
| 25 | own | `vfunc_25` | `0x1418b9310` | `virtual int vfunc_25()` |
| 26 | own | `vfunc_26` | `0x1418b9330` | `virtual egf::EntityID`<br>`vfunc_26()` |
| 27 | own | `vfunc_27` | `0x1418b9390` | `virtual int vfunc_27(const`<br>`char* szEvent, const`<br>`Scaleform::GFx::Value*`<br>`pArgs, unsigned int nArgs)` |
| 28 | own | `vfunc_28` | `0x1418b9730` | `virtual void vfunc_28(void*`<br>`p1, TPtr<Unk_UISwfEntity_25>`<br>`spTarget, void* pArg, void*`<br>`pUnused)` |
| 29 | own | `vfunc_29` | `0x1418b9b20` | `virtual void vfunc_29(int n)` |
| 30 | own | `~UIAvatarBase` | `0x1418b7c00` | `virtual ~UIAvatarBase()` |

### Vftable `0x142f92298` · subobject +0x0 · 30 slots

COL `0x1432bcff8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418c1900` | `UIAvatarBase::~UIAvatarBase` | yes |
| 1 | `0x1418b7cd0` | `UIAvatarBase::vfunc_1` | yes |
| 2 | `0x1418b7d00` | `UIAvatarBase::vfunc_2` | yes |
| 3 | `0x1418b7d10` | `UIAvatarBase::vfunc_3` | yes |
| 4 | `0x1418b7d20` | `UIAvatarBase::vfunc_4` | yes |
| 5 | `0x1418b7d40` | `UIAvatarBase::vfunc_5` | yes |
| 6 | `0x1418b7db0` | `UIAvatarBase::vfunc_6` | yes |
| 7 | `0x1418b7e20` | `UIAvatarBase::vfunc_7` | yes |
| 8 | `0x1418b7e90` | `UIAvatarBase::vfunc_8` | yes |
| 9 | `0x1418b9140` | `UIAvatarBase::vfunc_9` | yes |
| 10 | `0x1418b7f00` | `UIAvatarBase::vfunc_10` | yes |
| 11 | `0x1418b8300` | `UIAvatarBase::vfunc_11` | yes |
| 12 | `0x1418b84c0` | `UIAvatarBase::vfunc_12` | yes |
| 13 | `0x1418b8750` | `UIAvatarBase::vfunc_13` | yes |
| 14 | `0x1418b8560` | `UIAvatarBase::vfunc_14` | yes |
| 15 | `0x1418b89f0` | `UIAvatarBase::vfunc_15` | yes |
| 16 | `0x1418b8b00` | `UIAvatarBase::vfunc_16` | yes |
| 17 | `0x1418b8c20` | `UIAvatarBase::vfunc_17` | yes |
| 18 | `0x1418b8d00` | `UIAvatarBase::vfunc_18` | yes |
| 19 | `0x1418b8e20` | `UIAvatarBase::vfunc_19` | yes |
| 20 | `0x1418b8f00` | `UIAvatarBase::vfunc_20` | yes |
| 21 | `0x1418b9200` | `UIAvatarBase::vfunc_21` | yes |
| 22 | `0x1418b9290` | `UIAvatarBase::vfunc_22` | yes |
| 23 | `0x1418b92a0` | `UIAvatarBase::vfunc_23` | yes |
| 24 | `0x1418b92d0` | `UIAvatarBase::vfunc_24` | yes |
| 25 | `0x1418b9310` | `UIAvatarBase::vfunc_25` | yes |
| 26 | `0x1418b9330` | `UIAvatarBase::vfunc_26` | yes |
| 27 | `0x1418b9390` | `UIAvatarBase::vfunc_27` | yes |
| 28 | `0x1418b9730` | `UIAvatarBase::vfunc_28` | yes |
| 29 | `0x1418b9b20` | `UIAvatarBase::vfunc_29` | yes |

### Vftable `0x142f92390` · subobject +0x18 · 5 slots

COL `0x1432bd0a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418b9880` | `UIAvatarBase::vfunc_0` | yes |
| 1 | `0x1409f7ef0` | `IAvatarObjectEventListener::vfunc_1` | - |
| 2 | `0x1418b9970` | `UIAvatarBase::vfunc_2` | yes |
| 3 | `0x1418b9a00` | `UIAvatarBase::vfunc_3` | yes |
| 4 | `0x1418b9a60` | `UIAvatarBase::vfunc_4` | yes |

## UIAvatarBaseIdSlotView

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiugcitemeditdialog.cpp:1444` · status partial

flags: unit-local-view, size-unknown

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
| 26 | own | `vfunc_26` | `0x1418b9330` | `virtual egf::EntityID* vfunc_26(`<br>`egf::EntityID* pId)` |

## UIAvatarCube

**class** · size 0xc8 (pin) · bases `UIAvatarBase` (source) · vftable `0x142f924e8` · source `src/ms2/client/ms2/uiavatarbase.h:241` · status partial

TD `0x143a75b90` · 2 RTTI vftables, 35 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIAvatarBase` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `IAvatarObjectEventListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xc0 | `CItemData*` | `m_pItemData` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIAvatarCube` | `0x1418bd950` | `virtual ~UIAvatarCube()` |
| 1 | own | `vfunc_1` | `0x1418bd9a0` | `virtual void vfunc_1(`<br>`IUIAvatarEventListener*`<br>`pListener)` |
| 3 | own | `vfunc_3` | `0x1418bdce0` | `virtual void vfunc_3()` |
| 21 | own | `vfunc_21` | `0x1418bda50` | `virtual void vfunc_21(`<br>`UIRenderView* pView)` |
| 22 | own | `vfunc_22` | `0x1418bdbb0` | `virtual void vfunc_22()` |
| 28 | own | `vfunc_28` | `0x1418bdd30` | `virtual void vfunc_28(void*`<br>`p1, TPtr<Unk_UISwfEntity_25>`<br>`spTarget, void* pArg, void*`<br>`pUnused)` |

### Vftable `0x142f924e8` · subobject +0x0 · 30 slots

COL `0x1432bd208` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418c1940` | `UIAvatarCube::~UIAvatarCube` | yes |
| 1 | `0x1418bd9a0` | `UIAvatarCube::vfunc_1` | yes |
| 2 | `0x1418b7d00` | `UIAvatarBase::vfunc_2` | yes |
| 3 | `0x1418bdce0` | `UIAvatarCube::vfunc_3` | yes |
| 4 | `0x1418b7d20` | `UIAvatarBase::vfunc_4` | yes |
| 5 | `0x1418b7d40` | `UIAvatarBase::vfunc_5` | yes |
| 6 | `0x1418b7db0` | `UIAvatarBase::vfunc_6` | yes |
| 7 | `0x1418b7e20` | `UIAvatarBase::vfunc_7` | yes |
| 8 | `0x1418b7e90` | `UIAvatarBase::vfunc_8` | yes |
| 9 | `0x1418b9140` | `UIAvatarBase::vfunc_9` | yes |
| 10 | `0x1418b7f00` | `UIAvatarBase::vfunc_10` | yes |
| 11 | `0x1418b8300` | `UIAvatarBase::vfunc_11` | yes |
| 12 | `0x1418b84c0` | `UIAvatarBase::vfunc_12` | yes |
| 13 | `0x1418b8750` | `UIAvatarBase::vfunc_13` | yes |
| 14 | `0x1418b8560` | `UIAvatarBase::vfunc_14` | yes |
| 15 | `0x1418b89f0` | `UIAvatarBase::vfunc_15` | yes |
| 16 | `0x1418b8b00` | `UIAvatarBase::vfunc_16` | yes |
| 17 | `0x1418b8c20` | `UIAvatarBase::vfunc_17` | yes |
| 18 | `0x1418b8d00` | `UIAvatarBase::vfunc_18` | yes |
| 19 | `0x1418b8e20` | `UIAvatarBase::vfunc_19` | yes |
| 20 | `0x1418b8f00` | `UIAvatarBase::vfunc_20` | yes |
| 21 | `0x1418bda50` | `UIAvatarCube::vfunc_21` | yes |
| 22 | `0x1418bdbb0` | `UIAvatarCube::vfunc_22` | yes |
| 23 | `0x1418b92a0` | `UIAvatarBase::vfunc_23` | yes |
| 24 | `0x1418b92d0` | `UIAvatarBase::vfunc_24` | yes |
| 25 | `0x1418b9310` | `UIAvatarBase::vfunc_25` | yes |
| 26 | `0x1418b9330` | `UIAvatarBase::vfunc_26` | yes |
| 27 | `0x1418b9390` | `UIAvatarBase::vfunc_27` | yes |
| 28 | `0x1418bdd30` | `UIAvatarCube::vfunc_28` | yes |
| 29 | `0x1418b9b20` | `UIAvatarBase::vfunc_29` | yes |

### Vftable `0x142f925e0` · subobject +0x18 · 5 slots

COL `0x1432bd298` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418b9880` | `UIAvatarBase::vfunc_0` | yes |
| 1 | `0x1409f7ef0` | `IAvatarObjectEventListener::vfunc_1` | - |
| 2 | `0x1418b9970` | `UIAvatarBase::vfunc_2` | yes |
| 3 | `0x1418b9a00` | `UIAvatarBase::vfunc_3` | yes |
| 4 | `0x1418b9a60` | `UIAvatarBase::vfunc_4` | yes |

## UIAvatarPC

**class** · size 0xf0 (pin) · bases `UIAvatarBase` (source) · vftable `0x142f923c0` · source `src/ms2/client/ms2/uiavatarbase.h:165` · status partial

TD `0x143a75bb8` · 2 RTTI vftables, 35 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIAvatarBase` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `IAvatarObjectEventListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xc0 | `MS2Ptr<Customize>` | `m_spCustomize` |  |
| +0xd0 | `bool` | `m_bFlag` |  |
| +0xd4 | `int` | `m_nPose` |  |
| +0xd8 | `int` | `m_nAction` | (1) |
| +0xdc | `int` | `m_nActionParam` | (10) |
| +0xe0 | `std::map<Unk_AvPackageKey, MS2Ptr<`<br>`CAvatarPackageEquip> >` | `m_mapPackages` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | `0x1418bae00` | `virtual int vfunc_0(`<br>`GameObject* pObj)` |
| 1 | own | `vfunc_1` | `0x1418ba9f0` | `virtual void vfunc_1(`<br>`IUIAvatarEventListener*`<br>`pListener)` |
| 2 | own | `vfunc_2` | `0x1418baab0` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1418bc210` | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | `0x1418bc2e0` | `virtual void vfunc_4(__int64`<br>`nItemUid)` |
| 5 | own | `~UIAvatarPC` | `0x1418ba950` | `virtual ~UIAvatarPC()` |
| 21 | own | `vfunc_21` | `0x1418bab20` | `virtual void vfunc_21(`<br>`UIRenderView* pView)` |
| 23 | own | `vfunc_23` | `0x1418babb0` | `virtual GameObject* vfunc_23(`<br>`)` |
| 27 | own | `vfunc_27` | `0x1418bac20` | `virtual int vfunc_27(const`<br>`char* szEvent, const Scaleform:`<br>`:GFx::Value* pArgs, unsigned`<br>`int nArgs)` |

### Vftable `0x142f923c0` · subobject +0x0 · 30 slots

COL `0x1432bd0d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418c1980` | `UIAvatarPC::~UIAvatarPC` | yes |
| 1 | `0x1418ba9f0` | `UIAvatarPC::vfunc_1` | yes |
| 2 | `0x1418baab0` | `UIAvatarPC::vfunc_2` | yes |
| 3 | `0x1418bc210` | `UIAvatarPC::vfunc_3` | yes |
| 4 | `0x1418bc2e0` | `UIAvatarPC::vfunc_4` | yes |
| 5 | `0x1418b7d40` | `UIAvatarBase::vfunc_5` | yes |
| 6 | `0x1418b7db0` | `UIAvatarBase::vfunc_6` | yes |
| 7 | `0x1418b7e20` | `UIAvatarBase::vfunc_7` | yes |
| 8 | `0x1418b7e90` | `UIAvatarBase::vfunc_8` | yes |
| 9 | `0x1418b9140` | `UIAvatarBase::vfunc_9` | yes |
| 10 | `0x1418b7f00` | `UIAvatarBase::vfunc_10` | yes |
| 11 | `0x1418b8300` | `UIAvatarBase::vfunc_11` | yes |
| 12 | `0x1418b84c0` | `UIAvatarBase::vfunc_12` | yes |
| 13 | `0x1418b8750` | `UIAvatarBase::vfunc_13` | yes |
| 14 | `0x1418b8560` | `UIAvatarBase::vfunc_14` | yes |
| 15 | `0x1418b89f0` | `UIAvatarBase::vfunc_15` | yes |
| 16 | `0x1418b8b00` | `UIAvatarBase::vfunc_16` | yes |
| 17 | `0x1418b8c20` | `UIAvatarBase::vfunc_17` | yes |
| 18 | `0x1418b8d00` | `UIAvatarBase::vfunc_18` | yes |
| 19 | `0x1418b8e20` | `UIAvatarBase::vfunc_19` | yes |
| 20 | `0x1418b8f00` | `UIAvatarBase::vfunc_20` | yes |
| 21 | `0x1418bab20` | `UIAvatarPC::vfunc_21` | yes |
| 22 | `0x1418b9290` | `UIAvatarBase::vfunc_22` | yes |
| 23 | `0x1418babb0` | `UIAvatarPC::vfunc_23` | yes |
| 24 | `0x1418b92d0` | `UIAvatarBase::vfunc_24` | yes |
| 25 | `0x1418b9310` | `UIAvatarBase::vfunc_25` | yes |
| 26 | `0x1418b9330` | `UIAvatarBase::vfunc_26` | yes |
| 27 | `0x1418bac20` | `UIAvatarPC::vfunc_27` | yes |
| 28 | `0x1418b9730` | `UIAvatarBase::vfunc_28` | yes |
| 29 | `0x1418b9b20` | `UIAvatarBase::vfunc_29` | yes |

### Vftable `0x142f924b8` · subobject +0x18 · 5 slots

COL `0x1432bd160` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418bae00` | `UIAvatarPC::vfunc_0` | yes |
| 1 | `0x1409f7ef0` | `IAvatarObjectEventListener::vfunc_1` | - |
| 2 | `0x1418b9970` | `UIAvatarBase::vfunc_2` | yes |
| 3 | `0x1418b9a00` | `UIAvatarBase::vfunc_3` | yes |
| 4 | `0x1418b9a60` | `UIAvatarBase::vfunc_4` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uidungeonclosingphotodialog.cpp:153`, `src/ms2/client/ms2/uidungeonrewarddialog.cpp:178`

## UIAvatarPet

**class** · size 0xc8 (pin) · bases `UIAvatarBase` (source) · vftable `0x142f92738` · source `src/ms2/client/ms2/uiavatarbase.h:295` · status partial

TD `0x143a75c08` · 2 RTTI vftables, 35 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIAvatarBase` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `IAvatarObjectEventListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xc0 | `CItemData*` | `m_pItemData` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIAvatarPet` | `0x1418be960` | `virtual ~UIAvatarPet()` |
| 1 | own | `vfunc_1` | `0x1418be9b0` | `virtual void vfunc_1(`<br>`IUIAvatarEventListener*`<br>`pListener)` |
| 3 | own | `vfunc_3` | `0x1418bec60` | `virtual void vfunc_3()` |
| 21 | own | `vfunc_21` | `0x1418bea60` | `virtual void vfunc_21(`<br>`UIRenderView* pView)` |
| 22 | own | `vfunc_22` | `0x1418beb80` | `virtual void vfunc_22()` |
| 28 | own | `vfunc_28` | `0x1418becb0` | `virtual void vfunc_28(void*`<br>`p1, TPtr<Unk_UISwfEntity_25>`<br>`spTarget, void* pArg, void*`<br>`pUnused)` |

### Vftable `0x142f92738` · subobject +0x0 · 30 slots

COL `0x1432bd378` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418c19c0` | `UIAvatarPet::~UIAvatarPet` | yes |
| 1 | `0x1418be9b0` | `UIAvatarPet::vfunc_1` | yes |
| 2 | `0x1418b7d00` | `UIAvatarBase::vfunc_2` | yes |
| 3 | `0x1418bec60` | `UIAvatarPet::vfunc_3` | yes |
| 4 | `0x1418b7d20` | `UIAvatarBase::vfunc_4` | yes |
| 5 | `0x1418b7d40` | `UIAvatarBase::vfunc_5` | yes |
| 6 | `0x1418b7db0` | `UIAvatarBase::vfunc_6` | yes |
| 7 | `0x1418b7e20` | `UIAvatarBase::vfunc_7` | yes |
| 8 | `0x1418b7e90` | `UIAvatarBase::vfunc_8` | yes |
| 9 | `0x1418b9140` | `UIAvatarBase::vfunc_9` | yes |
| 10 | `0x1418b7f00` | `UIAvatarBase::vfunc_10` | yes |
| 11 | `0x1418b8300` | `UIAvatarBase::vfunc_11` | yes |
| 12 | `0x1418b84c0` | `UIAvatarBase::vfunc_12` | yes |
| 13 | `0x1418b8750` | `UIAvatarBase::vfunc_13` | yes |
| 14 | `0x1418b8560` | `UIAvatarBase::vfunc_14` | yes |
| 15 | `0x1418b89f0` | `UIAvatarBase::vfunc_15` | yes |
| 16 | `0x1418b8b00` | `UIAvatarBase::vfunc_16` | yes |
| 17 | `0x1418b8c20` | `UIAvatarBase::vfunc_17` | yes |
| 18 | `0x1418b8d00` | `UIAvatarBase::vfunc_18` | yes |
| 19 | `0x1418b8e20` | `UIAvatarBase::vfunc_19` | yes |
| 20 | `0x1418b8f00` | `UIAvatarBase::vfunc_20` | yes |
| 21 | `0x1418bea60` | `UIAvatarPet::vfunc_21` | yes |
| 22 | `0x1418beb80` | `UIAvatarPet::vfunc_22` | yes |
| 23 | `0x1418b92a0` | `UIAvatarBase::vfunc_23` | yes |
| 24 | `0x1418b92d0` | `UIAvatarBase::vfunc_24` | yes |
| 25 | `0x1418b9310` | `UIAvatarBase::vfunc_25` | yes |
| 26 | `0x1418b9330` | `UIAvatarBase::vfunc_26` | yes |
| 27 | `0x1418b9390` | `UIAvatarBase::vfunc_27` | yes |
| 28 | `0x1418becb0` | `UIAvatarPet::vfunc_28` | yes |
| 29 | `0x1418b9b20` | `UIAvatarBase::vfunc_29` | yes |

### Vftable `0x142f92830` · subobject +0x18 · 5 slots

COL `0x1432bd408` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418b9880` | `UIAvatarBase::vfunc_0` | yes |
| 1 | `0x1409f7ef0` | `IAvatarObjectEventListener::vfunc_1` | - |
| 2 | `0x1418b9970` | `UIAvatarBase::vfunc_2` | yes |
| 3 | `0x1418b9a00` | `UIAvatarBase::vfunc_3` | yes |
| 4 | `0x1418b9a60` | `UIAvatarBase::vfunc_4` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiitempetboxdialog.cpp:133`

## UIAvatarRidee

**class** · size 0xd8 (pin) · bases `UIAvatarBase` (source) · vftable `0x142f92610` · source `src/ms2/client/ms2/uiavatarbase.h:265` · status partial

TD `0x143a75be0` · 2 RTTI vftables, 35 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIAvatarBase` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `IAvatarObjectEventListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xc0 | `CItemData*` | `m_pItemData` |  |
| +0xc8 | `MS2SvrPtr<CRideeData>` | `m_spRow` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIAvatarRidee` | `0x1418be060` | `virtual ~UIAvatarRidee()` |
| 1 | own | `vfunc_1` | `0x1418be0b0` | `virtual void vfunc_1(`<br>`IUIAvatarEventListener*`<br>`pListener)` |
| 3 | own | `vfunc_3` | `0x1418be640` | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | `0x1418be860` | `virtual int vfunc_4(`<br>`GameObject* pObj)` |
| 21 | own | `vfunc_21` | `0x1418be2b0` | `virtual void vfunc_21(`<br>`UIRenderView* pView)` |
| 22 | own | `vfunc_22` | `0x1418be410` | `virtual void vfunc_22()` |
| 28 | own | `vfunc_28` | `0x1418be690` | `virtual void vfunc_28(`<br>`void* p1, TPtr<`<br>`Unk_UISwfEntity_25>`<br>`spTarget, void* pArg, void*`<br>`pUnused)` |

### Vftable `0x142f92610` · subobject +0x0 · 30 slots

COL `0x1432bd2c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418c1a00` | `UIAvatarRidee::~UIAvatarRidee` | yes |
| 1 | `0x1418be0b0` | `UIAvatarRidee::vfunc_1` | yes |
| 2 | `0x1418b7d00` | `UIAvatarBase::vfunc_2` | yes |
| 3 | `0x1418be640` | `UIAvatarRidee::vfunc_3` | yes |
| 4 | `0x1418b7d20` | `UIAvatarBase::vfunc_4` | yes |
| 5 | `0x1418b7d40` | `UIAvatarBase::vfunc_5` | yes |
| 6 | `0x1418b7db0` | `UIAvatarBase::vfunc_6` | yes |
| 7 | `0x1418b7e20` | `UIAvatarBase::vfunc_7` | yes |
| 8 | `0x1418b7e90` | `UIAvatarBase::vfunc_8` | yes |
| 9 | `0x1418b9140` | `UIAvatarBase::vfunc_9` | yes |
| 10 | `0x1418b7f00` | `UIAvatarBase::vfunc_10` | yes |
| 11 | `0x1418b8300` | `UIAvatarBase::vfunc_11` | yes |
| 12 | `0x1418b84c0` | `UIAvatarBase::vfunc_12` | yes |
| 13 | `0x1418b8750` | `UIAvatarBase::vfunc_13` | yes |
| 14 | `0x1418b8560` | `UIAvatarBase::vfunc_14` | yes |
| 15 | `0x1418b89f0` | `UIAvatarBase::vfunc_15` | yes |
| 16 | `0x1418b8b00` | `UIAvatarBase::vfunc_16` | yes |
| 17 | `0x1418b8c20` | `UIAvatarBase::vfunc_17` | yes |
| 18 | `0x1418b8d00` | `UIAvatarBase::vfunc_18` | yes |
| 19 | `0x1418b8e20` | `UIAvatarBase::vfunc_19` | yes |
| 20 | `0x1418b8f00` | `UIAvatarBase::vfunc_20` | yes |
| 21 | `0x1418be2b0` | `UIAvatarRidee::vfunc_21` | yes |
| 22 | `0x1418be410` | `UIAvatarRidee::vfunc_22` | yes |
| 23 | `0x1418b92a0` | `UIAvatarBase::vfunc_23` | yes |
| 24 | `0x1418b92d0` | `UIAvatarBase::vfunc_24` | yes |
| 25 | `0x1418b9310` | `UIAvatarBase::vfunc_25` | yes |
| 26 | `0x1418b9330` | `UIAvatarBase::vfunc_26` | yes |
| 27 | `0x1418b9390` | `UIAvatarBase::vfunc_27` | yes |
| 28 | `0x1418be690` | `UIAvatarRidee::vfunc_28` | yes |
| 29 | `0x1418b9b20` | `UIAvatarBase::vfunc_29` | yes |

### Vftable `0x142f92708` · subobject +0x18 · 5 slots

COL `0x1432bd350` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418b9880` | `UIAvatarBase::vfunc_0` | yes |
| 1 | `0x1409f7ef0` | `IAvatarObjectEventListener::vfunc_1` | - |
| 2 | `0x1418b9970` | `UIAvatarBase::vfunc_2` | yes |
| 3 | `0x1418b9a00` | `UIAvatarBase::vfunc_3` | yes |
| 4 | `0x1418be860` | `UIAvatarRidee::vfunc_4` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uimainplayerinfo.cpp:213`

## UIBanner

**class** · size 0x120 (pin) · bases `UIHudEntity` (source) · vftable `0x142decbd0` · source `src/ms2/client/ms2/uibanner.h:14` · status partial

RTTI `UIBanner` · TD `0x143a68230` · 2 RTTI vftables, 53 slots · flags: rtti-vftables

> // uibanner.h - UIBanner (RTTI .?AVUIBanner@@, 0x120 bytes: UIHudEntity (0xf0) + the listener map; the swf "Banner"

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIHudEntity` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xf0 | `ATL::CRBMap<BannerType, MS2Ptr<`<br>`class UIBannerEventListener> >` | `m_f0` | banner type -> listener |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIBanner` | `0x140ba8990` | `virtual ~UIBanner()` |
| 1 | own | `GetTypeName` | `0x140ba89e0` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140ba8a30` | `virtual void OnLoadComplete(`<br>`)` |
| 28 | own | `vfunc_28` | `0x140ba8a60` | `virtual int vfunc_28(const`<br>`char* szName, const`<br>`Scaleform::GFx::Value*`<br>`pArgs, unsigned int nArgs)` |
| 48 | own | `vfunc_48` | `0x140baa6b0` | `virtual int vfunc_48()` |

### Vftable `0x142decbd0` · subobject +0x0 · 52 slots

COL `0x143263af8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ba9ef0` | `UIBanner::~UIBanner` | yes |
| 1 | `0x140ba89e0` | `UIBanner::GetTypeName` | yes |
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
| 22 | `0x140ba8a30` | `UIBanner::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x140f49900` | `UIHudEntity::vfunc_26` | yes |
| 27 | `0x1422dc700` | `UISwfEntity::vfunc_27` | - |
| 28 | `0x140ba8a60` | `UIBanner::vfunc_28` | yes |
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
| 48 | `0x140baa6b0` | `UIBanner::vfunc_48` | yes |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |

### Vftable `0x142decd78` · subobject +0x18 · 1 slots

COL `0x143263c08` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422dc790` | `UISwfEntity::OnMessage` | - |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2007`

*Nested types:* `Entity`

## UIBannerAdvertisingDialog

**class** · size 0x198 (pin) · bases `UIDialog` (source) · vftable `0x142ea0618` · source `src/ms2/client/ms2/uiattendgiftdialog.h:98` · status partial

TD `0x143a81468` · 2 RTTI vftables, 85 slots · flags: offsets-incomplete, rtti-vftables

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
| +0x178 | `int` | `m_refs` |  |
| - | `CString` | `m_name` |  |
| +0x188 | `CString` | `m_link` |  |
| - | `CString` | `m_image` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIBannerAdvertisingDialog` | - | `virtual`<br>`~UIBannerAdvertisingDialog(`<br>`)` |
| 1 | own | `GetTypeName` | - | `virtual CString`<br>`GetTypeName()` |
| 2 | own | `OnLoadInit` | - | `virtual void OnLoadInit(`<br>`)` |
| 3 | own | `OnLoadComplete` | - | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(`<br>`const char*,const`<br>`Scaleform::GFx::`<br>`Value*,unsigned int)` |
| 43 | own | `vfunc_43` | - | `virtual void vfunc_43()` |
| 67 | own | `vfunc_67` | - | `virtual void vfunc_67()` |

### Vftable `0x142ea0618` · subobject +0x0 · 84 slots

COL `0x1432858e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1410313e0` | `UIBannerAdvertisingDialog::`<br>`~UIBannerAdvertisingDialog` | yes |
| 1 | `0x141030f60` | `UIBannerAdvertisingDialog::GetTypeName` | yes |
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
| 20 | `0x141031090` | `UIBannerAdvertisingDialog::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141031120` | `UIBannerAdvertisingDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x1410311e0` | `UIBannerAdvertisingDialog::vfunc_28` | yes |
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
| 43 | `0x141030fe0` | `UIBannerAdvertisingDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x141031420` | `UIBannerAdvertisingDialog::vfunc_48` | - |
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
| 67 | `0x141030fb0` | `UIBannerAdvertisingDialog::vfunc_67` | yes |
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

### Vftable `0x142ea08c0` · subobject +0x18 · 1 slots

COL `0x143285980` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2162`

## UIBannerEventListener

**class** · size 0x18 (pin) · bases `CPtred` (source) · vftable `0x142decd88` · source `src/ms2/client/ms2/uibanner.h:60` · status partial

TD `0x143a6ede8` · 1 RTTI vftables, 2 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIBannerEventListener` | `0x140ba9ce0` | `virtual`<br>`~UIBannerEventListener(`<br>`) = default` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1(`<br>`MS2Ptr<UIBanner::`<br>`Entity> pEntity) = 0` |

### Vftable `0x142decd88` · subobject +0x0 · 2 slots

COL `0x143263a78` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ba9f30` | `UIBannerEventListener::`<br>`~UIBannerEventListener` | yes |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## UIBannerEventListenerCoupleDance

**class** · size 0x18 (pin) · bases `UIBannerEventListener` (source) · vftable `0x142decdb8` · source `src/ms2/client/ms2/uibanner.h:76` · status partial

TD `0x143a6eed0` · 1 RTTI vftables, 2 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIBannerEventListener` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIBannerEventListenerCoupleDance` | `0x140ba9d00` | `virtual`<br>`~UIBannerEventListenerCoupleDance(`<br>`) = default` |
| 1 | own | `vfunc_1` | `0x140bac880` | `virtual void vfunc_1(`<br>`MS2Ptr<UIBanner::`<br>`Entity> pEntity)` |

### Vftable `0x142decdb8` · subobject +0x0 · 2 slots

COL `0x143263d98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ba9f70` | `UIBannerEventListenerCoupleDance::`<br>`~UIBannerEventListenerCoupleDance` | yes |
| 1 | `0x140bac880` | `UIBannerEventListenerCoupleDance::vfunc_1` | yes |

## UIBannerEventListenerRpsGame

**class** · size 0x18 (pin) · bases `UIBannerEventListener` (source) · vftable `0x142decda0` · source `src/ms2/client/ms2/uibanner.h:68` · status partial

TD `0x143a6ee98` · 1 RTTI vftables, 2 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIBannerEventListener` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIBannerEventListenerRpsGame` | `0x140ba9d20` | `virtual`<br>`~UIBannerEventListenerRpsGame(`<br>`) = default` |
| 1 | own | `vfunc_1` | `0x140bac2f0` | `virtual void vfunc_1(`<br>`MS2Ptr<UIBanner::`<br>`Entity> pEntity)` |

### Vftable `0x142decda0` · subobject +0x0 · 2 slots

COL `0x143263d10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ba9fb0` | `UIBannerEventListenerRpsGame::`<br>`~UIBannerEventListenerRpsGame` | yes |
| 1 | `0x140bac2f0` | `UIBannerEventListenerRpsGame::vfunc_1` | yes |

## UIBeautyListDialog

**class** · size 0x178 (pin) · bases `UIDialog` (source) · vftable `0x142e6d760` · source `src/ms2/client/ms2/uibeautylistdialog.h:18` · status partial

RTTI `UIBeautyListDialog` · TD `0x143a7cfa0` · 2 RTTI vftables, 85 slots · flags: no-fields, rtti-vftables

> // UIBeautyListDialog (RTTI .?AVUIBeautyListDialog@@, UI type 0x4efe, swf "BeautyListDialog") is the beauty salon menu.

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
| 0 | own | `~UIBeautyListDialog` | `0x140f00510` | `virtual`<br>`~UIBeautyListDialog()` |
| 1 | own | `GetTypeName` | `0x140f00550` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140f005f0` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | `0x140f00730` | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::GFx:`<br>`:Value* pArgs, unsigned`<br>`int nArgs)` |
| 65 | own | `vfunc_65` | `0x140f005a0` | `virtual int vfunc_65(`<br>`)` |
| 67 | own | `vfunc_67` | `0x140f005d0` | `virtual void vfunc_67(`<br>`)` |

### Vftable `0x142e6d760` · subobject +0x0 · 84 slots

COL `0x14327e080` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f00dc0` | `UIBeautyListDialog::~UIBeautyListDialog` | yes |
| 1 | `0x140f00550` | `UIBeautyListDialog::GetTypeName` | yes |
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
| 22 | `0x140f005f0` | `UIBeautyListDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140f00730` | `UIBeautyListDialog::vfunc_28` | yes |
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
| 48 | `0x140f00e00` | `UIBeautyListDialog::vfunc_48` | - |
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
| 65 | `0x140f005a0` | `UIBeautyListDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x140f005d0` | `UIBeautyListDialog::vfunc_67` | yes |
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

### Vftable `0x142e6da08` · subobject +0x18 · 1 slots

COL `0x14327e120` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2202`

## UIBeautyShopDevDialog

**class** · size 0x2c8 (pin) · bases `UIDialog`, `UIItemEventListener`, `IItemCustomizeEventListener` (source) · vftable `0x142fa0a58` · source `src/ms2/client/ms2/uibeautyshopdevdialog.h:20` · status partial

RTTI `UIBeautyShopDevDialog` · TD `0x143a98fc8` · 4 RTTI vftables, 129 slots · flags: rtti-vftables

> // uibeautyshopdevdialog.h - the beauty shop developer page (RTTI UIBeautyShopDevDialog, UI id 0x4e79, 0x2c8 bytes): a

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |
| 6 | `UIItemEventListener` | 376 | -1 | 0 | 0 | 64 | yes |
| 7 | `IItemCustomizeEventListener` | 384 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x198 | `int` | `m_198` | an item was changed |
| +0x19c | `int` | `m_19c` | the page takes input (1) |
| +0x1a0 | `int` | `m_1a0` | the current tab (-1: none;<br>0..6) |
| +0x1a4 | `int` | `m_1a4` | the item id whose debug text<br>is pending |
| +0x1a8 | `ATL::CAtlArray<unsigned>` | `m_1a8[7]` | the item ids of each tab |
| +0x288 | `MS2Ptr<Customize>` | `m_288` | the customize controller |
| +0x298 | `Unk_BSCamera*` | `m_298` | the camera |
| +0x2a0 | `std::vector<CString>` | `m_2a0` | the listed emotions |
| +0x2b8 | `MS2Ptr<ASDropdownMenu>` | `m_2b8` | "m_colorIndexMenu" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIBeautyShopDevDialog` | `0x14191c980` | `virtual`<br>`~UIBeautyShopDevDialog(`<br>`)` |
| 1 | own | `vfunc_1` | - | `virtual int vfunc_1(`<br>`void* p)` |
| 2 | own | `vfunc_2` | - | `virtual int vfunc_2(`<br>`void* p, float fValue,`<br>`int nIndex)` |
| 3 | own | `vfunc_3` | - | `virtual int vfunc_3(`<br>`void* p, float fValue)` |
| 4 | own | `vfunc_4` | - | `virtual int vfunc_4(`<br>`void* p, void* q)` |
| 5 | own | `vfunc_5` | - | `virtual int vfunc_5(`<br>`void* p, void* q)` |
| 6 | own | `GetTypeName` | - | `virtual CString`<br>`GetTypeName()` |
| 7 | own | `OnLoadComplete` | - | `virtual void`<br>`OnLoadComplete()` |
| 8 | own | `OnMessage` | - | `virtual int OnMessage(`<br>`UISwfEntity* pSender,`<br>`UIMsg* pMsg)` |
| 13 | own | `vfunc_13` | - | `virtual int vfunc_13(`<br>`)` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15(`<br>`)` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21(`<br>`void* p)` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24(`<br>`void* p)` |
| 25 | own | `vfunc_25` | - | `virtual void vfunc_25(`<br>`void* p)` |
| 26 | own | `vfunc_26` | - | `virtual void vfunc_26(`<br>`)` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 45 | own | `vfunc_45` | - | `virtual void vfunc_45(`<br>`Scaleform::GFx::`<br>`Value* pRetVal, const`<br>`CString& strMethod,`<br>`ASData* pArgs)` |
| 65 | own | `vfunc_65` | - | `virtual int vfunc_65(`<br>`)` |
| 67 | own | `vfunc_67` | - | `virtual void vfunc_67(`<br>`)` |
| 74 | own | `vfunc_74` | - | `virtual int vfunc_74(`<br>`int a1, void* p2, void*`<br>`p3)` |
| 79 | own | `vfunc_79` | - | `virtual void vfunc_79(`<br>`void* pPacket)` |
| 84 | own | `vfunc_84` | - | `virtual void vfunc_84(`<br>`int nTab, int`<br>`bKeepList, const`<br>`CStringW& strSearch)` |
| 85 | own | `vfunc_85` | - | `virtual void vfunc_85(`<br>`int nPalette, int`<br>`nType)` |
| 86 | own | `vfunc_86` | - | `virtual void vfunc_86(`<br>`int nPalette, int`<br>`nColor)` |

### Vftable `0x142fa0a58` · subobject +0x0 · 87 slots

COL `0x1432bf520` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141922df0` | `UIBeautyShopDevDialog::`<br>`~UIBeautyShopDevDialog` | yes |
| 1 | `0x14191ca70` | `UIBeautyShopDevDialog::GetTypeName` | yes |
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
| 13 | `0x14191d220` | `UIBeautyShopDevDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x14191d3d0` | `UIBeautyShopDevDialog::vfunc_15` | yes |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x14191cec0` | `UIBeautyShopDevDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x14191d1e0` | `UIBeautyShopDevDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x14191d8d0` | `UIBeautyShopDevDialog::vfunc_28` | yes |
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
| 45 | `0x14191e390` | `UIBeautyShopDevDialog::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x141922e30` | `UIBeautyShopDevDialog::vfunc_48` | - |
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
| 65 | `0x14191cd10` | `UIBeautyShopDevDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x14191cac0` | `UIBeautyShopDevDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x141925030` | `UIDialog::vfunc_72` | yes |
| 73 | `0x141925040` | `UIDialog::vfunc_73` | yes |
| 74 | `0x14191ccd0` | `UIBeautyShopDevDialog::vfunc_74` | yes |
| 75 | `0x141925120` | `UIDialog::vfunc_75` | yes |
| 76 | `0x141925670` | `UIDialog::vfunc_76` | yes |
| 77 | `0x141925690` | `UIDialog::vfunc_77` | yes |
| 78 | `0x141925720` | `UIDialog::vfunc_78` | yes |
| 79 | `0x14191e2c0` | `UIBeautyShopDevDialog::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |
| 84 | `0x14191ea20` | `UIBeautyShopDevDialog::vfunc_84` | yes |
| 85 | `0x14191f540` | `UIBeautyShopDevDialog::vfunc_85` | yes |
| 86 | `0x14191f5b0` | `UIBeautyShopDevDialog::vfunc_86` | yes |

### Vftable `0x142fa0d18` · subobject +0x18 · 1 slots

COL `0x1432bf5d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14191d7e0` | `UIBeautyShopDevDialog::OnMessage` | yes |

### Vftable `0x142fa0d28` · subobject +0x178 · 35 slots

COL `0x1432bf5f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141922d60` | `UIBeautyShopDevDialog::`<br>`~UIBeautyShopDevDialog` | yes |
| 1 | `0x1419cad60` | `UIItemEventListener::vfunc_il1` | yes |
| 2 | `0x140be5490` | `UIItemEventListener::vfunc_2` | - |
| 3 | `0x140c255d0` | `UIItemEventListener::vfunc_3` | - |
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
| 21 | `0x14191e440` | `UIBeautyShopDevDialog::vfunc_21` | yes |
| 22 | `0x140be5420` | `UIItemEventListener::vfunc_22` | - |
| 23 | `0x140be5440` | `UIItemEventListener::vfunc_23` | - |
| 24 | `0x14191e4d0` | `UIBeautyShopDevDialog::vfunc_24` | yes |
| 25 | `0x14191e560` | `UIBeautyShopDevDialog::vfunc_25` | yes |
| 26 | `0x140be53e0` | `UIItemEventListener::vfunc_26` | - |
| 27 | `0x140be53f0` | `UIItemEventListener::vfunc_27` | - |
| 28 | `0x140be53d0` | `UIItemEventListener::vfunc_28` | - |
| 29 | `0x140be53c0` | `UIItemEventListener::vfunc_29` | - |
| 30 | `0x140be5480` | `UIItemEventListener::vfunc_30` | - |
| 31 | `0x140be5470` | `UIItemEventListener::vfunc_31` | - |
| 32 | `0x140be5450` | `UIItemEventListener::vfunc_32` | - |
| 33 | `0x140be53b0` | `UIItemEventListener::vfunc_33` | - |
| 34 | `0x140be5400` | `UIItemEventListener::vfunc_34` | - |

### Vftable `0x142fa0e48` · subobject +0x180 · 6 slots

COL `0x1432bf620` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f0b6e0` | `IItemCustomizeEventListener::vfunc_0` | - |
| 1 | `0x14191e5f0` | `UIBeautyShopDevDialog::vfunc_1` | yes |
| 2 | `0x14191e630` | `UIBeautyShopDevDialog::vfunc_2` | yes |
| 3 | `0x14191e680` | `UIBeautyShopDevDialog::vfunc_3` | yes |
| 4 | `0x14191e760` | `UIBeautyShopDevDialog::vfunc_4` | yes |
| 5 | `0x14191e830` | `UIBeautyShopDevDialog::vfunc_5` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2039`

## UIBeautyShopDialog

**class** · size 0x2f8 (pin) · bases `UIDialog`, `UIItemEventListener`, `IItemCustomizeEventListener` (source) · vftable `0x142f93da0` · source `src/ms2/client/ms2/uibeautyshopdialog.h:23` · status partial

RTTI `UIBeautyShopDialog` · TD `0x143a94be0` · 4 RTTI vftables, 130 slots · flags: offsets-incomplete, rtti-vftables

> // uibeautyshopdialog.h - the beauty shop page (RTTI UIBeautyShopDialog, UI id 0x4eee): the hair / makeup / skin

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |
| 6 | `UIItemEventListener` | 376 | -1 | 0 | 0 | 64 | yes |
| 7 | `IItemCustomizeEventListener` | 384 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x198 | `ATL::CAtlArray<MS2Ptr<`<br>`Unk_BSPriceRow> >` | `m_198` | the shop rows |
| +0x1b8 | `MS2Ptr<Customize>` | `m_1b8` | the customize controller |
| +0x1c8 | `Unk_BSCamera*` | `m_1c8` | the camera |
| +0x1d0 | `CBeautyShopDataCli` | `m_1d0` | the shop |
| +0x278 | `MS2Ptr<Unk_BSPriceRow>` | `m_278` | the selected row |
| +0x288 | `std::pair<unsigned,`<br>`unsigned>` | `m_288` | (palette id, colour index) |
| +0x290 | `int` | `m_290` | mode (0 none, 1 hair, 2 style<br>save, 3, 4 skin) |
| +0x294 | `unsigned` | `m_294` | owned style slots |
| +0x298 | `unsigned` | `m_298` | used style slots |
| +0x2a0 | `__int64` | `m_2a0` |  |
| +0x2a8 | `int` | `m_2a8` |  |
| +0x2ac | `int` | `m_2ac` | preview with the cap |
| +0x2b0 | `int` | `m_2b0` | the player wears a cap |
| - | `char` | `m_2b4` |  |
| +0x2b5 | `char` | `m_2b5` | the style select dialog is<br>open |
| +0x2b8 | `MS2Ptr<CItem>` | `m_2b8` |  |
| - | `MS2Ptr<CItem>` | `m_2c8` |  |
| +0x2d8 | `char` | `m_2d8` | an apply is pending |
| +0x2dc | `unsigned int` | `m_2dc` | palette id (the exe compares<br>it unsigned: jbe) |
| - | `int` | `m_2e0` |  |
| +0x2e4 | `int` | `m_2e4` | 1 |
| +0x2e8 | `MS2Ptr<Unk_140acd6e0>` | `m_2e8` | "m_probInfo" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual int vfunc_0(`<br>`void* p, int)` |
| 1 | own | `vfunc_1` | - | `virtual int vfunc_1(`<br>`void* p)` |
| 2 | own | `vfunc_2` | - | `virtual int vfunc_2(`<br>`void* p, float fValue,`<br>`int nIndex)` |
| 3 | own | `vfunc_3` | - | `virtual int vfunc_3(`<br>`void* p, float fValue)` |
| 4 | own | `~UIBeautyShopDialog` | `0x1418c3950` | `virtual`<br>`~UIBeautyShopDialog()` |
| 5 | own | `GetTypeName` | - | `virtual CString`<br>`GetTypeName()` |
| 6 | own | `OnLoadInit` | - | `virtual void`<br>`OnLoadInit()` |
| 7 | own | `OnLoadComplete` | - | `virtual void`<br>`OnLoadComplete()` |
| 8 | own | `OnMessage` | - | `virtual int OnMessage(`<br>`UISwfEntity* pSender,`<br>`UIMsg* pMsg)` |
| 13 | own | `vfunc_13` | - | `virtual int vfunc_13(`<br>`)` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15(`<br>`)` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21(`<br>`void* p)` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22(`<br>`void* p)` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24(`<br>`void* p)` |
| 25 | own | `vfunc_25` | - | `virtual void vfunc_25(`<br>`void* p)` |
| 26 | own | `vfunc_26` | - | `virtual void vfunc_26(`<br>`)` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::GFx:`<br>`:Value* pArgs, unsigned`<br>`int nArgs)` |
| 45 | own | `vfunc_45` | - | `virtual void vfunc_45(`<br>`Scaleform::GFx::`<br>`Value* pRetVal, const`<br>`CString& strMethod,`<br>`ASData* pArgs)` |
| 46 | own | `vfunc_46` | - | `virtual int vfunc_46(`<br>`)` |
| 67 | own | `vfunc_67` | - | `virtual void vfunc_67(`<br>`)` |
| 74 | own | `vfunc_74` | - | `virtual int vfunc_74(`<br>`int a1, void* p2, void*`<br>`p3)` |
| 84 | own | `vfunc_84` | - | `virtual void vfunc_84(`<br>`)` |
| 85 | own | `vfunc_85` | - | `virtual void vfunc_85(`<br>`)` |
| 86 | own | `vfunc_86` | - | `virtual void vfunc_86(`<br>`)` |
| 87 | own | `vfunc_87` | - | `virtual void vfunc_87(`<br>`)` |

### Vftable `0x142f93da0` · subobject +0x0 · 88 slots

COL `0x1432bd430` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418cca40` | `UIBeautyShopDialog::~UIBeautyShopDialog` | yes |
| 1 | `0x1418c3b00` | `UIBeautyShopDialog::GetTypeName` | yes |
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
| 13 | `0x1418c4170` | `UIBeautyShopDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1418c41d0` | `UIBeautyShopDialog::vfunc_15` | yes |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x1418c3f40` | `UIBeautyShopDialog::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x1418c4040` | `UIBeautyShopDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x1418c42e0` | `UIBeautyShopDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x1418c4550` | `UIBeautyShopDialog::vfunc_28` | yes |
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
| 45 | `0x1418c5410` | `UIBeautyShopDialog::vfunc_45` | yes |
| 46 | `0x1418c4320` | `UIBeautyShopDialog::vfunc_46` | yes |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x1418ccb60` | `UIBeautyShopDialog::vfunc_48` | - |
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
| 67 | `0x1418c3b50` | `UIBeautyShopDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x141925030` | `UIDialog::vfunc_72` | yes |
| 73 | `0x141925040` | `UIDialog::vfunc_73` | yes |
| 74 | `0x1418c3f00` | `UIBeautyShopDialog::vfunc_74` | yes |
| 75 | `0x141925120` | `UIDialog::vfunc_75` | yes |
| 76 | `0x141925670` | `UIDialog::vfunc_76` | yes |
| 77 | `0x141925690` | `UIDialog::vfunc_77` | yes |
| 78 | `0x141925720` | `UIDialog::vfunc_78` | yes |
| 79 | `0x1419259c0` | `UIDialog::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |
| 84 | `0x1418c5dc0` | `UIBeautyShopDialog::vfunc_84` | yes |
| 85 | `0x1418c5e40` | `UIBeautyShopDialog::vfunc_85` | yes |
| 86 | `0x1418c5ec0` | `UIBeautyShopDialog::vfunc_86` | yes |
| 87 | `0x1418c6250` | `UIBeautyShopDialog::vfunc_87` | yes |

### Vftable `0x142f94068` · subobject +0x18 · 1 slots

COL `0x1432bd4e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418c43e0` | `UIBeautyShopDialog::OnMessage` | yes |

### Vftable `0x142f94078` · subobject +0x178 · 35 slots

COL `0x1432bd508` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418cc970` | `UIBeautyShopDialog::~UIBeautyShopDialog` | yes |
| 1 | `0x1419cad60` | `UIItemEventListener::vfunc_il1` | yes |
| 2 | `0x140be5490` | `UIItemEventListener::vfunc_2` | - |
| 3 | `0x140c255d0` | `UIItemEventListener::vfunc_3` | - |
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
| 21 | `0x1418c57b0` | `UIBeautyShopDialog::vfunc_21` | yes |
| 22 | `0x1418c5830` | `UIBeautyShopDialog::vfunc_22` | yes |
| 23 | `0x140be5440` | `UIItemEventListener::vfunc_23` | - |
| 24 | `0x1418c5850` | `UIBeautyShopDialog::vfunc_24` | yes |
| 25 | `0x1418c58a0` | `UIBeautyShopDialog::vfunc_25` | yes |
| 26 | `0x140be53e0` | `UIItemEventListener::vfunc_26` | - |
| 27 | `0x140be53f0` | `UIItemEventListener::vfunc_27` | - |
| 28 | `0x140be53d0` | `UIItemEventListener::vfunc_28` | - |
| 29 | `0x140be53c0` | `UIItemEventListener::vfunc_29` | - |
| 30 | `0x140be5480` | `UIItemEventListener::vfunc_30` | - |
| 31 | `0x140be5470` | `UIItemEventListener::vfunc_31` | - |
| 32 | `0x140be5450` | `UIItemEventListener::vfunc_32` | - |
| 33 | `0x140be53b0` | `UIItemEventListener::vfunc_33` | - |
| 34 | `0x140be5400` | `UIItemEventListener::vfunc_34` | - |

### Vftable `0x142f94198` · subobject +0x180 · 6 slots

COL `0x1432bd530` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418c58f0` | `UIBeautyShopDialog::vfunc_0` | yes |
| 1 | `0x1418c5980` | `UIBeautyShopDialog::vfunc_1` | yes |
| 2 | `0x1418c5a90` | `UIBeautyShopDialog::vfunc_2` | yes |
| 3 | `0x1418c5c90` | `UIBeautyShopDialog::vfunc_3` | yes |
| 4 | `0x140f0b680` | `IItemCustomizeEventListener::vfunc_4` | - |
| 5 | `0x140f0b6c0` | `IItemCustomizeEventListener::vfunc_5` | - |

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:1136`, `src/ms2/client/ms2/uiservice.cpp:2079`

---
[Class Atlas](Class-Atlas) · [Class Atlas - client-ms2](Class-Atlas---client-ms2)

