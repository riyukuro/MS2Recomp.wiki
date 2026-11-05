# Client gameplay (src/ms2/client/ms2) (C - C)

[Class Atlas](Class-Atlas) · [Class Atlas - client-ms2](Class-Atlas---client-ms2) · 119 classes.

The vftable tables are the exe RTTI slot tables, one per subobject offset. `In source` is yes when the target VA is an explicit source slot address or the symbol names a virtual declared by the source class. Source virtual declarations are kept on their own table; inherited slots are not repeated.

## CPaneltyResolveCinematicComponent

**class** · size 0x38 (scan) · bases `CCinematicComponent` (source) · vftable `0x142ea6d70` · source `src/ms2/client/ms2/cinematiccomponent.h:201` · status partial

RTTI `CPaneltyResolveCinematicComponent` · TD `0x143a821f8` · 1 RTTI vftables, 6 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CCinematicComponent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CPaneltyResolveCinematicComponent` | `0x141080cd0` | `virtual`<br>`~CPaneltyResolveCinemat`<br>`icComponent()` |
| 2 | own | `vfunc_2` | `0x141080d00` | `virtual int vfunc_2(`<br>`int nMsg)` |
| 3 | own | `vfunc_3` | `0x141082df0` | `virtual int vfunc_3(`<br>`)` |
| 5 | own | `vfunc_5` | `0x141080f10` | `virtual void vfunc_5(`<br>`ASObj& obj)` |

### Vftable `0x142ea6d70` · subobject +0x0 · 6 slots

COL `0x143287148` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1410828c0` | `CPaneltyResolveCinematicComponent::`<br>`~CPaneltyResolveCinematicComponent` | yes |
| 1 | `0x141083070` | `CCinematicComponent::vfunc_1` | yes |
| 2 | `0x141080d00` | `CPaneltyResolveCinematicComponent::vfunc_2` | yes |
| 3 | `0x141082df0` | `CPaneltyResolveCinematicComponent::vfunc_3` | yes |
| 4 | `0x1410830c0` | `CCinematicComponent::vfunc_4` | yes |
| 5 | `0x141080f10` | `CPaneltyResolveCinematicComponent::vfunc_5` | yes |

Vftable symbol(s): `??_7CPaneltyResolveCinematicComponent@@6B@`

## CPartyManager

**class** · size 0x160 (pin) · bases `TSingleton<CPartyManager>` (source) · vftable `0x142f48100` · source `src/ms2/client/ms2/partymanager.h:18` · status partial

RTTI `class` · TD `0x143a924b0` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // CPartyManager; names other than the RTTI class name are inferred.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CPartyManager>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `partyId` |  |
| - | `__int64` | `leaderId` |  |
| - | `CStringW` | `leaderName` |  |
| - | `bool` | `matchmaking` |  |
| - | `int` | `dungeonId` |  |
| - | `Unk_PartyBits` | `permissions` |  |
| - | `bool` | `flag29` |  |
| +0x30 | `ATL::CAtlArray<MS2Ptr<CPartyMember>>` | `members` |  |
| - | `CStringW` | `partyName` |  |
| - | `int` | `partyKind` |  |
| +0x60 | `std::map<CStringW, CMsTime>` | `invitations` |  |
| +0x70 | `CMatchPartyRecruit` | `recruitment` |  |
| +0xd8 | `ATL::CAtlMap<__int64, MS2Ptr<`<br>`CMatchPartyRecruit>>` | `recruits` |  |
| +0x120 | `ATL::CAtlArray<MS2Ptr<`<br>`CMatchPartyRecruit>>` | `results` |  |
| - | `unsigned` | `deadline` |  |
| - | `int searchPending,` | `recruitPending` |  |
| +0x150 | `MS2Ptr<PartyVoteCli>` | `vote` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CPartyManager` | - | `virtual ~CPartyManager()` |

### Vftable `0x142f48100` · subobject +0x0 · 1 slots

COL `0x1432ad6b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141634920` | `CPartyManager::~CPartyManager` | yes |

Vftable symbol(s): `??_7CPartyManager@@6B@`

## CPendingBuyBase

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142e2f728` · source `src/ms2/client/ms2/cmeratmarketbuy.h:18` · status partial

RTTI `CPendingBuyBase` · TD `0x143a76108` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

> // cmeratmarketbuy.h - CPendingBuyBase (RTTI .?AVCPendingBuyBase@@, base CPtred; 0x38 bytes) and CMeratMarketBuy (base

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nState` | 1 |
| +0x1c | `int` | `m_nCount` | the quantity (FUN_140d60a80<br>stores it) |
| +0x20 | `MS2Ptr<`<br>`CMeratMarketProduct>` | `m_spItem` | the product being bought |
| +0x30 | `unsigned __int64` | `m_n30` | the product's price key |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CPendingBuyBase` | `0x140d65230` | `virtual ~CPendingBuyBase(`<br>`)` |
| 1 | own | `vfunc_1` | `0x140d66ba0` | `virtual CStringW vfunc_1(`<br>`)` |
| 2 | own | `vfunc_2` | `0x140d66e40` | `virtual __int64 vfunc_2(`<br>`)` |
| 3 | own | `vfunc_3` | `0x140d66df0` | `virtual int vfunc_3()` |
| 4 | own | `vfunc_4` | `0x140d6a430` | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | `0x140d67630` | `virtual bool vfunc_5()` |

### Vftable `0x142e2f728` · subobject +0x0 · 6 slots

COL `0x143270148` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d66100` | `CPendingBuyBase::~CPendingBuyBase` | yes |
| 1 | `0x140d66ba0` | `CPendingBuyBase::vfunc_1` | yes |
| 2 | `0x140d66e40` | `CPendingBuyBase::vfunc_2` | yes |
| 3 | `0x140d66df0` | `CPendingBuyBase::vfunc_3` | yes |
| 4 | `0x140d6a430` | `CPendingBuyBase::vfunc_4` | yes |
| 5 | `0x140d67630` | `CPendingBuyBase::vfunc_5` | yes |

Vftable symbol(s): `??_7CPendingBuyBase@@6B@`

## CPersonalInfoAgreement

**class** · size 0xc (pin) · vftable unknown · source `src/ms2/client/ms2/gameoptionstruct.cpp:3363` · status full

flags: unit-local-view

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `bool` | `m_bAgreeVisitHome` |  |
| +0x04 | `unsigned` | `m_nFlags` | the agreement bits (2/4: group 0,<br>8/0x10/0x20: group 1) |
| +0x08 | `bool` | `m_bAnswered` | the house visit question was<br>answered |

## CPhysXHelper

**class** · size 0x28 (pin) · bases `TSingleton<CPhysXHelper>` (source) · vftable `0x142f4d580` · source `src/ms2/client/ms2/physxhelper.h:63` · status partial

RTTI `name` · TD `0x143a92980` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // CPhysXHelper (RTTI name): the game-side wrapper around the PhysX scenes owned by the Gamebryo services (ray casts,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CPhysXHelper>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `NxControllerManager*` | `m_pControllerMgr` |  |
| +0x10 | `Unk_PhysXLockOwner*` | `m_pLock` |  |
| +0x18 | `Unk_PhysXSceneHandle*` | `m_apScene[2]` | default / item scene |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CPhysXHelper` | `0x141689240` | `virtual ~CPhysXHelper()` |

### Vftable `0x142f4d580` · subobject +0x0 · 1 slots

COL `0x1432ae520` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14168b030` | `CPhysXHelper::~CPhysXHelper` | yes |

Vftable symbol(s): `??_7CPhysXHelper@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/mainsystem.cpp:80`

## CPlaneReflectionSetting

**class** · size 0x40 (pin) · bases `egf::IBuiltinModelImpl` (source) · vftable `0x142f4da30` (base subobject) · source `src/ms2/client/ms2/planereflectionsetting.h:19` · status partial

RTTI `CPlaneReflectionSetting` · TD `0x143a92a40` · 2 RTTI vftables, 37 slots · flags: vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `egf::`<br>`IBuiltinModelImpl` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `egf::IBuiltinModel` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 66 | - |
| 5 | `egf::IProperty` | 16 | -1 | 0 | 1 | 64 | - |
| 6 | `efd::MemObject` | 24 | -1 | 0 | 0 | 66 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x24 | `bool` | `m_bEnable` |  |
| +0x28 | `efd::Point3` | `m_vA` |  |
| +0x34 | `efd::Point3` | `m_vB` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CPlaneReflectionSetting` | `0x14168b530` | `virtual`<br>`~CPlaneReflectionSetting(`<br>`)` |

### Vftable `0x142f4da30` · subobject +0x0 · 17 slots

COL `0x1432ae6f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14168e980` | `CPlaneReflectionSetting::DeleteThis` | - |
| 1 | `0x14168f1d0` | `CPlaneReflectionSetting::IncRefCount` | - |
| 2 | `0x14168e910` | `CPlaneReflectionSetting::DecRefCount` | - |
| 3 | `0x14168f120` | `CPlaneReflectionSetting::GetRefCount` | - |
| 4 | `0x14168fa20` | `CPlaneReflectionSetting::TypeCast` | - |
| 5 | `0x14168f9d0` | `CPlaneReflectionSetting::TypeCast` | - |
| 6 | `0x14168ee80` | `CPlaneReflectionSetting::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x14168e850` | `CPlaneReflectionSetting::`<br>`~CPlaneReflectionSetting` | yes |
| 9 | `0x142171d80` | `egf::IBuiltinModelImpl::Initialize` | - |
| 10 | `0x142171540` | `egf::IBuiltinModel::Dispatch` | - |
| 11 | `0x142171580` | `egf::IBuiltinModel::OnAdded` | - |
| 12 | `0x142171590` | `egf::IBuiltinModel::OnEndLifecycle` | - |
| 13 | `0x1421715b0` | `egf::IBuiltinModel::OnRemoved` | - |
| 14 | `0x1421715a0` | `egf::IBuiltinModel::`<br>`OnOwningEntityReinitialized` | - |
| 15 | `0x142171e90` | `egf::IBuiltinModelImpl::ResetProperty` | - |
| 16 | `0x14168ef20` | `CPlaneReflectionSetting::GetPropertyMap` | - |

### Vftable `0x142f4dac0` · subobject +0x10 · 20 slots

COL `0x1432ae8d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14168e5b8` | `CPlaneReflectionSetting::`<br>`~CPlaneReflectionSetting` | yes |
| 1 | `0x142171a60` | `egf::IBuiltinModelImpl::GetValue` | - |
| 2 | `0x142171b00` | `egf::IBuiltinModelImpl::GetValue` | - |
| 3 | `0x142172130` | `egf::IBuiltinModelImpl::SetValue` | - |
| 4 | `0x1421721d0` | `egf::IBuiltinModelImpl::SetValue` | - |
| 5 | `0x142171c40` | `egf::IBuiltinModelImpl::GetValueAsString` | - |
| 6 | `0x142171ba0` | `egf::IBuiltinModelImpl::GetValueAsString` | - |
| 7 | `0x142172270` | `egf::IBuiltinModelImpl::SetValueByString` | - |
| 8 | `0x142172310` | `egf::IBuiltinModelImpl::SetValueByString` | - |
| 9 | `0x142171920` | `egf::IBuiltinModelImpl::GetPropertyCount` | - |
| 10 | `0x1421719c0` | `egf::IBuiltinModelImpl::GetPropertyKeys` | - |
| 11 | `0x142171880` | `egf::IBuiltinModelImpl::GetNextPropertyKey` | - |
| 12 | `0x142171ce0` | `egf::IBuiltinModelImpl::HasValue` | - |
| 13 | `0x142171df0` | `egf::IBuiltinModelImpl::RemoveValue` | - |
| 14 | `0x142171550` | `egf::IBuiltinModel::GetPropertyType` | - |
| 15 | `0x142171810` | `egf::IBuiltinModelImpl::GetDataType` | - |
| 16 | `0x142171530` | `egf::IBuiltinModel::Clone` | - |
| 17 | `0x142172070` | `egf::IBuiltinModelImpl::SerializeProperty` | - |
| 18 | `0x142171700` | `egf::IBuiltinModelImpl::AdvanceStream` | - |
| 19 | `0x142171450` | `egf::8IBuiltinModel` | - |

Vftable symbol(s): `??_7CPlaneReflectionSetting@@6BIBase@efd@@@`, `??_7CPlaneReflectionSetting@@6BIProperty@egf@@@`

## CPlatformEventHandler

**class** · size 0x8 (comment) · bases `CNMEventHandler` (source) · vftable `0x142f43d18` · source `src/ms2/client/ms2/nxman.h:24` · status full

RTTI `CPlatformEventHandler` · TD `0x143a918d8` · 1 RTTI vftables, 42 slots · 3 recovered slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMEventHandler` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 2 | own | `vfunc_2` | `0x14160d520` | `virtual void vfunc_2(void* pParam)` |

### Vftable `0x142f43d18` · subobject +0x0 · 42 slots

COL `0x1432abf40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415cba80` | `CNMEventHandler::vfunc_0` | yes |
| 1 | `0x1415cc350` | `CNMEventHandler::vfunc_1` | yes |
| 2 | `0x14160d520` | `CPlatformEventHandler::vfunc_2` | yes |
| 3 | `0x1415cc390` | `CNMEventHandler::vfunc_3` | - |
| 4 | `0x1415cc3b0` | `CNMEventHandler::vfunc_4` | - |
| 5 | `0x1415cc3d0` | `CNMEventHandler::vfunc_5` | - |
| 6 | `0x1415cc3f0` | `CNMEventHandler::vfunc_6` | - |
| 7 | `0x1415cc410` | `CNMEventHandler::vfunc_7` | - |
| 8 | `0x1415cc430` | `CNMEventHandler::vfunc_8` | - |
| 9 | `0x1415cc450` | `CNMEventHandler::vfunc_9` | - |
| 10 | `0x1415cc470` | `CNMEventHandler::vfunc_10` | - |
| 11 | `0x1415cc490` | `CNMEventHandler::vfunc_11` | - |
| 12 | `0x1415cc4b0` | `CNMEventHandler::vfunc_12` | - |
| 13 | `0x1415cc4d0` | `CNMEventHandler::vfunc_13` | - |
| 14 | `0x1415cc4f0` | `CNMEventHandler::vfunc_14` | - |
| 15 | `0x1415cc510` | `CNMEventHandler::vfunc_15` | - |
| 16 | `0x1415cc530` | `CNMEventHandler::vfunc_16` | - |
| 17 | `0x1415cc550` | `CNMEventHandler::vfunc_17` | - |
| 18 | `0x1415cc570` | `CNMEventHandler::vfunc_18` | - |
| 19 | `0x1415cc590` | `CNMEventHandler::vfunc_19` | - |
| 20 | `0x1415cc5b0` | `CNMEventHandler::vfunc_20` | - |
| 21 | `0x1415cc5d0` | `CNMEventHandler::vfunc_21` | - |
| 22 | `0x1415cc5f0` | `CNMEventHandler::vfunc_22` | - |
| 23 | `0x1415cc610` | `CNMEventHandler::vfunc_23` | - |
| 24 | `0x1415cc630` | `CNMEventHandler::vfunc_24` | - |
| 25 | `0x1415cc650` | `CNMEventHandler::vfunc_25` | - |
| 26 | `0x1415cc670` | `CNMEventHandler::vfunc_26` | - |
| 27 | `0x1415cc690` | `CNMEventHandler::vfunc_27` | - |
| 28 | `0x1415cc6b0` | `CNMEventHandler::vfunc_28` | - |
| 29 | `0x1415cc6d0` | `CNMEventHandler::vfunc_29` | - |
| 30 | `0x1415cc6f0` | `CNMEventHandler::vfunc_30` | - |
| 31 | `0x1415cc710` | `CNMEventHandler::vfunc_31` | - |
| 32 | `0x1415cc730` | `CNMEventHandler::vfunc_32` | - |
| 33 | `0x1415cc750` | `CNMEventHandler::vfunc_33` | - |
| 34 | `0x1415cc770` | `CNMEventHandler::vfunc_34` | - |
| 35 | `0x1415cc790` | `CNMEventHandler::vfunc_35` | - |
| 36 | `0x1415cc7b0` | `CNMEventHandler::vfunc_36` | - |
| 37 | `0x1415cc7d0` | `CNMEventHandler::vfunc_37` | - |
| 38 | `0x1415cc7f0` | `CNMEventHandler::vfunc_38` | - |
| 39 | `0x1415cc810` | `CNMEventHandler::vfunc_39` | - |
| 40 | `0x1415cc830` | `CNMEventHandler::vfunc_40` | - |
| 41 | `0x1415cc850` | `CNMEventHandler::vfunc_41` | - |

Vftable symbol(s): `??_7CPlatformEventHandler@@6B@`

## CPonyTailController

**class** · size 0x250 (pin) · bases `CItemCustomizeController` (source) · vftable `0x142f4e310` · source `src/ms2/client/ms2/ponytailphysxhelper.h:57` · status partial

RTTI `CPonyTailController` · TD `0x143a92d88` · 1 RTTI vftables, 42 slots · flags: rtti-vftables

> // ponytailphysxhelper.h - CPonyTailController (RTTI .?AVCPonyTailController@@, 0x250 bytes): the customize controller

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CItemCustomizeController` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xb8 | `float` | `m_fSensitivity` | drag speed (client<br>config) |
| +0xbc | `int` | `m_bBusy` | 1 once the parts are in<br>the rest pose |
| +0xc0 | `int` | `m_nValue` | the slider value (-1<br>none) |
| +0xc8 | `efd::SmartPointer<`<br>`NiSourceTexture>` | `m_kControlMap` | the "_control.dds" mask |
| +0xd0 | `Unk_PonyPart` | `m_kFirst` |  |
| +0x190 | `Unk_PonyPart` | `m_kSecond` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CPonyTailController` | `0x141691ad0` | `virtual`<br>`~CPonyTailController(`<br>`)` |
| 3 | own | `vfunc_3` | `0x141691b40` | `virtual int vfunc_3(`<br>`)` |
| 5 | own | `vfunc_5` | `0x141691d30` | `virtual void vfunc_5(`<br>`)` |
| 6 | own | `vfunc_6` | `0x141691de0` | `virtual void vfunc_6(`<br>`)` |
| 9 | own | `vfunc_9` | `0x141692850` | `virtual void vfunc_9(`<br>`int nIndex)` |
| 14 | own | `vfunc_14` | `0x1416925e0` | `virtual void vfunc_14(`<br>`float fValue)` |
| 17 | own | `vfunc_17` | `0x1416925c0` | `virtual int vfunc_17(`<br>`)` |
| 19 | own | `vfunc_19` | `0x1416923e0` | `virtual float`<br>`vfunc_19()` |
| 20 | own | `vfunc_20` | `0x141692410` | `virtual float`<br>`vfunc_20()` |
| 23 | own | `vfunc_23` | `0x141692440` | `virtual const`<br>`Unk_CustomizeRange*`<br>`vfunc_23()` |
| 25 | own | `vfunc_25` | `0x141692560` | `virtual void vfunc_25(`<br>`float* pfMin, float*`<br>`pfMax)` |
| 28 | own | `vfunc_28` | `0x141692a90` | `virtual void vfunc_28(`<br>`)` |
| 29 | own | `vfunc_29` | `0x1416929b0` | `virtual int vfunc_29(`<br>`)` |
| 30 | own | `vfunc_30` | `0x141692db0` | `virtual void vfunc_30(`<br>`const NiPoint3& kPos)` |
| 32 | own | `vfunc_32` | - | `virtual void vfunc_32(`<br>`const NiPoint3& kHit,`<br>`const NiPoint3&`<br>`kNormal, const`<br>`NiPoint2& kUV, float`<br>`fValue)` |
| 33 | own | `vfunc_33` | `0x141694380` | `virtual void vfunc_33(`<br>`)` |
| 37 | own | `vfunc_37` | `0x141692b60` | `virtual void vfunc_37(`<br>`)` |
| 40 | own | `vfunc_40` | `0x141692b40` | `virtual float`<br>`vfunc_40()` |

### Vftable `0x142f4e310` · subobject +0x0 · 42 slots

COL `0x1432aec40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141695ea0` | `CPonyTailController::~CPonyTailController` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x141695f00` | `CPonyTailController::GetRTTI` | - |
| 3 | `0x141691b40` | `CPonyTailController::vfunc_3` | yes |
| 4 | `0x1414111f0` | `CItemCustomizeController::vfunc_4` | yes |
| 5 | `0x141691d30` | `CPonyTailController::vfunc_5` | yes |
| 6 | `0x141691de0` | `CPonyTailController::vfunc_6` | yes |
| 7 | `0x141411340` | `CItemCustomizeController::vfunc_7` | yes |
| 8 | `0x1414113c0` | `CItemCustomizeController::vfunc_8` | yes |
| 9 | `0x141692850` | `CPonyTailController::vfunc_9` | yes |
| 10 | `0x140b02db0` | `CItemCustomizeController::vfunc_10` | - |
| 11 | `0x141411450` | `CItemCustomizeController::vfunc_11` | yes |
| 12 | `0x1414114c0` | `CItemCustomizeController::vfunc_12` | yes |
| 13 | `0x141411580` | `CItemCustomizeController::vfunc_13` | yes |
| 14 | `0x1416925e0` | `CPonyTailController::vfunc_14` | yes |
| 15 | `0x140b02d80` | `CItemCustomizeController::vfunc_15` | - |
| 16 | `0x140b02d60` | `CItemCustomizeController::vfunc_16` | - |
| 17 | `0x1416925c0` | `CPonyTailController::vfunc_17` | yes |
| 18 | `0x140b02bf0` | `CItemCustomizeController::vfunc_18` | - |
| 19 | `0x1416923e0` | `CPonyTailController::vfunc_19` | yes |
| 20 | `0x141692410` | `CPonyTailController::vfunc_20` | yes |
| 21 | `0x140b02c40` | `CItemCustomizeController::vfunc_21` | - |
| 22 | `0x140b02c60` | `CItemCustomizeController::vfunc_22` | - |
| 23 | `0x141692440` | `CPonyTailController::vfunc_23` | yes |
| 24 | `0x141411680` | `CItemCustomizeController::vfunc_24` | yes |
| 25 | `0x141692560` | `CPonyTailController::vfunc_25` | yes |
| 26 | `0x140b02d10` | `CItemCustomizeController::vfunc_26` | - |
| 27 | `0x140b02c00` | `CItemCustomizeController::vfunc_27` | - |
| 28 | `0x141692a90` | `CPonyTailController::vfunc_28` | yes |
| 29 | `0x1416929b0` | `CPonyTailController::vfunc_29` | yes |
| 30 | `0x141692db0` | `CPonyTailController::vfunc_30` | yes |
| 31 | `0x141413110` | `CItemCustomizeController::vfunc_31` | - |
| 32 | `0x141693210` | `CPonyTailController::vfunc_32` | yes |
| 33 | `0x141694380` | `CPonyTailController::vfunc_33` | yes |
| 34 | `0x141413130` | `CItemCustomizeController::vfunc_34` | - |
| 35 | `0x1414130e0` | `CItemCustomizeController::vfunc_35` | - |
| 36 | `0x1414130d0` | `CItemCustomizeController::vfunc_36` | - |
| 37 | `0x141692b60` | `CPonyTailController::vfunc_37` | yes |
| 38 | `0x141411b20` | `CItemCustomizeController::vfunc_38` | yes |
| 39 | `0x141412500` | `CItemCustomizeController::vfunc_39` | yes |
| 40 | `0x141692b40` | `CPonyTailController::vfunc_40` | yes |
| 41 | `0x1414126d0` | `CItemCustomizeController::vfunc_41` | yes |

Vftable symbol(s): `??_7CPonyTailController@@6B@`

## CPonyTailPhysXHelper

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/ponytailphysxhelper.h:111` · status stub

flags: size-unknown, no-fields

## CPortal

**class** · size 0x1b8 (pin) · bases `CPtred` (source) · vftable `0x142f4f4f8` · source `src/ms2/client/ms2/portal.h:40` · status partial

RTTI `CPortal` · TD `0x143a92f10` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // portal.h - CPortal (RTTI .?AVCPortal@@, CPtred, 0x1b8 bytes): the client-side object of one map portal (field portal,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `egf::EntityID` | `m_idEntity` |  |
| +0x20 | `int` | `m_nId` | portal / room id |
| - | `int` | `m_unk_24` |  |
| - | `int` | `m_unk_28` |  |
| +0x2c | `Vector3` | `m_pos2c` |  |
| +0x38 | `Vector3` | `m_pos38` |  |
| +0x44 | `Vector3` | `m_pos44` |  |
| +0x50 | `Unk_PortalBox` | `m_box` |  |
| +0x108 | `QuestMask` | `m_questMask` |  |
| +0x148 | `int` | `m_unk_148` | (string-table argument of<br>the tooltip) |
| - | `int` | `m_unk_14c` |  |
| - | `int` | `m_unk_150` |  |
| - | `int` | `m_unk_154` |  |
| - | `__int64` | `m_unk_158` |  |
| +0x160 | `int` | `m_nType` | portal type |
| +0x164 | `unsigned` | `m_nEndTime` | countdown target (0 =<br>none) |
| +0x168 | `CStringW` | `m_strTime` | last countdown text |
| +0x170 | `unsigned` | `m_nEventTime` | event deadline (0 = none) |
| +0x178 | `CStringW` | `m_strTip` | tooltip format argument |
| +0x180 | `CString` | `m_strImage` | theme image path |
| - | `int` | `m_unk_188` |  |
| - | `bool` | `m_b18c` |  |
| +0x190 | `CStringW` | `m_strFeature` | content switch names |
| +0x198 | `CStringW` | `m_strLocale` |  |
| +0x1a0 | `MS2Ptr<UIDebugTooltip>` | `m_tooltip` |  |
| +0x1b0 | `int` | `m_bFlash` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CPortal` | `0x14169b520` | `virtual ~CPortal()` |

### Vftable `0x142f4f4f8` · subobject +0x0 · 1 slots

COL `0x1432af000` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14169d5d0` | `CPortal::~CPortal` | yes |

Vftable symbol(s): `??_7CPortal@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:7183`, `src/ms2/client/ms2/worldservice_4.cpp:207`

## CPostEffect

**class** · size 0x38 (pin) · bases `CEffect` (source) · vftable `0x142e37980` · source `src/ms2/client/ms2/posteffectparam.h:41` · status full

RTTI `CPostEffect` · TD `0x143a77cf0` · 1 RTTI vftables, 13 slots · 13 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CEffect` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_nType` | param m_nType |
| +0x34 | `int` | `m_nId` | NextId() |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CPostEffect` | `0x140dbcfa0` | `virtual ~CPostEffect()` |
| 3 | own | `vfunc_3` | `0x140dbcfd0` | `virtual bool vfunc_3(const`<br>`CEffectParam* pParam,`<br>`Unk_EffectTarget* pTarget)` |
| 4 | own | `vfunc_4` | `0x140dbd400` | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | `0x140dbd440` | `virtual void vfunc_5()` |
| 7 | own | `vfunc_7` | `0x140dbd480` | `virtual void vfunc_7()` |
| 12 | own | `vfunc_12` | `0x140dbdc80` | `virtual int vfunc_12()` |

### Vftable `0x142e37980` · subobject +0x0 · 13 slots

COL `0x143273cb0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140dbdba0` | `CPostEffect::~CPostEffect` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x140dbdc90` | `CPostEffect::GetRTTI` | - |
| 3 | `0x140dbcfd0` | `CPostEffect::vfunc_3` | yes |
| 4 | `0x140dbd400` | `CPostEffect::vfunc_4` | yes |
| 5 | `0x140dbd440` | `CPostEffect::vfunc_5` | yes |
| 6 | `0x14119f1d0` | `CEffect::vfunc_6` | yes |
| 7 | `0x140dbd480` | `CPostEffect::vfunc_7` | yes |
| 8 | `0x14119f220` | `CEffect::vfunc_8` | yes |
| 9 | `0x14119f240` | `CEffect::vfunc_9` | yes |
| 10 | `0x14119f2f0` | `CEffect::vfunc_10` | yes |
| 11 | `0x14119f300` | `CEffect::vfunc_11` | yes |
| 12 | `0x140dbdc80` | `CPostEffect::vfunc_12` | yes |

Vftable symbol(s): `??_7CPostEffect@@6B@`

## CPostEffectParam

**class** · size 0x60 (pin) · bases `CEffectParam` (source) · vftable `0x142e37938` · source `src/ms2/client/ms2/posteffectparam.h:15` · status full

RTTI `CPostEffectParam` · TD `0x143a734f0` · 1 RTTI vftables, 8 slots · 8 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CEffectParam` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x48 | `bool` | `m_bUseFade` | "useFade" |
| +0x4c | `float` | `m_fFadeStartDuration` |  |
| +0x50 | `float` | `m_fFadeEndDuration` |  |
| +0x54 | `float` | `m_fHoldDuration` |  |
| +0x58 | `int` | `m_nFadeStartInterpolator` | 1 linear, 2/3 (strings<br>0x142e37850/54) = 1 |
| +0x5c | `int` | `m_nFadeEndInterpolator` | = 1 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x140dbcc40` | `virtual void vfunc_1(`<br>`Unk_140165cf0* pNode)` |
| 6 | own | `vfunc_6` | `0x140dbce60` | `virtual CEffectPtr vfunc_6()` |
| 7 | own | `vfunc_7` | `0x140dbcf00` | `virtual bool vfunc_7(`<br>`Unk_EffectTarget* p)` |

### Vftable `0x142e37938` · subobject +0x0 · 8 slots

COL `0x143273c88` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140dbdc00` | `CPostEffectParam::~CPostEffectParam` | - |
| 1 | `0x140dbcc40` | `CPostEffectParam::vfunc_1` | yes |
| 2 | `0x1411a03d0` | `CEffectParam::vfunc_2` | yes |
| 3 | `0x14119e920` | `CEffectParam::vfunc_3` | yes |
| 4 | `0x14119e930` | `CEffectParam::vfunc_4` | yes |
| 5 | `0x1411a0480` | `CEffectParam::vfunc_5` | yes |
| 6 | `0x140dbce60` | `CPostEffectParam::vfunc_6` | yes |
| 7 | `0x140dbcf00` | `CPostEffectParam::vfunc_7` | yes |

Vftable symbol(s): `??_7CPostEffectParam@@6B@`

## CPropSliderCtrl

**class** · size 0x108 (pin) · bases `CSliderCtrl` (source) · vftable `0x142f86060` · source `src/ms2/client/ms2/toolpropertygrid.h:49` · status partial

RTTI `CPropSliderCtrl` · TD `0x143a97300` · 1 RTTI vftables, 93 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CSliderCtrl` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `CWnd` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `CCmdTarget` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CObject` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xf8 | `COLORREF` | `m_clrBack` |  |
| +0x100 | `CSliderProp*` | `m_pProperty` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CPropSliderCtrl` | `0x141855690` | `virtual ~CPropSliderCtrl(`<br>`)` |

### Vftable `0x142f86060` · subobject +0x0 · 93 slots

COL `0x1432ba660` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142748c82` | `FUN_142748c82` | - |
| 1 | `0x141856b90` | `CPropSliderCtrl::~CPropSliderCtrl` | yes |
| 2 | `0x14098a6a0` | `CObject::Serialize` | - |
| 3 | `0x14098a3e0` | `CObject::AssertValid` | - |
| 4 | `0x14098a450` | `CObject::Dump` | - |
| 5 | `0x1427488fe` | `FUN_1427488fe` | - |
| 6 | `0x142748ae4` | `FUN_142748ae4` | - |
| 7 | `0x142748904` | `FUN_142748904` | - |
| 8 | `0x14274890a` | `FUN_14274890a` | - |
| 9 | `0x142748910` | `FUN_142748910` | - |
| 10 | `0x142748916` | `FUN_142748916` | - |
| 11 | `0x14274891c` | `FUN_14274891c` | - |
| 12 | `0x141855780` | `CPropSliderCtrl::GetMessageMap` | - |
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
| 66 | `0x14098a440` | `CWnd::DoDataExchange` | - |
| 67 | `0x14098a3f0` | `CWnd::BeginModalState` | - |
| 68 | `0x14098a460` | `CWnd::EndModalState` | - |
| 69 | `0x142748a72` | `FUN_142748a72` | - |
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
| 85 | `0x142748ad8` | `FUN_142748ad8` | - |
| 86 | `0x142748ade` | `FUN_142748ade` | - |
| 87 | `0x142748aea` | `FUN_142748aea` | - |
| 88 | `0x142748af0` | `FUN_142748af0` | - |
| 89 | `0x142748af6` | `FUN_142748af6` | - |
| 90 | `0x142748afc` | `FUN_142748afc` | - |
| 91 | `0x142748c88` | `FUN_142748c88` | - |
| 92 | `0x142748c8e` | `FUN_142748c8e` | - |

Vftable symbol(s): `??_7CPropSliderCtrl@@6B@`

## CProxyObject

**class** · size 0x148 (pin) · bases `GameObject` (source) · vftable `0x142f54c98` (base subobject) · source `src/ms2/client/ms2/proxyobject.h:15` · status partial

RTTI `CProxyObject` · TD `0x143a94348` · 2 RTTI vftables, 63 slots · flags: vtable-base-only, rtti-vftables

> // proxyobject.h - CProxyObject (efd RTTI "CProxyObject", class id 0x0620004b): a GameObject that stands for a map entity in the

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameObject` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 4 | `NiActorManager::`<br>`CallbackObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x140 | `CTwoCircleCollision*` | `m_pCollision` | owned |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CProxyObject` | `0x1416c2c60` | `virtual ~CProxyObject()` |
| 11 | own | `vfunc_11` | `0x1416c2d10` | `virtual int vfunc_11()` |
| 19 | own | `vfunc_19` | `0x1416c2d80` | `virtual void vfunc_19(efd::`<br>`Point3 kPos)` |
| 26 | own | `vfunc_26` | `0x1416c3ee0` | `virtual Unk_GoAttachment*`<br>`vfunc_26()` |

### Vftable `0x142f54c98` · subobject +0x0 · 57 slots

COL `0x1432b1698` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409f2f00` | `GameObject::DeleteThis` | - |
| 1 | `0x1409f2fe0` | `GameObject::IncRefCount` | yes |
| 2 | `0x1409f2ec0` | `GameObject::DecRefCount` | - |
| 3 | `0x1409f2fc0` | `GameObject::GetRefCount` | - |
| 4 | `0x1416c4d90` | `CProxyObject::TypeCast` | - |
| 5 | `0x1416c4d40` | `CProxyObject::TypeCast` | - |
| 6 | `0x1416c3ed0` | `CProxyObject::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x1416c3ce0` | `CProxyObject::~CProxyObject` | yes |
| 9 | `0x14123b8d0` | `GameObject::vfunc_9` | yes |
| 10 | `0x14123b970` | `GameObject::vfunc_10` | yes |
| 11 | `0x1416c2d10` | `CProxyObject::vfunc_11` | yes |
| 12 | `0x14123b9d0` | `GameObject::vfunc_12` | yes |
| 13 | `0x14123b9f0` | `GameObject::vfunc_13` | yes |
| 14 | `0x14123ba60` | `GameObject::vfunc_14` | yes |
| 15 | `0x14123bb10` | `GameObject::vfunc_15` | yes |
| 16 | `0x14123bb20` | `GameObject::vfunc_16` | yes |
| 17 | `0x14123bec0` | `GameObject::vfunc_17` | yes |
| 18 | `0x14123c120` | `GameObject::vfunc_18` | yes |
| 19 | `0x1416c2d80` | `CProxyObject::vfunc_19` | yes |
| 20 | `0x14123c1c0` | `GameObject::vfunc_20` | yes |
| 21 | `0x14123c1f0` | `GameObject::vfunc_21` | yes |
| 22 | `0x14123c3a0` | `GameObject::vfunc_22` | yes |
| 23 | `0x14123c5c0` | `GameObject::vfunc_23` | yes |
| 24 | `0x1409f3020` | `GameObject::vfunc_24` | - |
| 25 | `0x1409f2fb0` | `GameObject::vfunc_25` | - |
| 26 | `0x1416c3ee0` | `CProxyObject::vfunc_26` | yes |
| 27 | `0x14123c750` | `GameObject::vfunc_27` | yes |
| 28 | `0x14123c770` | `GameObject::vfunc_28` | yes |
| 29 | `0x14123c790` | `GameObject::vfunc_29` | yes |
| 30 | `0x14123c9f0` | `GameObject::vfunc_30` | yes |
| 31 | `0x14123cad0` | `GameObject::vfunc_31` | yes |
| 32 | `0x14123cb90` | `GameObject::vfunc_32` | yes |
| 33 | `0x14123cf10` | `GameObject::vfunc_33` | yes |
| 34 | `0x14123cfb0` | `GameObject::vfunc_34` | yes |
| 35 | `0x14123d040` | `GameObject::vfunc_35` | yes |
| 36 | `0x14123d0e0` | `GameObject::vfunc_36` | yes |
| 37 | `0x14123d220` | `GameObject::vfunc_37` | yes |
| 38 | `0x14123d250` | `GameObject::vfunc_38` | yes |
| 39 | `0x14123d640` | `GameObject::vfunc_39` | yes |
| 40 | `0x14123d650` | `GameObject::vfunc_40` | yes |
| 41 | `0x14123d750` | `GameObject::vfunc_41` | yes |
| 42 | `0x14123d6f0` | `GameObject::vfunc_42` | yes |
| 43 | `0x14123d9c0` | `GameObject::vfunc_43` | yes |
| 44 | `0x14123d9f0` | `GameObject::vfunc_44` | yes |
| 45 | `0x1409f3000` | `GameObject::vfunc_45` | - |
| 46 | `0x14123da30` | `GameObject::vfunc_46` | yes |
| 47 | `0x14123db10` | `GameObject::vfunc_47` | yes |
| 48 | `0x14123dc10` | `GameObject::vfunc_48` | yes |
| 49 | `0x14123dd00` | `GameObject::vfunc_49` | yes |
| 50 | `0x14123dd10` | `GameObject::vfunc_50` | yes |
| 51 | `0x14123de70` | `GameObject::vfunc_51` | yes |
| 52 | `0x14123dec0` | `GameObject::vfunc_52` | yes |
| 53 | `0x14123e1a0` | `GameObject::vfunc_53` | yes |
| 54 | `0x14123e220` | `GameObject::vfunc_54` | yes |
| 55 | `0x14123e450` | `GameObject::vfunc_55` | yes |
| 56 | `0x14123e3f0` | `GameObject::vfunc_56` | yes |

### Vftable `0x142f54e68` · subobject +0x8 · 6 slots

COL `0x1432b1730` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416c3c90` | `CProxyObject::~CProxyObject` | yes |
| 1 | `0x14123d5a0` | `GameObject::AnimActivated` | yes |
| 2 | `0x14123d5c0` | `GameObject::AnimDeactivated` | yes |
| 3 | `0x14123d5e0` | `GameObject::AnimCompleted` | yes |
| 4 | `0x14123d600` | `GameObject::TextKeyEvent` | yes |
| 5 | `0x14123d620` | `GameObject::EndOfSequence` | yes |

Vftable symbol(s): `??_7CProxyObject@@6BIBase@efd@@@`, `??_7CProxyObject@@6BCallbackObject@NiActorManager@@@`

## CPVPManager

**class** · size 0x108 (pin) · bases `TSingleton<CPVPManager>` (source) · vftable `0x142ecfdc0` · source `src/ms2/client/ms2/pvpmanager.h:141` · status partial

RTTI `CPVPManager` · TD `0x143a85400` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // pvpmanager.h - CPVPManager (RTTI .?AVCPVPManager@@, 0x108 bytes, TSingleton<CPVPManager>), the PvP manager singleton.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CPVPManager>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `Unk_PvpTimerBlock` | `m_timers` |  |
| +0x68 | `Unk_PvpEntryBlock` | `m_entries` |  |
| +0xc8 | `CPvpRankDuelComponent` | `m_rankDuel` |  |
| +0x100 | `int` | `m_nState` |  |
| +0x104 | `int` | `m_nSelection` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CPVPManager` | `0x141280be0` | `virtual ~CPVPManager()`<br>`noexcept` |

### Vftable `0x142ecfdc0` · subobject +0x0 · 1 slots

COL `0x14328e740` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141281860` | `CPVPManager::~CPVPManager` | yes |

Vftable symbol(s): `??_7CPVPManager@@6B@`

## CQuest

**class** · size 0x78 (pin) · bases `CPtred`, `CQuestCommon` (source) · vftable `0x142f554e0` (base subobject) · source `src/ms2/client/ms2/questmanager_1.h:27` · status partial

RTTI `CQuest` · TD `0x143a76548` · 2 RTTI vftables, 31 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CQuestCommon` | 24 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `int` | `m_state` |  |
| +0x28 | `MS2Ptr<CQuestData>` | `m_data` |  |
| +0x38 | `ATL::CAtlArray<__int64, ATL::`<br>`CElementTraits<__int64> >` | `m_progress` |  |
| - | `__int64 m_startTime,` | `m_completeTime` |  |
| +0x70 | `int m_68, m_trackingState,` | `m_trackedValue` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CQuest` | - | `virtual ~CQuest()` |
| 1 | own | `Init` | - | `virtual int Init(int id, int`<br>`state)` |
| 2 | own | `GetFlag` | - | `virtual unsigned char GetFlag(`<br>`)` |
| 3 | own | `GetTrackingState` | - | `virtual int GetTrackingState(`<br>`)` |
| 4 | own | `FUN_140d73960` | - | `virtual void FUN_140d73960()` |
| 5 | own | `FUN_140d73950` | - | `virtual void FUN_140d73950()` |
| 6 | own | `FUN_140d73970` | - | `virtual int FUN_140d73970()` |
| 7 | own | `FUN_140d738e0` | - | `virtual void FUN_140d738e0()` |
| 8 | own | `FUN_140d738c0` | - | `virtual int FUN_140d738c0()` |
| 9 | own | `FUN_140d738d0` | - | `virtual int FUN_140d738d0()` |
| 10 | own | `ShowProgress` | - | `virtual void ShowProgress(int`<br>`index)` |
| 11 | own | `PlayAcceptSound` | - | `virtual void PlayAcceptSound(`<br>`)` |
| 12 | own | `PlayProgressSound` | - | `virtual void PlayProgressSound(`<br>`)` |
| 13 | own | `PlayRewardSound` | - | `virtual void PlayRewardSound(`<br>`)` |
| 14 | own | `ShowRewards` | - | `virtual void ShowRewards(int`<br>`reward)` |
| 15 | own | `GetQuestType` | - | `virtual int GetQuestType() =`<br>`0` |
| 16 | own | `DecodeStart` | - | `virtual void DecodeStart(`<br>`CInPacket& packet)` |
| 17 | own | `DecodeProgress` | - | `virtual void DecodeProgress(`<br>`CInPacket& packet)` |
| 18 | own | `Complete` | - | `virtual void Complete(`<br>`CInPacket& packet)` |
| 19 | own | `ShowExpired` | - | `virtual void ShowExpired()` |

### Vftable `0x142f554e0` · subobject +0x0 · 20 slots

COL `0x1432b17e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416c7e70` | `CQuest::~CQuest` | yes |
| 1 | `0x1416c6510` | `CQuest::Init` | yes |
| 2 | `0x1416c6610` | `CQuest::GetFlag` | yes |
| 3 | `0x1416c6b70` | `CQuest::GetTrackingState` | yes |
| 4 | `0x140d73960` | `CQuest::FUN_140d73960` | yes |
| 5 | `0x140d73950` | `CQuest::FUN_140d73950` | yes |
| 6 | `0x140d73970` | `CQuest::FUN_140d73970` | yes |
| 7 | `0x140d738e0` | `CQuest::FUN_140d738e0` | yes |
| 8 | `0x140d738c0` | `CQuest::FUN_140d738c0` | yes |
| 9 | `0x140d738d0` | `CQuest::FUN_140d738d0` | yes |
| 10 | `0x1416c6ec0` | `CQuest::ShowProgress` | yes |
| 11 | `0x1416c7130` | `CQuest::PlayAcceptSound` | yes |
| 12 | `0x1416c71d0` | `CQuest::PlayProgressSound` | yes |
| 13 | `0x1416c7270` | `CQuest::PlayRewardSound` | yes |
| 14 | `0x1416c7310` | `CQuest::ShowRewards` | yes |
| 15 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 16 | `0x1416c7960` | `CQuest::DecodeStart` | yes |
| 17 | `0x1416c7a60` | `CQuest::DecodeProgress` | yes |
| 18 | `0x1416c7bd0` | `CQuest::Complete` | yes |
| 19 | `0x1416c7c40` | `CQuest::ShowExpired` | yes |

### Vftable `0x142f55588` · subobject +0x18 · 11 slots

COL `0x1432b1810` · cdOffset 0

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

Vftable symbol(s): `??_7CQuest@@6BCPtred@@@`, `??_7CQuest@@6BCQuestCommon@@@`

*Other unit-local views:* `src/ms2/client/ms2/uiminimapentity.cpp:218`

## CQuestAcceptCinematicComponent

**class** · size 0x38 (scan) · bases `CCinematicComponent` (source) · vftable `0x142ea6b40` · source `src/ms2/client/ms2/cinematiccomponent.h:108` · status partial

RTTI `CQuestAcceptCinematicComponent` · TD `0x143a81fe8` · 1 RTTI vftables, 6 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CCinematicComponent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CQuestAcceptCinematicComponent` | `0x14107e830` | `virtual`<br>`~CQuestAcceptCinematicComponent(`<br>`)` |
| 2 | own | `vfunc_2` | `0x14107e860` | `virtual int vfunc_2(`<br>`int nMsg)` |
| 3 | own | `vfunc_3` | `0x141082e00` | `virtual int vfunc_3(`<br>`)` |
| 5 | own | `vfunc_5` | `0x14107ebd0` | `virtual void vfunc_5(`<br>`ASObj& obj)` |

### Vftable `0x142ea6b40` · subobject +0x0 · 6 slots

COL `0x143286be8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141082900` | `CQuestAcceptCinematicComponent::`<br>`~CQuestAcceptCinematicComponent` | yes |
| 1 | `0x141083070` | `CCinematicComponent::vfunc_1` | yes |
| 2 | `0x14107e860` | `CQuestAcceptCinematicComponent::vfunc_2` | yes |
| 3 | `0x141082e00` | `CQuestAcceptCinematicComponent::vfunc_3` | yes |
| 4 | `0x1410830c0` | `CCinematicComponent::vfunc_4` | yes |
| 5 | `0x14107ebd0` | `CQuestAcceptCinematicComponent::vfunc_5` | yes |

Vftable symbol(s): `??_7CQuestAcceptCinematicComponent@@6B@`

## CQuestCommon

**class** · size 0x8 (pin) · vftable `0x142f55480` · source `src/ms2/client/ms2/questmanager_1.h:8` · status partial

RTTI `CQuestCommon` · TD `0x143a76568` · 1 RTTI vftables, 11 slots · flags: no-fields, rtti-vftables

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetData` | - | `virtual MS2Ptr<CQuestData>`<br>`GetData() = 0` |
| 1 | own | `IsComplete` | - | `virtual int IsComplete() const = 0` |
| 2 | own | `IsActive` | - | `virtual int IsActive() = 0` |
| 3 | own | `IsRewarded` | - | `virtual int IsRewarded() = 0` |
| 4 | own | `GetStartTime` | - | `virtual __int64 GetStartTime() =`<br>`0` |
| 5 | own | `FUN_1407441f0` | - | `virtual int FUN_1407441f0(int`<br>`field)` |
| 6 | own | `FUN_1407443e0` | - | `virtual int FUN_1407443e0(int`<br>`field)` |
| 7 | own | `FUN_140744670` | - | `virtual int FUN_140744670(int`<br>`field)` |
| 8 | own | `FUN_1407447c0` | - | `virtual int FUN_1407447c0()` |
| 9 | own | `FUN_1407448a0` | - | `virtual __int64 FUN_1407448a0()` |
| 10 | own | `FUN_140744b90` | - | `virtual int FUN_140744b90(int`<br>`field)` |

### Vftable `0x142f55480` · subobject +0x0 · 11 slots

COL `0x1432b1838` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 4 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 5 | `0x1407441f0` | `CQuestCommon::FUN_1407441f0` | yes |
| 6 | `0x1407443e0` | `CQuestCommon::FUN_1407443e0` | yes |
| 7 | `0x140744670` | `CQuestCommon::FUN_140744670` | yes |
| 8 | `0x1407447c0` | `CQuestCommon::FUN_1407447c0` | yes |
| 9 | `0x1407448a0` | `CQuestCommon::FUN_1407448a0` | yes |
| 10 | `0x140744b90` | `CQuestCommon::FUN_140744b90` | yes |

Vftable symbol(s): `??_7CQuestCommon@@6B@`

## CQuestCompleteCinematicComponent

**class** · size 0x38 (scan) · bases `CCinematicComponent` (source) · vftable `0x142ea6bb0` · source `src/ms2/client/ms2/cinematiccomponent.h:129` · status partial

RTTI `CQuestCompleteCinematicComponent` · TD `0x143a82058` · 1 RTTI vftables, 6 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CCinematicComponent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CQuestCompleteCinematicComponent` | `0x14107efd0` | `virtual`<br>`~CQuestCompleteCinematicComponent(`<br>`)` |
| 2 | own | `vfunc_2` | `0x14107f000` | `virtual int vfunc_2(`<br>`int nMsg)` |
| 3 | own | `vfunc_3` | `0x141082e10` | `virtual int vfunc_3(`<br>`)` |
| 5 | own | `vfunc_5` | `0x14107f270` | `virtual void vfunc_5(`<br>`ASObj& obj)` |

### Vftable `0x142ea6bb0` · subobject +0x0 · 6 slots

COL `0x143286d00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141082940` | `CQuestCompleteCinematicComponent::`<br>`~CQuestCompleteCinematicComponent` | yes |
| 1 | `0x141083070` | `CCinematicComponent::vfunc_1` | yes |
| 2 | `0x14107f000` | `CQuestCompleteCinematicComponent::vfunc_2` | yes |
| 3 | `0x141082e10` | `CQuestCompleteCinematicComponent::vfunc_3` | yes |
| 4 | `0x1410830c0` | `CCinematicComponent::vfunc_4` | yes |
| 5 | `0x14107f270` | `CQuestCompleteCinematicComponent::vfunc_5` | yes |

Vftable symbol(s): `??_7CQuestCompleteCinematicComponent@@6B@`

## CQuestManager

**class** · size 0x270 (pin) · bases `TSingleton<CQuestManager>`, `UIItemEventListener`, `CQuestManagerCommon` (source) · vftable `0x142f57498` (base subobject) · source `src/ms2/client/ms2/questmanager_2.h:58` · status partial

RTTI `CQuestManager` · TD `0x143a94540` · 3 RTTI vftables, 61 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CQuestManager>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `UIItemEventListener` | 8 | -1 | 0 | 0 | 64 | yes |
| 3 | `CQuestManagerCommon` | 16 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `QuestMap m_quests20,`<br>`m_quests50, m_quests80,` | `m_questsb0` |  |
| +0x140 | `QuestMap m_questse0,`<br>`m_quests110,` | `m_quests140` |  |
| +0x170 | `int` | `m_levelDirty` | +170 |
| - | `int` | `m_availableDirty` | +174 |
| - | `int` | `m_field178` |  |
| - | `int` | `m_itemsDirty` | +17c |
| - | `int` | `m_field180` |  |
| - | `int` | `m_group` | +184 |
| - | `int` | `m_refreshCount` | +188 |
| - | `int` | `m_targetObject` | +18c |
| - | `int` | `m_field190` |  |
| +0x194 | `unsigned` | `m_requestTick` | +194 |
| - | `Unk_IntervalTimer` | `m_counter198` |  |
| +0x1a0 | `ATL::CAtlArray<`<br>`unsigned>` | `m_pinnedQuests` | +1a0 |
| +0x1c0 | `ATL::CAtlMap<int,`<br>`int>` | `m_dailyCounts` | +1c0 |
| +0x208 | `ATL::CAtlMap<int,`<br>`int>` | `m_weeklyCounts` | +208 |
| +0x250 | `std::map<unsigned,`<br>`std::set<unsigned`<br>`__int64>>` | `m_targets250` | key unsigned: the exe<br>tree calls<br>less<unsigned> |
| +0x260 | `std::map<int, MS2Ptr<`<br>`CQuest>>` | `m_quests260` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CQuestManager` | - | `virtual ~CQuestManager()` |
| 1 | own | `vfunc_1` | - | `virtual int vfunc_1(int, int)` |

### Vftable `0x142f57498` · subobject +0x0 · 2 slots

COL `0x1432b19d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416dd110` | `CQuestManager::~CQuestManager` | yes |
| 1 | `0x1416c9e10` | `CQuestManager::vfunc_1` | yes |

### Vftable `0x142f574b0` · subobject +0x8 · 35 slots

COL `0x1432b1ad8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416dcf04` | `CQuestManager::~CQuestManager` | yes |
| 1 | `0x1419cad60` | `UIItemEventListener::vfunc_il1` | yes |
| 2 | `0x1416ca310` | `CQuestManager::vfunc_2` | - |
| 3 | `0x1416ca340` | `CQuestManager::vfunc_3` | - |
| 4 | `0x1416ca370` | `CQuestManager::vfunc_4` | - |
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
| 21 | `0x1416ca3a0` | `CQuestManager::vfunc_21` | - |
| 22 | `0x1416ca3d0` | `CQuestManager::vfunc_22` | - |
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
| 33 | `0x1416ca400` | `CQuestManager::vfunc_33` | - |
| 34 | `0x140be5400` | `UIItemEventListener::vfunc_34` | - |

### Vftable `0x142f575d0` · subobject +0x10 · 24 slots

COL `0x1432b1b00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416c9810` | `CQuestManager::vfunc_o10_0` | - |
| 1 | `0x1416c9760` | `CQuestManager::vfunc_o10_1` | - |
| 2 | `0x1416c9850` | `CQuestManager::vfunc_o10_2` | - |
| 3 | `0x1416ca1c0` | `CQuestManager::vfunc_o10_3` | - |
| 4 | `0x1416c98a0` | `CQuestManager::vfunc_o10_4` | - |
| 5 | `0x1416c98f0` | `CQuestManager::vfunc_o10_5` | - |
| 6 | `0x1416c99a0` | `CQuestManager::vfunc_o10_6` | - |
| 7 | `0x1416c99e0` | `CQuestManager::vfunc_o10_7` | - |
| 8 | `0x1416c9b90` | `CQuestManager::vfunc_o10_8` | - |
| 9 | `0x1416c9a20` | `CQuestManager::vfunc_o10_9` | - |
| 10 | `0x1416c9a50` | `CQuestManager::vfunc_o10_10` | - |
| 11 | `0x1416c9a80` | `CQuestManager::vfunc_o10_11` | - |
| 12 | `0x1416c9ab0` | `CQuestManager::vfunc_o10_12` | - |
| 13 | `0x1416c9bd0` | `CQuestManager::vfunc_o10_13` | - |
| 14 | `0x1416c9c10` | `CQuestManager::vfunc_o10_14` | - |
| 15 | `0x1416c9c70` | `CQuestManager::vfunc_o10_15` | - |
| 16 | `0x1416c9ce0` | `CQuestManager::vfunc_o10_16` | - |
| 17 | `0x1416c9d10` | `CQuestManager::vfunc_o10_17` | - |
| 18 | `0x1416c9da0` | `CQuestManager::vfunc_o10_18` | - |
| 19 | `0x1416c9dd0` | `CQuestManager::vfunc_o10_19` | - |
| 20 | `0x1416ca250` | `CQuestManager::vfunc_o10_20` | - |
| 21 | `0x140744d40` | `CQuestManagerCommon::vfunc_o10_21` | yes |
| 22 | `0x1416ca2a0` | `CQuestManager::vfunc_o10_22` | - |
| 23 | `0x1416ca2c0` | `CQuestManager::vfunc_o10_23` | - |

Vftable symbol(s): `??_7CQuestManager@@6B?$TSingleton@VCQuestManager@@@@@`, `??_7CQuestManager@@6BUIItemEventListener@@@`, `??_7CQuestManager@@6BCQuestManagerCommon@@@`

## CQuestProgressCinematicComponent

**class** · size 0x40 (scan) · bases `CCloseCinematicComponent` (source) · vftable `0x142ea6b78` · source `src/ms2/client/ms2/cinematiccomponent.h:120` · status partial

RTTI `CQuestProgressCinematicComponent` · TD `0x143a82020` · 1 RTTI vftables, 6 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CCloseCinematicComponent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `CCinematicComponent` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CQuestProgressCinematicComponent` | `0x14107ee30` | `virtual`<br>`~CQuestProgressCinematicComponent(`<br>`)` |
| 2 | own | `vfunc_2` | `0x14107ee60` | `virtual int vfunc_2(`<br>`int nMsg)` |
| 3 | own | `vfunc_3` | `0x141082e20` | `virtual int vfunc_3(`<br>`)` |

### Vftable `0x142ea6b78` · subobject +0x0 · 6 slots

COL `0x143286c70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141082980` | `CQuestProgressCinematicComponent::`<br>`~CQuestProgressCinematicComponent` | yes |
| 1 | `0x141083070` | `CCinematicComponent::vfunc_1` | yes |
| 2 | `0x14107ee60` | `CQuestProgressCinematicComponent::vfunc_2` | yes |
| 3 | `0x141082e20` | `CQuestProgressCinematicComponent::vfunc_3` | yes |
| 4 | `0x1410830c0` | `CCinematicComponent::vfunc_4` | yes |
| 5 | `0x14107e480` | `CCloseCinematicComponent::vfunc_5` | yes |

Vftable symbol(s): `??_7CQuestProgressCinematicComponent@@6B@`

## CQuestUIData

**class** · size 0x90 (pin) · bases `CPtred`, `CValidData<CQuestUIData>` (source) · vftable `0x142f58518` (base subobject) · source `src/ms2/client/ms2/questuidata.h:18` · status partial

RTTI `CQuestUIData` · TD `0x143a946b0` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // questuidata.h - CQuestUIData (RTTI, 0x90 bytes) and CChapterUIData (RTTI, 0x38 bytes): the quest / chapter texts

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CQuestUIData>` | 24 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` |  |
| +0x20 | `int` | `m_nQuestId` | "questID" |
| +0x28 | `CStringW` | `m_strName` | "name" |
| +0x30 | `CStringW` | `m_strSummary` | "name" (second copy, the<br>mission summary) |
| +0x38 | `CStringW` | `m_strDesc` | "desc" |
| +0x40 | `CStringW` | `m_strComplete` | "complete" |
| +0x48 | `ATL::CAtlArray<`<br>`CStringW>` | `m_manual` | "manual" (per condition,<br>'\|' separated) |
| +0x68 | `ATL::CAtlArray<int>` | `m_counts` | "count" (per condition,<br>'\|' separated) |
| +0x88 | `CStringW` | `m_strDescFameUI` | "descFameUI" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CQuestUIData` | `0x1416e4270` | `virtual ~CQuestUIData()` |

### Vftable `0x142f58518` · subobject +0x0 · 1 slots

COL `0x1432b1f40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416e8e40` | `CQuestUIData::~CQuestUIData` | yes |

### Vftable `0x142f58528` · subobject +0x18 · 1 slots

COL `0x1432b2040` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416e8cec` | `CQuestUIData::~CQuestUIData` | yes |

Vftable symbol(s): `??_7CQuestUIData@@6BCPtred@@@`, `??_7CQuestUIData@@6B?$CValidData@VCQuestUIData@@@@@`

## CRandomEffect

**class** · size 0x38 (pin) · bases `CEffect` (source) · vftable `0x142f590f0` · source `src/ms2/client/ms2/randomeffectparam.h:89` · status full

RTTI `CRandomEffect` · TD `0x143a94878` · 1 RTTI vftables, 13 slots · 13 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CEffect` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `CEffectPtr` | `m_spEffect` | the chosen child effect |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CRandomEffect` | `0x1416f48a0` | `virtual ~CRandomEffect()` |
| 3 | own | `vfunc_3` | `0x1416f48e0` | `virtual bool vfunc_3(const`<br>`CEffectParam* pParam,`<br>`Unk_EffectTarget* pTarget)` |
| 5 | own | `vfunc_5` | `0x1416f4ba0` | `virtual void vfunc_5()` |
| 7 | own | `vfunc_7` | `0x1416f4be0` | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | `0x1416f4c20` | `virtual int vfunc_8(void*`<br>`p)` |
| 9 | own | `vfunc_9` | `0x1416f4b60` | `virtual bool vfunc_9()` |
| 10 | own | `vfunc_10` | `0x1416f4c70` | `virtual void vfunc_10(bool`<br>`b)` |
| 12 | own | `vfunc_12` | `0x1416f4cc0` | `virtual int vfunc_12()` |

### Vftable `0x142f590f0` · subobject +0x0 · 13 slots

COL `0x1432b2580` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416f5040` | `CRandomEffect::~CRandomEffect` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x1416f5240` | `CRandomEffect::GetRTTI` | - |
| 3 | `0x1416f48e0` | `CRandomEffect::vfunc_3` | yes |
| 4 | `0x14119f190` | `CEffect::vfunc_4` | yes |
| 5 | `0x1416f4ba0` | `CRandomEffect::vfunc_5` | yes |
| 6 | `0x14119f1d0` | `CEffect::vfunc_6` | yes |
| 7 | `0x1416f4be0` | `CRandomEffect::vfunc_7` | yes |
| 8 | `0x1416f4c20` | `CRandomEffect::vfunc_8` | yes |
| 9 | `0x1416f4b60` | `CRandomEffect::vfunc_9` | yes |
| 10 | `0x1416f4c70` | `CRandomEffect::vfunc_10` | yes |
| 11 | `0x14119f300` | `CEffect::vfunc_11` | yes |
| 12 | `0x1416f4cc0` | `CRandomEffect::vfunc_12` | yes |

Vftable symbol(s): `??_7CRandomEffect@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1400fedb0_randomeffectheaderstatics.cpp:21`

## CRandomEffectParam

**class** · size 0x88 (pin) · bases `CEffectParam` (source) · vftable `0x142f590a8` · source `src/ms2/client/ms2/randomeffectparam.h:72` · status full

RTTI `CRandomEffectParam` · TD `0x143a94848` · 1 RTTI vftables, 8 slots · 8 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CEffectParam` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x48 | `ATL::CAtlArray<`<br>`CEffectParamPtr>` | `m_arrEffects` | child effect params |
| +0x68 | `ATL::CAtlArray<DWORD>` | `m_arrWeights` | "prob" (comma list;<br>missing = 0) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x1416f4540` | `virtual void vfunc_1(`<br>`Unk_140165cf0* pNode)` |
| 2 | own | `vfunc_2` | `0x1416f4640` | `virtual bool vfunc_2()` |
| 5 | own | `vfunc_5` | `0x1416f46c0` | `virtual bool vfunc_5(int n)` |
| 6 | own | `vfunc_6` | `0x1416f47b0` | `virtual CEffectPtr vfunc_6()` |

### Vftable `0x142f590a8` · subobject +0x0 · 8 slots

COL `0x1432b24f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416f50a0` | `CRandomEffectParam::~CRandomEffectParam` | - |
| 1 | `0x1416f4540` | `CRandomEffectParam::vfunc_1` | yes |
| 2 | `0x1416f4640` | `CRandomEffectParam::vfunc_2` | yes |
| 3 | `0x14119e920` | `CEffectParam::vfunc_3` | yes |
| 4 | `0x14119e930` | `CEffectParam::vfunc_4` | yes |
| 5 | `0x1416f46c0` | `CRandomEffectParam::vfunc_5` | yes |
| 6 | `0x1416f47b0` | `CRandomEffectParam::vfunc_6` | yes |
| 7 | `0x14119e940` | `CEffectParam::vfunc_7` | yes |

Vftable symbol(s): `??_7CRandomEffectParam@@6B@`

## CRandomTargetEffect

**class** · size 0x38 (scan) · bases `CPtred` (source) · vftable `0x142dcfec8` · source `src/ms2/client/ms2/randomtargeteffect.h:14` · status full

RTTI `CRandomTargetEffect` · TD `0x143a6bda8` · 1 RTTI vftables, 1 slots · 1 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `void*` | `m_pOwner` | the target game object |
| +0x20 | `int` | `m_nEffectId` | effect-manager handle, 0 = none |
| +0x28 | `NiNodePtr` | `m_spNode` | attached NiNode |
| +0x30 | `float` | `m_fScale` | (1.0) |
| +0x34 | `bool` | `m_bVisible` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CRandomTargetEffect` | `0x140aaae40` | `virtual`<br>`~CRandomTargetEffect(`<br>`)` |

### Vftable `0x142dcfec8` · subobject +0x0 · 1 slots

COL `0x14325c080` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140aac460` | `CRandomTargetEffect::~CRandomTargetEffect` | yes |

Vftable symbol(s): `??_7CRandomTargetEffect@@6B@`

## CRandomTargetEffectController

**class** · size 0x78 (scan) · bases `CPtred` (source) · vftable `0x142dcfed8` · source `src/ms2/client/ms2/randomtargeteffect.h:52` · status full

RTTI `CRandomTargetEffectController` · TD `0x143a6bdd8` · 1 RTTI vftables, 1 slots · 1 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CAtlArray<unsigned>` | `m_aIdsA` |  |
| +0x38 | `CString` | `m_strEffectA` |  |
| +0x40 | `CAtlArray<unsigned>` | `m_aIdsB` |  |
| +0x60 | `CString` | `m_strEffectB` |  |
| +0x68 | `unsigned` | `m_nTick` |  |
| +0x6c | `bool` | `m_bToggle` |  |
| +0x70 | `unsigned` | `m_nIndex` |  |
| +0x74 | `int` | `m_nMode` | 0 idle, 1 sequence, 2 flicker |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CRandomTargetEffectController` | `0x140aab4b0` | `virtual`<br>`~CRandomTargetEffectController(`<br>`)` |

### Vftable `0x142dcfed8` · subobject +0x0 · 1 slots

COL `0x14325c100` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140aac4a0` | `CRandomTargetEffectController::`<br>`~CRandomTargetEffectController` | yes |

Vftable symbol(s): `??_7CRandomTargetEffectController@@6B@`

## CReactor

**class** · size 0x1e0 (pin) · bases `GameObject` (source) · vftable `0x142de2ea0` (base subobject) · source `src/ms2/client/ms2/reactor.h:16` · status partial

RTTI `CReactor` · TD `0x143a6e518` · 2 RTTI vftables, 63 slots · flags: vtable-base-only, rtti-vftables

> // reactor.h - CReactor (efd RTTI "CReactor", class id 0x0620007e): a GameObject that is one world reactor (a field

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameObject` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 4 | `NiActorManager::`<br>`CallbackObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x140 | `int` | `m_nStateIdx` |  |
| +0x148 | `CString` | `m_strName` | server-sent name |
| +0x150 | `__int64` | `m_n150` |  |
| +0x158 | `unsigned __int64` | `m_n158` |  |
| +0x160 | `MS2Ptr<ReactorData>` | `m_spData` |  |
| +0x170 | `ATL::CAtlList<CString>` | `m_listAnims` | animation queue |
| +0x1a0 | `std::set<unsigned`<br>`__int64>` | `m_setPlayers` | players that already used<br>it |
| +0x1b0 | `ATL::CRBMap<CString,`<br>`int>` | `m_mapEffects` | effect name -> effect<br>handle |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CReactor` | `0x140b789c0` | `virtual ~CReactor()` |
| 1 | own | `EndOfSequence` | `0x140b7a1b0` | `virtual void EndOfSequence(`<br>`NiActorManager* pkManager,`<br>`NiActorManager::SequenceID`<br>`eSequenceID,`<br>`NiControllerSequence* pkSeq,`<br>`float fEventTime)` |
| 9 | own | `vfunc_9` | `0x140b7a160` | `virtual void vfunc_9(void*`<br>`p)` |
| 53 | own | `vfunc_53` | `0x140b7a120` | `virtual void vfunc_53(float`<br>`f)` |

### Vftable `0x142de2ea0` · subobject +0x0 · 57 slots

COL `0x143262358` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409f2f00` | `GameObject::DeleteThis` | - |
| 1 | `0x1409f2fe0` | `GameObject::IncRefCount` | yes |
| 2 | `0x1409f2ec0` | `GameObject::DecRefCount` | - |
| 3 | `0x1409f2fc0` | `GameObject::GetRefCount` | - |
| 4 | `0x140b7e520` | `CReactor::TypeCast` | - |
| 5 | `0x140b7e4d0` | `CReactor::TypeCast` | - |
| 6 | `0x140b7cc30` | `CReactor::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x140b7c9d0` | `CReactor::~CReactor` | yes |
| 9 | `0x140b7a160` | `CReactor::vfunc_9` | yes |
| 10 | `0x14123b970` | `GameObject::vfunc_10` | yes |
| 11 | `0x14123b9b0` | `GameObject::vfunc_11` | yes |
| 12 | `0x14123b9d0` | `GameObject::vfunc_12` | yes |
| 13 | `0x14123b9f0` | `GameObject::vfunc_13` | yes |
| 14 | `0x14123ba60` | `GameObject::vfunc_14` | yes |
| 15 | `0x14123bb10` | `GameObject::vfunc_15` | yes |
| 16 | `0x14123bb20` | `GameObject::vfunc_16` | yes |
| 17 | `0x14123bec0` | `GameObject::vfunc_17` | yes |
| 18 | `0x14123c120` | `GameObject::vfunc_18` | yes |
| 19 | `0x14123c150` | `GameObject::vfunc_19` | yes |
| 20 | `0x14123c1c0` | `GameObject::vfunc_20` | yes |
| 21 | `0x14123c1f0` | `GameObject::vfunc_21` | yes |
| 22 | `0x14123c3a0` | `GameObject::vfunc_22` | yes |
| 23 | `0x14123c5c0` | `GameObject::vfunc_23` | yes |
| 24 | `0x1409f3020` | `GameObject::vfunc_24` | - |
| 25 | `0x1409f2fb0` | `GameObject::vfunc_25` | - |
| 26 | `0x14123c740` | `GameObject::vfunc_26` | yes |
| 27 | `0x14123c750` | `GameObject::vfunc_27` | yes |
| 28 | `0x14123c770` | `GameObject::vfunc_28` | yes |
| 29 | `0x14123c790` | `GameObject::vfunc_29` | yes |
| 30 | `0x14123c9f0` | `GameObject::vfunc_30` | yes |
| 31 | `0x14123cad0` | `GameObject::vfunc_31` | yes |
| 32 | `0x14123cb90` | `GameObject::vfunc_32` | yes |
| 33 | `0x14123cf10` | `GameObject::vfunc_33` | yes |
| 34 | `0x14123cfb0` | `GameObject::vfunc_34` | yes |
| 35 | `0x14123d040` | `GameObject::vfunc_35` | yes |
| 36 | `0x14123d0e0` | `GameObject::vfunc_36` | yes |
| 37 | `0x14123d220` | `GameObject::vfunc_37` | yes |
| 38 | `0x14123d250` | `GameObject::vfunc_38` | yes |
| 39 | `0x14123d640` | `GameObject::vfunc_39` | yes |
| 40 | `0x14123d650` | `GameObject::vfunc_40` | yes |
| 41 | `0x14123d750` | `GameObject::vfunc_41` | yes |
| 42 | `0x14123d6f0` | `GameObject::vfunc_42` | yes |
| 43 | `0x14123d9c0` | `GameObject::vfunc_43` | yes |
| 44 | `0x14123d9f0` | `GameObject::vfunc_44` | yes |
| 45 | `0x1409f3000` | `GameObject::vfunc_45` | - |
| 46 | `0x14123da30` | `GameObject::vfunc_46` | yes |
| 47 | `0x14123db10` | `GameObject::vfunc_47` | yes |
| 48 | `0x14123dc10` | `GameObject::vfunc_48` | yes |
| 49 | `0x14123dd00` | `GameObject::vfunc_49` | yes |
| 50 | `0x14123dd10` | `GameObject::vfunc_50` | yes |
| 51 | `0x14123de70` | `GameObject::vfunc_51` | yes |
| 52 | `0x14123dec0` | `GameObject::vfunc_52` | yes |
| 53 | `0x140b7a120` | `CReactor::vfunc_53` | yes |
| 54 | `0x14123e220` | `GameObject::vfunc_54` | yes |
| 55 | `0x14123e450` | `GameObject::vfunc_55` | yes |
| 56 | `0x14123e3f0` | `GameObject::vfunc_56` | yes |

### Vftable `0x142de3070` · subobject +0x8 · 6 slots

COL `0x1432623f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b7c980` | `CReactor::~CReactor` | yes |
| 1 | `0x14123d5a0` | `GameObject::AnimActivated` | yes |
| 2 | `0x14123d5c0` | `GameObject::AnimDeactivated` | yes |
| 3 | `0x14123d5e0` | `GameObject::AnimCompleted` | yes |
| 4 | `0x14123d600` | `GameObject::TextKeyEvent` | yes |
| 5 | `0x140b7a1b0` | `CReactor::EndOfSequence` | yes |

Vftable symbol(s): `??_7CReactor@@6BIBase@efd@@@`, `??_7CReactor@@6BCallbackObject@NiActorManager@@@`

## CReconnectionManagerCli

**class** · size 0xd8 (pin) · bases `TSingleton<CReconnectionManagerCli>` (source) · vftable `0x142dd0260` · source `src/ms2/client/ms2/reconnectionmanagercli.h:18` · status partial

RTTI `inferred` · TD `0x143a6be40` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // CReconnectionManagerCli: client reconnect state machine over the game socket. Names except RTTI inferred.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CReconnectionManagerCli>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_08` |  |
| +0x10 | `ReconnectionOptions` | `m_options` |  |
| +0x58 | `ReconnectionContext` | `m_context` |  |
| +0x88 | `ReconnectionContextCli` | `m_cli` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CReconnectionManagerCli` | `0x140aacee0` | `virtual`<br>`~CReconnectionManagerCli(`<br>`)` |

### Vftable `0x142dd0260` · subobject +0x0 · 1 slots

COL `0x14325c180` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140aadf30` | `CReconnectionManagerCli::`<br>`~CReconnectionManagerCli` | yes |

Vftable symbol(s): `??_7CReconnectionManagerCli@@6B@`

## CRegionSkillObject

**class** · size 0x158 (pin) · bases `CPtred` (source) · vftable `0x142f593e0` · source `src/ms2/client/ms2/scenestategame.cpp:7700` · status partial

RTTI `CRegionSkillObject` · TD `0x143a948a0` · 1 RTTI vftables, 1 slots · flags: unit-local-view, offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_18[0x28 - 0x18]` |  |
| +0x28 | `MS2Ptr<`<br>`Unk_InventorySkillLevel>` | `m_spSkill` | the skill (id, level) |
| - | `char` | `m_pad_38[0x158 -`<br>`0x38]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CRegionSkillObject` | - | `virtual ~CRegionSkillObject(`<br>`)` |

### Vftable `0x142f593e0` · subobject +0x0 · 1 slots

COL `0x1432b2610` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416f8250` | `CRegionSkillObject::~CRegionSkillObject` | yes |

Vftable symbol(s): `??_7CRegionSkillObject@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/worldservice_4.cpp:208`

## CRenderCallback

**class** · size 0x8 (pin) · bases `NiRenderer::CallbackObject` (source) · vftable `0x142f253a0` · source `src/ms2/client/ms2/ms2renderservice.h:15` · status partial

RTTI `CRenderCallback` · TD `0x143a8d038` · 1 RTTI vftables, 4 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiRenderer::`<br>`CallbackObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `Message` | `0x1414ea3d0` | `virtual void Message(const char*`<br>`pText)` |
| 1 | own | `Warning` | `0x1414ea490` | `virtual void Warning(const char*`<br>`pText)` |
| 2 | own | `Error` | `0x1414ea550` | `virtual void Error(const char*`<br>`pText)` |

### Vftable `0x142f253a0` · subobject +0x0 · 4 slots

COL `0x14329f720` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414eff30` | `CRenderCallback::~CRenderCallback` | - |
| 1 | `0x1414ea3d0` | `CRenderCallback::Message` | yes |
| 2 | `0x1414ea490` | `CRenderCallback::Warning` | yes |
| 3 | `0x1414ea550` | `CRenderCallback::Error` | yes |

Vftable symbol(s): `??_7CRenderCallback@@6B@`

## CResearchAndDevelopmentDialog

**class** · size 0x280 (pin) · bases `CDialogEx` (source) · vftable `0x142e158f8` · source `src/ms2/client/ms2/researchanddevelopmentdialog.h:12` · status partial

RTTI `CResearchAndDevelopmentDialog` · TD `0x143a73928` · 1 RTTI vftables, 101 slots · flags: rtti-vftables

> // researchanddevelopmentdialog.h - CResearchAndDevelopmentDialog (RTTI .?AVCResearchAndDevelopmentDialog@@, 0x280 bytes):

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CDialogEx` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `CDialog` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `CWnd` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CCmdTarget` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `CObject` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x178 | `CSliderCtrl` | `m_sldVolume` | DDX_Control 0x4e7 |
| +0x260 | `CString` | `m_strVolume` | DDX_Text 0x4e8 |
| +0x268 | `CString` | `m_strStatus` | DDX_Text 0x4e9 |
| +0x270 | `CString` | `m_strRecordName` | DDX_Text 0x4ea |
| +0x278 | `CString` | `m_strRecordStatus` | DDX_Text 0x4ee |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CResearchAndDevelopmentDialog` | `0x140c9c350` | `virtual`<br>`~CResearchAndDevelopmentDialog(`<br>`)` |
| 66 | own | `DoDataExchange` | `0x140c9c5a0` | `virtual void`<br>`DoDataExchange(`<br>`CDataExchange* pDX)` |
| 96 | own | `OnInitDialog` | `0x140c9c400` | `virtual BOOL`<br>`OnInitDialog()` |

### Vftable `0x142e158f8` · subobject +0x0 · 101 slots

COL `0x14326b110` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c9c240` | `CResearchAndDevelopmentDialog::`<br>`GetRuntimeClass` | - |
| 1 | `0x140c9ca10` | `CResearchAndDevelopmentDialog::`<br>`~CResearchAndDevelopmentDialog` | yes |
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
| 12 | `0x140c9c690` | `CResearchAndDevelopmentDialog::`<br>`GetMessageMap` | - |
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
| 63 | `0x142748c10` | `FUN_142748c10` | - |
| 64 | `0x142748a66` | `FUN_142748a66` | - |
| 65 | `0x142748a6c` | `FUN_142748a6c` | - |
| 66 | `0x140c9c5a0` | `CResearchAndDevelopmentDialog::`<br>`DoDataExchange` | yes |
| 67 | `0x14098a3f0` | `CWnd::BeginModalState` | - |
| 68 | `0x14098a460` | `CWnd::EndModalState` | - |
| 69 | `0x142748ca0` | `FUN_142748ca0` | - |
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
| 96 | `0x140c9c400` | `CResearchAndDevelopmentDialog::`<br>`OnInitDialog` | yes |
| 97 | `0x142748b32` | `FUN_142748b32` | - |
| 98 | `0x142748b38` | `FUN_142748b38` | - |
| 99 | `0x142748b3e` | `FUN_142748b3e` | - |
| 100 | `0x142748b68` | `FUN_142748b68` | - |

Vftable symbol(s): `??_7CResearchAndDevelopmentDialog@@6B@`

## CRewardPreviewTable

**class** · size 0x88 (pin) · bases `TSingleton<CRewardPreviewTable>`, `CValidData<CRewardPreviewTable>` (source) · vftable `0x142e38708` (base subobject) · source `src/ms2/client/ms2/rewardpreviewitem.h:78` · status full

RTTI `CRewardPreviewTable` · TD `0x143a77df8` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // The table. RTTI CRewardPreviewTable, 0x88 bytes: TSingleton +0, CValidData +8 (vftables 0x142e38708 / 0x142e38718).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CRewardPreviewTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CRewardPreviewTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` | DAT_143ac4900 |
| +0x10 | `ATL::CAtlMap<unsigned,`<br>`MS2Ptr<RewardPreviewInfo>`<br>`>` | `m_boss` | npc id -> preview |
| +0x58 | `ATL::CRBMap<unsigned,`<br>`MS2Ptr<RewardPreviewInfo>`<br>`>` | `m_dungeon` | dungeon room id -> preview |

### Vftable `0x142e38708` · subobject +0x0 · 1 slots

COL `0x143273f60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140dc6530` | `CRewardPreviewTable::~CRewardPreviewTable` | - |

### Vftable `0x142e38718` · subobject +0x8 · 1 slots

COL `0x1432740b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140dc63a0` | `CRewardPreviewTable::~CRewardPreviewTable` | - |

Vftable symbol(s): `??_7CRewardPreviewTable@@6B?$TSingleton@VCRewardPreviewTable@@@@@`, `??_7CRewardPreviewTable@@6B?$CValidData@VCRewardPreviewTable@@@@@`

## CRibbonEffect

**class** · size 0x80 (pin) · bases `CEffect` (source) · vftable `0x142f5b270` · source `src/ms2/client/ms2/ribboneffectparam.h:49` · status full

RTTI `CRibbonEffect` · TD `0x143a949d0` · 1 RTTI vftables, 13 slots · 13 recovered slots · flags: rtti-vftables

> // 0x80 bytes. vftable 13 slots. dtor 0x1417017a0, ??_G 0x141703860. RTTI "CRibbonEffect" 0x143ae6a10.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CEffect` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `NiNodePtr` | `m_spOwner` | node the root is attached<br>to (owner node or the<br>effect scene root) |
| +0x38 | `NiNodePtr` | `m_spRoot` | "Effect Root" EffectNode |
| +0x40 | `NiNodePtr` | `m_spUnused40` | (never set) |
| +0x48 | `NiPointer<CMesh>` | `m_spMesh` | "RibbonEffect" |
| +0x50 | `NiNodePtr` | `m_spTarget` | node of the target handle |
| +0x58 | `float` | `m_fHalfWidth` | param width / 2 |
| +0x5c | `int` | `m_nQuality` | param quality |
| +0x60 | `int` | `m_nUVSets` | = 1 |
| +0x64 | `float` | `m_fFadeStart` | = 0 alpha ramp: start |
| +0x68 | `float` | `m_fFadeEnd` | = 1 alpha ramp: end |
| +0x6c | `float` | `m_fAlphaFrom` | = 1 |
| +0x70 | `float` | `m_fAlphaTo` | = 1 |
| +0x78 | `ATL::CAtlArray<Vector3>`<br>`*` | `m_pPoints` | the target's point list |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CRibbonEffect` | `0x1417017a0` | `virtual ~CRibbonEffect()` |
| 3 | own | `vfunc_3` | `0x141701850` | `virtual bool vfunc_3(const`<br>`CEffectParam* pParam,`<br>`Unk_EffectTarget* pTarget)` |
| 4 | own | `vfunc_4` | `0x141702ae0` | `virtual void vfunc_4()` |
| 7 | own | `vfunc_7` | `0x141702bd0` | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | `0x141702c50` | `virtual int vfunc_8(void*`<br>`p)` |
| 9 | own | `vfunc_9` | `0x141702a50` | `virtual bool vfunc_9()` |
| 10 | own | `vfunc_10` | `0x141702c00` | `virtual void vfunc_10(bool`<br>`bVisible)` |
| 12 | own | `vfunc_12` | `0x141703900` | `virtual int vfunc_12()` |

### Vftable `0x142f5b270` · subobject +0x0 · 13 slots

COL `0x1432b28a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141703860` | `CRibbonEffect::~CRibbonEffect` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x141703910` | `CRibbonEffect::GetRTTI` | - |
| 3 | `0x141701850` | `CRibbonEffect::vfunc_3` | yes |
| 4 | `0x141702ae0` | `CRibbonEffect::vfunc_4` | yes |
| 5 | `0x14119f1b0` | `CEffect::vfunc_5` | yes |
| 6 | `0x14119f1d0` | `CEffect::vfunc_6` | yes |
| 7 | `0x141702bd0` | `CRibbonEffect::vfunc_7` | yes |
| 8 | `0x141702c50` | `CRibbonEffect::vfunc_8` | yes |
| 9 | `0x141702a50` | `CRibbonEffect::vfunc_9` | yes |
| 10 | `0x141702c00` | `CRibbonEffect::vfunc_10` | yes |
| 11 | `0x14119f300` | `CEffect::vfunc_11` | yes |
| 12 | `0x141703900` | `CRibbonEffect::vfunc_12` | yes |

Vftable symbol(s): `??_7CRibbonEffect@@6B@`

## CRibbonEffectParam

**class** · size 0x68 (pin) · bases `CEffectParam` (source) · vftable `0x142f5b228` · source `src/ms2/client/ms2/ribboneffectparam.h:16` · status full

RTTI `CRibbonEffectParam` · TD `0x143a949a0` · 1 RTTI vftables, 8 slots · 8 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CEffectParam` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x48 | `CString` | `m_strTexturePath` | "texturePath" |
| +0x50 | `CString` | `m_strNifPath` | "nifPath" |
| +0x58 | `float` | `m_fWidth` | "width" = 10 |
| +0x5c | `int` | `m_nQuality` | "quality" = 4 (samples per curve<br>segment) |
| +0x60 | `int` | `m_nAlphaMode` | "alphaMode": SWOOSH 0, STANDARD 1, ADD<br>2 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x141701410` | `virtual void vfunc_1(`<br>`Unk_140165cf0* pNode)` |
| 5 | own | `vfunc_5` | `0x141701560` | `virtual bool vfunc_5(int n)` |
| 6 | own | `vfunc_6` | `0x141701610` | `virtual CEffectPtr vfunc_6()` |

### Vftable `0x142f5b228` · subobject +0x0 · 8 slots

COL `0x1432b2820` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417038c0` | `CRibbonEffectParam::~CRibbonEffectParam` | - |
| 1 | `0x141701410` | `CRibbonEffectParam::vfunc_1` | yes |
| 2 | `0x1411a03d0` | `CEffectParam::vfunc_2` | yes |
| 3 | `0x14119e920` | `CEffectParam::vfunc_3` | yes |
| 4 | `0x14119e930` | `CEffectParam::vfunc_4` | yes |
| 5 | `0x141701560` | `CRibbonEffectParam::vfunc_5` | yes |
| 6 | `0x141701610` | `CRibbonEffectParam::vfunc_6` | yes |
| 7 | `0x14119e940` | `CEffectParam::vfunc_7` | yes |

Vftable symbol(s): `??_7CRibbonEffectParam@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/effectservice.cpp:186`

## CRouletteCinematicComponent

**class** · size 0x40 (scan) · bases `CCinematicComponent` (source) · vftable `0x142ea6e50` · source `src/ms2/client/ms2/cinematiccomponent.h:241` · status partial

RTTI `CRouletteCinematicComponent` · TD `0x143a822d8` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CCinematicComponent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x38 | `int` | `m_nSent` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CRouletteCinematicComponent` | `0x1410815f0` | `virtual`<br>`~CRouletteCinematicComponent(`<br>`)` |
| 2 | own | `vfunc_2` | `0x141081620` | `virtual int vfunc_2(`<br>`int nMsg)` |
| 3 | own | `vfunc_3` | `0x141082e30` | `virtual int vfunc_3(`<br>`)` |
| 5 | own | `vfunc_5` | `0x1410816c0` | `virtual void vfunc_5(`<br>`ASObj& obj)` |

### Vftable `0x142ea6e50` · subobject +0x0 · 6 slots

COL `0x143287368` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1410829c0` | `CRouletteCinematicComponent::`<br>`~CRouletteCinematicComponent` | yes |
| 1 | `0x141083070` | `CCinematicComponent::vfunc_1` | yes |
| 2 | `0x141081620` | `CRouletteCinematicComponent::vfunc_2` | yes |
| 3 | `0x141082e30` | `CRouletteCinematicComponent::vfunc_3` | yes |
| 4 | `0x1410830c0` | `CCinematicComponent::vfunc_4` | yes |
| 5 | `0x1410816c0` | `CRouletteCinematicComponent::vfunc_5` | yes |

Vftable symbol(s): `??_7CRouletteCinematicComponent@@6B@`

## CRouletteSkipCinematicComponent

**class** · size 0x40 (scan) · bases `CCloseCinematicComponent` (source) · vftable `0x142ea6e88` · source `src/ms2/client/ms2/cinematiccomponent.h:252` · status partial

RTTI `CRouletteSkipCinematicComponent` · TD `0x143a82310` · 1 RTTI vftables, 6 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CCloseCinematicComponent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `CCinematicComponent` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CRouletteSkipCinematicComponent` | `0x141081770` | `virtual`<br>`~CRouletteSkipCinematicComponent(`<br>`)` |
| 3 | own | `vfunc_3` | `0x141082e40` | `virtual int vfunc_3(`<br>`)` |
| 5 | own | `vfunc_5` | `0x1410817a0` | `virtual void vfunc_5(`<br>`ASObj& obj)` |

### Vftable `0x142ea6e88` · subobject +0x0 · 6 slots

COL `0x1432873f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141082a00` | `CRouletteSkipCinematicComponent::`<br>`~CRouletteSkipCinematicComponent` | yes |
| 1 | `0x141083070` | `CCinematicComponent::vfunc_1` | yes |
| 2 | `0x14107e3c0` | `CCloseCinematicComponent::vfunc_2` | yes |
| 3 | `0x141082e40` | `CRouletteSkipCinematicComponent::vfunc_3` | yes |
| 4 | `0x1410830c0` | `CCinematicComponent::vfunc_4` | yes |
| 5 | `0x1410817a0` | `CRouletteSkipCinematicComponent::vfunc_5` | yes |

Vftable symbol(s): `??_7CRouletteSkipCinematicComponent@@6B@`

## CRPGCameraMode

**class** · size 0x108 (pin) · bases `CTargetCameraMode` (source) · vftable `0x142f5c0d8` · source `src/ms2/client/ms2/rpgcameramode.h:10` · status full

RTTI `CRPGCameraMode` · TD `0x143a94a70` · 1 RTTI vftables, 40 slots · 40 recovered slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CTargetCameraMode` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `CCameraMode` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CRPGCameraMode` | `0x1417099f0` | `virtual ~CRPGCameraMode(`<br>`)` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6(int`<br>`n)` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8(`<br>`double fTime)` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 30 | own | `vfunc_30` | - | `virtual void vfunc_30()` |
| 31 | own | `vfunc_31` | - | `virtual BOOL vfunc_31()` |
| 39 | own | `vfunc_39` | - | `virtual void vfunc_39(`<br>`double fTime)` |

### Vftable `0x142f5c0d8` · subobject +0x0 · 40 slots

COL `0x1432b2b48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14170b4c0` | `CRPGCameraMode::~CRPGCameraMode` | yes |
| 1 | `0x14170b500` | `CRPGCameraMode::vfunc_1` | - |
| 2 | `0x14170b510` | `CRPGCameraMode::vfunc_2` | - |
| 3 | `0x14183bcd0` | `CTargetCameraMode::vfunc_3` | yes |
| 4 | `0x14183bd60` | `CTargetCameraMode::vfunc_4` | yes |
| 5 | `0x140afd630` | `CCameraMode::vfunc_5` | yes |
| 6 | `0x14170a7c0` | `CRPGCameraMode::vfunc_6` | yes |
| 7 | `0x14183a510` | `CTargetCameraMode::vfunc_7` | yes |
| 8 | `0x141709c00` | `CRPGCameraMode::vfunc_8` | yes |
| 9 | `0x141709a20` | `CRPGCameraMode::vfunc_9` | yes |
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
| 24 | `0x14170b520` | `CRPGCameraMode::vfunc_24` | - |
| 25 | `0x14183b600` | `CTargetCameraMode::vfunc_25` | yes |
| 26 | `0x14183b9f0` | `CTargetCameraMode::vfunc_26` | yes |
| 27 | `0x14183bc30` | `CTargetCameraMode::vfunc_27` | yes |
| 28 | `0x140afda60` | `CCameraMode::vfunc_28` | yes |
| 29 | `0x14183cca0` | `CTargetCameraMode::vfunc_29` | yes |
| 30 | `0x14170ac20` | `CRPGCameraMode::vfunc_30` | yes |
| 31 | `0x14170ad70` | `CRPGCameraMode::vfunc_31` | yes |
| 32 | `0x140afe320` | `CCameraMode::vfunc_32` | yes |
| 33 | `0x14183be70` | `CTargetCameraMode::vfunc_33` | yes |
| 34 | `0x1409478d0` | `CCameraMode::vfunc_34` | - |
| 35 | `0x140a38d30` | `CTargetCameraMode::vfunc_35` | - |
| 36 | `0x140afe410` | `CCameraMode::vfunc_36` | yes |
| 37 | `0x14183cd00` | `CTargetCameraMode::vfunc_37` | yes |
| 38 | `0x14183cec0` | `CTargetCameraMode::vfunc_38` | yes |
| 39 | `0x14170ada0` | `CRPGCameraMode::vfunc_39` | yes |

Vftable symbol(s): `??_7CRPGCameraMode@@6B@`

## CScaleModifier

**class** · size 0x30 (pin) · bases `NiRefObject` (source) · vftable `0x142f5c228` · source `src/ms2/client/ms2/scalemodifier.h:9` · status partial

RTTI `CScaleModifier` · TD `0x143a94a98` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `float` | `m_fBaseScale` |  |
| +0x14 | `float` | `m_fScale` | current output |
| +0x18 | `float` | `m_fDuration` | seconds |
| +0x1c | `float` | `m_fMaxScale` | peak factor |
| +0x20 | `double` | `m_dStartTime` |  |
| +0x28 | `bool` | `m_bActive` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CScaleModifier` | `0x14170b5e0` | `virtual ~CScaleModifier(`<br>`)` |

### Vftable `0x142f5c228` · subobject +0x0 · 2 slots

COL `0x1432b2bd8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14170b7f0` | `CScaleModifier::~CScaleModifier` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |

Vftable symbol(s): `??_7CScaleModifier@@6B@`

## CSceneStateBase

**class** · size 0x10 (pin) · bases `efd::IBase` (source) · vftable `0x142f5c268` · source `src/ms2/client/ms2/scenestatebase.h:23` · status full

RTTI `CSceneStateBase` · TD `0x143a6bee0` · 1 RTTI vftables, 16 slots · 16 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x0c | `unsigned int` | `m_nEnterTime` | tick count at OnEnter |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CSceneStateBase` | `0x14170b8b0` | `virtual ~CSceneStateBase(`<br>`)` |
| 9 | own | `OnEnter` | `0x14170b8e0` | `virtual void OnEnter(int`<br>`nPrevState)` |
| 10 | own | `OnLeave` | `0x14170b930` | `virtual void OnLeave(int`<br>`nNextState)` |
| 11 | own | `OnUpdate` | `0x14170b940` | `virtual void OnUpdate(`<br>`double fTime)` |
| 12 | own | `OnPacket` | `0x14170b960` | `virtual void OnPacket(`<br>`CInPacket& packet)` |
| 13 | own | `OnWndMessage` | `0x14170b980` | `virtual void OnWndMessage(`<br>`unsigned int nMsg, int`<br>`wParam, int lParam)` |
| 14 | own | `vfunc_14` | `0x14170b9a0` | `virtual int vfunc_14()` |
| 15 | own | `vfunc_15` | `0x14170b9b0` | `virtual int vfunc_15()` |

### Vftable `0x142f5c268` · subobject +0x0 · 16 slots

COL `0x1432b2c60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140aae3d0` | `CSceneStateBase::DeleteThis` | - |
| 1 | `0x140aae460` | `CSceneStateBase::IncRefCount` | - |
| 2 | `0x140aae390` | `CSceneStateBase::DecRefCount` | - |
| 3 | `0x140aae440` | `CSceneStateBase::GetRefCount` | - |
| 4 | `0x14170bae0` | `CSceneStateBase::TypeCast` | - |
| 5 | `0x14170ba90` | `CSceneStateBase::TypeCast` | - |
| 6 | `0x14170ba20` | `CSceneStateBase::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x14170b9c0` | `CSceneStateBase::~CSceneStateBase` | yes |
| 9 | `0x14170b8e0` | `CSceneStateBase::OnEnter` | yes |
| 10 | `0x14170b930` | `CSceneStateBase::OnLeave` | yes |
| 11 | `0x14170b940` | `CSceneStateBase::OnUpdate` | yes |
| 12 | `0x14170b960` | `CSceneStateBase::OnPacket` | yes |
| 13 | `0x14170b980` | `CSceneStateBase::OnWndMessage` | yes |
| 14 | `0x14170b9a0` | `CSceneStateBase::vfunc_14` | yes |
| 15 | `0x14170b9b0` | `CSceneStateBase::vfunc_15` | yes |

Vftable symbol(s): `??_7CSceneStateBase@@6B@`

## CSceneStateGame

**class** · size 0x78 (pin) · bases `CSceneStateBase`, `IWorldServiceCallback` (source) · vftable `0x142f5fa18` (base subobject) · source `src/ms2/client/ms2/scenestategame.h:18` · status partial

RTTI `name` · TD `0x143a94cc8` · 2 RTTI vftables, 24 slots · flags: vtable-base-only, rtti-vftables

> // scenestategame.h - CSceneStateGame (efd RTTI name "CSceneStateGame", class id 0x0620000c): the

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CSceneStateBase` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 4 | `IWorldServiceCallback` | 16 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `bool` | `m_b18` | (true) |
| +0x20 | `double` | `m_f20` | (OnEnter: FUN_141473280) |
| +0x28 | `int` | `m_nOpcode` | opcode of the packet being handled |
| +0x2c | `int` | `m_nTaxiEffect` | effect handle (FUN_1411a49c0) |
| +0x30 | `bool` | `m_bReconnecting` |  |
| +0x38 | `Timer` | `m_reconnectTimer` |  |
| +0x70 | `int` | `m_nRetry` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CSceneStateGame` | `0x14170be40` | `virtual ~CSceneStateGame(`<br>`)` |

### Vftable `0x142f5fa18` · subobject +0x0 · 16 slots

COL `0x1432b2e88` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140aae3d0` | `CSceneStateBase::DeleteThis` | - |
| 1 | `0x140aae460` | `CSceneStateBase::IncRefCount` | - |
| 2 | `0x140aae390` | `CSceneStateBase::DecRefCount` | - |
| 3 | `0x140aae440` | `CSceneStateBase::GetRefCount` | - |
| 4 | `0x14174a770` | `CSceneStateGame::TypeCast` | - |
| 5 | `0x14174a720` | `CSceneStateGame::TypeCast` | - |
| 6 | `0x141747f90` | `CSceneStateGame::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x1417476f0` | `CSceneStateGame::~CSceneStateGame` | yes |
| 9 | `0x14170beb0` | `CSceneStateGame::OnEnter` | - |
| 10 | `0x14170bfd0` | `CSceneStateGame::OnLeave` | - |
| 11 | `0x14170c0c0` | `CSceneStateGame::OnUpdate` | - |
| 12 | `0x14170c5b0` | `CSceneStateGame::OnPacket` | - |
| 13 | `0x14170dbe0` | `CSceneStateGame::OnWndMessage` | - |
| 14 | `0x14170dbc0` | `CSceneStateGame::vfunc_14` | - |
| 15 | `0x14170be90` | `CSceneStateGame::vfunc_15` | - |

### Vftable `0x142f5faa0` · subobject +0x10 · 8 slots

COL `0x1432b2f20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a184c0` | `IWorldServiceCallback::vfunc_0` | - |
| 1 | `0x14170d9f0` | `CSceneStateGame::vfunc_1` | - |
| 2 | `0x140a184f0` | `IWorldServiceCallback::vfunc_2` | - |
| 3 | `0x140a18530` | `IWorldServiceCallback::vfunc_3` | - |
| 4 | `0x14170daf0` | `CSceneStateGame::vfunc_4` | - |
| 5 | `0x140a184e0` | `IWorldServiceCallback::vfunc_5` | - |
| 6 | `0x140a18550` | `IWorldServiceCallback::vfunc_6` | - |
| 7 | `0x140a18520` | `IWorldServiceCallback::vfunc_7` | - |

Vftable symbol(s): `??_7CSceneStateGame@@6BCSceneStateBase@@@`, `??_7CSceneStateGame@@6BIWorldServiceCallback@@@`

*Other unit-local views:* `src/ms2/placeholder/scenestategame.h:9`

## CSceneStateLoading

**class** · size 0x10 (pin) · bases `CSceneStateBase` (source) · vftable `0x142f5fc60` · source `src/ms2/client/ms2/scenestateloading.h:6` · status partial

RTTI `name` · TD `0x143a94e40` · 1 RTTI vftables, 16 slots · flags: no-fields, rtti-vftables

> // scenestateloading.h - CSceneStateLoading (efd RTTI name "CSceneStateLoading", class id 0x0620000a): the loading scene

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CSceneStateBase` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CSceneStateLoading` | `0x14174bdb0` | `virtual`<br>`~CSceneStateLoading()` |

### Vftable `0x142f5fc60` · subobject +0x0 · 16 slots

COL `0x1432b34a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140aae3d0` | `CSceneStateBase::DeleteThis` | - |
| 1 | `0x140aae460` | `CSceneStateBase::IncRefCount` | - |
| 2 | `0x140aae390` | `CSceneStateBase::DecRefCount` | - |
| 3 | `0x140aae440` | `CSceneStateBase::GetRefCount` | - |
| 4 | `0x14174bfb0` | `CSceneStateLoading::TypeCast` | - |
| 5 | `0x14174bf60` | `CSceneStateLoading::TypeCast` | - |
| 6 | `0x14174bef0` | `CSceneStateLoading::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x14174be90` | `CSceneStateLoading::~CSceneStateLoading` | yes |
| 9 | `0x14174bde0` | `CSceneStateLoading::OnEnter` | - |
| 10 | `0x14174be20` | `CSceneStateLoading::OnLeave` | - |
| 11 | `0x14174be50` | `CSceneStateLoading::OnUpdate` | - |
| 12 | `0x14170b960` | `CSceneStateBase::OnPacket` | yes |
| 13 | `0x14170b980` | `CSceneStateBase::OnWndMessage` | yes |
| 14 | `0x14170b9a0` | `CSceneStateBase::vfunc_14` | yes |
| 15 | `0x14174be80` | `CSceneStateLoading::vfunc_15` | - |

Vftable symbol(s): `??_7CSceneStateLoading@@6B@`

## CSceneStateLogin

**class** · size 0x18 (pin) · bases `CSceneStateBase`, `IWorldServiceCallback` (source) · vftable `0x142f5fe58` (base subobject) · source `src/ms2/client/ms2/scenestatelogin.h:7` · status partial

RTTI `name` · TD `0x143a94e70` · 2 RTTI vftables, 24 slots · flags: vtable-base-only, no-fields, rtti-vftables

> // scenestatelogin.h - CSceneStateLogin (efd RTTI name "CSceneStateLogin", class id 0x06200009): the login scene state.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CSceneStateBase` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 4 | `IWorldServiceCallback` | 16 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CSceneStateLogin` | `0x14174c060` | `virtual`<br>`~CSceneStateLogin()` |

### Vftable `0x142f5fe58` · subobject +0x0 · 16 slots

COL `0x1432b3538` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140aae3d0` | `CSceneStateBase::DeleteThis` | - |
| 1 | `0x140aae460` | `CSceneStateBase::IncRefCount` | - |
| 2 | `0x140aae390` | `CSceneStateBase::DecRefCount` | - |
| 3 | `0x140aae440` | `CSceneStateBase::GetRefCount` | - |
| 4 | `0x14174c6c0` | `CSceneStateLogin::TypeCast` | - |
| 5 | `0x14174c670` | `CSceneStateLogin::TypeCast` | - |
| 6 | `0x14174c600` | `CSceneStateLogin::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x14174c5a0` | `CSceneStateLogin::~CSceneStateLogin` | yes |
| 9 | `0x14174c0a0` | `CSceneStateLogin::OnEnter` | - |
| 10 | `0x14174c170` | `CSceneStateLogin::OnLeave` | - |
| 11 | `0x14174c1d0` | `CSceneStateLogin::OnUpdate` | - |
| 12 | `0x14174c200` | `CSceneStateLogin::OnPacket` | - |
| 13 | `0x14170b980` | `CSceneStateBase::OnWndMessage` | yes |
| 14 | `0x14170b9a0` | `CSceneStateBase::vfunc_14` | yes |
| 15 | `0x14170b9b0` | `CSceneStateBase::vfunc_15` | yes |

### Vftable `0x142f5fee0` · subobject +0x10 · 8 slots

COL `0x1432b35d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a184c0` | `IWorldServiceCallback::vfunc_0` | - |
| 1 | `0x14174c4a0` | `CSceneStateLogin::vfunc_1` | - |
| 2 | `0x140a184f0` | `IWorldServiceCallback::vfunc_2` | - |
| 3 | `0x140a18530` | `IWorldServiceCallback::vfunc_3` | - |
| 4 | `0x140a18540` | `IWorldServiceCallback::vfunc_4` | - |
| 5 | `0x140a184e0` | `IWorldServiceCallback::vfunc_5` | - |
| 6 | `0x140a18550` | `IWorldServiceCallback::vfunc_6` | - |
| 7 | `0x140a18520` | `IWorldServiceCallback::vfunc_7` | - |

Vftable symbol(s): `??_7CSceneStateLogin@@6BCSceneStateBase@@@`, `??_7CSceneStateLogin@@6BIWorldServiceCallback@@@`

## CSceneStateLogo

**class** · size 0x18 (pin) · bases `CSceneStateBase`, `IWorldServiceCallback` (source) · vftable `0x142f5ffc0` (base subobject) · source `src/ms2/client/ms2/scenestatelogo.h:7` · status partial

RTTI `name` · TD `0x143a94e98` · 2 RTTI vftables, 24 slots · flags: vtable-base-only, no-fields, rtti-vftables

> // scenestatelogo.h - CSceneStateLogo (efd RTTI name "CSceneStateLogo", class id 0x0620000b): the logo scene state.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CSceneStateBase` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 4 | `IWorldServiceCallback` | 16 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CSceneStateLogo` | `0x14174c770` | `virtual ~CSceneStateLogo(`<br>`)` |

### Vftable `0x142f5ffc0` · subobject +0x0 · 16 slots

COL `0x1432b35f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140aae3d0` | `CSceneStateBase::DeleteThis` | - |
| 1 | `0x140aae460` | `CSceneStateBase::IncRefCount` | - |
| 2 | `0x140aae390` | `CSceneStateBase::DecRefCount` | - |
| 3 | `0x140aae440` | `CSceneStateBase::GetRefCount` | - |
| 4 | `0x14174c970` | `CSceneStateLogo::TypeCast` | - |
| 5 | `0x14174c920` | `CSceneStateLogo::TypeCast` | - |
| 6 | `0x14174c8b0` | `CSceneStateLogo::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x14174c850` | `CSceneStateLogo::~CSceneStateLogo` | yes |
| 9 | `0x14174c7b0` | `CSceneStateLogo::OnEnter` | - |
| 10 | `0x14174c7e0` | `CSceneStateLogo::OnLeave` | - |
| 11 | `0x14174c810` | `CSceneStateLogo::OnUpdate` | - |
| 12 | `0x14170b960` | `CSceneStateBase::OnPacket` | yes |
| 13 | `0x14170b980` | `CSceneStateBase::OnWndMessage` | yes |
| 14 | `0x14170b9a0` | `CSceneStateBase::vfunc_14` | yes |
| 15 | `0x14174c840` | `CSceneStateLogo::vfunc_15` | - |

### Vftable `0x142f60048` · subobject +0x10 · 8 slots

COL `0x1432b3690` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a184c0` | `IWorldServiceCallback::vfunc_0` | - |
| 1 | `0x140a184d0` | `IWorldServiceCallback::vfunc_1` | - |
| 2 | `0x140a184f0` | `IWorldServiceCallback::vfunc_2` | - |
| 3 | `0x140a18530` | `IWorldServiceCallback::vfunc_3` | - |
| 4 | `0x140a18540` | `IWorldServiceCallback::vfunc_4` | - |
| 5 | `0x140a184e0` | `IWorldServiceCallback::vfunc_5` | - |
| 6 | `0x140a18550` | `IWorldServiceCallback::vfunc_6` | - |
| 7 | `0x140a18520` | `IWorldServiceCallback::vfunc_7` | - |

Vftable symbol(s): `??_7CSceneStateLogo@@6BCSceneStateBase@@@`, `??_7CSceneStateLogo@@6BIWorldServiceCallback@@@`

## CSceneStateModeSelect

**class** · size 0x18 (pin) · bases `CSceneStateBase`, `IWorldServiceCallback` (source) · vftable `0x142dd02f0` (base subobject) · source `src/ms2/client/ms2/scenestatemodeselect.h:7` · status partial

RTTI `name` · TD `0x143a6beb0` · 2 RTTI vftables, 24 slots · flags: vtable-base-only, no-fields, rtti-vftables

> // scenestatemodeselect.h - CSceneStateModeSelect (efd RTTI name "CSceneStateModeSelect", class id 0x06200085): the

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CSceneStateBase` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 4 | `IWorldServiceCallback` | 16 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CSceneStateModeSelect` | `0x140aae050` | `virtual`<br>`~CSceneStateModeSelect(`<br>`)` |

### Vftable `0x142dd02f0` · subobject +0x0 · 16 slots

COL `0x14325c278` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140aae3d0` | `CSceneStateBase::DeleteThis` | - |
| 1 | `0x140aae460` | `CSceneStateBase::IncRefCount` | - |
| 2 | `0x140aae390` | `CSceneStateBase::DecRefCount` | - |
| 3 | `0x140aae440` | `CSceneStateBase::GetRefCount` | - |
| 4 | `0x140aae530` | `CSceneStateModeSelect::TypeCast` | - |
| 5 | `0x140aae4e0` | `CSceneStateModeSelect::TypeCast` | - |
| 6 | `0x140aae420` | `CSceneStateModeSelect::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x140aae330` | `CSceneStateModeSelect::`<br>`~CSceneStateModeSelect` | yes |
| 9 | `0x140aae090` | `CSceneStateModeSelect::OnEnter` | - |
| 10 | `0x140aae160` | `CSceneStateModeSelect::OnLeave` | - |
| 11 | `0x140aae1d0` | `CSceneStateModeSelect::OnUpdate` | - |
| 12 | `0x140aae200` | `CSceneStateModeSelect::OnPacket` | - |
| 13 | `0x14170b980` | `CSceneStateBase::OnWndMessage` | yes |
| 14 | `0x14170b9a0` | `CSceneStateBase::vfunc_14` | yes |
| 15 | `0x14170b9b0` | `CSceneStateBase::vfunc_15` | yes |

### Vftable `0x142dd0378` · subobject +0x10 · 8 slots

COL `0x14325c398` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a184c0` | `IWorldServiceCallback::vfunc_0` | - |
| 1 | `0x140aae230` | `CSceneStateModeSelect::vfunc_1` | - |
| 2 | `0x140a184f0` | `IWorldServiceCallback::vfunc_2` | - |
| 3 | `0x140a18530` | `IWorldServiceCallback::vfunc_3` | - |
| 4 | `0x140a18540` | `IWorldServiceCallback::vfunc_4` | - |
| 5 | `0x140a184e0` | `IWorldServiceCallback::vfunc_5` | - |
| 6 | `0x140a18550` | `IWorldServiceCallback::vfunc_6` | - |
| 7 | `0x140a18520` | `IWorldServiceCallback::vfunc_7` | - |

Vftable symbol(s): `??_7CSceneStateModeSelect@@6BCSceneStateBase@@@`, `??_7CSceneStateModeSelect@@6BIWorldServiceCallback@@@`

## CSceneStateMove

**class** · size 0x60 (pin) · bases `CSceneStateBase`, `IWorldServiceCallback` (source) · vftable `0x142f60250` (base subobject) · source `src/ms2/client/ms2/scenestatemove.h:9` · status partial

RTTI `name` · TD `0x143a94ec0` · 2 RTTI vftables, 24 slots · flags: vtable-base-only, rtti-vftables

> // scenestatemove.h - CSceneStateMove (efd RTTI name "CSceneStateMove", class id 0x0620003b): the scene state shown while

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CSceneStateBase` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 4 | `IWorldServiceCallback` | 16 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_bConnecting` | a reconnect attempt is in flight |
| +0x20 | `Timer` | `m_timer` |  |
| +0x58 | `int` | `m_nRetry` | attempt number (6 = giving up) |
| +0x5c | `int` | `m_bFailed` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CSceneStateMove` | `0x14174ca50` | `virtual ~CSceneStateMove(`<br>`)` |

### Vftable `0x142f60250` · subobject +0x0 · 16 slots

COL `0x1432b36b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140aae3d0` | `CSceneStateBase::DeleteThis` | - |
| 1 | `0x140aae460` | `CSceneStateBase::IncRefCount` | - |
| 2 | `0x140aae390` | `CSceneStateBase::DecRefCount` | - |
| 3 | `0x140aae440` | `CSceneStateBase::GetRefCount` | - |
| 4 | `0x14174d210` | `CSceneStateMove::TypeCast` | - |
| 5 | `0x14174d1c0` | `CSceneStateMove::TypeCast` | - |
| 6 | `0x14174d150` | `CSceneStateMove::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x14174d0f0` | `CSceneStateMove::~CSceneStateMove` | yes |
| 9 | `0x14174caa0` | `CSceneStateMove::OnEnter` | - |
| 10 | `0x14174cb40` | `CSceneStateMove::OnLeave` | - |
| 11 | `0x14174cb70` | `CSceneStateMove::OnUpdate` | - |
| 12 | `0x14174d0c0` | `CSceneStateMove::OnPacket` | - |
| 13 | `0x14170b980` | `CSceneStateBase::OnWndMessage` | yes |
| 14 | `0x14170b9a0` | `CSceneStateBase::vfunc_14` | yes |
| 15 | `0x14170b9b0` | `CSceneStateBase::vfunc_15` | yes |

### Vftable `0x142f602d8` · subobject +0x10 · 8 slots

COL `0x1432b3750` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a184c0` | `IWorldServiceCallback::vfunc_0` | - |
| 1 | `0x140a184d0` | `IWorldServiceCallback::vfunc_1` | - |
| 2 | `0x140a184f0` | `IWorldServiceCallback::vfunc_2` | - |
| 3 | `0x140a18530` | `IWorldServiceCallback::vfunc_3` | - |
| 4 | `0x140a18540` | `IWorldServiceCallback::vfunc_4` | - |
| 5 | `0x140a184e0` | `IWorldServiceCallback::vfunc_5` | - |
| 6 | `0x140a18550` | `IWorldServiceCallback::vfunc_6` | - |
| 7 | `0x140a18520` | `IWorldServiceCallback::vfunc_7` | - |

Vftable symbol(s): `??_7CSceneStateMove@@6BCSceneStateBase@@@`, `??_7CSceneStateMove@@6BIWorldServiceCallback@@@`

## CSceneStateMulti

**class** · size 0x1a0 (pin) · bases `CSceneStateBase`, `IWorldServiceCallback`, `IMessageListener` (source) · vftable `0x142f60870` (base subobject) · source `src/ms2/client/ms2/scenestatemulti.h:46` · status partial

RTTI `name` · TD `0x143a95038` · 3 RTTI vftables, 25 slots · flags: assumed-names, vtable-base-only, rtti-vftables

> // scenestatemulti.h - CSceneStateMulti (efd RTTI name "CSceneStateMulti", class id 0x0620000d): the multi (character

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CSceneStateBase` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 4 | `IWorldServiceCallback` | 16 | -1 | 0 | 0 | 64 | yes |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `unsigned long long` | `m_hPreviewPC` | handle of the lobby preview<br>actor |
| +0x28 | `int` | `m_nMode` | 1 none, 0 server list, 1<br>select, 2 create |
| +0x2c | `int` | `m_nCreateMap` |  |
| +0x30 | `int` | `m_nJobCode` |  |
| +0x38 | `LobbyFieldTable` | `m_lobbyField` |  |
| +0x118 | `unsigned long long` | `m_nServerTime` | (opcode 0x10f) |
| +0x120 | `Timer` | `m_timer` |  |
| +0x158 | `bool` | `m_bReconnecting` |  |
| +0x160 | `Timer` | `m_reconnectTimer` |  |
| +0x198 | `int` | `m_nRetry` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CSceneStateMulti` | `0x14174db30` | `virtual`<br>`~CSceneStateMulti()` |

### Vftable `0x142f60870` · subobject +0x0 · 16 slots

COL `0x1432b3800` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140aae3d0` | `CSceneStateBase::DeleteThis` | - |
| 1 | `0x140aae460` | `CSceneStateBase::IncRefCount` | - |
| 2 | `0x140aae390` | `CSceneStateBase::DecRefCount` | - |
| 3 | `0x140aae440` | `CSceneStateBase::GetRefCount` | - |
| 4 | `0x141750be0` | `CSceneStateMulti::TypeCast` | - |
| 5 | `0x141750b90` | `CSceneStateMulti::TypeCast` | - |
| 6 | `0x141750860` | `CSceneStateMulti::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x1417506f0` | `CSceneStateMulti::~CSceneStateMulti` | yes |
| 9 | `0x14174dd90` | `CSceneStateMulti::OnEnter` | - |
| 10 | `0x14174dff0` | `CSceneStateMulti::OnLeave` | - |
| 11 | `0x14174e150` | `CSceneStateMulti::OnUpdate` | - |
| 12 | `0x14174e6b0` | `CSceneStateMulti::OnPacket` | - |
| 13 | `0x14170b980` | `CSceneStateBase::OnWndMessage` | yes |
| 14 | `0x14170b9a0` | `CSceneStateBase::vfunc_14` | yes |
| 15 | `0x14174f3c0` | `CSceneStateMulti::vfunc_15` | - |

### Vftable `0x142f608f8` · subobject +0x10 · 8 slots

COL `0x1432b38a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a184c0` | `IWorldServiceCallback::vfunc_0` | - |
| 1 | `0x14174e880` | `CSceneStateMulti::vfunc_1` | - |
| 2 | `0x140a184f0` | `IWorldServiceCallback::vfunc_2` | - |
| 3 | `0x140a18530` | `IWorldServiceCallback::vfunc_3` | - |
| 4 | `0x14174e980` | `CSceneStateMulti::vfunc_4` | - |
| 5 | `0x140a184e0` | `IWorldServiceCallback::vfunc_5` | - |
| 6 | `0x140a18550` | `IWorldServiceCallback::vfunc_6` | - |
| 7 | `0x140a18520` | `IWorldServiceCallback::vfunc_7` | - |

### Vftable `0x142f60940` · subobject +0x18 · 1 slots

COL `0x1432b38c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14174ea50` | `CSceneStateMulti::OnMessage` | - |

Vftable symbol(s): `??_7CSceneStateMulti@@6BCSceneStateBase@@@`, `??_7CSceneStateMulti@@6BIWorldServiceCallback@@@`, `??_7CSceneStateMulti@@6BIMessageListener@@@`

*Nested types:* `BackUpCharacterInfo`

## CSceneStateRelocateWorld

**class** · size 0x20 (pin) · bases `CSceneStateBase`, `IWorldServiceCallback` (source) · vftable `0x142f60a60` (base subobject) · source `src/ms2/client/ms2/scenestaterelocateworld.h:8` · status partial

RTTI `name` · TD `0x143a950a0` · 2 RTTI vftables, 24 slots · flags: vtable-base-only, rtti-vftables

> // scenestaterelocateworld.h - CSceneStateRelocateWorld (efd RTTI name "CSceneStateRelocateWorld", class id 0x06200042):

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CSceneStateBase` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 4 | `IWorldServiceCallback` | 16 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nState` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CSceneStateRelocateWorld` | `0x141750f60` | `virtual`<br>`~CSceneStateRelocateWorld(`<br>`)` |

### Vftable `0x142f60a60` · subobject +0x0 · 16 slots

COL `0x1432b3a70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140aae3d0` | `CSceneStateBase::DeleteThis` | - |
| 1 | `0x140aae460` | `CSceneStateBase::IncRefCount` | - |
| 2 | `0x140aae390` | `CSceneStateBase::DecRefCount` | - |
| 3 | `0x140aae440` | `CSceneStateBase::GetRefCount` | - |
| 4 | `0x141751240` | `CSceneStateRelocateWorld::TypeCast` | - |
| 5 | `0x1417511f0` | `CSceneStateRelocateWorld::TypeCast` | - |
| 6 | `0x141751180` | `CSceneStateRelocateWorld::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x141751120` | `CSceneStateRelocateWorld::`<br>`~CSceneStateRelocateWorld` | yes |
| 9 | `0x141750fa0` | `CSceneStateRelocateWorld::OnEnter` | - |
| 10 | `0x141751020` | `CSceneStateRelocateWorld::OnLeave` | - |
| 11 | `0x141751060` | `CSceneStateRelocateWorld::OnUpdate` | - |
| 12 | `0x14170b960` | `CSceneStateBase::OnPacket` | yes |
| 13 | `0x14170b980` | `CSceneStateBase::OnWndMessage` | yes |
| 14 | `0x14170b9a0` | `CSceneStateBase::vfunc_14` | yes |
| 15 | `0x14170b9b0` | `CSceneStateBase::vfunc_15` | yes |

### Vftable `0x142f60ae8` · subobject +0x10 · 8 slots

COL `0x1432b3b08` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a184c0` | `IWorldServiceCallback::vfunc_0` | - |
| 1 | `0x140a184d0` | `IWorldServiceCallback::vfunc_1` | - |
| 2 | `0x140a184f0` | `IWorldServiceCallback::vfunc_2` | - |
| 3 | `0x140a18530` | `IWorldServiceCallback::vfunc_3` | - |
| 4 | `0x140a18540` | `IWorldServiceCallback::vfunc_4` | - |
| 5 | `0x140a184e0` | `IWorldServiceCallback::vfunc_5` | - |
| 6 | `0x140a18550` | `IWorldServiceCallback::vfunc_6` | - |
| 7 | `0x140a18520` | `IWorldServiceCallback::vfunc_7` | - |

Vftable symbol(s): `??_7CSceneStateRelocateWorld@@6BCSceneStateBase@@@`, `??_7CSceneStateRelocateWorld@@6BIWorldServiceCallback@@@`

## CScreenEffectBase

**class** · size 0x50 (pin) · bases `CPtred` (source) · vftable `0x142e379f0` · source `src/ms2/client/ms2/posteffectparam.h:65` · status full

RTTI `CScreenEffectBase` · TD `0x143a73540` · 1 RTTI vftables, 8 slots · 8 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nType` |  |
| +0x1c | `float` | `m_fDuration` | param+0x2c (or fadeStart+fadeEnd+hold<br>when fading) |
| +0x20 | `float` | `m_fFadeStart` | param+0x4c |
| +0x24 | `float` | `m_fFadeEnd` | param+0x50 |
| +0x28 | `float` | `m_fHold` | param+0x54 |
| +0x2c | `bool` | `m_bLoop` | param+0x30 |
| +0x2d | `bool` | `m_bEnding` |  |
| +0x2e | `bool` | `m_bUseFade` | param+0x48 |
| +0x2f | `bool` | `m_bStopped` |  |
| +0x30 | `bool` | `m_bStarted` |  |
| +0x38 | `double` | `m_dStartTime` |  |
| +0x40 | `int` | `m_nState` |  |
| +0x44 | `float` | `m_fAlpha` |  |
| +0x48 | `int` | `m_nFadeStartInterp` | = 1 |
| +0x4c | `int` | `m_nFadeEndInterp` | = 1 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CScreenEffectBase` | `0x140dbd650` | `virtual`<br>`~CScreenEffectBase()` |
| 1 | own | `vfunc_1` | `0x140dbd680` | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | `0x140dbd710` | `virtual bool vfunc_2()` |
| 3 | own | `vfunc_3` | `0x140dbd9c0` | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | `0x140dbda80` | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual int vfunc_5()`<br>`= 0` |
| 6 | own | `vfunc_6` | `0x140dbdab0` | `virtual bool vfunc_6(`<br>`bool b)` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7(`<br>`int nState, float`<br>`fAlpha) = 0` |

### Vftable `0x142e379f0` · subobject +0x0 · 8 slots

COL `0x143273d40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140dbdc40` | `CScreenEffectBase::~CScreenEffectBase` | yes |
| 1 | `0x140dbd680` | `CScreenEffectBase::vfunc_1` | yes |
| 2 | `0x140dbd710` | `CScreenEffectBase::vfunc_2` | yes |
| 3 | `0x140dbd9c0` | `CScreenEffectBase::vfunc_3` | yes |
| 4 | `0x140dbda80` | `CScreenEffectBase::vfunc_4` | yes |
| 5 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 6 | `0x140dbdab0` | `CScreenEffectBase::vfunc_6` | yes |
| 7 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

Vftable symbol(s): `??_7CScreenEffectBase@@6B@`

## CSelectableBeautyCinematicComponent

**class** · size 0x38 (scan) · bases `CSelectableDistractorCinematicComponent` (source) · vftable `0x142ea6c68` · source `src/ms2/client/ms2/cinematiccomponent.h:158` · status partial

RTTI `CSelectableBeautyCinematicComponent` · TD `0x143a82118` · 1 RTTI vftables, 7 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CSelectableDistractorC`<br>`inematicComponent` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `CDistractorCinematicComponent` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `CCinematicComponent` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CSelectableBeautyCinem`<br>`aticComponent` | `0x14107fbf0` | `virtual`<br>`~CSelectableBeautyCinem`<br>`aticComponent()` |
| 1 | own | `vfunc_1` | `0x14107fc20` | `virtual void vfunc_1(`<br>`int nSelect)` |
| 3 | own | `vfunc_3` | `0x141082e50` | `virtual int vfunc_3(`<br>`)` |
| 5 | own | `vfunc_5` | `0x14107fc50` | `virtual void vfunc_5(`<br>`ASObj& obj)` |

### Vftable `0x142ea6c68` · subobject +0x0 · 7 slots

COL `0x143286eb0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141082a40` | `CSelectableBeautyCinematicComponent::`<br>`~CSelectableBeautyCinematicComponent` | yes |
| 1 | `0x14107fc20` | `CSelectableBeautyCinematicComponent::`<br>`vfunc_1` | yes |
| 2 | `0x14107e570` | `CDistractorCinematicComponent::vfunc_2` | yes |
| 3 | `0x141082e50` | `CSelectableBeautyCinematicComponent::`<br>`vfunc_3` | yes |
| 4 | `0x1410830c0` | `CCinematicComponent::vfunc_4` | yes |
| 5 | `0x14107fc50` | `CSelectableBeautyCinematicComponent::`<br>`vfunc_5` | yes |
| 6 | `0x14107e600` | `CDistractorCinematicComponent::vfunc_6` | yes |

Vftable symbol(s): `??_7CSelectableBeautyCinematicComponent@@6B@`

## CSelectableDistractorCinematicComponent

**class** · size 0x38 (scan) · bases `CDistractorCinematicComponent` (source) · vftable `0x142ea6be8` · source `src/ms2/client/ms2/cinematiccomponent.h:139` · status partial

RTTI `CSelectableDistractorCinematicComponent` · TD `0x143a82090` · 1 RTTI vftables, 7 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CDistractorCinematicComponent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `CCinematicComponent` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CSelectableDistractorC`<br>`inematicComponent` | `0x14107f7f0` | `virtual`<br>`~CSelectableDistractorC`<br>`inematicComponent()` |
| 1 | own | `vfunc_1` | `0x14107f820` | `virtual void vfunc_1(`<br>`int nSelect)` |
| 3 | own | `vfunc_3` | `0x141082e60` | `virtual int vfunc_3(`<br>`)` |
| 5 | own | `vfunc_5` | `0x14107f850` | `virtual void vfunc_5(`<br>`ASObj& obj)` |

### Vftable `0x142ea6be8` · subobject +0x0 · 7 slots

COL `0x143286d88` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141082a80` | `CSelectableDistractorCinematicComponent::`<br>`~CSelectableDistractorCinematicComponent` | yes |
| 1 | `0x14107f820` | `CSelectableDistractorCinematicComponent::`<br>`vfunc_1` | yes |
| 2 | `0x14107e570` | `CDistractorCinematicComponent::vfunc_2` | yes |
| 3 | `0x141082e60` | `CSelectableDistractorCinematicComponent::`<br>`vfunc_3` | yes |
| 4 | `0x1410830c0` | `CCinematicComponent::vfunc_4` | yes |
| 5 | `0x14107f850` | `CSelectableDistractorCinematicComponent::`<br>`vfunc_5` | yes |
| 6 | `0x14107e600` | `CDistractorCinematicComponent::vfunc_6` | yes |

Vftable symbol(s): `??_7CSelectableDistractorCinematicComponent@@6B@`

## CSelectableTalkCinematicComponent

**class** · size 0x38 (scan) · bases `CDistractorCinematicComponent` (source) · vftable `0x142ea6ca8` · source `src/ms2/client/ms2/cinematiccomponent.h:168` · status partial

RTTI `CSelectableTalkCinematicComponent` · TD `0x143a82158` · 1 RTTI vftables, 7 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CDistractorCinematicComponent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `CCinematicComponent` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CSelectableTalkCinematicComponent` | `0x14107fcc0` | `virtual`<br>`~CSelectableTalkCinemat`<br>`icComponent()` |
| 1 | own | `vfunc_1` | `0x14107fcf0` | `virtual void vfunc_1(`<br>`int nSelect)` |
| 3 | own | `vfunc_3` | `0x141082e70` | `virtual int vfunc_3(`<br>`)` |
| 5 | own | `vfunc_5` | `0x14107fd20` | `virtual void vfunc_5(`<br>`ASObj& obj)` |

### Vftable `0x142ea6ca8` · subobject +0x0 · 7 slots

COL `0x143286f48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141082ac0` | `CSelectableTalkCinematicComponent::`<br>`~CSelectableTalkCinematicComponent` | yes |
| 1 | `0x14107fcf0` | `CSelectableTalkCinematicComponent::vfunc_1` | yes |
| 2 | `0x14107e570` | `CDistractorCinematicComponent::vfunc_2` | yes |
| 3 | `0x141082e70` | `CSelectableTalkCinematicComponent::vfunc_3` | yes |
| 4 | `0x1410830c0` | `CCinematicComponent::vfunc_4` | yes |
| 5 | `0x14107fd20` | `CSelectableTalkCinematicComponent::vfunc_5` | yes |
| 6 | `0x14107e600` | `CDistractorCinematicComponent::vfunc_6` | yes |

Vftable symbol(s): `??_7CSelectableTalkCinematicComponent@@6B@`

## CSellUGCMapCinematicComponent

**class** · size 0x38 (scan) · bases `CCinematicComponent` (source) · vftable `0x142ea6e18` · source `src/ms2/client/ms2/cinematiccomponent.h:231` · status partial

RTTI `CSellUGCMapCinematicComponent` · TD `0x143a822a0` · 1 RTTI vftables, 6 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CCinematicComponent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CSellUGCMapCinematicComponent` | `0x141081450` | `virtual`<br>`~CSellUGCMapCinematicComponent(`<br>`)` |
| 2 | own | `vfunc_2` | `0x141081480` | `virtual int vfunc_2(`<br>`int nMsg)` |
| 3 | own | `vfunc_3` | `0x141082e80` | `virtual int vfunc_3(`<br>`)` |
| 5 | own | `vfunc_5` | `0x141081530` | `virtual void vfunc_5(`<br>`ASObj& obj)` |

### Vftable `0x142ea6e18` · subobject +0x0 · 6 slots

COL `0x1432872e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141082b00` | `CSellUGCMapCinematicComponent::`<br>`~CSellUGCMapCinematicComponent` | yes |
| 1 | `0x141083070` | `CCinematicComponent::vfunc_1` | yes |
| 2 | `0x141081480` | `CSellUGCMapCinematicComponent::vfunc_2` | yes |
| 3 | `0x141082e80` | `CSellUGCMapCinematicComponent::vfunc_3` | yes |
| 4 | `0x1410830c0` | `CCinematicComponent::vfunc_4` | yes |
| 5 | `0x141081530` | `CSellUGCMapCinematicComponent::vfunc_5` | yes |

Vftable symbol(s): `??_7CSellUGCMapCinematicComponent@@6B@`

## CServerListTable

**class** · size 0x58 (pin) · bases `TSingleton<CServerListTable>`, `CValidData<CServerListTable>` (source) · vftable `0x142f61068` (base subobject) · source `src/ms2/client/ms2/serverlisttable.h:16` · status partial

RTTI `CServerListTable` · TD `0x143a950f8` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // One <server> row of serverList.xml. RTTI CServerListTable::ServerInfo, 0x38 bytes.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CServerListTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CServerListTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` |  |
| +0x10 | `Map` | `m_map` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CServerListTable` | `0x141751780` | `virtual`<br>`~CServerListTable()` |

### Vftable `0x142f61068` · subobject +0x0 · 1 slots

COL `0x1432b3bd8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417522f0` | `CServerListTable::~CServerListTable` | yes |

### Vftable `0x142f61078` · subobject +0x8 · 1 slots

COL `0x1432b3d28` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141752220` | `CServerListTable::~CServerListTable` | yes |

Vftable symbol(s): `??_7CServerListTable@@6B?$TSingleton@VCServerListTable@@@@@`, `??_7CServerListTable@@6B?$CValidData@VCServerListTable@@@@@`

*Nested types:* `ServerInfo`

## cShapeDescCopier

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/pathengine/buildfromphysx.cpp:141` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `std::map<NxTriangleMesh*,`<br>`NxTriangleMesh*>` | `_recookedMeshes` |  |
| - | `std::vector<NxShapeDesc*>` | `_descs` |  |

## CSidePopupCondition

**class** · size 0x20 (pin) · bases `ClassObject` (source) · vftable `0x142e5b3b0` · source `src/ms2/client/ms2/uisidepopuptalk.h:47` · status full

RTTI `CSidePopupCondition` · TD `0x143a7bc90` · 1 RTTI vftables, 5 slots · 5 recovered slots · flags: rtti-vftables

> // RTTI .?AVCSidePopupCondition@@, vftable 0x142e5b3b0 (5 slots), 0x20 bytes. The dtors are implicit.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_nId` | "key": quest id / npc id |
| +0x1c | `eSidePopupEvent` | `m_eKind` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x140e8d7d0` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x140e8d860` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |

### Vftable `0x142e5b3b0` · subobject +0x0 · 5 slots

COL `0x14327b6e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e916b0` | `CSidePopupCondition::~CSidePopupCondition` | - |
| 1 | `0x140e8d7d0` | `CSidePopupCondition::GetTypeName` | yes |
| 2 | `0x140e8d860` | `CSidePopupCondition::vfunc_2` | yes |
| 3 | `0x140e91ba0` | `CSidePopupCondition::vfunc_3` | - |
| 4 | `0x140e91b90` | `CSidePopupCondition::vfunc_4` | - |

Vftable symbol(s): `??_7CSidePopupCondition@@6B@`

## CSidePopupConditionBossRegen

**class** · size 0x20 (scan) · bases `CSidePopupCondition` (source) · vftable `0x142e5b470` · source `src/ms2/client/ms2/uisidepopuptalk.h:89` · status partial

RTTI `CSidePopupConditionBossRegen` · TD `0x143a7bd68` · 1 RTTI vftables, 5 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CSidePopupCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x140e8dc80` | `virtual CStringW GetTypeName(`<br>`)` |

### Vftable `0x142e5b470` · subobject +0x0 · 5 slots

COL `0x14327b918` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e916f0` | `CSidePopupConditionBossRegen::`<br>`~CSidePopupConditionBossRegen` | - |
| 1 | `0x140e8dc80` | `CSidePopupConditionBossRegen::GetTypeName` | yes |
| 2 | `0x140e8d860` | `CSidePopupCondition::vfunc_2` | yes |
| 3 | `0x140e91ba0` | `CSidePopupCondition::vfunc_3` | - |
| 4 | `0x140e91b90` | `CSidePopupCondition::vfunc_4` | - |

Vftable symbol(s): `??_7CSidePopupConditionBossRegen@@6B@`

## CSidePopupConditionQuestAccept

**class** · size 0x20 (scan) · bases `CSidePopupCondition` (source) · vftable `0x142e5b3e0` · source `src/ms2/client/ms2/uisidepopuptalk.h:64` · status partial

RTTI `CSidePopupConditionQuestAccept` · TD `0x143a7bcc0` · 1 RTTI vftables, 5 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CSidePopupCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x140e8d900` | `virtual CStringW GetTypeName(`<br>`)` |

### Vftable `0x142e5b3e0` · subobject +0x0 · 5 slots

COL `0x14327b768` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e91730` | `CSidePopupConditionQuestAccept::`<br>`~CSidePopupConditionQuestAccept` | - |
| 1 | `0x140e8d900` | `CSidePopupConditionQuestAccept::GetTypeName` | yes |
| 2 | `0x140e8d860` | `CSidePopupCondition::vfunc_2` | yes |
| 3 | `0x140e91ba0` | `CSidePopupCondition::vfunc_3` | - |
| 4 | `0x140e91b90` | `CSidePopupCondition::vfunc_4` | - |

Vftable symbol(s): `??_7CSidePopupConditionQuestAccept@@6B@`

## CSidePopupConditionQuestComplete

**class** · size 0x20 (scan) · bases `CSidePopupCondition` (source) · vftable `0x142e5b440` · source `src/ms2/client/ms2/uisidepopuptalk.h:81` · status partial

RTTI `CSidePopupConditionQuestComplete` · TD `0x143a7bd30` · 1 RTTI vftables, 5 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CSidePopupCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x140e8db90` | `virtual CStringW GetTypeName(`<br>`)` |

### Vftable `0x142e5b440` · subobject +0x0 · 5 slots

COL `0x14327b888` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e91770` | `CSidePopupConditionQuestComplete::`<br>`~CSidePopupConditionQuestComplete` | - |
| 1 | `0x140e8db90` | `CSidePopupConditionQuestComplete::`<br>`GetTypeName` | yes |
| 2 | `0x140e8d860` | `CSidePopupCondition::vfunc_2` | yes |
| 3 | `0x140e91ba0` | `CSidePopupCondition::vfunc_3` | - |
| 4 | `0x140e91b90` | `CSidePopupCondition::vfunc_4` | - |

Vftable symbol(s): `??_7CSidePopupConditionQuestComplete@@6B@`

## CSidePopupConditionQuestProgress

**class** · size 0x40 (pin) · bases `CSidePopupCondition` (source) · vftable `0x142e5b4a0` · source `src/ms2/client/ms2/uisidepopuptalk.h:98` · status partial

RTTI `CSidePopupConditionQuestProgress` · TD `0x143a7bda0` · 1 RTTI vftables, 5 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CSidePopupCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `ATL::CAtlArray<int>` | `m_args` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x140e8dd70` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x140e8de10` | `virtual void vfunc_2(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x140e8de60` | `virtual int vfunc_3()` |
| 4 | own | `vfunc_4` | `0x140e8de80` | `virtual int vfunc_4()` |

### Vftable `0x142e5b4a0` · subobject +0x0 · 5 slots

COL `0x14327b9a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e917b0` | `CSidePopupConditionQuestProgress::`<br>`~CSidePopupConditionQuestProgress` | - |
| 1 | `0x140e8dd70` | `CSidePopupConditionQuestProgress::`<br>`GetTypeName` | yes |
| 2 | `0x140e8de10` | `CSidePopupConditionQuestProgress::vfunc_2` | yes |
| 3 | `0x140e8de60` | `CSidePopupConditionQuestProgress::vfunc_3` | yes |
| 4 | `0x140e8de80` | `CSidePopupConditionQuestProgress::vfunc_4` | yes |

Vftable symbol(s): `??_7CSidePopupConditionQuestProgress@@6B@`

## CSidePopupConditionQuestSatisfied

**class** · size 0x20 (scan) · bases `CSidePopupCondition` (source) · vftable `0x142e5b410` · source `src/ms2/client/ms2/uisidepopuptalk.h:72` · status partial

RTTI `CSidePopupConditionQuestSatisfied` · TD `0x143a7bcf8` · 1 RTTI vftables, 5 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CSidePopupCondition` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x140e8d9f0` | `virtual CStringW GetTypeName(`<br>`)` |
| 4 | own | `vfunc_4` | `0x140e8da80` | `virtual int vfunc_4()` |

### Vftable `0x142e5b410` · subobject +0x0 · 5 slots

COL `0x14327b7f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e917f0` | `CSidePopupConditionQuestSatisfied::`<br>`~CSidePopupConditionQuestSatisfied` | - |
| 1 | `0x140e8d9f0` | `CSidePopupConditionQuestSatisfied::`<br>`GetTypeName` | yes |
| 2 | `0x140e8d860` | `CSidePopupCondition::vfunc_2` | yes |
| 3 | `0x140e91ba0` | `CSidePopupCondition::vfunc_3` | - |
| 4 | `0x140e8da80` | `CSidePopupConditionQuestSatisfied::vfunc_4` | yes |

Vftable symbol(s): `??_7CSidePopupConditionQuestSatisfied@@6B@`

## CSidePopupTalkTable

**class** · size 0x10 (pin) · vftable `0x142e5b4d0` · source `src/ms2/client/ms2/uisidepopuptalk.h:114` · status full

RTTI `PopupData::CSidePopupTalkTable` · flags: vtable-slots-unknown

> // RTTI .?AVPopupData@CSidePopupTalkTable@@, vftable 0x142e5b4d0, 0x48 bytes.

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `PopupMap` | `m_popups` |  |

*Nested types:* `PopupData`

## CSimpleSocket

**class** · size 0x28 (pin) · bases `CSocketBase` (source) · vftable `0x142ecd298` · source `src/ms2/client/ms2/gamesocket.h:60` · status partial

RTTI `CSimpleSocket` · TD `0x143a85110` · 1 RTTI vftables, 5 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CSocketBase` | 8 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_SocketPtr<CSocketThread>` | `m_worker` |  |
| - | `ISocketCallBack*` | `m_callback` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CSimpleSocket` | - | `virtual ~CSimpleSocket()` |
| 1 | own | `vfunc_1` | - | `virtual int vfunc_1(char*,int)` |
| 2 | own | `vfunc_2` | - | `virtual int vfunc_2(const char*,`<br>`int)` |
| 3 | own | `vfunc_3` | - | `virtual int vfunc_3(char*,int)` |
| 4 | own | `vfunc_4` | - | `virtual int vfunc_4(const char*,`<br>`int)` |

### Vftable `0x142ecd298` · subobject +0x0 · 5 slots

COL `0x14328dec0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1412692f0` | `CSimpleSocket::~CSimpleSocket` | yes |
| 1 | `0x14126b3a0` | `CSimpleSocket::vfunc_1` | yes |
| 2 | `0x14126ca60` | `CSimpleSocket::vfunc_2` | yes |
| 3 | `0x14126b470` | `CSimpleSocket::vfunc_3` | yes |
| 4 | `0x14126ca90` | `CSimpleSocket::vfunc_4` | yes |

Vftable symbol(s): `??_7CSimpleSocket@@6B@`

## CSkillCollisionManager

**class** · size 0x80 (pin) · bases `TSingleton<CSkillCollisionManager>` (source) · vftable `0x142f61408` · source `src/ms2/client/ms2/skillcollisionmanager.h:19` · status partial

RTTI `name` · TD `0x143a95258` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // skillcollisionmanager.h - CSkillCollisionManager (RTTI name): owns the debug collision shapes of skill areas.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CSkillCollisionManager>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `CacheMap` | `m_mapCache` |  |
| +0x38 | `ActiveMap` | `m_mapActive` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CSkillCollisionManager` | `0x141754520` | `virtual`<br>`~CSkillCollisionManager(`<br>`)` |

### Vftable `0x142f61408` · subobject +0x0 · 1 slots

COL `0x1432b3f98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417564b0` | `CSkillCollisionManager::`<br>`~CSkillCollisionManager` | yes |

Vftable symbol(s): `??_7CSkillCollisionManager@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/mainsystem.cpp:89`

## CSkillMagicControlGuide

**class** · size 0xdd8 (pin) · bases `CGuideObject` (source) · vftable `0x142eaaef0` (base subobject) · source `src/ms2/client/ms2/cubecraft_1.h:193` · status partial

RTTI `CSkillMagicControlGuide` · TD `0x143a82630` · 2 RTTI vftables, 136 slots · flags: vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideObject` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `PCBase` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `GameObject` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 6 | `NiActorManager::`<br>`CallbackObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xda8 | `MS2Ptr<`<br>`Unk_SkillMagicInfo>` | `m_spInfo` |  |
| +0xdb8 | `efd::Point3` | `m_kAim` | (assigned with<br>Point3::operator=<br>0x140194470) |
| +0xdc4 | `bool` | `m_bControl` |  |
| +0xdc8 | `float` | `m_fDc8` |  |
| +0xdcc | `float` | `m_fDcc` |  |
| +0xdd0 | `bool` | `m_bReleased` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CSkillMagicControlGuide` | `0x1410a5e50` | `virtual`<br>`~CSkillMagicControlGuide(`<br>`)` |
| 11 | own | `vfunc_11` | `0x1410a65c0` | `virtual int vfunc_11(`<br>`) override` |
| 24 | own | `vfunc_24` | `0x1410a65e0` | `virtual void vfunc_24(`<br>`int n) override` |
| 53 | own | `vfunc_53` | `0x1410a6840` | `virtual void vfunc_53(`<br>`float f) override` |
| 125 | own | `vfunc_125` | `0x1410a64d0` | `virtual void`<br>`vfunc_125(double`<br>`fTime) override` |
| 127 | own | `vfunc_127` | `0x1410a60e0` | `virtual void`<br>`vfunc_127() override` |
| 128 | own | `vfunc_128` | `0x1410a63d0` | `virtual void`<br>`vfunc_128() override` |

### Vftable `0x142eaaef0` · subobject +0x0 · 130 slots

COL `0x143287f48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409f2f00` | `GameObject::DeleteThis` | - |
| 1 | `0x1409f2fe0` | `GameObject::IncRefCount` | yes |
| 2 | `0x1409f2ec0` | `GameObject::DecRefCount` | - |
| 3 | `0x1409f2fc0` | `GameObject::GetRefCount` | - |
| 4 | `0x1410a7c00` | `CSkillMagicControlGuide::TypeCast` | - |
| 5 | `0x1410a7bb0` | `CSkillMagicControlGuide::TypeCast` | - |
| 6 | `0x1410a75f0` | `CSkillMagicControlGuide::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x1410a73a0` | `CSkillMagicControlGuide::`<br>`~CSkillMagicControlGuide` | yes |
| 9 | `0x14166b470` | `PCBase::vfunc_9` | yes |
| 10 | `0x14166b550` | `PCBase::vfunc_10` | yes |
| 11 | `0x1410a65c0` | `CSkillMagicControlGuide::vfunc_11` | yes |
| 12 | `0x14166b810` | `PCBase::vfunc_12` | yes |
| 13 | `0x14123b9f0` | `GameObject::vfunc_13` | yes |
| 14 | `0x14166b880` | `PCBase::vfunc_14` | yes |
| 15 | `0x14166b990` | `PCBase::vfunc_15` | yes |
| 16 | `0x14166b9e0` | `PCBase::vfunc_16` | yes |
| 17 | `0x14123bec0` | `GameObject::vfunc_17` | yes |
| 18 | `0x14166bbe0` | `PCBase::vfunc_18` | yes |
| 19 | `0x14166bb10` | `PCBase::vfunc_19` | yes |
| 20 | `0x14166bc50` | `PCBase::vfunc_20` | yes |
| 21 | `0x14166bb60` | `PCBase::vfunc_21` | yes |
| 22 | `0x14123c3a0` | `GameObject::vfunc_22` | yes |
| 23 | `0x14166c5b0` | `PCBase::vfunc_23` | yes |
| 24 | `0x1410a65e0` | `CSkillMagicControlGuide::vfunc_24` | yes |
| 25 | `0x1409f2fb0` | `GameObject::vfunc_25` | - |
| 26 | `0x14166bd70` | `PCBase::vfunc_26` | yes |
| 27 | `0x14123c750` | `GameObject::vfunc_27` | yes |
| 28 | `0x14123c770` | `GameObject::vfunc_28` | yes |
| 29 | `0x14123c790` | `GameObject::vfunc_29` | yes |
| 30 | `0x14123c9f0` | `GameObject::vfunc_30` | yes |
| 31 | `0x14123cad0` | `GameObject::vfunc_31` | yes |
| 32 | `0x14166bdd0` | `PCBase::vfunc_32` | yes |
| 33 | `0x14123cf10` | `GameObject::vfunc_33` | yes |
| 34 | `0x14123cfb0` | `GameObject::vfunc_34` | yes |
| 35 | `0x14123d040` | `GameObject::vfunc_35` | yes |
| 36 | `0x14123d0e0` | `GameObject::vfunc_36` | yes |
| 37 | `0x14166bcc0` | `PCBase::vfunc_37` | yes |
| 38 | `0x14123d250` | `GameObject::vfunc_38` | yes |
| 39 | `0x14123d640` | `GameObject::vfunc_39` | yes |
| 40 | `0x14123d650` | `GameObject::vfunc_40` | yes |
| 41 | `0x14123d750` | `GameObject::vfunc_41` | yes |
| 42 | `0x14123d6f0` | `GameObject::vfunc_42` | yes |
| 43 | `0x14123d9c0` | `GameObject::vfunc_43` | yes |
| 44 | `0x14123d9f0` | `GameObject::vfunc_44` | yes |
| 45 | `0x1409f3000` | `GameObject::vfunc_45` | - |
| 46 | `0x14123da30` | `GameObject::vfunc_46` | yes |
| 47 | `0x14123db10` | `GameObject::vfunc_47` | yes |
| 48 | `0x14123dc10` | `GameObject::vfunc_48` | yes |
| 49 | `0x14123dd00` | `GameObject::vfunc_49` | yes |
| 50 | `0x14123dd10` | `GameObject::vfunc_50` | yes |
| 51 | `0x14123de70` | `GameObject::vfunc_51` | yes |
| 52 | `0x14166c640` | `PCBase::vfunc_52` | yes |
| 53 | `0x1410a6840` | `CSkillMagicControlGuide::vfunc_53` | yes |
| 54 | `0x14123e220` | `GameObject::vfunc_54` | yes |
| 55 | `0x14123e450` | `GameObject::vfunc_55` | yes |
| 56 | `0x14123e3f0` | `GameObject::vfunc_56` | yes |
| 57 | `0x14166c7d0` | `PCBase::vfunc_57` | yes |
| 58 | `0x14166c7e0` | `PCBase::vfunc_58` | yes |
| 59 | `0x14166c800` | `PCBase::vfunc_59` | yes |
| 60 | `0x14166c9b0` | `PCBase::vfunc_60` | yes |
| 61 | `0x14166ca00` | `PCBase::vfunc_61` | yes |
| 62 | `0x14166ca10` | `PCBase::vfunc_62` | yes |
| 63 | `0x14166ce00` | `PCBase::vfunc_63` | yes |
| 64 | `0x14166cec0` | `PCBase::vfunc_64` | yes |
| 65 | `0x14166ced0` | `PCBase::vfunc_65` | yes |
| 66 | `0x14166cef0` | `PCBase::vfunc_66` | yes |
| 67 | `0x14166cf40` | `PCBase::vfunc_67` | yes |
| 68 | `0x14166e100` | `PCBase::vfunc_68` | yes |
| 69 | `0x14166f9f0` | `PCBase::vfunc_69` | yes |
| 70 | `0x14166fa00` | `PCBase::vfunc_70` | yes |
| 71 | `0x14166fa30` | `PCBase::vfunc_71` | yes |
| 72 | `0x14166fa60` | `PCBase::vfunc_72` | yes |
| 73 | `0x14166fa70` | `PCBase::vfunc_73` | yes |
| 74 | `0x14166fbf0` | `PCBase::vfunc_74` | yes |
| 75 | `0x14166fc70` | `PCBase::vfunc_75` | yes |
| 76 | `0x14166fcf0` | `PCBase::vfunc_76` | yes |
| 77 | `0x14166fd50` | `PCBase::vfunc_77` | yes |
| 78 | `0x14166fda0` | `PCBase::vfunc_78` | yes |
| 79 | `0x14166fdb0` | `PCBase::vfunc_79` | yes |
| 80 | `0x14166fde0` | `PCBase::vfunc_80` | yes |
| 81 | `0x14166fe20` | `PCBase::vfunc_81` | yes |
| 82 | `0x14166fe60` | `PCBase::vfunc_82` | yes |
| 83 | `0x14166fea0` | `PCBase::vfunc_83` | yes |
| 84 | `0x14166fee0` | `PCBase::vfunc_84` | yes |
| 85 | `0x14166ff20` | `PCBase::vfunc_85` | yes |
| 86 | `0x14166ff60` | `PCBase::vfunc_86` | yes |
| 87 | `0x14166ffa0` | `PCBase::vfunc_87` | yes |
| 88 | `0x14166ffe0` | `PCBase::vfunc_88` | yes |
| 89 | `0x141670450` | `PCBase::vfunc_89` | yes |
| 90 | `0x141670a90` | `PCBase::vfunc_90` | yes |
| 91 | `0x141670cd0` | `PCBase::vfunc_91` | yes |
| 92 | `0x141670d10` | `PCBase::vfunc_92` | yes |
| 93 | `0x141671130` | `PCBase::vfunc_93` | yes |
| 94 | `0x141671380` | `PCBase::vfunc_94` | yes |
| 95 | `0x141671620` | `PCBase::vfunc_95` | yes |
| 96 | `0x141671680` | `PCBase::vfunc_96` | yes |
| 97 | `0x141671720` | `PCBase::vfunc_97` | yes |
| 98 | `0x1416718d0` | `PCBase::vfunc_98` | yes |
| 99 | `0x141671b70` | `PCBase::vfunc_99` | yes |
| 100 | `0x141672910` | `PCBase::vfunc_100` | yes |
| 101 | `0x141672de0` | `PCBase::vfunc_101` | yes |
| 102 | `0x141673890` | `PCBase::vfunc_102` | yes |
| 103 | `0x1416738c0` | `PCBase::vfunc_103` | yes |
| 104 | `0x1416739c0` | `PCBase::vfunc_104` | yes |
| 105 | `0x141673a10` | `PCBase::vfunc_105` | yes |
| 106 | `0x141674750` | `PCBase::vfunc_106` | yes |
| 107 | `0x141674020` | `PCBase::vfunc_107` | yes |
| 108 | `0x141674bf0` | `PCBase::vfunc_108` | yes |
| 109 | `0x141674c00` | `PCBase::vfunc_109` | yes |
| 110 | `0x141674c50` | `PCBase::vfunc_110` | yes |
| 111 | `0x141674c60` | `PCBase::vfunc_111` | yes |
| 112 | `0x141674d80` | `PCBase::vfunc_112` | yes |
| 113 | `0x141674ec0` | `PCBase::vfunc_113` | yes |
| 114 | `0x1410a1720` | `CGuideObject::vfunc_114` | yes |
| 115 | `0x1410a1240` | `CGuideObject::vfunc_115` | yes |
| 116 | `0x1410a1190` | `CGuideObject::vfunc_116` | yes |
| 117 | `0x1416752a0` | `PCBase::vfunc_117` | yes |
| 118 | `0x1416752f0` | `PCBase::vfunc_118` | yes |
| 119 | `0x141675450` | `PCBase::vfunc_119` | yes |
| 120 | `0x141676b90` | `PCBase::vfunc_120` | yes |
| 121 | `0x1416773f0` | `PCBase::vfunc_121` | yes |
| 122 | `0x1416781c0` | `PCBase::vfunc_122` | yes |
| 123 | `0x1416790b0` | `PCBase::vfunc_123` | yes |
| 124 | `0x1410a0ff0` | `CGuideObject::vfunc_124` | yes |
| 125 | `0x1410a64d0` | `CSkillMagicControlGuide::vfunc_125` | yes |
| 126 | `0x1410a1340` | `CGuideObject::vfunc_126` | yes |
| 127 | `0x1410a60e0` | `CSkillMagicControlGuide::vfunc_127` | yes |
| 128 | `0x1410a63d0` | `CSkillMagicControlGuide::vfunc_128` | yes |
| 129 | `0x1410a1830` | `CGuideObject::vfunc_129` | yes |

### Vftable `0x142eab308` · subobject +0x8 · 6 slots

COL `0x143287ff0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1410a7234` | `CSkillMagicControlGuide::`<br>`~CSkillMagicControlGuide` | yes |
| 1 | `0x14166bec0` | `PCBase::AnimActivated` | yes |
| 2 | `0x14123d5c0` | `GameObject::AnimDeactivated` | yes |
| 3 | `0x14123d5e0` | `GameObject::AnimCompleted` | yes |
| 4 | `0x14166bf40` | `PCBase::TextKeyEvent` | yes |
| 5 | `0x14166c550` | `PCBase::EndOfSequence` | yes |

Vftable symbol(s): `??_7CSkillMagicControlGuide@@6BIBase@efd@@@`, `??_7CSkillMagicControlGuide@@6BCallbackObject@NiActorManager@@@`

## CSkillMeterData

**class** · size 0x58 (pin) · bases `CPtred` (source) · vftable `0x142eb83b8` · source `src/ms2/client/ms2/dpsmetersystem.h:51` · status full

RTTI `CSkillMeterData` · TD `0x143a82fa0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nSkillId` |  |
| +0x1c | `short` | `m_nLevel` |  |
| +0x20 | `__int64` | `m_nTotal` |  |
| +0x28 | `__int64` | `m_nNormal` |  |
| +0x30 | `__int64` | `m_nCritical` |  |
| +0x38 | `int` | `m_nHit` |  |
| +0x3c | `int` | `m_nMiss` |  |
| +0x40 | `int` | `m_nAttribute` |  |
| +0x48 | `__int64` | `m_nNormalMax` |  |
| +0x50 | `__int64` | `m_nCriticalMax` |  |

### Vftable `0x142eb83b8` · subobject +0x0 · 1 slots

COL `0x1432896e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141186900` | `CSkillMeterData::~CSkillMeterData` | - |

Vftable symbol(s): `??_7CSkillMeterData@@6B@`

## CSkillPointSimulator

**class** · size 0x150 (pin) · bases `CPtred` (source) · vftable `0x142dd1ae0` · source `src/ms2/client/ms2/skillpointsimulator.h:17` · status partial

RTTI `CSkillPointSimulator` · TD `0x143a6bf68` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // skillpointsimulator.h - CSkillPointSimulator (RTTI .?AVCSkillPointSimulator@@, 0x150 bytes, CPtred base): the skill

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned short` | `m_nLevel` | character level |
| +0x1c | `int` | `m_nJobCode` |  |
| +0x20 | `int` | `m_nJobRank` |  |
| +0x28 | `SkillMap` | `m_mapSnapshot` | skill id -> JobSkill |
| +0x70 | `SkillMap` | `m_mapEdit` |  |
| +0xb8 | `Unk_FieldIdListMap` | `m_mapUnused` | (only constructed) |
| +0x100 | `int` | `m_nSpent` | points spent on the learnt<br>skills |
| +0x104 | `int` | `m_nRemain` |  |
| +0x108 | `int` | `m_nBonus` |  |
| +0x110 | `PointMap` | `m_mapTotal` | rank -> points granted |
| +0x120 | `PointMap` | `m_mapRemain` |  |
| +0x130 | `PointMap` | `m_mapSpent` |  |
| +0x140 | `PointMap` | `m_mapExtra` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CSkillPointSimulator` | `0x140abc450` | `virtual`<br>`~CSkillPointSimulator(`<br>`)` |

### Vftable `0x142dd1ae0` · subobject +0x0 · 1 slots

COL `0x14325c510` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140abf0d0` | `CSkillPointSimulator::~CSkillPointSimulator` | yes |

Vftable symbol(s): `??_7CSkillPointSimulator@@6B@`

## CSkillRecord

**class** · size 0x1c0 (pin) · bases `CPtred` (source) · vftable `0x142f616f0` · source `src/ms2/client/ms2/skillrecord.h:89` · status partial

RTTI `names` · TD `0x143a952c8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // skillrecord.h - the skill cast records of ?\skillrecord.cpp (RTTI names: SkillTargetRecord, CSkillRecord,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nTick` |  |
| +0x1c | `int` | `m_nSendTick` |  |
| +0x20 | `int` | `m_nSendCount` |  |
| +0x28 | `__int64` | `m_nCastId` |  |
| +0x30 | `MS2Ptr<SkillData>` | `m_spSkill` |  |
| +0x40 | `MS2Ptr<SkillLevelData>` | `m_spLevel` |  |
| +0x50 | `Vector3` | `m_ptPos` |  |
| +0x5c | `Vector3` | `m_ptDir` |  |
| +0x68 | `Vector3` | `m_ptRot` |  |
| +0x74 | `float` | `m_fCooldown` | (0: the motion's) |
| +0x78 | `float` | `m_fDuration` |  |
| +0x7c | `float` | `m_fElapsed` |  |
| +0x80 | `float` | `m_f80` |  |
| +0x84 | `int` | `m_n84` |  |
| +0x88 | `int` | `m_n88` |  |
| +0x8c | `int` | `m_nMotion` |  |
| +0x90 | `int` | `m_nAttack` |  |
| +0x94 | `int` | `m_nAttackIndex` |  |
| +0x98 | `int` | `m_n98` |  |
| +0x9c | `int` | `m_n9c` |  |
| +0xa0 | `int` | `m_nA0` |  |
| +0xa4 | `int` | `m_nA4` |  |
| +0xa8 | `int` | `m_nA8` |  |
| +0xac | `bool` | `m_bAC` |  |
| +0xad | `bool` | `m_bAD` |  |
| +0xae | `bool` | `m_bAE` |  |
| +0xb0 | `int` | `m_nB0` |  |
| +0xb8 | `CString` | `m_strB8` |  |
| +0xc0 | `ATL::CAtlMap<int, int>` | `m_mapC0` |  |
| +0x108 | `ATL::CAtlList<Unk_SocketPtr<`<br>`CMagicModel> >` | `m_magics` |  |
| +0x138 | `ATL::CRBMap<CString,`<br>`unsigned int>` | `m_map138` |  |
| +0x168 | `ATL::CAtlMap<unsigned,`<br>`TargetSetPtr>` | `m_targets` |  |
| +0x1b0 | `bool` | `m_bEnd` |  |
| +0x1b8 | `__int64` | `m_n1b8` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CSkillRecord` | `0x141759520` | `virtual ~CSkillRecord()` |

### Vftable `0x142f616f0` · subobject +0x0 · 1 slots

COL `0x1432b4090` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14175b740` | `CSkillRecord::~CSkillRecord` | yes |

Vftable symbol(s): `??_7CSkillRecord@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/avatarpc.cpp:249`, `src/ms2/client/ms2/mypc.cpp:554`, `src/ms2/client/ms2/pcbase.cpp:505`, `src/ms2/client/ms2/petmanager.cpp:79`, `src/ms2/client/ms2/statefall.cpp:77`, `src/ms2/client/ms2/stateholddata.cpp:87`, `src/ms2/client/ms2/stateusefurnituredata.cpp:58`, `src/ms2/client/ms2/statewaitingselect.cpp:43`, `src/ms2/client/ms2/uimessagebox.cpp:312`

## CSkillSystem

**class** · size 0x1f0 (pin) · vftable `0x142f62e30` · source `src/ms2/client/ms2/skillsystem.h:51` · status partial

RTTI `CSkillSystem` · TD `0x143a953b8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // One learned emotion (RTTI CSkillSystem::stEmotion, 0x40). ctor 0x141764340, deleting dtor 0x14176cfe0.

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `MyPC*` | `m_pOwner` |  |
| +0x10 | `float` | `m_fLastCastTime` |  |
| +0x14 | `int` | `m_nLastCastSkill` |  |
| +0x18 | `int` | `m_nShowError` | (1) |
| +0x20 | `ATL::CAtlMap<unsigned`<br>`__int64,`<br>`Unk_SkillCooltime>` | `m_mapCooltime` | by the cooldown key |
| +0x68 | `std::vector<MS2Ptr<`<br>`stEmotion> >` | `m_vEmotions` |  |
| +0x80 | `int` | `m_nGroundState` |  |
| +0x84 | `float` | `m_fGroundDistance` |  |
| +0x88 | `int` | `m_nCastAllowed` |  |
| +0x90 | `ATL::CAtlList<unsigned>` | `m_lstLapenSkills` |  |
| +0xc0 | `ATL::CAtlList<unsigned>` | `m_lstLapenChains` |  |
| +0xf0 | `int` | `m_nLapenJob` | (1) |
| +0xf4 | `int` | `m_nf4` |  |
| +0xf8 | `ATL::CAtlList<MS2Ptr<`<br>`CSkillCompactControlConfig>`<br>`>` | `m_lstCompact` |  |
| +0x128 | `MS2Ptr<`<br>`CSkillCompactControlConfig>` | `m_spCompact` |  |
| +0x138 | `unsigned` | `m_nLapenTick` |  |
| +0x13c | `int` | `m_nLapenDirty` | (1) |
| +0x140 | `MS2Ptr<CSkillSet>` | `m_spSkillSet` |  |
| +0x150 | `std::list<unsigned>` | `m_lstSkillSets` |  |
| +0x160 | `ATL::CAtlMap<unsigned,`<br>`int>` | `m_mapUses` | uses by recharge id |
| +0x1a8 | `ATL::CAtlMap<unsigned,`<br>`unsigned>` | `m_mapRechargeTick` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CSkillSystem` | `0x141764900` | `virtual ~CSkillSystem()` |

### Vftable `0x142f62e30` · subobject +0x0 · 1 slots

COL `0x1432b4460` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14176cfa0` | `CSkillSystem::~CSkillSystem` | yes |

Vftable symbol(s): `??_7CSkillSystem@@6B@`

*Nested types:* `stEmotion`

## CSkillTierOption

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142d94bd0` · source `src/ms2/client/ms2/skilltieroptionmanager.h:22` · status full

RTTI `CSkillTierOptionManager` · TD `0x143a65688` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // skilltieroptionmanager.h - CSkillTierOptionManager (RTTI .?AVCSkillTierOptionManager@@, 0xe0 bytes) and CSkillTierOption

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `void*` | `m_18` |  |
| +0x20 | `TPtrValue<Unk_SkillJobMap>` | `m_skills` |  |

### Vftable `0x142d94bd0` · subobject +0x0 · 1 slots

COL `0x14324c188` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14080d0e0` | `CSkillTierOption::~CSkillTierOption` | - |

Vftable symbol(s): `??_7CSkillTierOption@@6B@`

## CSkillTierOptionManager

**class** · size 0xe0 (pin) · bases `CPtred` (source) · vftable `0x142d94be0` · source `src/ms2/client/ms2/skilltieroptionmanager.h:34` · status full

RTTI `CSkillTierOptionManager` · TD `0x143a65738` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // skilltieroptionmanager.h - CSkillTierOptionManager (RTTI .?AVCSkillTierOptionManager@@, 0xe0 bytes) and CSkillTierOption

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `PC*` | `m_pOwner` |  |
| +0x20 | `CLockCriticalSection` | `m_lock` |  |
| +0x50 | `ATL::CAtlMap<unsigned int,`<br>`unsigned short>` | `m_skillLevels` | skill id -> level |
| +0x98 | `ATL::CAtlMap<TierId, unsigned`<br>`short>` | `m_tierLevels` | tier id -> level |

### Vftable `0x142d94be0` · subobject +0x0 · 1 slots

COL `0x14324c288` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14080d120` | `CSkillTierOptionManager::`<br>`~CSkillTierOptionManager` | - |

Vftable symbol(s): `??_7CSkillTierOptionManager@@6B@`

## CSliderProp

**class** · size 0x170 (pin) · bases `CMS2PropertyGridProperty` (source) · vftable `0x142f864e8` · source `src/ms2/client/ms2/toolpropertygrid.h:28` · status partial

RTTI `CSliderProp` · TD `0x143a97278` · 1 RTTI vftables, 50 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CMS2PropertyGridProperty` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `CMFCPropertyGridProperty` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CObject` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x160 | `float` | `m_fScale` | slider ticks per unit |
| +0x164 | `int` | `m_nMin` |  |
| +0x168 | `int` | `m_nMax` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CSliderProp` | `0x141856ac0` | `virtual ~CSliderProp()`<br>`= default` |
| 1 | own | `OnUpdateValue` | `0x141855a30` | `virtual BOOL`<br>`OnUpdateValue()` |
| 2 | own | `CreateInPlaceEdit` | `0x141855ba0` | `virtual CWnd*`<br>`CreateInPlaceEdit(CRect`<br>`rectEdit, BOOL&`<br>`bDefaultFormat)` |
| 3 | own | `OnSetCursor` | `0x141856de0` | `virtual BOOL OnSetCursor(`<br>`) const` |

### Vftable `0x142f864e8` · subobject +0x0 · 50 slots

COL `0x1432ba518` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142748fca` | `FUN_142748fca` | - |
| 1 | `0x141856bf0` | `CSliderProp::~CSliderProp` | yes |
| 2 | `0x14098a6a0` | `CObject::Serialize` | - |
| 3 | `0x14098a3e0` | `CObject::AssertValid` | - |
| 4 | `0x14098a450` | `CObject::Dump` | - |
| 5 | `0x142748fe2` | `FUN_142748fe2` | - |
| 6 | `0x142748fe8` | `FUN_142748fe8` | - |
| 7 | `0x142748fee` | `FUN_142748fee` | - |
| 8 | `0x142748ff4` | `FUN_142748ff4` | - |
| 9 | `0x142748ffa` | `FUN_142748ffa` | - |
| 10 | `0x142749000` | `FUN_142749000` | - |
| 11 | `0x141855810` | `CMS2PropertyGridProperty::FormatProperty` | yes |
| 12 | `0x141855a30` | `CSliderProp::OnUpdateValue` | yes |
| 13 | `0x142749012` | `FUN_142749012` | - |
| 14 | `0x141855ba0` | `CSliderProp::CreateInPlaceEdit` | yes |
| 15 | `0x14274901e` | `FUN_14274901e` | - |
| 16 | `0x142749024` | `FUN_142749024` | - |
| 17 | `0x14274902a` | `FUN_14274902a` | - |
| 18 | `0x142749030` | `FUN_142749030` | - |
| 19 | `0x142749036` | `FUN_142749036` | - |
| 20 | `0x14274903c` | `FUN_14274903c` | - |
| 21 | `0x142749042` | `FUN_142749042` | - |
| 22 | `0x141856de0` | `CSliderProp::OnSetCursor` | yes |
| 23 | `0x14274904e` | `FUN_14274904e` | - |
| 24 | `0x142749054` | `FUN_142749054` | - |
| 25 | `0x14274905a` | `FUN_14274905a` | - |
| 26 | `0x141856d70` | `CMFCPropertyGridProperty::OnClickName` | - |
| 27 | `0x141856dc0` | `CMFCPropertyGridProperty::OnRClickName` | - |
| 28 | `0x141856dd0` | `CMFCPropertyGridProperty::OnRClickValue` | - |
| 29 | `0x141856db0` | `CMFCPropertyGridProperty::OnPosSizeChanged` | - |
| 30 | `0x141856df0` | `CMFCPropertyGridProperty::OnSetSelection` | - |
| 31 | `0x141856da0` | `CMFCPropertyGridProperty::OnKillSelection` | - |
| 32 | `0x142749060` | `FUN_142749060` | - |
| 33 | `0x142749066` | `FUN_142749066` | - |
| 34 | `0x14274906c` | `FUN_14274906c` | - |
| 35 | `0x142749072` | `FUN_142749072` | - |
| 36 | `0x142749078` | `FUN_142749078` | - |
| 37 | `0x141856d90` | `CMFCPropertyGridProperty::OnKillFocus` | - |
| 38 | `0x141856d80` | `CMFCPropertyGridProperty::OnEditKillFocus` | - |
| 39 | `0x14274907e` | `FUN_14274907e` | - |
| 40 | `0x141856d60` | `CMFCPropertyGridProperty::`<br>`IsProcessFirstClick` | - |
| 41 | `0x141856d50` | `CMFCPropertyGridProperty::HasValueField` | - |
| 42 | `0x142749084` | `FUN_142749084` | - |
| 43 | `0x14274908a` | `FUN_14274908a` | - |
| 44 | `0x142749090` | `FUN_142749090` | - |
| 45 | `0x142749096` | `FUN_142749096` | - |
| 46 | `0x141856d40` | `CMFCPropertyGridProperty::GetValue` | - |
| 47 | `0x14274909c` | `FUN_14274909c` | - |
| 48 | `0x1427490a2` | `FUN_1427490a2` | - |
| 49 | `0x1427490a8` | `FUN_1427490a8` | - |

Vftable symbol(s): `??_7CSliderProp@@6B@`

## CSmartPush

**class** · size 0x38 (pin) · bases `ClassObject` (source) · vftable `0x142e3ac50` · source `src/ms2/client/ms2/smartpush.h:23` · status partial

RTTI `CSmartPush` · TD `0x143a78538` · 1 RTTI vftables, 13 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nId` | CSmartPushData::m_nId |
| +0x1c | `int` | `m_n1c` | chosen price package (index) |
| +0x20 | `int` | `m_nState` | state last shown on the<br>strip |
| - | `int` | `m_pad_24` |  |
| +0x28 | `MS2SvrPtr<CSmartPushData>` | `m_data` | the table row |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CSmartPush` | `0x140dcf140` | `virtual ~CSmartPush()` |
| 2 | own | `vfunc_2` | `0x140dd7930` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x140dcf1a0` | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | `0x140dcf440` | `virtual void vfunc_4(int`<br>`nValue)` |
| 5 | own | `vfunc_5` | `0x140dcf590` | `virtual void vfunc_5(bool`<br>`bAccept)` |
| 6 | own | `vfunc_6` | `0x140dcf640` | `virtual int vfunc_6()` |
| 7 | own | `vfunc_7` | `0x140dcf650` | `virtual CStringW vfunc_7()` |
| 8 | own | `vfunc_8` | `0x140dcf6a0` | `virtual CStringW vfunc_8()` |
| 9 | own | `vfunc_9` | `0x140dcf740` | `virtual CStringW vfunc_9()` |
| 10 | own | `vfunc_10` | `0x140dcf790` | `virtual CStringW vfunc_10()` |
| 11 | own | `vfunc_11` | `0x140dcf7e0` | `virtual bool vfunc_11()` |
| 12 | own | `vfunc_12` | `0x140dcf7f0` | `virtual bool vfunc_12()` |

### Vftable `0x142e3ac50` · subobject +0x0 · 13 slots

COL `0x1432745b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140dd7450` | `CSmartPush::~CSmartPush` | yes |
| 1 | `0x1401f8450` | `ClassObject::GetTypeName` | yes |
| 2 | `0x140dd7930` | `CSmartPush::vfunc_2` | yes |
| 3 | `0x140dcf1a0` | `CSmartPush::vfunc_3` | yes |
| 4 | `0x140dcf440` | `CSmartPush::vfunc_4` | yes |
| 5 | `0x140dcf590` | `CSmartPush::vfunc_5` | yes |
| 6 | `0x140dcf640` | `CSmartPush::vfunc_6` | yes |
| 7 | `0x140dcf650` | `CSmartPush::vfunc_7` | yes |
| 8 | `0x140dcf6a0` | `CSmartPush::vfunc_8` | yes |
| 9 | `0x140dcf740` | `CSmartPush::vfunc_9` | yes |
| 10 | `0x140dcf790` | `CSmartPush::vfunc_10` | yes |
| 11 | `0x140dcf7e0` | `CSmartPush::vfunc_11` | yes |
| 12 | `0x140dcf7f0` | `CSmartPush::vfunc_12` | yes |

Vftable symbol(s): `??_7CSmartPush@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/smartpushmanager.h:19`, `src/ms2/client/ms2/uismartpush.cpp:24`

## CSmartPushAutoBreeding

**class** · size 0x38 (scan) · bases `CSmartPushAutoFunctionCubeObject` (source) · vftable `0x142e3b178` · source `src/ms2/client/ms2/smartpush.h:197` · status partial

RTTI `CSmartPushAutoBreeding` · TD `0x143a78760` · 1 RTTI vftables, 15 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CSmartPushAutoFunctionCubeObject` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `CSmartPushAutoInteraction` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `CSmartPush` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x140dd4680` | `virtual CStringW GetTypeName(`<br>`)` |

### Vftable `0x142e3b178` · subobject +0x0 · 15 slots

COL `0x143274c08` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140dd7490` | `CSmartPushAutoBreeding::`<br>`~CSmartPushAutoBreeding` | - |
| 1 | `0x140dd4680` | `CSmartPushAutoBreeding::GetTypeName` | yes |
| 2 | `0x140dd7930` | `CSmartPush::vfunc_2` | yes |
| 3 | `0x140dd2fc0` | `CSmartPushAutoInteraction::vfunc_3` | yes |
| 4 | `0x140dd2da0` | `CSmartPushAutoInteraction::vfunc_4` | yes |
| 5 | `0x140dcf590` | `CSmartPush::vfunc_5` | yes |
| 6 | `0x140dd40a0` | `CSmartPushAutoFunctionCubeObject::vfunc_6` | yes |
| 7 | `0x140dd2f10` | `CSmartPushAutoInteraction::vfunc_7` | yes |
| 8 | `0x140dcf6a0` | `CSmartPush::vfunc_8` | yes |
| 9 | `0x140dcf740` | `CSmartPush::vfunc_9` | yes |
| 10 | `0x140dcf790` | `CSmartPush::vfunc_10` | yes |
| 11 | `0x140dcf7e0` | `CSmartPush::vfunc_11` | yes |
| 12 | `0x140dcf7f0` | `CSmartPush::vfunc_12` | yes |
| 13 | `0x140dd4130` | `CSmartPushAutoFunctionCubeObject::vfunc_13` | yes |
| 14 | `0x140dd41b0` | `CSmartPushAutoFunctionCubeObject::vfunc_14` | yes |

Vftable symbol(s): `??_7CSmartPushAutoBreeding@@6B@`

## CSmartPushAutoBreedingBuff

**class** · size 0x40 (scan) · bases `CSmartPushAutoFunctionCubeObjectBuffItem` (source) · vftable `0x142e3b478` · source `src/ms2/client/ms2/smartpush.h:254` · status partial

RTTI `CSmartPushAutoBreedingBuff` · TD `0x143a788a8` · 1 RTTI vftables, 15 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CSmartPushAutoFunction`<br>`CubeObjectBuffItem` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `CSmartPushAutoFunctionCubeObject` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `CSmartPushAutoInteraction` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `CSmartPush` | 0 | -1 | 0 | 2 | 64 | - |
| 5 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 6 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x140dd5240` | `virtual CStringW GetTypeName(`<br>`)` |

### Vftable `0x142e3b478` · subobject +0x0 · 15 slots

COL `0x143274fd8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140dd74d0` | `CSmartPushAutoBreedingBuff::`<br>`~CSmartPushAutoBreedingBuff` | - |
| 1 | `0x140dd5240` | `CSmartPushAutoBreedingBuff::GetTypeName` | yes |
| 2 | `0x140dd7930` | `CSmartPush::vfunc_2` | yes |
| 3 | `0x140dd4c00` | `CSmartPushAutoFunctionCubeObjectBuffItem::`<br>`vfunc_3` | yes |
| 4 | `0x140dd2da0` | `CSmartPushAutoInteraction::vfunc_4` | yes |
| 5 | `0x140dcf590` | `CSmartPush::vfunc_5` | yes |
| 6 | `0x140dd40a0` | `CSmartPushAutoFunctionCubeObject::vfunc_6` | yes |
| 7 | `0x140dd2f10` | `CSmartPushAutoInteraction::vfunc_7` | yes |
| 8 | `0x140dcf6a0` | `CSmartPush::vfunc_8` | yes |
| 9 | `0x140dcf740` | `CSmartPush::vfunc_9` | yes |
| 10 | `0x140dcf790` | `CSmartPush::vfunc_10` | yes |
| 11 | `0x140dcf7e0` | `CSmartPush::vfunc_11` | yes |
| 12 | `0x140dcf7f0` | `CSmartPush::vfunc_12` | yes |
| 13 | `0x140dd4130` | `CSmartPushAutoFunctionCubeObject::vfunc_13` | yes |
| 14 | `0x140dd4fc0` | `CSmartPushAutoFunctionCubeObjectBuffItem::`<br>`vfunc_14` | yes |

Vftable symbol(s): `??_7CSmartPushAutoBreedingBuff@@6B@`

## CSmartPushAutoFarming

**class** · size 0x38 (scan) · bases `CSmartPushAutoFunctionCubeObject` (source) · vftable `0x142e3b1f8` · source `src/ms2/client/ms2/smartpush.h:204` · status partial

RTTI `CSmartPushAutoFarming` · TD `0x143a78790` · 1 RTTI vftables, 15 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CSmartPushAutoFunctionCubeObject` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `CSmartPushAutoInteraction` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `CSmartPush` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x140dd4730` | `virtual CStringW GetTypeName(`<br>`)` |

### Vftable `0x142e3b1f8` · subobject +0x0 · 15 slots

COL `0x143274ca8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140dd7510` | `CSmartPushAutoFarming::`<br>`~CSmartPushAutoFarming` | - |
| 1 | `0x140dd4730` | `CSmartPushAutoFarming::GetTypeName` | yes |
| 2 | `0x140dd7930` | `CSmartPush::vfunc_2` | yes |
| 3 | `0x140dd2fc0` | `CSmartPushAutoInteraction::vfunc_3` | yes |
| 4 | `0x140dd2da0` | `CSmartPushAutoInteraction::vfunc_4` | yes |
| 5 | `0x140dcf590` | `CSmartPush::vfunc_5` | yes |
| 6 | `0x140dd40a0` | `CSmartPushAutoFunctionCubeObject::vfunc_6` | yes |
| 7 | `0x140dd2f10` | `CSmartPushAutoInteraction::vfunc_7` | yes |
| 8 | `0x140dcf6a0` | `CSmartPush::vfunc_8` | yes |
| 9 | `0x140dcf740` | `CSmartPush::vfunc_9` | yes |
| 10 | `0x140dcf790` | `CSmartPush::vfunc_10` | yes |
| 11 | `0x140dcf7e0` | `CSmartPush::vfunc_11` | yes |
| 12 | `0x140dcf7f0` | `CSmartPush::vfunc_12` | yes |
| 13 | `0x140dd4130` | `CSmartPushAutoFunctionCubeObject::vfunc_13` | yes |
| 14 | `0x140dd41b0` | `CSmartPushAutoFunctionCubeObject::vfunc_14` | yes |

Vftable symbol(s): `??_7CSmartPushAutoFarming@@6B@`

## CSmartPushAutoFarmingBuff

**class** · size 0x40 (scan) · bases `CSmartPushAutoFunctionCubeObjectBuffItem` (source) · vftable `0x142e3b4f8` · source `src/ms2/client/ms2/smartpush.h:262` · status partial

RTTI `CSmartPushAutoFarmingBuff` · TD `0x143a788e0` · 1 RTTI vftables, 15 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CSmartPushAutoFunction`<br>`CubeObjectBuffItem` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `CSmartPushAutoFunctionCubeObject` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `CSmartPushAutoInteraction` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `CSmartPush` | 0 | -1 | 0 | 2 | 64 | - |
| 5 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 6 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x140dd52f0` | `virtual CStringW GetTypeName(`<br>`)` |

### Vftable `0x142e3b4f8` · subobject +0x0 · 15 slots

COL `0x143275080` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140dd7550` | `CSmartPushAutoFarmingBuff::`<br>`~CSmartPushAutoFarmingBuff` | - |
| 1 | `0x140dd52f0` | `CSmartPushAutoFarmingBuff::GetTypeName` | yes |
| 2 | `0x140dd7930` | `CSmartPush::vfunc_2` | yes |
| 3 | `0x140dd4c00` | `CSmartPushAutoFunctionCubeObjectBuffItem::`<br>`vfunc_3` | yes |
| 4 | `0x140dd2da0` | `CSmartPushAutoInteraction::vfunc_4` | yes |
| 5 | `0x140dcf590` | `CSmartPush::vfunc_5` | yes |
| 6 | `0x140dd40a0` | `CSmartPushAutoFunctionCubeObject::vfunc_6` | yes |
| 7 | `0x140dd2f10` | `CSmartPushAutoInteraction::vfunc_7` | yes |
| 8 | `0x140dcf6a0` | `CSmartPush::vfunc_8` | yes |
| 9 | `0x140dcf740` | `CSmartPush::vfunc_9` | yes |
| 10 | `0x140dcf790` | `CSmartPush::vfunc_10` | yes |
| 11 | `0x140dcf7e0` | `CSmartPush::vfunc_11` | yes |
| 12 | `0x140dcf7f0` | `CSmartPush::vfunc_12` | yes |
| 13 | `0x140dd4130` | `CSmartPushAutoFunctionCubeObject::vfunc_13` | yes |
| 14 | `0x140dd4fc0` | `CSmartPushAutoFunctionCubeObjectBuffItem::`<br>`vfunc_14` | yes |

Vftable symbol(s): `??_7CSmartPushAutoFarmingBuff@@6B@`

## CSmartPushAutoFishing

**class** · size 0x40 (pin) · bases `CSmartPush` (source) · vftable `0x142e3acc0` · source `src/ms2/client/ms2/smartpush.h:54` · status partial

RTTI `CSmartPushAutoFishing` · TD `0x143a78560` · 1 RTTI vftables, 13 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CSmartPush` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x38 | `int` | `m_bActive` | the auto fishing buff was on at the last poll |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x140dcf8a0` | `virtual CStringW`<br>`GetTypeName()` |
| 1 | own | `~CSmartPushAutoFishing` | `0x140dcf930` | `virtual`<br>`~CSmartPushAutoFishing(`<br>`)` |
| 2 | own | `vfunc_2` | `0x140dcf960` | `virtual void vfunc_2(`<br>`)` |
| 3 | own | `vfunc_3` | `0x140dcfd40` | `virtual void vfunc_3(`<br>`)` |
| 4 | own | `vfunc_4` | `0x140dd03e0` | `virtual void vfunc_4(`<br>`int nValue)` |
| 6 | own | `vfunc_6` | `0x140dd0470` | `virtual int vfunc_6(`<br>`)` |
| 7 | own | `vfunc_7` | `0x140dd04e0` | `virtual CStringW`<br>`vfunc_7()` |
| 8 | own | `vfunc_8` | `0x140dd05a0` | `virtual CStringW`<br>`vfunc_8()` |
| 10 | own | `vfunc_10` | `0x140dd05f0` | `virtual CStringW`<br>`vfunc_10()` |

### Vftable `0x142e3acc0` · subobject +0x0 · 13 slots

COL `0x143274638` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140dd7590` | `CSmartPushAutoFishing::`<br>`~CSmartPushAutoFishing` | yes |
| 1 | `0x140dcf8a0` | `CSmartPushAutoFishing::GetTypeName` | yes |
| 2 | `0x140dcf960` | `CSmartPushAutoFishing::vfunc_2` | yes |
| 3 | `0x140dcfd40` | `CSmartPushAutoFishing::vfunc_3` | yes |
| 4 | `0x140dd03e0` | `CSmartPushAutoFishing::vfunc_4` | yes |
| 5 | `0x140dcf590` | `CSmartPush::vfunc_5` | yes |
| 6 | `0x140dd0470` | `CSmartPushAutoFishing::vfunc_6` | yes |
| 7 | `0x140dd04e0` | `CSmartPushAutoFishing::vfunc_7` | yes |
| 8 | `0x140dd05a0` | `CSmartPushAutoFishing::vfunc_8` | yes |
| 9 | `0x140dcf740` | `CSmartPush::vfunc_9` | yes |
| 10 | `0x140dd05f0` | `CSmartPushAutoFishing::vfunc_10` | yes |
| 11 | `0x140dcf7e0` | `CSmartPush::vfunc_11` | yes |
| 12 | `0x140dcf7f0` | `CSmartPush::vfunc_12` | yes |

Vftable symbol(s): `??_7CSmartPushAutoFishing@@6B@`

## CSmartPushAutoFunctionCubeObject

**class** · size 0x38 (pin) · bases `CSmartPushAutoInteraction` (source) · vftable `0x142e3aff8` · source `src/ms2/client/ms2/smartpush.h:172` · status partial

RTTI `CSmartPushAutoFunctionCubeObject` · TD `0x143a786c8` · 1 RTTI vftables, 15 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CSmartPushAutoInteraction` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `CSmartPush` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 6 | own | `vfunc_6` | `0x140dd40a0` | `virtual int vfunc_6()` |
| 13 | own | `vfunc_13` | `0x140dd4130` | `virtual int vfunc_13()` |
| 14 | own | `vfunc_14` | `0x140dd41b0` | `virtual int vfunc_14()` |

### Vftable `0x142e3aff8` · subobject +0x0 · 15 slots

COL `0x143274a30` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140dd75d0` | `CSmartPushAutoFunctionCubeObject::`<br>`~CSmartPushAutoFunctionCubeObject` | - |
| 1 | `0x1401f8450` | `ClassObject::GetTypeName` | yes |
| 2 | `0x140dd7930` | `CSmartPush::vfunc_2` | yes |
| 3 | `0x140dd2fc0` | `CSmartPushAutoInteraction::vfunc_3` | yes |
| 4 | `0x140dd2da0` | `CSmartPushAutoInteraction::vfunc_4` | yes |
| 5 | `0x140dcf590` | `CSmartPush::vfunc_5` | yes |
| 6 | `0x140dd40a0` | `CSmartPushAutoFunctionCubeObject::vfunc_6` | yes |
| 7 | `0x140dd2f10` | `CSmartPushAutoInteraction::vfunc_7` | yes |
| 8 | `0x140dcf6a0` | `CSmartPush::vfunc_8` | yes |
| 9 | `0x140dcf740` | `CSmartPush::vfunc_9` | yes |
| 10 | `0x140dcf790` | `CSmartPush::vfunc_10` | yes |
| 11 | `0x140dcf7e0` | `CSmartPush::vfunc_11` | yes |
| 12 | `0x140dcf7f0` | `CSmartPush::vfunc_12` | yes |
| 13 | `0x140dd4130` | `CSmartPushAutoFunctionCubeObject::vfunc_13` | yes |
| 14 | `0x140dd41b0` | `CSmartPushAutoFunctionCubeObject::vfunc_14` | yes |

Vftable symbol(s): `??_7CSmartPushAutoFunctionCubeObject@@6B@`

## CSmartPushAutoFunctionCubeObjectBuffItem

**class** · size 0x40 (pin) · bases `CSmartPushAutoFunctionCubeObject` (source) · vftable `0x142e3b2f8` · source `src/ms2/client/ms2/smartpush.h:226` · status partial

RTTI `CSmartPushAutoFunctionCubeObjectBuffItem` · TD `0x143a78800` · 1 RTTI vftables, 15 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CSmartPushAutoFunctionCubeObject` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `CSmartPushAutoInteraction` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `CSmartPush` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x38 | `int` | `m_nAbility` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 3 | own | `vfunc_3` | `0x140dd4c00` | `virtual void vfunc_3()` |
| 14 | own | `vfunc_14` | `0x140dd4fc0` | `virtual int vfunc_14()` |

### Vftable `0x142e3b2f8` · subobject +0x0 · 15 slots

COL `0x143274de8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140dd7610` | `CSmartPushAutoFunctionCubeObjectBuffItem::`<br>`~CSmartPushAutoFunctionCubeObjectBuffItem` | - |
| 1 | `0x1401f8450` | `ClassObject::GetTypeName` | yes |
| 2 | `0x140dd7930` | `CSmartPush::vfunc_2` | yes |
| 3 | `0x140dd4c00` | `CSmartPushAutoFunctionCubeObjectBuffItem::`<br>`vfunc_3` | yes |
| 4 | `0x140dd2da0` | `CSmartPushAutoInteraction::vfunc_4` | yes |
| 5 | `0x140dcf590` | `CSmartPush::vfunc_5` | yes |
| 6 | `0x140dd40a0` | `CSmartPushAutoFunctionCubeObject::vfunc_6` | yes |
| 7 | `0x140dd2f10` | `CSmartPushAutoInteraction::vfunc_7` | yes |
| 8 | `0x140dcf6a0` | `CSmartPush::vfunc_8` | yes |
| 9 | `0x140dcf740` | `CSmartPush::vfunc_9` | yes |
| 10 | `0x140dcf790` | `CSmartPush::vfunc_10` | yes |
| 11 | `0x140dcf7e0` | `CSmartPush::vfunc_11` | yes |
| 12 | `0x140dcf7f0` | `CSmartPush::vfunc_12` | yes |
| 13 | `0x140dd4130` | `CSmartPushAutoFunctionCubeObject::vfunc_13` | yes |
| 14 | `0x140dd4fc0` | `CSmartPushAutoFunctionCubeObjectBuffItem::`<br>`vfunc_14` | yes |

Vftable symbol(s): `??_7CSmartPushAutoFunctionCubeObjectBuffItem@@6B@`

## CSmartPushAutoGathering

**class** · size 0x38 (scan) · bases `CSmartPushAutoInteractObject` (source) · vftable `0x142e3b078` · source `src/ms2/client/ms2/smartpush.h:183` · status partial

RTTI `CSmartPushAutoGathering` · TD `0x143a78700` · 1 RTTI vftables, 15 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CSmartPushAutoInteractObject` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `CSmartPushAutoInteraction` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `CSmartPush` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x140dd4520` | `virtual CStringW GetTypeName(`<br>`)` |

### Vftable `0x142e3b078` · subobject +0x0 · 15 slots

COL `0x143274ac8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140dd7650` | `CSmartPushAutoGathering::`<br>`~CSmartPushAutoGathering` | - |
| 1 | `0x140dd4520` | `CSmartPushAutoGathering::GetTypeName` | yes |
| 2 | `0x140dd7930` | `CSmartPush::vfunc_2` | yes |
| 3 | `0x140dd2fc0` | `CSmartPushAutoInteraction::vfunc_3` | yes |
| 4 | `0x140dd2da0` | `CSmartPushAutoInteraction::vfunc_4` | yes |
| 5 | `0x140dcf590` | `CSmartPush::vfunc_5` | yes |
| 6 | `0x140dd3cb0` | `CSmartPushAutoInteractObject::vfunc_6` | yes |
| 7 | `0x140dd2f10` | `CSmartPushAutoInteraction::vfunc_7` | yes |
| 8 | `0x140dcf6a0` | `CSmartPush::vfunc_8` | yes |
| 9 | `0x140dcf740` | `CSmartPush::vfunc_9` | yes |
| 10 | `0x140dcf790` | `CSmartPush::vfunc_10` | yes |
| 11 | `0x140dcf7e0` | `CSmartPush::vfunc_11` | yes |
| 12 | `0x140dcf7f0` | `CSmartPush::vfunc_12` | yes |
| 13 | `0x140dd3d10` | `CSmartPushAutoInteractObject::vfunc_13` | yes |
| 14 | `0x140dd3d50` | `CSmartPushAutoInteractObject::vfunc_14` | yes |

Vftable symbol(s): `??_7CSmartPushAutoGathering@@6B@`

## CSmartPushAutoGatheringBuff

**class** · size 0x40 (scan) · bases `CSmartPushAutoInteractObjectBuffItem` (source) · vftable `0x142e3b378` · source `src/ms2/client/ms2/smartpush.h:238` · status partial

RTTI `CSmartPushAutoGatheringBuff` · TD `0x143a78840` · 1 RTTI vftables, 15 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CSmartPushAutoInteract`<br>`ObjectBuffItem` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `CSmartPushAutoInteractObject` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `CSmartPushAutoInteraction` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `CSmartPush` | 0 | -1 | 0 | 2 | 64 | - |
| 5 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 6 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x140dd50e0` | `virtual CStringW GetTypeName(`<br>`)` |

### Vftable `0x142e3b378` · subobject +0x0 · 15 slots

COL `0x143274e88` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140dd7690` | `CSmartPushAutoGatheringBuff::`<br>`~CSmartPushAutoGatheringBuff` | - |
| 1 | `0x140dd50e0` | `CSmartPushAutoGatheringBuff::GetTypeName` | yes |
| 2 | `0x140dd7930` | `CSmartPush::vfunc_2` | yes |
| 3 | `0x140dd4780` | `CSmartPushAutoInteractObjectBuffItem::`<br>`vfunc_3` | yes |
| 4 | `0x140dd2da0` | `CSmartPushAutoInteraction::vfunc_4` | yes |
| 5 | `0x140dcf590` | `CSmartPush::vfunc_5` | yes |
| 6 | `0x140dd3cb0` | `CSmartPushAutoInteractObject::vfunc_6` | yes |
| 7 | `0x140dd2f10` | `CSmartPushAutoInteraction::vfunc_7` | yes |
| 8 | `0x140dcf6a0` | `CSmartPush::vfunc_8` | yes |
| 9 | `0x140dcf740` | `CSmartPush::vfunc_9` | yes |
| 10 | `0x140dcf790` | `CSmartPush::vfunc_10` | yes |
| 11 | `0x140dcf7e0` | `CSmartPush::vfunc_11` | yes |
| 12 | `0x140dcf7f0` | `CSmartPush::vfunc_12` | yes |
| 13 | `0x140dd3d10` | `CSmartPushAutoInteractObject::vfunc_13` | yes |
| 14 | `0x140dd4b40` | `CSmartPushAutoInteractObjectBuffItem::`<br>`vfunc_14` | yes |

Vftable symbol(s): `??_7CSmartPushAutoGatheringBuff@@6B@`

## CSmartPushAutoInteraction

**class** · size 0x38 (pin) · bases `CSmartPush` (source) · vftable `0x142e3aef8` · source `src/ms2/client/ms2/smartpush.h:146` · status partial

RTTI `CSmartPushAutoInteraction` · TD `0x143a78660` · 1 RTTI vftables, 15 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CSmartPush` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 3 | own | `vfunc_3` | `0x140dd2fc0` | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | `0x140dd2da0` | `virtual void vfunc_4(int nValue)` |
| 7 | own | `vfunc_7` | `0x140dd2f10` | `virtual CStringW vfunc_7()` |
| 13 | own | `vfunc_13` | - | `virtual int vfunc_13() = 0` |
| 14 | own | `vfunc_14` | - | `virtual int vfunc_14() = 0` |

### Vftable `0x142e3aef8` · subobject +0x0 · 15 slots

COL `0x143274908` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140dd7750` | `CSmartPushAutoInteraction::`<br>`~CSmartPushAutoInteraction` | - |
| 1 | `0x1401f8450` | `ClassObject::GetTypeName` | yes |
| 2 | `0x140dd7930` | `CSmartPush::vfunc_2` | yes |
| 3 | `0x140dd2fc0` | `CSmartPushAutoInteraction::vfunc_3` | yes |
| 4 | `0x140dd2da0` | `CSmartPushAutoInteraction::vfunc_4` | yes |
| 5 | `0x140dcf590` | `CSmartPush::vfunc_5` | yes |
| 6 | `0x140dcf640` | `CSmartPush::vfunc_6` | yes |
| 7 | `0x140dd2f10` | `CSmartPushAutoInteraction::vfunc_7` | yes |
| 8 | `0x140dcf6a0` | `CSmartPush::vfunc_8` | yes |
| 9 | `0x140dcf740` | `CSmartPush::vfunc_9` | yes |
| 10 | `0x140dcf790` | `CSmartPush::vfunc_10` | yes |
| 11 | `0x140dcf7e0` | `CSmartPush::vfunc_11` | yes |
| 12 | `0x140dcf7f0` | `CSmartPush::vfunc_12` | yes |
| 13 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 14 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

Vftable symbol(s): `??_7CSmartPushAutoInteraction@@6B@`

## CSmartPushAutoInteractObject

**class** · size 0x38 (pin) · bases `CSmartPushAutoInteraction` (source) · vftable `0x142e3af78` · source `src/ms2/client/ms2/smartpush.h:160` · status partial

RTTI `CSmartPushAutoInteractObject` · TD `0x143a78690` · 1 RTTI vftables, 15 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CSmartPushAutoInteraction` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `CSmartPush` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 6 | own | `vfunc_6` | `0x140dd3cb0` | `virtual int vfunc_6()` |
| 13 | own | `vfunc_13` | `0x140dd3d10` | `virtual int vfunc_13()` |
| 14 | own | `vfunc_14` | `0x140dd3d50` | `virtual int vfunc_14()` |

### Vftable `0x142e3af78` · subobject +0x0 · 15 slots

COL `0x143274998` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140dd76d0` | `CSmartPushAutoInteractObject::`<br>`~CSmartPushAutoInteractObject` | - |
| 1 | `0x1401f8450` | `ClassObject::GetTypeName` | yes |
| 2 | `0x140dd7930` | `CSmartPush::vfunc_2` | yes |
| 3 | `0x140dd2fc0` | `CSmartPushAutoInteraction::vfunc_3` | yes |
| 4 | `0x140dd2da0` | `CSmartPushAutoInteraction::vfunc_4` | yes |
| 5 | `0x140dcf590` | `CSmartPush::vfunc_5` | yes |
| 6 | `0x140dd3cb0` | `CSmartPushAutoInteractObject::vfunc_6` | yes |
| 7 | `0x140dd2f10` | `CSmartPushAutoInteraction::vfunc_7` | yes |
| 8 | `0x140dcf6a0` | `CSmartPush::vfunc_8` | yes |
| 9 | `0x140dcf740` | `CSmartPush::vfunc_9` | yes |
| 10 | `0x140dcf790` | `CSmartPush::vfunc_10` | yes |
| 11 | `0x140dcf7e0` | `CSmartPush::vfunc_11` | yes |
| 12 | `0x140dcf7f0` | `CSmartPush::vfunc_12` | yes |
| 13 | `0x140dd3d10` | `CSmartPushAutoInteractObject::vfunc_13` | yes |
| 14 | `0x140dd3d50` | `CSmartPushAutoInteractObject::vfunc_14` | yes |

Vftable symbol(s): `??_7CSmartPushAutoInteractObject@@6B@`

## CSmartPushAutoInteractObjectBuffItem

**class** · size 0x40 (pin) · bases `CSmartPushAutoInteractObject` (source) · vftable `0x142e3b278` · source `src/ms2/client/ms2/smartpush.h:214` · status partial

RTTI `CSmartPushAutoInteractObjectBuffItem` · TD `0x143a787c0` · 1 RTTI vftables, 15 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CSmartPushAutoInteractObject` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `CSmartPushAutoInteraction` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `CSmartPush` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x38 | `int` | `m_nAbility` | set by the derived ctor |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 3 | own | `vfunc_3` | `0x140dd4780` | `virtual void vfunc_3()` |
| 14 | own | `vfunc_14` | `0x140dd4b40` | `virtual int vfunc_14()` |

### Vftable `0x142e3b278` · subobject +0x0 · 15 slots

COL `0x143274d48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140dd7710` | `CSmartPushAutoInteractObjectBuffItem::`<br>`~CSmartPushAutoInteractObjectBuffItem` | - |
| 1 | `0x1401f8450` | `ClassObject::GetTypeName` | yes |
| 2 | `0x140dd7930` | `CSmartPush::vfunc_2` | yes |
| 3 | `0x140dd4780` | `CSmartPushAutoInteractObjectBuffItem::`<br>`vfunc_3` | yes |
| 4 | `0x140dd2da0` | `CSmartPushAutoInteraction::vfunc_4` | yes |
| 5 | `0x140dcf590` | `CSmartPush::vfunc_5` | yes |
| 6 | `0x140dd3cb0` | `CSmartPushAutoInteractObject::vfunc_6` | yes |
| 7 | `0x140dd2f10` | `CSmartPushAutoInteraction::vfunc_7` | yes |
| 8 | `0x140dcf6a0` | `CSmartPush::vfunc_8` | yes |
| 9 | `0x140dcf740` | `CSmartPush::vfunc_9` | yes |
| 10 | `0x140dcf790` | `CSmartPush::vfunc_10` | yes |
| 11 | `0x140dcf7e0` | `CSmartPush::vfunc_11` | yes |
| 12 | `0x140dcf7f0` | `CSmartPush::vfunc_12` | yes |
| 13 | `0x140dd3d10` | `CSmartPushAutoInteractObject::vfunc_13` | yes |
| 14 | `0x140dd4b40` | `CSmartPushAutoInteractObjectBuffItem::`<br>`vfunc_14` | yes |

Vftable symbol(s): `??_7CSmartPushAutoInteractObjectBuffItem@@6B@`

## CSmartPushAutoMining

**class** · size 0x38 (scan) · bases `CSmartPushAutoInteractObject` (source) · vftable `0x142e3b0f8` · source `src/ms2/client/ms2/smartpush.h:190` · status partial

RTTI `CSmartPushAutoMining` · TD `0x143a78730` · 1 RTTI vftables, 15 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CSmartPushAutoInteractObject` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `CSmartPushAutoInteraction` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `CSmartPush` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x140dd45d0` | `virtual CStringW GetTypeName(`<br>`)` |

### Vftable `0x142e3b0f8` · subobject +0x0 · 15 slots

COL `0x143274b68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140dd7790` | `CSmartPushAutoMining::~CSmartPushAutoMining` | - |
| 1 | `0x140dd45d0` | `CSmartPushAutoMining::GetTypeName` | yes |
| 2 | `0x140dd7930` | `CSmartPush::vfunc_2` | yes |
| 3 | `0x140dd2fc0` | `CSmartPushAutoInteraction::vfunc_3` | yes |
| 4 | `0x140dd2da0` | `CSmartPushAutoInteraction::vfunc_4` | yes |
| 5 | `0x140dcf590` | `CSmartPush::vfunc_5` | yes |
| 6 | `0x140dd3cb0` | `CSmartPushAutoInteractObject::vfunc_6` | yes |
| 7 | `0x140dd2f10` | `CSmartPushAutoInteraction::vfunc_7` | yes |
| 8 | `0x140dcf6a0` | `CSmartPush::vfunc_8` | yes |
| 9 | `0x140dcf740` | `CSmartPush::vfunc_9` | yes |
| 10 | `0x140dcf790` | `CSmartPush::vfunc_10` | yes |
| 11 | `0x140dcf7e0` | `CSmartPush::vfunc_11` | yes |
| 12 | `0x140dcf7f0` | `CSmartPush::vfunc_12` | yes |
| 13 | `0x140dd3d10` | `CSmartPushAutoInteractObject::vfunc_13` | yes |
| 14 | `0x140dd3d50` | `CSmartPushAutoInteractObject::vfunc_14` | yes |

Vftable symbol(s): `??_7CSmartPushAutoMining@@6B@`

## CSmartPushAutoMiningBuff

**class** · size 0x40 (scan) · bases `CSmartPushAutoInteractObjectBuffItem` (source) · vftable `0x142e3b3f8` · source `src/ms2/client/ms2/smartpush.h:246` · status partial

RTTI `CSmartPushAutoMiningBuff` · TD `0x143a78878` · 1 RTTI vftables, 15 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CSmartPushAutoInteract`<br>`ObjectBuffItem` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `CSmartPushAutoInteractObject` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `CSmartPushAutoInteraction` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `CSmartPush` | 0 | -1 | 0 | 2 | 64 | - |
| 5 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 6 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x140dd5190` | `virtual CStringW GetTypeName(`<br>`)` |

### Vftable `0x142e3b3f8` · subobject +0x0 · 15 slots

COL `0x143274f30` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140dd77d0` | `CSmartPushAutoMiningBuff::`<br>`~CSmartPushAutoMiningBuff` | - |
| 1 | `0x140dd5190` | `CSmartPushAutoMiningBuff::GetTypeName` | yes |
| 2 | `0x140dd7930` | `CSmartPush::vfunc_2` | yes |
| 3 | `0x140dd4780` | `CSmartPushAutoInteractObjectBuffItem::`<br>`vfunc_3` | yes |
| 4 | `0x140dd2da0` | `CSmartPushAutoInteraction::vfunc_4` | yes |
| 5 | `0x140dcf590` | `CSmartPush::vfunc_5` | yes |
| 6 | `0x140dd3cb0` | `CSmartPushAutoInteractObject::vfunc_6` | yes |
| 7 | `0x140dd2f10` | `CSmartPushAutoInteraction::vfunc_7` | yes |
| 8 | `0x140dcf6a0` | `CSmartPush::vfunc_8` | yes |
| 9 | `0x140dcf740` | `CSmartPush::vfunc_9` | yes |
| 10 | `0x140dcf790` | `CSmartPush::vfunc_10` | yes |
| 11 | `0x140dcf7e0` | `CSmartPush::vfunc_11` | yes |
| 12 | `0x140dcf7f0` | `CSmartPush::vfunc_12` | yes |
| 13 | `0x140dd3d10` | `CSmartPushAutoInteractObject::vfunc_13` | yes |
| 14 | `0x140dd4b40` | `CSmartPushAutoInteractObjectBuffItem::`<br>`vfunc_14` | yes |

Vftable symbol(s): `??_7CSmartPushAutoMiningBuff@@6B@`

## CSmartPushAutoPlayInstrument

**class** · size 0x40 (pin) · bases `CSmartPush` (source) · vftable `0x142e3ad30` · source `src/ms2/client/ms2/smartpush.h:77` · status partial

RTTI `CSmartPushAutoPlayInstrument` · TD `0x143a78590` · 1 RTTI vftables, 13 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CSmartPush` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x38 | `int` | `m_bPlaying` | the auto play was on at the last poll |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x140dd0c90` | `virtual CStringW`<br>`GetTypeName()` |
| 1 | own | `~CSmartPushAutoPlayInstrument` | `0x140dd0d20` | `virtual`<br>`~CSmartPushAutoPlayInstrument(`<br>`)` |
| 2 | own | `vfunc_2` | `0x140dd0d50` | `virtual void vfunc_2(`<br>`)` |
| 3 | own | `vfunc_3` | `0x140dd1100` | `virtual void vfunc_3(`<br>`)` |
| 4 | own | `vfunc_4` | `0x140dd1800` | `virtual void vfunc_4(`<br>`int nValue)` |
| 6 | own | `vfunc_6` | `0x140dd1830` | `virtual int vfunc_6(`<br>`)` |
| 7 | own | `vfunc_7` | `0x140dd18d0` | `virtual CStringW`<br>`vfunc_7()` |
| 8 | own | `vfunc_8` | `0x140dd1990` | `virtual CStringW`<br>`vfunc_8()` |
| 10 | own | `vfunc_10` | `0x140dd19e0` | `virtual CStringW`<br>`vfunc_10()` |

### Vftable `0x142e3ad30` · subobject +0x0 · 13 slots

COL `0x1432746c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140dd7810` | `CSmartPushAutoPlayInstrument::`<br>`~CSmartPushAutoPlayInstrument` | yes |
| 1 | `0x140dd0c90` | `CSmartPushAutoPlayInstrument::GetTypeName` | yes |
| 2 | `0x140dd0d50` | `CSmartPushAutoPlayInstrument::vfunc_2` | yes |
| 3 | `0x140dd1100` | `CSmartPushAutoPlayInstrument::vfunc_3` | yes |
| 4 | `0x140dd1800` | `CSmartPushAutoPlayInstrument::vfunc_4` | yes |
| 5 | `0x140dcf590` | `CSmartPush::vfunc_5` | yes |
| 6 | `0x140dd1830` | `CSmartPushAutoPlayInstrument::vfunc_6` | yes |
| 7 | `0x140dd18d0` | `CSmartPushAutoPlayInstrument::vfunc_7` | yes |
| 8 | `0x140dd1990` | `CSmartPushAutoPlayInstrument::vfunc_8` | yes |
| 9 | `0x140dcf740` | `CSmartPush::vfunc_9` | yes |
| 10 | `0x140dd19e0` | `CSmartPushAutoPlayInstrument::vfunc_10` | yes |
| 11 | `0x140dcf7e0` | `CSmartPush::vfunc_11` | yes |
| 12 | `0x140dcf7f0` | `CSmartPush::vfunc_12` | yes |

Vftable symbol(s): `??_7CSmartPushAutoPlayInstrument@@6B@`

## CSmartPushData

**class** · size 0x68 (pin) · bases `CPtred` (source) · vftable `0x142d951c0` · source `src/ms2/client/ms2/smartpushtable.h:16` · status full

RTTI `CSmartPushData` · TD `0x143a657c0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // One <push> row of smartPush.xml. RTTI CSmartPushData, 0x68 bytes, base CPtred.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nId` | "id" |
| +0x20 | `CStringW` | `m_strContent` | "content" |
| +0x28 | `int` | `m_nActionType` | "actionType" |
| +0x2c | `unsigned` | `m_nActionValue` | "actionValue" |
| +0x30 | `__int64` | `m_nRequireMerat` | "requireMerat" |
| +0x38 | `CIngredientInfo` | `m_requireItem` | "requireItem" (id:tag,count) |
| +0x60 | `CStringW` | `m_strImgPath` | "imgPath" |

### Vftable `0x142d951c0` · subobject +0x0 · 1 slots

COL `0x14324c388` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140812850` | `CSmartPushData::~CSmartPushData` | - |

Vftable symbol(s): `??_7CSmartPushData@@6B@`

## CSmartPushManager

**class** · size 0x58 (pin) · bases `TSingleton<CSmartPushManager>` (source) · vftable `0x142e3b878` · source `src/ms2/client/ms2/smartpushmanager.h:37` · status partial

RTTI `CSmartPushManager` · TD `0x143a78938` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CSmartPushManager>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `unsigned` | `m_nLastTick` | client clock of the last poll |
| +0x10 | `PushMap` | `m_pushes` | id -> push |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CSmartPushManager` | `0x140dd8250` | `virtual`<br>`~CSmartPushManager()` |

### Vftable `0x142e3b878` · subobject +0x0 · 1 slots

COL `0x143275428` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140dd8e50` | `CSmartPushManager::~CSmartPushManager` | yes |

Vftable symbol(s): `??_7CSmartPushManager@@6B@`

*Other unit-local views:* `src/ms2/placeholder/csmartpushmanager.h:10`

## CSmartPushSafeRiding

**class** · size 0x38 (pin) · bases `CSmartPush` (source) · vftable `0x142e3ada0` · source `src/ms2/client/ms2/smartpush.h:100` · status partial

RTTI `CSmartPushSafeRiding` · TD `0x143a785c8` · 1 RTTI vftables, 13 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CSmartPush` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x140dd2080` | `virtual CStringW`<br>`GetTypeName()` |
| 1 | own | `~CSmartPushSafeRiding` | `0x140dd2110` | `virtual`<br>`~CSmartPushSafeRiding(`<br>`)` |
| 6 | own | `vfunc_6` | `0x140dd2140` | `virtual int vfunc_6(`<br>`)` |
| 7 | own | `vfunc_7` | `0x140dd22a0` | `virtual CStringW`<br>`vfunc_7()` |
| 9 | own | `vfunc_9` | `0x140dd2360` | `virtual CStringW`<br>`vfunc_9()` |
| 12 | own | `vfunc_12` | `0x140dd2470` | `virtual bool vfunc_12(`<br>`)` |

### Vftable `0x142e3ada0` · subobject +0x0 · 13 slots

COL `0x143274758` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140dd7850` | `CSmartPushSafeRiding::~CSmartPushSafeRiding` | yes |
| 1 | `0x140dd2080` | `CSmartPushSafeRiding::GetTypeName` | yes |
| 2 | `0x140dd7930` | `CSmartPush::vfunc_2` | yes |
| 3 | `0x140dcf1a0` | `CSmartPush::vfunc_3` | yes |
| 4 | `0x140dcf440` | `CSmartPush::vfunc_4` | yes |
| 5 | `0x140dcf590` | `CSmartPush::vfunc_5` | yes |
| 6 | `0x140dd2140` | `CSmartPushSafeRiding::vfunc_6` | yes |
| 7 | `0x140dd22a0` | `CSmartPushSafeRiding::vfunc_7` | yes |
| 8 | `0x140dcf6a0` | `CSmartPush::vfunc_8` | yes |
| 9 | `0x140dd2360` | `CSmartPushSafeRiding::vfunc_9` | yes |
| 10 | `0x140dcf790` | `CSmartPush::vfunc_10` | yes |
| 11 | `0x140dcf7e0` | `CSmartPush::vfunc_11` | yes |
| 12 | `0x140dd2470` | `CSmartPushSafeRiding::vfunc_12` | yes |

Vftable symbol(s): `??_7CSmartPushSafeRiding@@6B@`

## CSmartPushSafeWaterRiding

**class** · size 0x38 (pin) · bases `CSmartPush` (source) · vftable `0x142e3ae10` · source `src/ms2/client/ms2/smartpush.h:115` · status partial

RTTI `CSmartPushSafeWaterRiding` · TD `0x143a785f8` · 1 RTTI vftables, 13 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CSmartPush` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x140dd2540` | `virtual CStringW`<br>`GetTypeName()` |
| 1 | own | `~CSmartPushSafeWaterRiding` | `0x140dd25d0` | `virtual`<br>`~CSmartPushSafeWaterRiding(`<br>`)` |
| 6 | own | `vfunc_6` | `0x140dd2600` | `virtual int vfunc_6(`<br>`)` |
| 7 | own | `vfunc_7` | `0x140dd2790` | `virtual CStringW`<br>`vfunc_7()` |
| 9 | own | `vfunc_9` | `0x140dd2850` | `virtual CStringW`<br>`vfunc_9()` |

### Vftable `0x142e3ae10` · subobject +0x0 · 13 slots

COL `0x1432747e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140dd7890` | `CSmartPushSafeWaterRiding::`<br>`~CSmartPushSafeWaterRiding` | yes |
| 1 | `0x140dd2540` | `CSmartPushSafeWaterRiding::GetTypeName` | yes |
| 2 | `0x140dd7930` | `CSmartPush::vfunc_2` | yes |
| 3 | `0x140dcf1a0` | `CSmartPush::vfunc_3` | yes |
| 4 | `0x140dcf440` | `CSmartPush::vfunc_4` | yes |
| 5 | `0x140dcf590` | `CSmartPush::vfunc_5` | yes |
| 6 | `0x140dd2600` | `CSmartPushSafeWaterRiding::vfunc_6` | yes |
| 7 | `0x140dd2790` | `CSmartPushSafeWaterRiding::vfunc_7` | yes |
| 8 | `0x140dcf6a0` | `CSmartPush::vfunc_8` | yes |
| 9 | `0x140dd2850` | `CSmartPushSafeWaterRiding::vfunc_9` | yes |
| 10 | `0x140dcf790` | `CSmartPush::vfunc_10` | yes |
| 11 | `0x140dcf7e0` | `CSmartPush::vfunc_11` | yes |
| 12 | `0x140dcf7f0` | `CSmartPush::vfunc_12` | yes |

Vftable symbol(s): `??_7CSmartPushSafeWaterRiding@@6B@`

## CSmartPushSafeWaterRidingToggle

**class** · size 0x38 (pin) · bases `CSmartPush` (source) · vftable `0x142e3ae80` · source `src/ms2/client/ms2/smartpush.h:129` · status partial

RTTI `CSmartPushSafeWaterRidingToggle` · TD `0x143a78628` · 1 RTTI vftables, 14 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CSmartPush` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x140dd29c0` | `virtual CStringW`<br>`GetTypeName()` |
| 1 | own | `~CSmartPushSafeWaterRidingToggle` | `0x140dd2a50` | `virtual`<br>`~CSmartPushSafeWaterRidingToggle(`<br>`)` |
| 3 | own | `vfunc_3` | `0x140dd2a80` | `virtual void vfunc_3(`<br>`)` |
| 4 | own | `vfunc_4` | `0x140dd2d90` | `virtual void vfunc_4(`<br>`int nValue)` |
| 6 | own | `vfunc_6` | `0x140dd2b30` | `virtual int vfunc_6(`<br>`)` |
| 7 | own | `vfunc_7` | `0x140dd2cc0` | `virtual CStringW`<br>`vfunc_7()` |
| 11 | own | `vfunc_11` | `0x140dd2d80` | `virtual bool vfunc_11(`<br>`)` |
| 13 | own | `vfunc_13` | `0x140dd2b20` | `virtual void vfunc_13(`<br>`)` |

### Vftable `0x142e3ae80` · subobject +0x0 · 14 slots

COL `0x143274878` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140dd78d0` | `CSmartPushSafeWaterRidingToggle::`<br>`~CSmartPushSafeWaterRidingToggle` | yes |
| 1 | `0x140dd29c0` | `CSmartPushSafeWaterRidingToggle::`<br>`GetTypeName` | yes |
| 2 | `0x140dd7930` | `CSmartPush::vfunc_2` | yes |
| 3 | `0x140dd2a80` | `CSmartPushSafeWaterRidingToggle::vfunc_3` | yes |
| 4 | `0x140dd2d90` | `CSmartPushSafeWaterRidingToggle::vfunc_4` | yes |
| 5 | `0x140dcf590` | `CSmartPush::vfunc_5` | yes |
| 6 | `0x140dd2b30` | `CSmartPushSafeWaterRidingToggle::vfunc_6` | yes |
| 7 | `0x140dd2cc0` | `CSmartPushSafeWaterRidingToggle::vfunc_7` | yes |
| 8 | `0x140dcf6a0` | `CSmartPush::vfunc_8` | yes |
| 9 | `0x140dcf740` | `CSmartPush::vfunc_9` | yes |
| 10 | `0x140dcf790` | `CSmartPush::vfunc_10` | yes |
| 11 | `0x140dd2d80` | `CSmartPushSafeWaterRidingToggle::vfunc_11` | yes |
| 12 | `0x140dcf7f0` | `CSmartPush::vfunc_12` | yes |
| 13 | `0x140dd2b20` | `CSmartPushSafeWaterRidingToggle::vfunc_13` | yes |

Vftable symbol(s): `??_7CSmartPushSafeWaterRidingToggle@@6B@`

## CSmartPushTable

**class** · size 0xa0 (pin) · bases `TSingleton<CSmartPushTable>`, `CValidData<CSmartPushTable>` (source) · vftable `0x142d951f0` (base subobject) · source `src/ms2/client/ms2/smartpushtable.h:49` · status partial

RTTI `names` · TD `0x143a65768` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // smartpushtable.h - CSmartPushData / CAutoActionPricePackage / CSmartPushTable (RTTI names): the smart-push (shop

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CSmartPushTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CSmartPushTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` |  |
| +0x10 | `DataMap` | `m_data` | id -> row |
| +0x58 | `PackageMap` | `m_packages` | package name -> packages |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CSmartPushTable` | `0x1408106c0` | `virtual ~CSmartPushTable(`<br>`)` |

### Vftable `0x142d951f0` · subobject +0x0 · 1 slots

COL `0x14324c408` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140812890` | `CSmartPushTable::~CSmartPushTable` | yes |

### Vftable `0x142d95200` · subobject +0x8 · 1 slots

COL `0x14324c558` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140812680` | `CSmartPushTable::~CSmartPushTable` | yes |

Vftable symbol(s): `??_7CSmartPushTable@@6B?$TSingleton@VCSmartPushTable@@@@@`, `??_7CSmartPushTable@@6B?$CValidData@VCSmartPushTable@@@@@`

*Other unit-local views:* `src/ms2/placeholder/csmartpushtable.h:11`

## CSoapResult

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142f63420` · source `src/ms2/client/ms2/soapclient.h:11` · status full

RTTI `CSoapResult` · TD `0x143a954b8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // soapclient.h - CSoapResult (RTTI .?AVCSoapResult@@, 0x28 bytes), the answer of one CSoapClient upload request:

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nResult` | (0 = ok) |
| +0x20 | `CString` | `m_strText` |  |

### Vftable `0x142f63420` · subobject +0x0 · 1 slots

COL `0x1432b47d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141772d20` | `CSoapResult::~CSoapResult` | - |

Vftable symbol(s): `??_7CSoapResult@@6B@`

## CSocketBase

**class** · size 0x8 (pin) · vftable unknown · source `src/ms2/client/ms2/gamesocket.h:36` · status full

TD `0x143a850e8` · flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `SOCKET` | `m_socket` |  |

## CSocketThread

**class** · size 0x100 (pin) · bases `CPtred`, `CThread` (source) · vftable `0x142ecd270` (base subobject) · source `src/ms2/client/ms2/gamesocket.h:81` · status partial

RTTI `CSocketThread` · TD `0x143a85138` · 2 RTTI vftables, 3 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CThread` | 24 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `ATL::CAtlArray<HANDLE>` | `m_events` |  |
| - | `CLockCriticalSection` | `m_lock` |  |
| - | `ATL::CAtlList<Unk_SocketCommand>` | `m_commands` |  |
| +0xb0 | `ATL::CAtlMap<HANDLE,CSimpleSocket*>` | `m_sockets` |  |
| - | `volatile int` | `m_quit` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CSocketThread` | - | `virtual ~CSocketThread()` |

### Vftable `0x142ecd270` · subobject +0x0 · 1 slots

COL `0x14328df68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141269330` | `CSocketThread::~CSocketThread` | yes |

### Vftable `0x142ecd280` · subobject +0x18 · 2 slots

COL `0x14328e018` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1412691e0` | `CSocketThread::~CSocketThread` | yes |
| 1 | `0x14126c1a0` | `CSocketThread::vfunc_1` | - |

Vftable symbol(s): `??_7CSocketThread@@6BCPtred@@@`, `??_7CSocketThread@@6BCThread@@@`

## CSoundDlg

**class** · size 0x8c0 (pin) · bases `CToolBaseDialog`, `TSingleton<CSoundDlg>` (source) · vftable `0x142f63698` (base subobject) · source `src/ms2/client/ms2/sounddlg.h:10` · status partial

RTTI `CSoundDlg` · TD `0x143a95540` · 2 RTTI vftables, 102 slots · flags: vtable-base-only, rtti-vftables

> // sounddlg.h - CSoundDlg (RTTI .?AVCSoundDlg@@): the debug tool dialog (resource 0x92) with eight volume sliders for the

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CToolBaseDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `CDialog` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `CWnd` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CCmdTarget` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `CObject` | 0 | -1 | 0 | 0 | 64 | - |
| 6 | `TSingleton<class`<br>`CSoundDlg>` | 312 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x228 | `CSliderCtrl` | `m_sldMyPcToObject` | DDX 0x4d9,<br>VolumeMyPcToObject |
| +0x310 | `CSliderCtrl` | `m_sldMyPcToBreakableObject` | DDX 0x4da |
| +0x3f8 | `CSliderCtrl` | `m_sldNpcToMyPc` | DDX 0x4df |
| +0x4e0 | `CSliderCtrl` | `m_sldOtherPc` | DDX 0x4db |
| +0x5c8 | `CSliderCtrl` | `m_sldPcToNpc` | DDX 0x4dc |
| +0x6b0 | `CSliderCtrl` | `m_sldPcToBreakableObject` | DDX 0x4dd |
| +0x798 | `CSliderCtrl` | `m_sldNpcToPc` | DDX 0x4de |
| +0x880 | `CString` | `m_strMyPcToNpc` | DDX 0x4d2 |
| +0x888 | `CString` | `m_strMyPcToObject` | DDX 0x4d3 |
| +0x890 | `CString` | `m_strMyPcToBreakableObject` | DDX 0x4d4 |
| +0x898 | `CString` | `m_strNpcToMyPc` | DDX 0x4d5 |
| +0x8a0 | `CString` | `m_strOtherPc` | DDX 0x4d6 |
| +0x8a8 | `CString` | `m_strPcToNpc` | DDX 0x4d7 |
| +0x8b0 | `CString` | `m_strPcToBreakableObject` | DDX 0x4d8 |
| +0x8b8 | `CString` | `m_strNpcToPc` | DDX 0x4e0 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CSoundDlg` | `0x141774460` | `virtual ~CSoundDlg()` |
| 66 | own | `DoDataExchange` | - | `virtual void`<br>`DoDataExchange(`<br>`CDataExchange* pDX)` |
| 69 | own | `PreTranslateMessage` | - | `virtual BOOL`<br>`PreTranslateMessage(`<br>`MSG* pMsg)` |
| 96 | own | `OnInitDialog` | - | `virtual BOOL`<br>`OnInitDialog()` |

### Vftable `0x142f63698` · subobject +0x0 · 101 slots

COL `0x1432b4950` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141774240` | `CSoundDlg::GetRuntimeClass` | - |
| 1 | `0x141775540` | `CSoundDlg::~CSoundDlg` | yes |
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
| 12 | `0x1417753d0` | `CSoundDlg::GetMessageMap` | - |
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
| 66 | `0x1417745f0` | `CSoundDlg::DoDataExchange` | yes |
| 67 | `0x14098a3f0` | `CWnd::BeginModalState` | - |
| 68 | `0x14098a460` | `CWnd::EndModalState` | - |
| 69 | `0x141774e10` | `CSoundDlg::PreTranslateMessage` | yes |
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
| 91 | `0x141852a60` | `CToolBaseDialog::Create` | yes |
| 92 | `0x142748b0e` | `FUN_142748b0e` | - |
| 93 | `0x142748b1a` | `FUN_142748b1a` | - |
| 94 | `0x142748b14` | `FUN_142748b14` | - |
| 95 | `0x142748b26` | `FUN_142748b26` | - |
| 96 | `0x1417747f0` | `CSoundDlg::OnInitDialog` | yes |
| 97 | `0x142748b32` | `FUN_142748b32` | - |
| 98 | `0x142748b38` | `FUN_142748b38` | - |
| 99 | `0x142748b3e` | `FUN_142748b3e` | - |
| 100 | `0x142748b68` | `FUN_142748b68` | - |

### Vftable `0x142f639c8` · subobject +0x138 · 1 slots

COL `0x1432b4a70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417754f0` | `CSoundDlg::~CSoundDlg` | yes |

Vftable symbol(s): `??_7CSoundDlg@@6BCToolBaseDialog@@@`, `??_7CSoundDlg@@6B?$TSingleton@VCSoundDlg@@@@@`

## CSoundEvent

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142f679d0` · source `src/ms2/client/ms2/soundeventmgr.h:28` · status partial

RTTI `CSoundEvent` · TD `0x143a955e8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CTwoCircleCollision*` | `m_pRange` | attenuation shape (null when<br>the event has no 3D distances) |
| +0x20 | `FMOD::Event*` | `m_pEvent` |  |
| +0x28 | `int` | `m_nStarted` |  |
| +0x2c | `int` | `m_nStopped` |  |
| +0x30 | `CString` | `m_strName` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CSoundEvent` | `0x14177a800` | `virtual ~CSoundEvent()` |

### Vftable `0x142f679d0` · subobject +0x0 · 1 slots

COL `0x1432b4bd8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141788bc0` | `CSoundEvent::~CSoundEvent` | yes |

Vftable symbol(s): `??_7CSoundEvent@@6B@`

## CSoundEventEffect

**class** · size 0x68 (pin) · bases `CEffect` (source) · vftable `0x142f64178` · source `src/ms2/client/ms2/soundeventmgr.h:114` · status partial

RTTI `CSoundEventEffect` · TD `0x143a955c0` · 1 RTTI vftables, 13 slots · flags: rtti-vftables

> // The runtime effect (CEffect::vfunc_12 == 2, 0x68 bytes). vftable 0x142f64178, RTTI "CSoundEventEffect" 0x143aea240.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CEffect` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `efd::SmartPointer<`<br>`NiNode>` | `m_spRoot` | "Effect Root" node |
| +0x38 | `float` | `m_fVolume` |  |
| +0x40 | `MS2Ptr<CSoundEvent>` | `m_spSound` |  |
| +0x50 | `bool` | `m_bDoNotStop` |  |
| +0x51 | `bool` | `m_bStopRequested` |  |
| +0x58 | `double` | `m_dStopTime` | stop requested: the<br>sound is released at<br>this time |
| +0x60 | `CString` | `m_strExtra` | param m_strExtra |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CSoundEventEffect` | `0x1417766e0` | `virtual`<br>`~CSoundEventEffect()` |
| 3 | own | `vfunc_3` | `0x141776760` | `virtual bool vfunc_3(`<br>`const CEffectParam*`<br>`pParam,`<br>`Unk_EffectTarget*`<br>`pTarget)` |
| 4 | own | `vfunc_4` | `0x141777370` | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | `0x141777520` | `virtual void vfunc_5()` |
| 7 | own | `vfunc_7` | `0x141777670` | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | `0x1417776b0` | `virtual int vfunc_8(`<br>`void* p)` |
| 9 | own | `vfunc_9` | `0x1417771a0` | `virtual bool vfunc_9()` |
| 12 | own | `vfunc_12` | `0x141778980` | `virtual int vfunc_12()` |

### Vftable `0x142f64178` · subobject +0x0 · 13 slots

COL `0x1432b4b48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141778410` | `CSoundEventEffect::~CSoundEventEffect` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x141778be0` | `CSoundEventEffect::GetRTTI` | - |
| 3 | `0x141776760` | `CSoundEventEffect::vfunc_3` | yes |
| 4 | `0x141777370` | `CSoundEventEffect::vfunc_4` | yes |
| 5 | `0x141777520` | `CSoundEventEffect::vfunc_5` | yes |
| 6 | `0x14119f1d0` | `CEffect::vfunc_6` | yes |
| 7 | `0x141777670` | `CSoundEventEffect::vfunc_7` | yes |
| 8 | `0x1417776b0` | `CSoundEventEffect::vfunc_8` | yes |
| 9 | `0x1417771a0` | `CSoundEventEffect::vfunc_9` | yes |
| 10 | `0x14119f2f0` | `CEffect::vfunc_10` | yes |
| 11 | `0x14119f300` | `CEffect::vfunc_11` | yes |
| 12 | `0x141778980` | `CSoundEventEffect::vfunc_12` | yes |

Vftable symbol(s): `??_7CSoundEventEffect@@6B@`

## CSoundEventEffectParam

**class** · size 0x110 (pin) · bases `CEffectParam` (source) · vftable `0x142f64130` · source `src/ms2/client/ms2/soundeventmgr.h:73` · status partial

RTTI `CSoundEventEffectParam` · TD `0x143a95590` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CEffectParam` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x48 | `bool` | `m_bAttachToNode` | "attachToNode" |
| +0x49 | `bool` | `m_bApplyNodeTransform` | "applyNodeTransform" |
| +0x4a | `bool` | `m_bDoNotStop` | "doNotStop" |
| +0x4c | `float` | `m_fVolume` | = 1 |
| +0x50 | `float` | `m_fViewDistance` | "forceHearDistance" (0<br>= use the table) |
| +0x58 | `CString` | `m_strExtra` |  |
| +0x60 | `CString` | `m_strEvent` | "event" |
| +0x68 | `CString` | `m_strGroup` | "group" |
| +0x70 | `CString` | `m_strParentNode` | "parentNode" |
| +0x78 | `bool` | `m_bByJob` | "byJob" |
| +0x79 | `bool` | `m_bSkipMusicConcert` | "isSkipMusicConcert" |
| +0x7c | `unsigned` | `m_nCooltimeId` | "cooltimeID" |
| +0x80 | `ATL::CAtlMap<`<br>`Unk_SoundJobCode,`<br>`CString>` | `m_mapJobEvent` | job -> event |
| +0xc8 | `ATL::CAtlMap<`<br>`Unk_SoundJobCode,`<br>`float>` | `m_mapJobDelay` | job -> start delay |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x141775af0` | `virtual void vfunc_1(`<br>`Unk_140165cf0* pNode)` |
| 2 | own | `vfunc_2` | `0x141775cb0` | `virtual bool vfunc_2()` |
| 6 | own | `vfunc_6` | `0x141775fc0` | `virtual CEffectPtr vfunc_6()` |
| 7 | own | `vfunc_7` | `0x141776060` | `virtual bool vfunc_7(`<br>`Unk_EffectTarget* pTarget)` |

### Vftable `0x142f64130` · subobject +0x0 · 8 slots

COL `0x1432b4ac0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141778470` | `CSoundEventEffectParam::`<br>`~CSoundEventEffectParam` | - |
| 1 | `0x141775af0` | `CSoundEventEffectParam::vfunc_1` | yes |
| 2 | `0x141775cb0` | `CSoundEventEffectParam::vfunc_2` | yes |
| 3 | `0x14119e920` | `CEffectParam::vfunc_3` | yes |
| 4 | `0x14119e930` | `CEffectParam::vfunc_4` | yes |
| 5 | `0x1411a0480` | `CEffectParam::vfunc_5` | yes |
| 6 | `0x141775fc0` | `CSoundEventEffectParam::vfunc_6` | yes |
| 7 | `0x141776060` | `CSoundEventEffectParam::vfunc_7` | yes |

Vftable symbol(s): `??_7CSoundEventEffectParam@@6B@`

## CSoundEventMgr

**class** · size 0x120 (pin) · bases `TSingleton<CSoundEventMgr>` (source) · vftable `0x142f67a30` · source `src/ms2/client/ms2/soundeventmgr.h:215` · status partial

RTTI `CSoundEventMgr` · TD `0x143a95610` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CSoundEventMgr>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `FMOD::EventSystem*` | `m_pEventSystem` |  |
| +0x10 | `void*` | `m_p10` |  |
| +0x18 | `FMOD::MusicSystem*` | `m_pMusicSystem` |  |
| +0x20 | `float` | `m_fMusicVolume` | = 1 |
| +0x24 | `float` | `m_fNowMusicVolume` | = 1 |
| +0x28 | `int` | `m_n28` |  |
| +0x2c | `float` | `m_f2c` | = 1 |
| +0x30 | `bool` | `m_b30` | = true |
| +0x38 | `TToolHistory<`<br>`MusicData>` | `m_histMusic` |  |
| +0x58 | `TToolHistory<`<br>`ReverbData>` | `m_histReverb` |  |
| +0x78 | `std::map<unsigned`<br>`int, TToolHistory<`<br>`ParamVaule> >` | `m_mapParams` | music parameter<br>histories by id |
| +0x88 | `int` | `m_bMusicPlaying` |  |
| +0x8c | `int` | `m_bReady` |  |
| +0x90 | `FMOD::EventCategory*` | `m_apCategory[11]` | effect, environment,<br>... |
| +0xe8 | `std::map<`<br>`Unk_EntityPtr,`<br>`MS2Ptr<CSoundEvent>`<br>`>` | `m_mapEnvSounds` |  |
| +0xf8 | `std::map<std::`<br>`string, FMOD::`<br>`EventGroup*>` | `m_mapGroups` |  |
| +0x108 | `std::map<int,`<br>`Unk_SoundFade>` | `m_mapFades` |  |
| +0x118 | `int` | `m_n118` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CSoundEventMgr` | `0x14177aea0` | `virtual ~CSoundEventMgr(`<br>`)` |

### Vftable `0x142f67a30` · subobject +0x0 · 1 slots

COL `0x1432b4c58` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141788c00` | `CSoundEventMgr::~CSoundEventMgr` | yes |

Vftable symbol(s): `??_7CSoundEventMgr@@6B@`

## CSoundMusicEffect

**class** · size 0x40 (pin) · bases `CEffect` (source) · vftable `0x142f67b98` · source `src/ms2/client/ms2/soundmusiceffectparam.h:42` · status full

RTTI `CSoundMusicEffect` · TD `0x143a95748` · 1 RTTI vftables, 13 slots · 13 recovered slots · flags: offsets-incomplete, rtti-vftables

> // The runtime effect (CEffect::vfunc_12 == 3, 0x40 bytes). vftable 0x142f67b98 (13 slots, ??_G 0x1417906b0), RTTI

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CEffect` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const NiRTTI` | `ms_RTTI` | (defined in ?\soundeventmgr.cpp) |
| +0x30 | `float` | `m_f30` | the target music volume at start (1) |
| +0x34 | `float` | `m_f34` | the music volume at start (not initialised<br>by the ctor) |
| +0x38 | `float` | `m_f38` | the volume delta applied over the duration |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CSoundMusicEffect` | `0x141790060` | `virtual`<br>`~CSoundMusicEffect()` |
| 2 | own | `GetRTTI` | `0x141790760` | `virtual const NiRTTI*`<br>`GetRTTI() const` |
| 3 | own | `vfunc_3` | `0x1417900e0` | `virtual bool vfunc_3(`<br>`const CEffectParam*`<br>`pParam,`<br>`Unk_EffectTarget*`<br>`pTarget)` |
| 9 | own | `vfunc_9` | `0x1417902b0` | `virtual bool vfunc_9()` |
| 12 | own | `vfunc_12` | `0x141790750` | `virtual int vfunc_12()` |

### Vftable `0x142f67b98` · subobject +0x0 · 13 slots

COL `0x1432b4f40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417906b0` | `CSoundMusicEffect::~CSoundMusicEffect` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x141790760` | `CSoundMusicEffect::GetRTTI` | yes |
| 3 | `0x1417900e0` | `CSoundMusicEffect::vfunc_3` | yes |
| 4 | `0x14119f190` | `CEffect::vfunc_4` | yes |
| 5 | `0x14119f1b0` | `CEffect::vfunc_5` | yes |
| 6 | `0x14119f1d0` | `CEffect::vfunc_6` | yes |
| 7 | `0x14119f200` | `CEffect::vfunc_7` | yes |
| 8 | `0x14119f220` | `CEffect::vfunc_8` | yes |
| 9 | `0x1417902b0` | `CSoundMusicEffect::vfunc_9` | yes |
| 10 | `0x14119f2f0` | `CEffect::vfunc_10` | yes |
| 11 | `0x14119f300` | `CEffect::vfunc_11` | yes |
| 12 | `0x141790750` | `CSoundMusicEffect::vfunc_12` | yes |

Vftable symbol(s): `??_7CSoundMusicEffect@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/soundeventmgr.h:64`

## CSoundMusicEffectParam

**class** · size 0x68 (pin) · bases `CEffectParam` (source) · vftable `0x142f67b50` · source `src/ms2/client/ms2/soundmusiceffectparam.h:14` · status full

RTTI `CSoundMusicEffectParam` · TD `0x143a95718` · 1 RTTI vftables, 8 slots · 8 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CEffectParam` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x48 | `int` | `m_nCueID` | "cueID" (-1) |
| +0x4c | `int` | `m_nPriority` | "priority" (0x80) |
| +0x50 | `int` | `m_nParamID` | "paramID" (-1) |
| +0x54 | `float` | `m_fParamValue` | "paramValue" (0) |
| +0x58 | `float` | `m_fVolume` | "volume" (-1) |
| +0x60 | `CString` | `m_strReverb` | "reverb" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x14178fdb0` | `virtual void vfunc_1(`<br>`Unk_140165cf0* pNode)` |
| 2 | own | `vfunc_2` | `0x14178fe90` | `virtual bool vfunc_2()` |
| 6 | own | `vfunc_6` | `0x14178ff60` | `virtual CEffectPtr vfunc_6()` |

### Vftable `0x142f67b50` · subobject +0x0 · 8 slots

COL `0x1432b4eb8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141790710` | `CSoundMusicEffectParam::`<br>`~CSoundMusicEffectParam` | - |
| 1 | `0x14178fdb0` | `CSoundMusicEffectParam::vfunc_1` | yes |
| 2 | `0x14178fe90` | `CSoundMusicEffectParam::vfunc_2` | yes |
| 3 | `0x14119e920` | `CEffectParam::vfunc_3` | yes |
| 4 | `0x14119e930` | `CEffectParam::vfunc_4` | yes |
| 5 | `0x1411a0480` | `CEffectParam::vfunc_5` | yes |
| 6 | `0x14178ff60` | `CSoundMusicEffectParam::vfunc_6` | yes |
| 7 | `0x14119e940` | `CEffectParam::vfunc_7` | yes |

Vftable symbol(s): `??_7CSoundMusicEffectParam@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/effectservice.cpp:178`

## CSoundService

**class** · size 0x98 (pin) · bases `TSingleton<CSoundService>`, `efd::ISystemService` (source) · vftable `0x142f6b990` (base subobject) · source `src/ms2/client/ms2/soundservice.h:65` · status partial

RTTI `CSoundService` · TD `0x143a95968` · 2 RTTI vftables, 17 slots · flags: vtable-base-only, rtti-vftables

> // soundservice.h - CSoundService (RTTI .?AVCSoundService@@): efd system service (class id 0x0610000e) that owns the FMOD

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CSoundService>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `efd::ISystemService` | 8 | -1 | 0 | 2 | 64 | yes |
| 3 | `efd::IBase` | 8 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 16 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `FMOD::System*` | `m_pSystem` |  |
| +0x30 | `FMOD::EventSystem*` | `m_pEventSystem` |  |
| +0x38 | `bool` | `m_bLoaded` |  |
| +0x40 | `std::vector<FMOD::`<br>`Sound*>` | `m_vecBanks` | the opened voice FSB<br>streams |
| +0x58 | `std::map<CStringA,`<br>`Unk_SoundTag>` | `m_mapTags` | sub sound name -> tag |
| +0x68 | `float` | `m_fVolume` |  |
| +0x70 | `FMOD::Sound*` | `m_pNetSound` |  |
| +0x78 | `CNetStreamSound*` | `m_pNetStream` |  |
| +0x80 | `std::list<CStringW>` | `m_listMessages` | net stream status<br>messages |
| +0x90 | `float` | `m_fMessageTimer` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CSoundService` | `0x1417ae650` | `virtual ~CSoundService()` |
| 1 | own | `GetDisplayName` | `0x1417ae6e0` | `virtual const char*`<br>`GetDisplayName() const` |
| 2 | own | `OnPreInit` | `0x1417b0650` | `virtual efd::SyncResult`<br>`OnPreInit(efd::`<br>`IDependencyRegistrar*`<br>`pRegistrar)` |
| 3 | own | `OnInit` | `0x1417b06b0` | `virtual efd::AsyncResult`<br>`OnInit()` |
| 4 | own | `OnTick` | `0x1417b0730` | `virtual efd::AsyncResult`<br>`OnTick()` |
| 5 | own | `OnShutdown` | `0x1417b0d70` | `virtual efd::AsyncResult`<br>`OnShutdown()` |

### Vftable `0x142f6b990` · subobject +0x0 · 1 slots

COL `0x1432b5390` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417b49e0` | `CSoundService::~CSoundService` | yes |

### Vftable `0x142f6b9a0` · subobject +0x8 · 16 slots

COL `0x1432b5478` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417b4a90` | `CSoundService::DeleteThis` | - |
| 1 | `0x1417b4b50` | `CSoundService::IncRefCount` | - |
| 2 | `0x1417b4a50` | `CSoundService::DecRefCount` | - |
| 3 | `0x1417b4b30` | `CSoundService::GetRefCount` | - |
| 4 | `0x1417b5100` | `CSoundService::TypeCast` | - |
| 5 | `0x1417b50b0` | `CSoundService::TypeCast` | - |
| 6 | `0x1417b4b10` | `CSoundService::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x1417b4908` | `CSoundService::~CSoundService` | yes |
| 9 | `0x14209cf70` | `efd::ISystemService::OnServiceRegistered` | - |
| 10 | `0x14209cf50` | `efd::ISystemService::OnPreInit` | - |
| 11 | `0x1417b0650` | `CSoundService::OnPreInit` | yes |
| 12 | `0x1417b06b0` | `CSoundService::OnInit` | yes |
| 13 | `0x1417b0730` | `CSoundService::OnTick` | yes |
| 14 | `0x1417b0d70` | `CSoundService::OnShutdown` | yes |
| 15 | `0x1417ae6e0` | `CSoundService::GetDisplayName` | yes |

Vftable symbol(s): `??_7CSoundService@@6B?$TSingleton@VCSoundService@@@@@`, `??_7CSoundService@@6BISystemService@efd@@@`

## CSplashDamageRecord

**class** · size 0xd8 (pin) · bases `CDamageRecord` (source) · vftable `0x142f61730` · source `src/ms2/client/ms2/pcbase.cpp:423` · status partial

RTTI `CSplashDamageRecord` · TD `0x143a95340` · 1 RTTI vftables, 2 slots · flags: unit-local-view, no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CDamageRecord` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CSplashDamageRecord` | `0x14175b5f0` | `virtual`<br>`~CSplashDamageRecord(`<br>`)` |

### Vftable `0x142f61730` · subobject +0x0 · 2 slots

COL `0x1432b4218` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14175b780` | `CSplashDamageRecord::~CSplashDamageRecord` | yes |
| 1 | `0x14175af50` | `CDamageRecord::vfunc_1` | yes |

Vftable symbol(s): `??_7CSplashDamageRecord@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:627`, `src/ms2/client/ms2/skillrecord.h:234`

## CStateManager

**class** · size 0x98 (pin) · bases `CPtred` (source) · vftable `0x142f715d0` · source `src/ms2/client/ms2/statemanager.h:114` · status partial

RTTI `CStateManager` · TD `0x143a96220` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nPrev` | previous state id |
| +0x1c | `int` | `m_nCur` | current state id |
| +0x20 | `State*` | `m_pState` | current state |
| +0x28 | `PCBase*` | `m_pOwner` |  |
| +0x30 | `ATL::CAtlMap<int, State*,`<br>`Unk_SMKeyTraits>` | `m_states` | id -> state |
| +0x78 | `std::list<MS2Ptr<`<br>`Unk_StateArg22> >` | `m_requests` | queued requests |
| +0x88 | `efd::Point3` | `m_pos` | last synced position |
| - | `int` | `m_pad_94` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CStateManager` | `0x1417da950` | `virtual ~CStateManager()` |

### Vftable `0x142f715d0` · subobject +0x0 · 1 slots

COL `0x1432b72a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417dd510` | `CStateManager::~CStateManager` | yes |

Vftable symbol(s): `??_7CStateManager@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/cubecraft_1.cpp:228`, `src/ms2/client/ms2/cubespawnobject.cpp:81`

## CStateService

**class** · size 0x60 (pin) · bases `TSingleton<CStateService>`, `efd::ISystemService` (source) · vftable `0x142f72250` (base subobject) · source `src/ms2/client/ms2/statemanager.h:320` · status partial

RTTI `CStateService` · TD `0x143a96328` · 2 RTTI vftables, 17 slots · flags: vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CStateService>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `efd::ISystemService` | 8 | -1 | 0 | 2 | 64 | yes |
| 3 | `efd::IBase` | 8 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 16 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `ATL::CRBMap<unsigned,`<br>`efd::SmartPointer<`<br>`CSceneStateBase>,`<br>`Unk_SMSceneTraits>` | `m_mapScenes` | scene id -> scene state |
| +0x58 | `efd::SmartPointer<`<br>`CSceneStateBase>` | `m_spCurrent` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CStateService` | `0x1417e2510` | `virtual ~CStateService()` |
| 1 | own | `GetDisplayName` | `0x1417e2580` | `virtual const char*`<br>`GetDisplayName() const` |
| 2 | own | `OnPreInit` | `0x1417e2a60` | `virtual efd::SyncResult`<br>`OnPreInit(efd::`<br>`IDependencyRegistrar*`<br>`pRegistrar)` |
| 3 | own | `OnInit` | `0x1417e30c0` | `virtual efd::AsyncResult`<br>`OnInit()` |
| 4 | own | `OnTick` | `0x1417e3160` | `virtual efd::AsyncResult`<br>`OnTick()` |
| 5 | own | `OnShutdown` | `0x1417e3200` | `virtual efd::AsyncResult`<br>`OnShutdown()` |

### Vftable `0x142f72250` · subobject +0x0 · 1 slots

COL `0x1432b7640` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417e3720` | `CStateService::~CStateService` | yes |

### Vftable `0x142f72260` · subobject +0x8 · 16 slots

COL `0x1432b76d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417e37c0` | `CStateService::DeleteThis` | - |
| 1 | `0x1417e39e0` | `CStateService::IncRefCount` | - |
| 2 | `0x1417e3780` | `CStateService::DecRefCount` | - |
| 3 | `0x1417e39c0` | `CStateService::GetRefCount` | - |
| 4 | `0x1417e4660` | `CStateService::TypeCast` | - |
| 5 | `0x1417e4610` | `CStateService::TypeCast` | - |
| 6 | `0x1417e39b0` | `CStateService::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x1417e3688` | `CStateService::~CStateService` | yes |
| 9 | `0x14209cf70` | `efd::ISystemService::OnServiceRegistered` | - |
| 10 | `0x14209cf50` | `efd::ISystemService::OnPreInit` | - |
| 11 | `0x1417e2a60` | `CStateService::OnPreInit` | yes |
| 12 | `0x1417e30c0` | `CStateService::OnInit` | yes |
| 13 | `0x1417e3160` | `CStateService::OnTick` | yes |
| 14 | `0x1417e3200` | `CStateService::OnShutdown` | yes |
| 15 | `0x1417e2580` | `CStateService::GetDisplayName` | yes |

Vftable symbol(s): `??_7CStateService@@6B?$TSingleton@VCStateService@@@@@`, `??_7CStateService@@6BISystemService@efd@@@`

## CStatMeterData

**class** · size 0x40 (pin) · bases `CPtred` (source) · vftable `0x142eb83e8` · source `src/ms2/client/ms2/dpsmetersystem.h:72` · status full

RTTI `CStatMeterData` · TD `0x143a83028` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_nTime` |  |
| +0x20 | `__int64` | `m_nValue` |  |
| +0x28 | `__int64` | `m_nEffective` |  |
| +0x30 | `__int64` | `m_nOver` |  |
| +0x38 | `int` | `m_nType` |  |

### Vftable `0x142eb83e8` · subobject +0x0 · 1 slots

COL `0x143289868` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141186940` | `CStatMeterData::~CStatMeterData` | - |

Vftable symbol(s): `??_7CStatMeterData@@6B@`

## CStatPointManager

**class** · size 0xc0 (pin) · bases `CPtred` (source) · vftable `0x142e170e8` · source `src/ms2/client/ms2/statpointmanager.h:13` · status partial

RTTI `name` · TD `0x143a73b30` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // statpointmanager.h - CStatPointManager (RTTI name, 0xc0 bytes): the character's stat point bookkeeping (total points,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `void*` | `m_pOwner` |  |
| +0x20 | `int` | `m_nTotal` |  |
| +0x24 | `int` | `m_nUsed` |  |
| +0x28 | `int` | `m_nRemaining` |  |
| +0x30 | `StatMap` | `m_stats` | stat -> spent points |
| +0x78 | `ExtraMap` | `m_extra` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CStatPointManager` | `0x140ca9e40` | `virtual`<br>`~CStatPointManager()` |

### Vftable `0x142e170e8` · subobject +0x0 · 1 slots

COL `0x14326b550` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140caa710` | `CStatPointManager::~CStatPointManager` | yes |

Vftable symbol(s): `??_7CStatPointManager@@6B@`

## CStatusEffect

**class** · size 0x48 (pin) · bases `CEffect` (source) · vftable `0x142f76150` · source `src/ms2/client/ms2/statuseffectparam.h:24` · status full

RTTI `CStatusEffect` · TD `0x143a96780` · 1 RTTI vftables, 13 slots · 13 recovered slots · flags: rtti-vftables

> // 0x48 bytes. vftable 13 slots. ??_G 0x141802d10. RTTI "CStatusEffect" 0x143aec370.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CEffect` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_nKind` | 0 ice, 1 fire, 2 poison, 3<br>dark, 4 super, 7 other |
| +0x38 | `efd::SmartPointer<`<br>`NiNode>` | `m_spNode` | target node |
| +0x40 | `bool` | `m_bSuper` | category "super": blinks |
| +0x41 | `bool` | `m_bFlag` | blink phase |
| +0x44 | `unsigned int` | `m_dwLastTick` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CStatusEffect` | `0x1418011e0` | `virtual ~CStatusEffect()` |
| 3 | own | `vfunc_3` | `0x141801220` | `virtual bool vfunc_3(const`<br>`CEffectParam* pParam,`<br>`Unk_EffectTarget* pTarget)` |
| 4 | own | `vfunc_4` | `0x141801520` | `virtual void vfunc_4()` |
| 7 | own | `vfunc_7` | `0x141801720` | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | `0x1418018b0` | `virtual int vfunc_8(void*`<br>`pOut)` |
| 9 | own | `vfunc_9` | `0x141801400` | `virtual bool vfunc_9()` |
| 12 | own | `vfunc_12` | `0x141802db0` | `virtual int vfunc_12()` |

### Vftable `0x142f76150` · subobject +0x0 · 13 slots

COL `0x1432b8570` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141802d10` | `CStatusEffect::~CStatusEffect` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x141802dc0` | `CStatusEffect::GetRTTI` | - |
| 3 | `0x141801220` | `CStatusEffect::vfunc_3` | yes |
| 4 | `0x141801520` | `CStatusEffect::vfunc_4` | yes |
| 5 | `0x14119f1b0` | `CEffect::vfunc_5` | yes |
| 6 | `0x14119f1d0` | `CEffect::vfunc_6` | yes |
| 7 | `0x141801720` | `CStatusEffect::vfunc_7` | yes |
| 8 | `0x1418018b0` | `CStatusEffect::vfunc_8` | yes |
| 9 | `0x141801400` | `CStatusEffect::vfunc_9` | yes |
| 10 | `0x14119f2f0` | `CEffect::vfunc_10` | yes |
| 11 | `0x14119f300` | `CEffect::vfunc_11` | yes |
| 12 | `0x141802db0` | `CStatusEffect::vfunc_12` | yes |

Vftable symbol(s): `??_7CStatusEffect@@6B@`

## CStatusEffectParam

**class** · size 0x50 (pin) · bases `CEffectParam` (source) · vftable `0x142f76108` · source `src/ms2/client/ms2/statuseffectparam.h:11` · status full

RTTI `CStatusEffectParam` · TD `0x143a96750` · 1 RTTI vftables, 8 slots · 8 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CEffectParam` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x48 | `CString` | `m_strCategory` | "category" attribute |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x1418010a0` | `virtual void vfunc_1(`<br>`Unk_140165cf0* pNode)` |
| 6 | own | `vfunc_6` | `0x1418010f0` | `virtual CEffectPtr vfunc_6()` |

### Vftable `0x142f76108` · subobject +0x0 · 8 slots

COL `0x1432b84e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141802d70` | `CStatusEffectParam::~CStatusEffectParam` | - |
| 1 | `0x1418010a0` | `CStatusEffectParam::vfunc_1` | yes |
| 2 | `0x1411a03d0` | `CEffectParam::vfunc_2` | yes |
| 3 | `0x14119e920` | `CEffectParam::vfunc_3` | yes |
| 4 | `0x14119e930` | `CEffectParam::vfunc_4` | yes |
| 5 | `0x1411a0480` | `CEffectParam::vfunc_5` | yes |
| 6 | `0x1418010f0` | `CStatusEffectParam::vfunc_6` | yes |
| 7 | `0x14119e940` | `CEffectParam::vfunc_7` | yes |

Vftable symbol(s): `??_7CStatusEffectParam@@6B@`

## CStopCinematicComponent

**class** · size 0x38 (scan) · bases `CCinematicComponent` (source) · vftable `0x142ea6ef8` · source `src/ms2/client/ms2/cinematiccomponent.h:271` · status partial

RTTI `CStopCinematicComponent` · TD `0x143a82378` · 1 RTTI vftables, 6 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CCinematicComponent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CStopCinematicComponent` | `0x141081910` | `virtual`<br>`~CStopCinematicComponent(`<br>`)` |
| 2 | own | `vfunc_2` | `0x141081940` | `virtual int vfunc_2(`<br>`int nMsg)` |
| 3 | own | `vfunc_3` | `0x141082e90` | `virtual int vfunc_3(`<br>`)` |
| 5 | own | `vfunc_5` | `0x141081980` | `virtual void vfunc_5(`<br>`ASObj& obj)` |

### Vftable `0x142ea6ef8` · subobject +0x0 · 6 slots

COL `0x143287508` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141082b40` | `CStopCinematicComponent::`<br>`~CStopCinematicComponent` | yes |
| 1 | `0x141083070` | `CCinematicComponent::vfunc_1` | yes |
| 2 | `0x141081940` | `CStopCinematicComponent::vfunc_2` | yes |
| 3 | `0x141082e90` | `CStopCinematicComponent::vfunc_3` | yes |
| 4 | `0x1410830c0` | `CCinematicComponent::vfunc_4` | yes |
| 5 | `0x141081980` | `CStopCinematicComponent::vfunc_5` | yes |

Vftable symbol(s): `??_7CStopCinematicComponent@@6B@`

## CStore

**class** · size 0xa0 (pin) · vftable unknown · source `src/ms2/client/ms2/store.h:15` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_capacity` |  |
| +0x04 | `int` | `m_extended` |  |
| +0x08 | `__int64` | `m_id` |  |
| +0x10 | `int` | `m_type` |  |
| +0x14 | `int` | `m_ready` |  |
| +0x18 | `int` | `m_received` |  |
| +0x20 | `CLockCriticalSection` | `m_lock` |  |
| +0x50 | `ATL::CRBMap<__int64, MS2Ptr<CItem> >` | `m_items` |  |
| +0x80 | `ATL::CAtlArray<MS2Ptr<CItem> >` | `m_slots` |  |

*Nested types:* `LoadRequest`, `MoveRequest`

## CStoryBookData

**class** · size 0x68 (pin) · bases `CPtred` (source) · vftable `0x142f7ebf0` · source `src/ms2/client/ms2/storybooktable.h:14` · status full

RTTI `CStoryBookData` · TD `0x143a96aa8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // One <book>. RTTI CStoryBookData, 0x68 bytes, base CPtred, only the deleting destructor is virtual.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nType` | 1 book, 2 sketchbook, 3<br>magazine, 4 adpaper |
| +0x1c | `int` | `m_nMaxPage` | the highest page number |
| +0x20 | `ATL::CAtlMap<int,`<br>`BookPagePtr>` | `m_pages` | page number -> page |

### Vftable `0x142f7ebf0` · subobject +0x0 · 1 slots

COL `0x1432b8dd8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14180ce20` | `CStoryBookData::~CStoryBookData` | - |

Vftable symbol(s): `??_7CStoryBookData@@6B@`

*Nested types:* `BookPage`

## CStoryBookTable

**class** · size 0x58 (pin) · bases `TSingleton<CStoryBookTable>`, `CValidData<CStoryBookTable>` (source) · vftable `0x142f7ec20` (base subobject) · source `src/ms2/client/ms2/storybooktable.h:45` · status partial

RTTI `CStoryBookTable` · TD `0x143a96a80` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // The table. RTTI CStoryBookTable, 0x58 bytes: TSingleton +0, CValidData +8 and the id -> book map +0x10. Created by

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CStoryBookTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CStoryBookTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` | DAT_143aeef28 |
| +0x10 | `ATL::CAtlMap<int, CStoryBookDataPtr>` | `m_map` | id -> book |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CStoryBookTable` | `0x14180bce0` | `virtual ~CStoryBookTable(`<br>`)` |

### Vftable `0x142f7ec20` · subobject +0x0 · 1 slots

COL `0x1432b8ed8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14180ce60` | `CStoryBookTable::~CStoryBookTable` | yes |

### Vftable `0x142f7ec30` · subobject +0x8 · 1 slots

COL `0x1432b9028` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14180ccd0` | `CStoryBookTable::~CStoryBookTable` | yes |

Vftable symbol(s): `??_7CStoryBookTable@@6B?$TSingleton@VCStoryBookTable@@@@@`, `??_7CStoryBookTable@@6B?$CValidData@VCStoryBookTable@@@@@`

## CSwooshEffect

**class** · size 0xf0 (pin) · bases `CEffect` (source) · vftable `0x142f809f8` · source `src/ms2/client/ms2/swoosheffectparam.h:43` · status full

RTTI `CSwooshEffect` · TD `0x143a96eb8` · 1 RTTI vftables, 13 slots · 13 recovered slots · flags: rtti-vftables

> // 0xf0 bytes. vftable 13 slots. dtor 0x14181d650, ??_G 0x141820d60. RTTI "CSwooshEffect" 0x143aef0b8.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CEffect` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `NiNodePtr` | `m_spRoot` | "Effect Root" EffectNode<br>(a SeparateNode child<br>holds the mesh) |
| +0x38 | `NiNodePtr` | `m_spUnused38` | (initialised, never used<br>here) |
| +0x40 | `NiPointer<CMesh>` | `m_spMesh` | "SwooshEffect" |
| +0x48 | `NiAVObjectPtr` | `m_spTrail1` | TrailNode1 (node named<br>by the param's node1) |
| +0x50 | `NiAVObjectPtr` | `m_spTrail2` | TrailNode2 |
| +0x58 | `NiNodePtr` | `m_spTarget` | node the effect follows |
| +0x60 | `int` | `m_nUVSets` | = 1 (taken from the<br>nif's mesh when there is<br>one) |
| +0x64 | `int` | `m_nCurveSamples` | samples kept in the<br>ribbon (segments *<br>quality) |
| +0x68 | `int` | `m_nSegments` | control segments kept<br>(length * sampling rate) |
| +0x6c | `int` | `m_unk_6c` |  |
| +0x70 | `efd::vector<Vector3>` | `m_kPointsA` | trail 1 control points<br>(reserved 0x28) |
| +0x88 | `efd::vector<Vector3>` | `m_kPointsB` | trail 2 control points |
| +0xa0 | `efd::vector<Vector3>` | `m_kCurveA` | trail 1 smoothed samples |
| +0xb8 | `efd::vector<Vector3>` | `m_kCurveB` | trail 2 smoothed samples |
| +0xd0 | `double` | `m_dLastSample` | time of the last control<br>point |
| +0xd8 | `float` | `m_fInterval` | seconds between control<br>points |
| +0xe0 | `CString` | `m_strNode1` | param node1 |
| +0xe8 | `CString` | `m_strNode2` | param node2 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CSwooshEffect` | `0x14181d650` | `virtual ~CSwooshEffect()` |
| 3 | own | `vfunc_3` | `0x14181d760` | `virtual bool vfunc_3(const`<br>`CEffectParam* pParam,`<br>`Unk_EffectTarget* pTarget)` |
| 4 | own | `vfunc_4` | `0x14181ed70` | `virtual void vfunc_4()` |
| 7 | own | `vfunc_7` | `0x14181f0c0` | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | `0x14181f140` | `virtual int vfunc_8(void*`<br>`p)` |
| 9 | own | `vfunc_9` | `0x14181ecd0` | `virtual bool vfunc_9()` |
| 10 | own | `vfunc_10` | `0x14181f0f0` | `virtual void vfunc_10(bool`<br>`bVisible)` |
| 12 | own | `vfunc_12` | `0x141820f80` | `virtual int vfunc_12()` |

### Vftable `0x142f809f8` · subobject +0x0 · 13 slots

COL `0x1432b9ab0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141820d60` | `CSwooshEffect::~CSwooshEffect` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x141820f90` | `CSwooshEffect::GetRTTI` | - |
| 3 | `0x14181d760` | `CSwooshEffect::vfunc_3` | yes |
| 4 | `0x14181ed70` | `CSwooshEffect::vfunc_4` | yes |
| 5 | `0x14119f1b0` | `CEffect::vfunc_5` | yes |
| 6 | `0x14119f1d0` | `CEffect::vfunc_6` | yes |
| 7 | `0x14181f0c0` | `CSwooshEffect::vfunc_7` | yes |
| 8 | `0x14181f140` | `CSwooshEffect::vfunc_8` | yes |
| 9 | `0x14181ecd0` | `CSwooshEffect::vfunc_9` | yes |
| 10 | `0x14181f0f0` | `CSwooshEffect::vfunc_10` | yes |
| 11 | `0x14119f300` | `CEffect::vfunc_11` | yes |
| 12 | `0x141820f80` | `CSwooshEffect::vfunc_12` | yes |

Vftable symbol(s): `??_7CSwooshEffect@@6B@`

## CSwooshEffectParam

**class** · size 0x78 (pin) · bases `CEffectParam` (source) · vftable `0x142f809b0` · source `src/ms2/client/ms2/swoosheffectparam.h:16` · status partial

RTTI `CSwooshEffectParam` · TD `0x143a96e88` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CEffectParam` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x48 | `CString` | `m_strTexturePath` | "texturePath" (used when there is no<br>nif) |
| +0x50 | `CString` | `m_strNifPath` | "nifPath" (a model whose first mesh<br>supplies the material) |
| +0x58 | `CString` | `m_strNode1` | "node1" |
| +0x60 | `CString` | `m_strNode2` | "node2" |
| +0x68 | `float` | `m_fLength` | "length" = 0.1 (seconds of trail) |
| +0x6c | `int` | `m_nQuality` | "quality" = 4, at most 4 (curve<br>samples per control segment) |
| +0x70 | `int` | `m_nAlphaMode` | "alphaMode": SWOOSH 0, STANDARD 1, ADD<br>2 |
| +0x74 | `int` | `m_nSampling` | "sampling" = 15, at most 60 (control<br>points per second) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x14181d010` | `virtual void vfunc_1(`<br>`Unk_140165cf0* pNode)` |
| 3 | own | `vfunc_3` | `0x14181d1e0` | `virtual bool vfunc_3()` |
| 4 | own | `vfunc_4` | `0x14181d290` | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | `0x14181d330` | `virtual bool vfunc_5(int n)` |
| 6 | own | `vfunc_6` | `0x14181d3f0` | `virtual CEffectPtr vfunc_6()` |

### Vftable `0x142f809b0` · subobject +0x0 · 8 slots

COL `0x1432b9a28` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141820dc0` | `CSwooshEffectParam::~CSwooshEffectParam` | - |
| 1 | `0x14181d010` | `CSwooshEffectParam::vfunc_1` | yes |
| 2 | `0x1411a03d0` | `CEffectParam::vfunc_2` | yes |
| 3 | `0x14181d1e0` | `CSwooshEffectParam::vfunc_3` | yes |
| 4 | `0x14181d290` | `CSwooshEffectParam::vfunc_4` | yes |
| 5 | `0x14181d330` | `CSwooshEffectParam::vfunc_5` | yes |
| 6 | `0x14181d3f0` | `CSwooshEffectParam::vfunc_6` | yes |
| 7 | `0x14119e940` | `CEffectParam::vfunc_7` | yes |

Vftable symbol(s): `??_7CSwooshEffectParam@@6B@`

## CTailEffectObject

**class** · size 0x50 (pin) · bases `CPtred` (source) · vftable `0x142dd42d0` · source `src/ms2/client/ms2/taileffectobject.h:17` · status partial

RTTI `CTailEffectObject` · TD `0x143a6c370` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

> // One spawned effect (0x28 bytes, vftable: deleting dtor only; RTTI CTailEffectObject::TailEffectInfo).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `GameObject*` | `m_pOwner` |  |
| +0x20 | `std::list<MS2Ptr<`<br>`TailEffectInfo> >` | `m_listInfo` |  |
| +0x30 | `MS2SvrPtr<TailEffectData>` | `m_spData` |  |
| +0x40 | `float` | `m_fAlpha` |  |
| +0x44 | `bool` | `m_bVisible` |  |
| +0x45 | `bool` | `m_bDestroyed` |  |
| +0x48 | `int` | `m_nCount` | wanted number of effects |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CTailEffectObject` | `0x140acee20` | `virtual`<br>`~CTailEffectObject()` |
| 1 | own | `vfunc_1` | `0x140ad0250` | `virtual bool vfunc_1()` |

### Vftable `0x142dd42d0` · subobject +0x0 · 2 slots

COL `0x14325ceb8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ad0cb0` | `CTailEffectObject::~CTailEffectObject` | yes |
| 1 | `0x140ad0250` | `CTailEffectObject::vfunc_1` | yes |

Vftable symbol(s): `??_7CTailEffectObject@@6B@`

*Nested types:* `TailEffectInfo`

## CTailEffectObjectFromAdditional

**class** · size 0x58 (pin) · bases `CTailEffectObject` (source) · vftable `0x142dd4b00` · source `src/ms2/client/ms2/taileffectobjectfromadditional.h:8` · status partial

RTTI `name` · TD `0x143a6c578` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

> // CTailEffectObjectFromAdditional (RTTI name): a CTailEffectObject spawned by an additional effect (buff); it remembers

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CTailEffectObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x50 | `int` | `m_nAdditionalId` | the additional effect that spawned the tail |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CTailEffectObjectFromAdditional` | `0x140ad5e80` | `virtual`<br>`~CTailEffectObjectFromAdditional(`<br>`)` |

### Vftable `0x142dd4b00` · subobject +0x0 · 2 slots

COL `0x14325d490` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ad5ec0` | `CTailEffectObjectFromAdditional::`<br>`~CTailEffectObjectFromAdditional` | yes |
| 1 | `0x140ad5eb0` | `CTailEffectObjectFromAdditional::vfunc_1` | - |

Vftable symbol(s): `??_7CTailEffectObjectFromAdditional@@6B@`

---
[Class Atlas](Class-Atlas) · [Class Atlas - client-ms2](Class-Atlas---client-ms2)

