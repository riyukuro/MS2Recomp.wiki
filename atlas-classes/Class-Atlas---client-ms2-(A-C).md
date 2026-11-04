# Client gameplay (src/ms2/client/ms2) (A - C)

[Class Atlas](Class-Atlas) · [Class Atlas - client-ms2](Class-Atlas---client-ms2) · 123 classes.

The vftable tables are the exe RTTI slot tables, one per subobject offset. `In source` is yes when the target VA is an explicit source slot address or the symbol names a virtual declared by the source class. Source virtual declarations are kept on their own table; inherited slots are not repeated.

## AcClearOrder

**struct** · size 0x1 (comment) · vftable unknown · source `src/ms2/client/ms2/uiachievedialog.cpp:152` · status full

flags: unit-local-view

## AccountBlockInfo

**class** · size 0x48 (pin) · bases `CPtred` (source) · vftable `0x142d15a58` · source `src/ms2/client/ms2/blockmanager.h:16` · status full

RTTI `AccountBlockInfo` · TD `0x143a55478` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // RTTI AccountBlockInfo as the exe has it: a CPtred with its own fields (unit_140268010 defines the class this way so

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_n18` |  |
| +0x20 | `__int64` | `m_nId` |  |
| +0x28 | `int` | `m_nKind` |  |
| - | `int` | `m_pad_2c` |  |
| +0x30 | `CStringW` | `m_strReason` |  |
| +0x38 | `__int64` | `m_nStart` |  |
| +0x40 | `__int64` | `m_nExpiry` |  |

### Vftable `0x142d15a58` · subobject +0x0 · 1 slots

COL `0x1432291c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14027f9b0` | `Unk_ScalarDeletingDtor` | - |

Vftable symbol(s): `??_7AccountBlockInfo@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/blockmanager.h:31`

## ActionCameraInfo

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/client/ms2/actioncameradata.h:12` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CString` | `m_strPath` | "path" |
| +0x08 | `float` | `m_fInterpolationTime` | "interpolationTime" (-1 =<br>unset) |
| +0x0c | `unsigned int` | `m_bStayLocked` | "stayLocked" == "true" |

## ActionKeyObject

**class** · size 0x18 (pin) · bases `CPtred` (source) · vftable `0x142db0250` · source `src/ms2/client/ms2/actionkeyobject.h:43` · status full

RTTI `ActionKeyObject` · TD `0x143a680a0` · 1 RTTI vftables, 13 slots · 13 recovered slots · flags: no-fields, rtti-vftables

> // actionkeyobject.h - ActionKeyObject (RTTI .?AVActionKeyObject@@, vftable 0x142db0250, 13 slots) and its 26 subclasses:

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ActionKeyObject` | - | `virtual ~ActionKeyObject()` |
| 1 | own | `vfunc_1` | - | `virtual int vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual int vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual int vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual CStringW vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual CStringW vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual CStringW vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual int vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual bool vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual Unk_AkoTarget vfunc_12(`<br>`)` |

### Vftable `0x142db0250` · subobject +0x0 · 13 slots

COL `0x143252f18` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140965f00` | `ActionKeyObject::~ActionKeyObject` | yes |
| 1 | `0x140954fd0` | `ActionKeyObject::vfunc_1` | yes |
| 2 | `0x140954fe0` | `ActionKeyObject::vfunc_2` | yes |
| 3 | `0x140954ff0` | `ActionKeyObject::vfunc_3` | yes |
| 4 | `0x140955000` | `ActionKeyObject::vfunc_4` | yes |
| 5 | `0x140955020` | `ActionKeyObject::vfunc_5` | yes |
| 6 | `0x140955040` | `ActionKeyObject::vfunc_6` | yes |
| 7 | `0x140955090` | `ActionKeyObject::vfunc_7` | yes |
| 8 | `0x1409550e0` | `ActionKeyObject::vfunc_8` | yes |
| 9 | `0x140955130` | `ActionKeyObject::vfunc_9` | yes |
| 10 | `0x140955140` | `ActionKeyObject::vfunc_10` | yes |
| 11 | `0x140954140` | `ActionKeyObject::vfunc_11` | yes |
| 12 | `0x140955150` | `ActionKeyObject::vfunc_12` | yes |

Vftable symbol(s): `??_7ActionKeyObject@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/mouseinteract.cpp:35`

## AddAffectedObjectFunctor

**class** · size 0x18 (scan) · bases `ecr::SceneGraphService::EntitySceneGraphFunctor`, `ecr::SceneGraphService::HandleSceneGraphFunctor` (source) · vftable `0x142f215d0` (base subobject) · source `src/ms2/client/ms2/ms2lightservice.cpp:96` · status partial

RTTI `AddAffectedObjectFunctor` · TD `0x143a8c6e8` · 2 RTTI vftables, 4 slots · flags: unit-local-view, vtable-base-only, offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ecr::`<br>`SceneGraphService::`<br>`EntitySceneGraphFunctor` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `ecr::`<br>`SceneGraphService::`<br>`HandleSceneGraphFunctor` | 8 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `NiLightPtr` | `m_spLight` |  |

### Vftable `0x142f215d0` · subobject +0x0 · 2 slots

COL `0x14329e760` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414c8d70` | `RAddAffectedObjectFunctor` | - |
| 1 | `0x1414c8fa0` | `AddAffectedObjectFunctor::`<br>`~AddAffectedObjectFunctor` | - |

### Vftable `0x142f215e8` · subobject +0x8 · 2 slots

COL `0x14329e7e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414c8cf0` | `RAddAffectedObjectFunctor` | - |
| 1 | `0x1414c8dec` | `AddAffectedObjectFunctor::`<br>`~AddAffectedObjectFunctor` | - |

Vftable symbol(s): `??_7AddAffectedObjectFunctor@@6BEntitySceneGraphFunctor@SceneGraphService@ecr@@@`, `??_7AddAffectedObjectFunctor@@6BHandleSceneGraphFunctor@SceneGraphService@ecr@@@`

## AdditionalCli

**class** · size 0x78 (pin) · bases `CPtred` (source) · vftable `0x142db12c8` · source `src/ms2/client/ms2/additionalcli.h:20` · status partial

RTTI `AdditionalCli` · TD `0x143a687d8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // additionalcli.h - AdditionalCli (RTTI .?AVAdditionalCli@@, 0x78 bytes, vftable 0x142db12c8): the client record of one

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nCasterId` | caster object id |
| +0x1c | `unsigned` | `m_nStartTick` |  |
| +0x20 | `unsigned` | `m_nEndTick` | (0: unlimited) |
| +0x24 | `unsigned` | `m_nOverlapCount` | (1) |
| +0x28 | `int` | `m_bEnabled` | (1) |
| +0x2c | `int` | `m_bSuspended` |  |
| +0x30 | `__int64` | `m_nShieldValue` |  |
| +0x38 | `__int64` | `m_nShieldMax` | (not set by the ctor) |
| +0x40 | `int` | `m_b40` | from the field enter<br>list |
| +0x44 | `int` | `m_b44` |  |
| +0x48 | `int` | `m_nKey` |  |
| +0x50 | `PCBase*` | `m_pOwner` |  |
| +0x58 | `unsigned` | `m_nId` |  |
| +0x5c | `unsigned short` | `m_nLevel` |  |
| +0x60 | `unsigned` | `m_nKeepEffect` | CEffectService id of the<br>keep effect |
| +0x68 | `MS2Ptr<`<br>`AdditionalLevelData>` | `m_spLevel` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~AdditionalCli` | `0x14096bbe0` | `virtual ~AdditionalCli()` |

### Vftable `0x142db12c8` · subobject +0x0 · 1 slots

COL `0x143253d90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14096e8e0` | `AdditionalCli::~AdditionalCli` | yes |

Vftable symbol(s): `??_7AdditionalCli@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/clonepc.cpp:70`, `src/ms2/client/ms2/notifychangebuff.h:19`, `src/ms2/client/ms2/smartpush.cpp:150`

## AdditionalCliList

**class** · size 0x1a0 (pin) · vftable unknown · source `src/ms2/client/ms2/additionalclilist.h:34` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `Map` | `m_map` | key -> record (block<br>size 10) |
| +0x30 | `PCBase*` | `m_pOwner` |  |
| +0x38 | `float` | `m_fAlpha` | (1.0) |
| +0x40 | `AdditionalLevelData:`<br>`:StatusProperty` | `m_status` |  |
| +0xa0 | `AdditionalLevelData:`<br>`:MotionProperty` | `m_motion` |  |
| +0x168 | `AdditionalLevelData:`<br>`:ConsumeProperty` | `m_consume` |  |
| +0x174 | `int` | `m_nInvincible` |  |
| +0x178 | `bool` | `m_bPvpOnOff` |  |
| +0x179 | `bool` | `m_bDisableRevivalHere` |  |
| +0x17c | `unsigned` | `m_nItemSlotDisable` |  |
| +0x180 | `int` | `m_nForceApplyTarget` |  |
| +0x184 | `bool` | `m_bInfinitySP` |  |
| +0x188 | `unsigned` | `m_nSkillUseDisable` | the last notified mask |
| +0x18c | `int` | `m_bDirty` |  |
| +0x190 | `MS2Ptr<`<br>`AdditionalCli>` | `m_spShield` |  |

## AdditionalCustomCli

**class** · size 0x78 (pin) · bases `AdditionalCli` (source) · vftable `0x142db12d8` · source `src/ms2/client/ms2/additionalcli.h:91` · status full

RTTI `AdditionalCustomCli` · TD `0x143a68800` · 1 RTTI vftables, 1 slots · flags: no-fields, rtti-vftables

> // timing, shield value and the keep effect it plays - and AdditionalCustomCli (RTTI, 0x78, vftable 0x142db12d8), a

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `AdditionalCli` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142db12d8` · subobject +0x0 · 1 slots

COL `0x143253e10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14096e920` | `AdditionalCustomCli::~AdditionalCustomCli` | - |

Vftable symbol(s): `??_7AdditionalCustomCli@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/uimainplayerinfo.cpp:273`

## AfterImageItem

**class** · size 0x68 (pin) · bases `CPtred` (source) · vftable `0x142db27a0` · source `src/ms2/client/ms2/afterimageitem.h:40` · status partial

RTTI `AfterImageItem` · TD `0x143a68b68` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `Unk_AfterImageRef` | `m_kParam` |  |
| +0x28 | `NiDynamicTexturePtr` | `m_spTexture` |  |
| +0x30 | `NiBillboardNodePtr` | `m_spNode` |  |
| +0x38 | `NiMeshScreenElementsPtr` | `m_spMesh` |  |
| +0x40 | `efd::Point3` | `m_kOffset` |  |
| +0x4c | `float` | `m_fSize` |  |
| +0x50 | `Unk_AfterImageColor` | `m_kColor` | the param's colour |
| +0x60 | `unsigned` | `m_nBirth` | tick count of the snapshot |
| +0x64 | `unsigned` | `m_nLife` | lifetime in ms |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~AfterImageItem` | `0x14097f600` | `virtual ~AfterImageItem(`<br>`) = default` |

### Vftable `0x142db27a0` · subobject +0x0 · 1 slots

COL `0x1432546d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14097fe80` | `AfterImageItem::~AfterImageItem` | yes |

Vftable symbol(s): `??_7AfterImageItem@@6B@`

## AiDebugDialog

**class** · size 0x398 (pin) · bases `CDialog`, `CPtred` (source) · vftable `0x142db3740` (base subobject) · source `src/ms2/client/ms2/aidebugdialog.h:16` · status partial

RTTI `AiDebugDialog` · TD `0x143a68d70` · 2 RTTI vftables, 102 slots · flags: vtable-base-only, rtti-vftables

> // aidebugdialog.h - AiDebugDialog (RTTI .?AVAiDebugDialog@@): the AI behaviour-tree debug tool dialog (resource 0xa5).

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
| +0x230 | `CListCtrl` | `m_listTrace` | DDX 0x4d3 |
| +0x318 | `CString` | `m_strFile` | file under<br>./Data/Xml/AI/ |
| +0x320 | `int` | `m_nId` |  |
| +0x328 | `std::vector<std::`<br>`pair<int, __int64> >` | `m_vecLines` | (line, time) queue |
| +0x340 | `int` | `m_nStartCount` |  |
| +0x348 | `CLockCriticalSection` | `m_lock` |  |
| +0x378 | `bool` | `m_bInit` |  |
| +0x37c | `int` | `m_nMarginLeft` | 20 |
| +0x380 | `int` | `m_nMarginRight` | 10 |
| +0x384 | `int` | `m_nMarginTop` | 50 |
| +0x388 | `int` | `m_nMarginBottom` | 10 |
| +0x38c | `int` | `m_nGap` | 10 |
| +0x390 | `UINT_PTR` | `m_nTimerId` | 0x65 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~AiDebugDialog` | `0x140987ca0` | `virtual ~AiDebugDialog(`<br>`)` |
| 66 | own | `DoDataExchange` | - | `virtual void`<br>`DoDataExchange(`<br>`CDataExchange* pDX)` |
| 69 | own | `PreTranslateMessage` | - | `virtual BOOL`<br>`PreTranslateMessage(`<br>`MSG* pMsg)` |
| 96 | own | `OnInitDialog` | - | `virtual BOOL`<br>`OnInitDialog()` |

### Vftable `0x142db3740` · subobject +0x0 · 101 slots

COL `0x143254cb0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140987b20` | `AiDebugDialog::GetRuntimeClass` | - |
| 1 | `0x14098a2c0` | `AiDebugDialog::~AiDebugDialog` | yes |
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
| 12 | `0x140988c10` | `AiDebugDialog::GetMessageMap` | - |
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
| 66 | `0x140988620` | `AiDebugDialog::DoDataExchange` | yes |
| 67 | `0x14098a3f0` | `CWnd::BeginModalState` | - |
| 68 | `0x14098a460` | `CWnd::EndModalState` | - |
| 69 | `0x140987e80` | `AiDebugDialog::PreTranslateMessage` | yes |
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
| 96 | `0x140987d60` | `AiDebugDialog::OnInitDialog` | yes |
| 97 | `0x142748b32` | `FUN_142748b32` | - |
| 98 | `0x142748b38` | `FUN_142748b38` | - |
| 99 | `0x142748b3e` | `FUN_142748b3e` | - |
| 100 | `0x142748b68` | `FUN_142748b68` | - |

### Vftable `0x142db3a70` · subobject +0x130 · 1 slots

COL `0x143254d78` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14098a2ac` | `AiDebugDialog::~AiDebugDialog` | yes |

Vftable symbol(s): `??_7AiDebugDialog@@6BCDialog@@@`, `??_7AiDebugDialog@@6BCPtred@@@`

## AlphaComponent

**class** · size 0x10 (pin) · bases `efd::MemObject` (source) · vftable `0x142db47b8` · source `src/ms2/client/ms2/alphacomponent.h:18` · status partial

RTTI `AlphaComponent` · TD `0x143a69020` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float` | `m_fAlpha` | +8 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0() = 0` |

### Vftable `0x142db47b8` · subobject +0x0 · 1 slots

COL `0x1432555a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

Vftable symbol(s): `??_7AlphaComponent@@6B@`

## AlphaObject

**class** · size 0x18 (pin) · bases `AlphaComponent` (source) · vftable `0x142db47c8` · source `src/ms2/client/ms2/alphacomponent.h:30` · status partial

RTTI `AlphaObject` · TD `0x143a69048` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `AlphaComponent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `NiAVObject*` | `m_pObject` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | `0x14098eb30` | `virtual void vfunc_0()` |

### Vftable `0x142db47c8` · subobject +0x0 · 1 slots

COL `0x143255628` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14098eb30` | `AlphaObject::vfunc_0` | yes |

Vftable symbol(s): `??_7AlphaObject@@6B@`

## AlphaShellComposite

**class** · size 0x40 (pin) · bases `AlphaComponent` (source) · vftable `0x142f22e08` · source `src/ms2/client/ms2/alphacomponent.h:43` · status partial

RTTI `AlphaShellComposite` · TD `0x143a8c9f0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `AlphaComponent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `efd::vector<NiRenderObject*>` | `m_aShells` |  |
| +0x28 | `efd::vector<AlphaObject>` | `m_aObjects` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | `0x14098ec00` | `virtual void vfunc_0()` |

### Vftable `0x142f22e08` · subobject +0x0 · 1 slots

COL `0x14329ef18` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14098ec00` | `AlphaShellComposite::vfunc_0` | yes |

Vftable symbol(s): `??_7AlphaShellComposite@@6B@`

## AlphaTourController

**class** · size 0x50 (pin) · bases `NiAlphaController` (source) · vftable `0x142db4108` · source `src/ms2/client/ms2/alphaanimation.h:126` · status partial

RTTI `AlphaTourController` · TD `0x143a68e98` · 1 RTTI vftables, 49 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiAlphaController` | 0 | -1 | 0 | 7 | 64 | yes |
| 2 | `NiFloatInterpController` | 0 | -1 | 0 | 6 | 64 | - |
| 3 | `NiSingleInterpController` | 0 | -1 | 0 | 5 | 64 | - |
| 4 | `NiInterpController` | 0 | -1 | 0 | 4 | 64 | - |
| 5 | `NiTimeController` | 0 | -1 | 0 | 3 | 64 | - |
| 6 | `NiObject` | 0 | -1 | 0 | 2 | 64 | - |
| 7 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 8 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~AlphaTourController` | - | `virtual`<br>`~AlphaTourController()`<br>`= default` |
| 20 | own | `Update` | - | `virtual void Update(`<br>`float fTime)` |
| 39 | own | `UpdateValue` | - | `virtual bool UpdateValue(`<br>`float fTime, float fFloat,`<br>`unsigned short usIndex =`<br>`0)` |
| 47 | own | `InterpTargetIsCorrectType` | - | `virtual bool`<br>`InterpTargetIsCorrectType(`<br>`NiObjectNET* pkTarget)`<br>`const` |
| 48 | own | `GetTargetFloatValue` | - | `virtual void`<br>`GetTargetFloatValue(`<br>`float& fValue)` |

### Vftable `0x142db4108` · subobject +0x0 · 49 slots

COL `0x1432550c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14098d300` | `AlphaTourController::~AlphaTourController` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x14098de60` | `NiAlphaController::GetRTTI` | - |
| 3 | `0x141c30130` | `NiAlphaController::CreateClone` | - |
| 4 | `0x141c30330` | `NiAlphaController::LoadBinary` | - |
| 5 | `0x141c30320` | `NiAlphaController::LinkObject` | - |
| 6 | `0x141c30340` | `NiAlphaController::RegisterStreamables` | - |
| 7 | `0x141c30350` | `NiAlphaController::SaveBinary` | - |
| 8 | `0x141c30310` | `NiAlphaController::IsEqual` | - |
| 9 | `0x141c30290` | `NiAlphaController::GetViewerStrings` | - |
| 10 | `0x1409801d0` | `NiObject::AddViewerStrings` | - |
| 11 | `0x141c2fbe0` | `NiSingleInterpController::ProcessClone` | - |
| 12 | `0x141d17240` | `NiObject::PostLinkObject` | - |
| 13 | `0x141d17340` | `NiObject::StreamCanSkip` | - |
| 14 | `0x141d17090` | `NiObject::GetStreamableRTTIName` | - |
| 15 | `0x141d17070` | `NiObject::GetBlockAllocationSize` | - |
| 16 | `0x141d17080` | `NiObject::GetGroup` | - |
| 17 | `0x141d17330` | `NiObject::SetGroup` | - |
| 18 | `0x141d24a30` | `NiTimeController::Start` | - |
| 19 | `0x141d24c50` | `NiTimeController::Stop` | - |
| 20 | `0x14098aa00` | `AlphaTourController::Update` | yes |
| 21 | `0x141d249b0` | `NiTimeController::SetTarget` | - |
| 22 | `0x14098e000` | `NiTimeController::IsTransformController` | - |
| 23 | `0x141d23d60` | `NiTimeController::ComputeScaledTime` | - |
| 24 | `0x141d247b0` | `NiTimeController::OnPreDisplay` | - |
| 25 | `0x14098dff0` | `NiTimeController::IsStreamable` | - |
| 26 | `0x141d24850` | `NiTimeController::ResetModifierData` | - |
| 27 | `0x141c2fd30` | `NiSingleInterpController::`<br>`TargetIsRequiredType` | - |
| 28 | `0x141c2fa50` | `NiSingleInterpController::`<br>`GetInterpolatorCount` | - |
| 29 | `0x141c2fa60` | `NiSingleInterpController::GetInterpolatorID` | - |
| 30 | `0x141c2fa70` | `NiSingleInterpController::`<br>`GetInterpolatorIndex` | - |
| 31 | `0x141c2fa40` | `NiSingleInterpController::GetInterpolator` | - |
| 32 | `0x141c2fce0` | `NiSingleInterpController::SetInterpolator` | - |
| 33 | `0x141c2fc70` | `NiSingleInterpController::ResetTimeExtrema` | - |
| 34 | `0x141c2f520` | `NiInterpController::GetCtlrID` | - |
| 35 | `0x141c2f8f0` | `NiInterpController::UpdateValue` | - |
| 36 | `0x141c2f8d0` | `NiInterpController::UpdateValue` | - |
| 37 | `0x141c2f8c0` | `NiInterpController::UpdateValue` | - |
| 38 | `0x141c2f8b0` | `NiInterpController::UpdateValue` | - |
| 39 | `0x14098a9c0` | `AlphaTourController::UpdateValue` | yes |
| 40 | `0x141c2f900` | `NiInterpController::UpdateValue` | - |
| 41 | `0x141c2fe80` | `NiFloatInterpController::`<br>`CreatePoseEvaluator` | - |
| 42 | `0x141c2fee0` | `NiFloatInterpController::`<br>`CreatePoseInterpolator` | - |
| 43 | `0x141c2fff0` | `NiFloatInterpController::`<br>`SynchronizePoseInterpolator` | - |
| 44 | `0x141c2fe00` | `NiFloatInterpController::`<br>`CreateBlendInterpolator` | - |
| 45 | `0x141c2faf0` | `NiSingleInterpController::`<br>`GuaranteeTimeRange` | - |
| 46 | `0x141c2ff90` | `NiFloatInterpController::`<br>`InterpolatorIsCorrectType` | - |
| 47 | `0x14098a990` | `AlphaTourController::`<br>`InterpTargetIsCorrectType` | yes |
| 48 | `0x14098ab10` | `AlphaTourController::GetTargetFloatValue` | yes |

Vftable symbol(s): `??_7AlphaTourController@@6B@`

## AniCallbackBridge

**class** · size 0x40 (pin) · bases `NiActorManager::CallbackObject` (source) · vftable `0x142db4f70` · source `src/ms2/client/ms2/animationcallbackmanager.h:102` · status full

RTTI `AniCallbackBridge` · TD `0x143a690d0` · 1 RTTI vftables, 6 slots · 6 recovered slots · flags: rtti-vftables

> // RTTI AniCallbackBridge, 0x40 bytes, NiActorManager::CallbackObject at +0 (vftable 0x142e..., 6 slots).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiActorManager::`<br>`CallbackObject` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `NiActorManager::CallbackObject*` | `m_pTarget` |  |
| +0x10 | `ATL::CAtlList<Unk_BridgeEvent>` | `m_queue` | (block size 10) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~AniCallbackBridge` | `0x14099b2f0` | `virtual`<br>`~AniCallbackBridge()` |
| 1 | own | `AnimActivated` | `0x14099b390` | `virtual void`<br>`AnimActivated(`<br>`NiActorManager*`<br>`pkManager,`<br>`NiActorManager::`<br>`SequenceID eSequenceID,`<br>`NiControllerSequence*`<br>`pkSeq, float fEventTime)` |
| 2 | own | `AnimDeactivated` | `0x14099b4d0` | `virtual void`<br>`AnimDeactivated(`<br>`NiActorManager*`<br>`pkManager,`<br>`NiActorManager::`<br>`SequenceID eSequenceID,`<br>`NiControllerSequence*`<br>`pkSeq, float fEventTime)` |
| 3 | own | `AnimCompleted` | `0x14099b620` | `virtual void`<br>`AnimCompleted(`<br>`NiActorManager*`<br>`pkManager,`<br>`NiActorManager::`<br>`SequenceID eSequenceID,`<br>`NiControllerSequence*`<br>`pkSeq, float fEventTime)` |
| 4 | own | `TextKeyEvent` | `0x14099b770` | `virtual void`<br>`TextKeyEvent(`<br>`NiActorManager*`<br>`pkManager,`<br>`NiActorManager::`<br>`SequenceID eSequenceID,`<br>`const NiFixedString&`<br>`kTextKey, const`<br>`NiTextKeyMatch*`<br>`pkMatchObject,`<br>`NiControllerSequenc` |
| 5 | own | `EndOfSequence` | `0x14099b8b0` | `virtual void`<br>`EndOfSequence(`<br>`NiActorManager*`<br>`pkManager,`<br>`NiActorManager::`<br>`SequenceID eSequenceID,`<br>`NiControllerSequence*`<br>`pkSeq, float fEventTime)` |

### Vftable `0x142db4f70` · subobject +0x0 · 6 slots

COL `0x143255828` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14099c620` | `AniCallbackBridge::~AniCallbackBridge` | yes |
| 1 | `0x14099b390` | `AniCallbackBridge::AnimActivated` | yes |
| 2 | `0x14099b4d0` | `AniCallbackBridge::AnimDeactivated` | yes |
| 3 | `0x14099b620` | `AniCallbackBridge::AnimCompleted` | yes |
| 4 | `0x14099b770` | `AniCallbackBridge::TextKeyEvent` | yes |
| 5 | `0x14099b8b0` | `AniCallbackBridge::EndOfSequence` | yes |

Vftable symbol(s): `??_7AniCallbackBridge@@6B@`

## AnimationCallbackManager

**class** · size 0x58 (pin) · bases `TSingleton<AnimationCallbackManager>` (source) · vftable `0x142db4fb8` · source `src/ms2/client/ms2/animationcallbackmanager.h:132` · status partial

RTTI `name` · TD `0x143a69148` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // animationcallbackmanager.h - AnimationCallbackManager (RTTI name), the bridge between Gamebryo's NiActorManager

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`AnimationCallbackManager>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `BridgeMap` | `m_bridges` |  |
| +0x50 | `int` | `m_nQueue` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~AnimationCallbackManager` | `0x14099ba80` | `virtual`<br>`~AnimationCallbackManager(`<br>`)` |

### Vftable `0x142db4fb8` · subobject +0x0 · 1 slots

COL `0x1432558a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14099c660` | `AnimationCallbackManager::`<br>`~AnimationCallbackManager` | yes |

Vftable symbol(s): `??_7AnimationCallbackManager@@6B@`

## AntiAliasRenderStep

**class** · size 0xa0 (pin) · bases `PostProcessEffect` (source) · vftable `0x142f4f5a8` · source `src/ms2/client/ms2/postprocessing/postprocessingservice.h:194` · status partial

RTTI `AntiAliasRenderStep` · TD `0x143a92f30` · 1 RTTI vftables, 23 slots · flags: offsets-incomplete, rtti-vftables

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

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~AntiAliasRenderStep` | `0x14169d9a0` | `virtual`<br>`~AntiAliasRenderStep(`<br>`)` |
| 1 | own | `GetRTTI` | `0x14169de50` | `virtual const NiRTTI*`<br>`GetRTTI() const` |
| 13 | own | `vfunc_13` | `0x14169de80` | `virtual bool vfunc_13(`<br>`)` |
| 14 | own | `vfunc_14` | `0x14169de70` | `virtual bool vfunc_14(`<br>`)` |
| 15 | own | `vfunc_15` | `0x14169d9d0` | `virtual bool vfunc_15(`<br>`unsigned int a, void*`<br>`b)` |

### Vftable `0x142f4f5a8` · subobject +0x0 · 23 slots

COL `0x1432af080` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14169dde0` | `AntiAliasRenderStep::~AntiAliasRenderStep` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x14169de50` | `AntiAliasRenderStep::GetRTTI` | yes |
| 3 | `0x141d44560` | `NiClickRenderStep::`<br>`SetOutputRenderTargetGroup` | - |
| 4 | `0x141d44380` | `NiClickRenderStep::`<br>`GetOutputRenderTargetGroup` | - |
| 5 | `0x141d44370` | `NiClickRenderStep::GetNumObjectsDrawn` | - |
| 6 | `0x141d44360` | `NiClickRenderStep::GetCullTime` | - |
| 7 | `0x141d443e0` | `NiClickRenderStep::GetRenderTime` | - |
| 8 | `0x141d44460` | `NiClickRenderStep::ReleaseCaches` | - |
| 9 | `0x141d443f0` | `NiClickRenderStep::PerformRendering` | - |
| 10 | `0x141d441d0` | `NiRenderStep::GetFrameID` | - |
| 11 | `0x141d2b3c0` | `NiDefaultClickRenderStep::GetRenderClicks` | - |
| 12 | `0x141d444a0` | `NiClickRenderStep::RenderClicks` | - |
| 13 | `0x14169de80` | `AntiAliasRenderStep::vfunc_13` | yes |
| 14 | `0x14169de70` | `AntiAliasRenderStep::vfunc_14` | yes |
| 15 | `0x14169d9d0` | `AntiAliasRenderStep::vfunc_15` | yes |
| 16 | `0x1416a2b50` | `PostProcessEffect::vfunc_16` | yes |
| 17 | `0x140c8f840` | `PostProcessEffect::vfunc_17` | yes |
| 18 | `0x140c8f810` | `PostProcessEffect::vfunc_18` | yes |
| 19 | `0x140c8f920` | `PostProcessEffect::vfunc_19` | yes |
| 20 | `0x140c8f930` | `PostProcessEffect::vfunc_20` | yes |
| 21 | `0x140c8f910` | `PostProcessEffect::vfunc_21` | yes |
| 22 | `0x140c8f940` | `PostProcessEffect::vfunc_22` | yes |

Vftable symbol(s): `??_7AntiAliasRenderStep@@6B@`

## ASAdditionalEffectSlot

**class** · size 0x90 (pin) · bases `ASUIComponent` (source) · vftable `0x142db7f10` · source `src/ms2/client/ms2/asitemslot.cpp:321` · status partial

RTTI `ASAdditionalEffectSlot` · TD `0x143a69a50` · 1 RTTI vftables, 26 slots · flags: unit-local-view, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASUIComponent` | 0 | -1 | 0 | 8 | 64 | yes |
| 2 | `ASMovieClip` | 0 | -1 | 0 | 7 | 64 | - |
| 3 | `ASSprite` | 0 | -1 | 0 | 6 | 64 | - |
| 4 | `ASDisplayObjectContainer` | 0 | -1 | 0 | 5 | 64 | - |
| 5 | `ASInteractiveObject` | 0 | -1 | 0 | 4 | 64 | - |
| 6 | `ASDisplayObject` | 0 | -1 | 0 | 3 | 64 | - |
| 7 | `ASEventDispatcher` | 0 | -1 | 0 | 2 | 64 | - |
| 8 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 9 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x88 | `int` | `m_nId` |  |
| +0x8c | `unsigned short` | `m_nLevel` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASAdditionalEffectSlot` | - | `virtual`<br>`~ASAdditionalEffectSlot(`<br>`)` |
| 25 | own | `vfunc_25` | - | `virtual void vfunc_25(`<br>`Scaleform::GFx::`<br>`Value** ppOut)` |

### Vftable `0x142db7f10` · subobject +0x0 · 26 slots

COL `0x143256c70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409bb8e0` | `ASAdditionalEffectSlot::`<br>`~ASAdditionalEffectSlot` | yes |
| 1 | `0x1422bf8c0` | `ASDisplayObject::vfunc_1` | yes |
| 2 | `0x1422bf840` | `ASDisplayObject::vfunc_2` | yes |
| 3 | `0x1422c7260` | `ASDragSlot::vfunc_3` | yes |
| 4 | `0x1422c7230` | `ASItemSlot::vfunc_4` | yes |
| 5 | `0x1422c1560` | `ASDisplayObject::vfunc_5` | yes |
| 6 | `0x1422c20a0` | `ASMovieClip::vfunc_6` | yes |
| 7 | `0x1422c20e0` | `ASMovieClip::vfunc_7` | yes |
| 8 | `0x1422c2120` | `ASMovieClip::vfunc_8` | yes |
| 9 | `0x1422c2160` | `ASMovieClip::vfunc_9` | yes |
| 10 | `0x1422c21a0` | `ASMovieClip::vfunc_10` | yes |
| 11 | `0x1422c21e0` | `ASMovieClip::vfunc_11` | yes |
| 12 | `0x1422c2260` | `ASMovieClip::vfunc_12` | yes |
| 13 | `0x1422c2220` | `ASMovieClip::vfunc_13` | yes |
| 14 | `0x1422c22d0` | `ASMovieClip::vfunc_14` | yes |
| 15 | `0x1422c2290` | `ASMovieClip::vfunc_15` | yes |
| 16 | `0x1422c7ec0` | `ASDragSlot::vfunc_16` | yes |
| 17 | `0x1422c7f00` | `ASDragSlot::vfunc_17` | yes |
| 18 | `0x1422c7f40` | `ASDragSlot::vfunc_18` | yes |
| 19 | `0x1422c7f80` | `ASDragSlot::vfunc_19` | yes |
| 20 | `0x1422c7fc0` | `ASDragSlot::vfunc_20` | yes |
| 21 | `0x1422c8000` | `ASDragSlot::vfunc_21` | yes |
| 22 | `0x1422c8040` | `ASDragSlot::vfunc_22` | yes |
| 23 | `0x1422c8080` | `ASDragSlot::vfunc_23` | yes |
| 24 | `0x1422c80c0` | `ASDragSlot::vfunc_24` | yes |
| 25 | `0x1409baf60` | `ASAdditionalEffectSlot::vfunc_25` | yes |

Vftable symbol(s): `??_7ASAdditionalEffectSlot@@6B@`

## ASCashShopBillData

**class** · size 0x58 (pin) · bases `ASBillData` (source) · vftable `0x142ea2380` · source `src/ms2/client/ms2/uicashshopdialog.h:49` · status partial

RTTI `ASCashShopBillData` · TD `0x143a815b8` · 1 RTTI vftables, 10 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASBillData` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x50 | `int` | `m_nProductId` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASCashShopBillData` | `0x14103bcd0` | `virtual`<br>`~ASCashShopBillData()` |

### Vftable `0x142ea2380` · subobject +0x0 · 10 slots

COL `0x143285ea0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14103c260` | `ASCashShopBillData::~ASCashShopBillData` | yes |
| 1 | `0x1409abd60` | `ASBillData::vfunc_1` | yes |
| 2 | `0x1409abd70` | `ASBillData::vfunc_2` | yes |
| 3 | `0x1409abe30` | `ASBillData::vfunc_3` | yes |
| 4 | `0x1409abef0` | `ASBillData::vfunc_4` | yes |
| 5 | `0x1409abf10` | `ASBillData::vfunc_5` | yes |
| 6 | `0x1409abf50` | `ASBillData::vfunc_6` | yes |
| 7 | `0x1409abf60` | `ASBillData::vfunc_7` | yes |
| 8 | `0x1409abf70` | `ASBillData::vfunc_8` | yes |
| 9 | `0x1409abf90` | `ASBillData::vfunc_9` | yes |

Vftable symbol(s): `??_7ASCashShopBillData@@6B@`

## ASCommonDepth

**class** · size 0x40 (scan) · bases `AScript` (source) · vftable `0x142db69d8` · source `src/ms2/client/ms2/ascommondepth.h:8` · status partial

RTTI `ASCommonDepth` · TD `0x143a69538` · 1 RTTI vftables, 1 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `AScript` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142db69d8` · subobject +0x0 · 1 slots

COL `0x1432562a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409b1ff0` | `ASCommonDepth::~ASCommonDepth` | - |

Vftable symbol(s): `??_7ASCommonDepth@@6B@`

## ASCountDownTimer

**class** · size 0x90 (pin) · bases `ASMovieClip` (source) · vftable `0x142db6a88` · source `src/ms2/client/ms2/ascountdowntimer.cpp:17` · status partial

RTTI `ASCountDownTimer` · TD `0x143a69560` · 1 RTTI vftables, 16 slots · flags: unit-local-view, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASMovieClip` | 0 | -1 | 0 | 7 | 64 | yes |
| 2 | `ASSprite` | 0 | -1 | 0 | 6 | 64 | - |
| 3 | `ASDisplayObjectContainer` | 0 | -1 | 0 | 5 | 64 | - |
| 4 | `ASInteractiveObject` | 0 | -1 | 0 | 4 | 64 | - |
| 5 | `ASDisplayObject` | 0 | -1 | 0 | 3 | 64 | - |
| 6 | `ASEventDispatcher` | 0 | -1 | 0 | 2 | 64 | - |
| 7 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 8 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x80 | `unsigned` | `m_nCount` | (at most 9; the number the clip counts down<br>from) |
| +0x84 | `unsigned` | `m_nRemain` | (the number currently shown; 0 = already<br>finished) |
| +0x88 | `int` | `m_nType` | (1 or 2: which tick sounds PlaySound plays) |
| +0x8c | `unsigned` | `m_nDeadline` | (clock value, ms, at which m_nRemain<br>reaches 0) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASCountDownTimer` | - | `virtual ~ASCountDownTimer()` |

### Vftable `0x142db6a88` · subobject +0x0 · 16 slots

COL `0x143256330` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409b2d30` | `ASCountDownTimer::~ASCountDownTimer` | yes |
| 1 | `0x1422bf8c0` | `ASDisplayObject::vfunc_1` | yes |
| 2 | `0x1422bf840` | `ASDisplayObject::vfunc_2` | yes |
| 3 | `0x1422bfc60` | `ASDisplayObject::vfunc_3` | yes |
| 4 | `0x1422bfbd0` | `ASDisplayObject::vfunc_4` | yes |
| 5 | `0x1422c1560` | `ASDisplayObject::vfunc_5` | yes |
| 6 | `0x1422c20a0` | `ASMovieClip::vfunc_6` | yes |
| 7 | `0x1422c20e0` | `ASMovieClip::vfunc_7` | yes |
| 8 | `0x1422c2120` | `ASMovieClip::vfunc_8` | yes |
| 9 | `0x1422c2160` | `ASMovieClip::vfunc_9` | yes |
| 10 | `0x1422c21a0` | `ASMovieClip::vfunc_10` | yes |
| 11 | `0x1422c21e0` | `ASMovieClip::vfunc_11` | yes |
| 12 | `0x1422c2260` | `ASMovieClip::vfunc_12` | yes |
| 13 | `0x1422c2220` | `ASMovieClip::vfunc_13` | yes |
| 14 | `0x1422c22d0` | `ASMovieClip::vfunc_14` | yes |
| 15 | `0x1422c2290` | `ASMovieClip::vfunc_15` | yes |

Vftable symbol(s): `??_7ASCountDownTimer@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/uiquizdialog.h:15`

## ASEffect

**class** · size 0xf0 (pin) · bases `ASMovieClip` (source) · vftable `0x142db6f30` · source `src/ms2/client/ms2/aseffect.h:49` · status partial

RTTI `base` · TD `0x143a697a8` · 1 RTTI vftables, 16 slots · flags: rtti-vftables

> // The buff record (AdditionalCli, RTTI base CPtred). Only the members ASEffect reads.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASMovieClip` | 0 | -1 | 0 | 7 | 64 | yes |
| 2 | `ASSprite` | 0 | -1 | 0 | 6 | 64 | - |
| 3 | `ASDisplayObjectContainer` | 0 | -1 | 0 | 5 | 64 | - |
| 4 | `ASInteractiveObject` | 0 | -1 | 0 | 4 | 64 | - |
| 5 | `ASDisplayObject` | 0 | -1 | 0 | 3 | 64 | - |
| 6 | `ASEventDispatcher` | 0 | -1 | 0 | 2 | 64 | - |
| 7 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 8 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x80 | `MS2Ptr<Unk_AsBuff>` | `m_buff` |  |
| +0x90 | `int` | `m_90` | start time (ms clock) |
| +0x94 | `Unk_AsTimer` | `m_94` | text refresh timer |
| +0xa0 | `MS2Ptr<ASMovieClip>` | `m_a0` | m_cooldown |
| +0xb0 | `MS2Ptr<ASMovieClip>` | `m_b0` | m_buffBorder |
| +0xc0 | `MS2Ptr<ASTextField>` | `m_c0` | m_textField (remaining time) |
| +0xd0 | `MS2Ptr<ASTextField>` | `m_d0` | m_textCountField (stacks) |
| +0xe0 | `int` | `m_e0` | owner level for the tooltip |
| +0xe4 | `int` | `m_e4` | list sort key |
| +0xe8 | `bool` | `m_e8` | timed (sweep running) |
| +0xe9 | `bool` | `m_e9` | icon needs refresh |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASEffect` | `0x1409b2ec0` | `virtual ~ASEffect()` |

### Vftable `0x142db6f30` · subobject +0x0 · 16 slots

COL `0x143256720` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409b4cc0` | `ASEffect::~ASEffect` | yes |
| 1 | `0x1422bf8c0` | `ASDisplayObject::vfunc_1` | yes |
| 2 | `0x1422bf840` | `ASDisplayObject::vfunc_2` | yes |
| 3 | `0x1422bfc60` | `ASDisplayObject::vfunc_3` | yes |
| 4 | `0x1422bfbd0` | `ASDisplayObject::vfunc_4` | yes |
| 5 | `0x1422c1560` | `ASDisplayObject::vfunc_5` | yes |
| 6 | `0x1422c20a0` | `ASMovieClip::vfunc_6` | yes |
| 7 | `0x1422c20e0` | `ASMovieClip::vfunc_7` | yes |
| 8 | `0x1422c2120` | `ASMovieClip::vfunc_8` | yes |
| 9 | `0x1422c2160` | `ASMovieClip::vfunc_9` | yes |
| 10 | `0x1422c21a0` | `ASMovieClip::vfunc_10` | yes |
| 11 | `0x1422c21e0` | `ASMovieClip::vfunc_11` | yes |
| 12 | `0x1422c2260` | `ASMovieClip::vfunc_12` | yes |
| 13 | `0x1422c2220` | `ASMovieClip::vfunc_13` | yes |
| 14 | `0x1422c22d0` | `ASMovieClip::vfunc_14` | yes |
| 15 | `0x1422c2290` | `ASMovieClip::vfunc_15` | yes |

Vftable symbol(s): `??_7ASEffect@@6B@`

## ASEffectManager

**class** · size 0x120 (pin) · bases `ASMovieClip` (source) · vftable `0x142db7470` · source `src/ms2/client/ms2/aseffect.h:92` · status partial

RTTI `ASEffectManager` · TD `0x143a697c8` · 1 RTTI vftables, 16 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASMovieClip` | 0 | -1 | 0 | 7 | 64 | yes |
| 2 | `ASSprite` | 0 | -1 | 0 | 6 | 64 | - |
| 3 | `ASDisplayObjectContainer` | 0 | -1 | 0 | 5 | 64 | - |
| 4 | `ASInteractiveObject` | 0 | -1 | 0 | 4 | 64 | - |
| 5 | `ASDisplayObject` | 0 | -1 | 0 | 3 | 64 | - |
| 6 | `ASEventDispatcher` | 0 | -1 | 0 | 2 | 64 | - |
| 7 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 8 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x80 | `MS2Ptr<ASMovieClip>` | `m_80` | container of the own buffs |
| +0x90 | `MS2Ptr<ASMovieClip>` | `m_90` | container of the debuffs |
| +0xa0 | `int` | `m_a0` |  |
| +0xa4 | `int` | `m_a4` | most icons per row set |
| +0xa8 | `bool` | `m_a8` | layout dirty |
| +0xac | `int` | `m_ac` | icons per row |
| +0xb0 | `bool` | `m_b0` | rows grow upwards |
| +0xb1 | `bool` | `m_b1` | filter by owner |
| +0xb8 | `ATL::CAtlMap<int, MS2Ptr<`<br>`ASEffect> >` | `m_b8` | buff id -> effect |
| +0x100 | `std::list<MS2Ptr<ASEffect> >` | `m_100` |  |
| +0x110 | `std::list<MS2Ptr<ASEffect> >` | `m_110` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASEffectManager` | `0x1409b5580` | `virtual ~ASEffectManager(`<br>`)` |

### Vftable `0x142db7470` · subobject +0x0 · 16 slots

COL `0x143256858` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409b72d0` | `ASEffectManager::~ASEffectManager` | yes |
| 1 | `0x1422bf8c0` | `ASDisplayObject::vfunc_1` | yes |
| 2 | `0x1422bf840` | `ASDisplayObject::vfunc_2` | yes |
| 3 | `0x1422bfc60` | `ASDisplayObject::vfunc_3` | yes |
| 4 | `0x1422bfbd0` | `ASDisplayObject::vfunc_4` | yes |
| 5 | `0x1422c1560` | `ASDisplayObject::vfunc_5` | yes |
| 6 | `0x1422c20a0` | `ASMovieClip::vfunc_6` | yes |
| 7 | `0x1422c20e0` | `ASMovieClip::vfunc_7` | yes |
| 8 | `0x1422c2120` | `ASMovieClip::vfunc_8` | yes |
| 9 | `0x1422c2160` | `ASMovieClip::vfunc_9` | yes |
| 10 | `0x1422c21a0` | `ASMovieClip::vfunc_10` | yes |
| 11 | `0x1422c21e0` | `ASMovieClip::vfunc_11` | yes |
| 12 | `0x1422c2260` | `ASMovieClip::vfunc_12` | yes |
| 13 | `0x1422c2220` | `ASMovieClip::vfunc_13` | yes |
| 14 | `0x1422c22d0` | `ASMovieClip::vfunc_14` | yes |
| 15 | `0x1422c2290` | `ASMovieClip::vfunc_15` | yes |

Vftable symbol(s): `??_7ASEffectManager@@6B@`

## ASEquipIcon

**class** · size 0x80 (pin) · bases `AScript` (source) · vftable `0x142db7898` · source `src/ms2/client/ms2/asequipicon.h:23` · status partial

RTTI `ASEquipIcon` · TD `0x143a697f0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // ASEquipIcon (RTTI .?AVASEquipIcon@@, 0x80 bytes, vftable 0x142db7898) is the C++ side of the equipment icon movie

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `AScript` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `MS2Ptr<CItem>` | `m_40` | the item shown |
| +0x50 | `MS2Ptr<ASUIComponent>` | `m_50` | the icon component |
| +0x60 | `MS2Ptr<ASMovieClip>` | `m_60` | its slot clip |
| +0x70 | `MS2Ptr<AScript>` | `m_70` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASEquipIcon` | `0x1409b9000` | `virtual ~ASEquipIcon()` |

### Vftable `0x142db7898` · subobject +0x0 · 1 slots

COL `0x143256918` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409b9c40` | `ASEquipIcon::~ASEquipIcon` | yes |

Vftable symbol(s): `??_7ASEquipIcon@@6B@`

## ASMailAdBillData

**class** · size 0x58 (pin) · bases `ASBillData` (source) · vftable `0x142fbef30` · source `src/ms2/client/ms2/uimaillistdialog.h:31` · status full

RTTI `ASMailAdBillData` · TD `0x143a9ac00` · 1 RTTI vftables, 10 slots · flags: rtti-vftables

> // One ad of an ad mail as a bill row (RTTI .?AVASMailAdBillData@@, 0x58 bytes; ctor 0x1419ea130, dtor 0x1419ea3c0).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASBillData` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x50 | `int` | `m_nSlot` |  |

### Vftable `0x142fbef30` · subobject +0x0 · 10 slots

COL `0x1432c3b50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1419ea650` | `ASMailAdBillData::~ASMailAdBillData` | - |
| 1 | `0x1409abd60` | `ASBillData::vfunc_1` | yes |
| 2 | `0x1409abd70` | `ASBillData::vfunc_2` | yes |
| 3 | `0x1409abe30` | `ASBillData::vfunc_3` | yes |
| 4 | `0x1409abef0` | `ASBillData::vfunc_4` | yes |
| 5 | `0x1419eaab0` | `ASMailAdBillData::vfunc_5` | - |
| 6 | `0x1409abf50` | `ASBillData::vfunc_6` | yes |
| 7 | `0x1409abf60` | `ASBillData::vfunc_7` | yes |
| 8 | `0x1409abf70` | `ASBillData::vfunc_8` | yes |
| 9 | `0x1409abf90` | `ASBillData::vfunc_9` | yes |

Vftable symbol(s): `??_7ASMailAdBillData@@6B@`

## ASMentoringMenteePage

**class** · size 0x40 (pin) · bases `CPtred` (source) · vftable `0x142e0e748` · source `src/ms2/client/ms2/uimentoringrewardpage.h:96` · status partial

RTTI `ASMentoringMenteePage` · TD `0x143a72c68` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `UIMentoringPage*` | `m_owner` |  |
| +0x20 | `MS2Ptr<AScript>` | `m_script` |  |
| +0x30 | `MS2Ptr<ASTextField>` | `m_coin` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASMentoringMenteePage` | - | `virtual`<br>`~ASMentoringMenteePage(`<br>`)` |

### Vftable `0x142e0e748` · subobject +0x0 · 1 slots

COL `0x1432698f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c701c0` | `ASMentoringMenteePage::`<br>`~ASMentoringMenteePage` | yes |

Vftable symbol(s): `??_7ASMentoringMenteePage@@6B@`

## ASMentoringMentorPage

**class** · size 0x40 (pin) · bases `CPtred` (source) · vftable `0x142e0ef48` · source `src/ms2/client/ms2/uimentoringrewardpage.h:108` · status partial

RTTI `ASMentoringMentorPage` · TD `0x143a72da8` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `UIMentoringPage*` | `m_owner` |  |
| +0x20 | `MS2Ptr<AScript>` | `m_script` |  |
| +0x30 | `MS2Ptr<ASTextField>` | `m_coin` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASMentoringMentorPage` | - | `virtual`<br>`~ASMentoringMentorPage(`<br>`)` |

### Vftable `0x142e0ef48` · subobject +0x0 · 1 slots

COL `0x143269b08` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c72710` | `ASMentoringMentorPage::`<br>`~ASMentoringMentorPage` | yes |

Vftable symbol(s): `??_7ASMentoringMentorPage@@6B@`

## ASMentoringRewardPage

**class** · size 0x90 (pin) · bases `CPtred` (source) · vftable `0x142e50350` · source `src/ms2/client/ms2/uimentoringrewardpage.h:90` · status partial

RTTI `ASMentoringRewardPage` · TD `0x143a7af88` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `UIMentoringPage*` | `m_owner` |  |
| +0x20 | `MS2Ptr<AScript>` | `m_script` |  |
| - | `MS2Ptr<ASButton>` | `m_button` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASMentoringRewardPage` | - | `virtual`<br>`~ASMentoringRewardPage(`<br>`)` |

### Vftable `0x142e50350` · subobject +0x0 · 1 slots

COL `0x1432790c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e63a90` | `ASMentoringRewardPage::`<br>`~ASMentoringRewardPage` | yes |

Vftable symbol(s): `??_7ASMentoringRewardPage@@6B@`

## ASMeratMarketEquipData

**class** · size 0x58 (pin) · bases `AScript` (source) · vftable `0x142db78a8` · source `src/ms2/client/ms2/asequipicon.h:55` · status partial

RTTI `ASMeratMarketEquipData` · TD `0x143a69818` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `AScript` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `MS2Ptr<Unk_MeratEquipEntry>` | `m_40` |  |
| +0x50 | `void*` | `m_50` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASMeratMarketEquipData` | `0x1409b9750` | `virtual`<br>`~ASMeratMarketEquipData(`<br>`)` |

### Vftable `0x142db78a8` · subobject +0x0 · 1 slots

COL `0x1432569a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409b9c80` | `ASMeratMarketEquipData::`<br>`~ASMeratMarketEquipData` | yes |

Vftable symbol(s): `??_7ASMeratMarketEquipData@@6B@`

## ASPartyVotePage

**class** · size 0x88 (pin) · bases `CPtred` (source) · vftable `0x142fd2450` · source `src/ms2/client/ms2/uipartydialog.h:23` · status partial

RTTI `ASPartyVotePage` · TD `0x143a9bbe0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `MS2Ptr<ASMovieClip>` | `m_page` |  |
| +0x28 | `MS2Ptr<ASTextField>` | `m_title` | "m_title" |
| +0x38 | `MS2Ptr<ASTextField>` | `m_yesCount` | "m_yesCount" |
| +0x48 | `MS2Ptr<ASTextField>` | `m_noCount` | "m_noCount" |
| +0x58 | `MS2Ptr<ASButton>` | `m_yesButton` | "m_yesButton" |
| +0x68 | `MS2Ptr<ASButton>` | `m_noButton` | "m_noButton" |
| +0x78 | `MS2Ptr<ASTextField>` | `m_votedText` | "m_votedText" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASPartyVotePage` | `0x141a739c0` | `virtual ~ASPartyVotePage(`<br>`)` |

### Vftable `0x142fd2450` · subobject +0x0 · 1 slots

COL `0x1432c5c08` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a7a9f0` | `ASPartyVotePage::~ASPartyVotePage` | yes |

Vftable symbol(s): `??_7ASPartyVotePage@@6B@`

## ASScoreBoardGauge

**class** · size 0x90 (pin) · bases `ASMovieClip` (source) · vftable `0x142e8a0a8` · source `src/ms2/client/ms2/uishadowexpeditionbossbar.h:21` · status full

RTTI `ASScoreBoardGauge` · TD `0x143a7fa10` · 1 RTTI vftables, 16 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASMovieClip` | 0 | -1 | 0 | 7 | 64 | yes |
| 2 | `ASSprite` | 0 | -1 | 0 | 6 | 64 | - |
| 3 | `ASDisplayObjectContainer` | 0 | -1 | 0 | 5 | 64 | - |
| 4 | `ASInteractiveObject` | 0 | -1 | 0 | 4 | 64 | - |
| 5 | `ASDisplayObject` | 0 | -1 | 0 | 3 | 64 | - |
| 6 | `ASEventDispatcher` | 0 | -1 | 0 | 2 | 64 | - |
| 7 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 8 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x80 | `MS2Ptr<ASMovieClip>` | `m_gauge` | "m_gauge" |

### Vftable `0x142e8a0a8` · subobject +0x0 · 16 slots

COL `0x143282588` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f9de20` | `ASScoreBoardGauge::~ASScoreBoardGauge` | - |
| 1 | `0x1422bf8c0` | `ASDisplayObject::vfunc_1` | yes |
| 2 | `0x1422bf840` | `ASDisplayObject::vfunc_2` | yes |
| 3 | `0x1422bfc60` | `ASDisplayObject::vfunc_3` | yes |
| 4 | `0x1422bfbd0` | `ASDisplayObject::vfunc_4` | yes |
| 5 | `0x1422c1560` | `ASDisplayObject::vfunc_5` | yes |
| 6 | `0x1422c20a0` | `ASMovieClip::vfunc_6` | yes |
| 7 | `0x1422c20e0` | `ASMovieClip::vfunc_7` | yes |
| 8 | `0x1422c2120` | `ASMovieClip::vfunc_8` | yes |
| 9 | `0x1422c2160` | `ASMovieClip::vfunc_9` | yes |
| 10 | `0x1422c21a0` | `ASMovieClip::vfunc_10` | yes |
| 11 | `0x1422c21e0` | `ASMovieClip::vfunc_11` | yes |
| 12 | `0x1422c2260` | `ASMovieClip::vfunc_12` | yes |
| 13 | `0x1422c2220` | `ASMovieClip::vfunc_13` | yes |
| 14 | `0x1422c22d0` | `ASMovieClip::vfunc_14` | yes |
| 15 | `0x1422c2290` | `ASMovieClip::vfunc_15` | yes |

Vftable symbol(s): `??_7ASScoreBoardGauge@@6B@`

## ASTooltip

**class** · size 0x60 (pin) · bases `AScript` (source) · vftable `0x142dbf440` · source `src/ms2/client/ms2/uibeautyshopdialog.cpp:178` · status partial

RTTI `ASTooltip` · TD `0x143a69c40` · 1 RTTI vftables, 1 slots · flags: unit-local-view, offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `AScript` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_40` |  |
| - | `void*` | `m_48` |  |
| - | `void*` | `m_50` |  |
| - | `void*` | `m_58` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASTooltip` | - | `virtual ~ASTooltip()` |

### Vftable `0x142dbf440` · subobject +0x0 · 1 slots

COL `0x1432571c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409ee9a0` | `ASTooltip::~ASTooltip` | yes |

Vftable symbol(s): `??_7ASTooltip@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/uibeautyshopstyledialog.cpp:138`, `src/ms2/client/ms2/uidteventdialog.cpp:65`, `src/ms2/client/ms2/uidungeonrewarddialog.cpp:80`, `src/ms2/client/ms2/uiitemdropinfodialog.cpp:84`, `src/ms2/placeholder/astooltip.h:19`

## ASUIComponentEx

**class** · size unknown · bases `ASUIComponent` (source) · vftable unknown · source `src/ms2/client/ms2/uidialog.cpp:107` · status partial

flags: unit-local-view, size-unknown, no-fields

## ASWeeklyRewardItemSlot

**class** · size 0xa8 (pin) · bases `ASItemSlot` (source) · vftable `0x142e43660` · source `src/ms2/client/ms2/uidungeonhelper.h:13` · status partial

RTTI `ASWeeklyRewardItemSlot` · TD `0x143a79458` · 1 RTTI vftables, 26 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASItemSlot` | 0 | -1 | 0 | 9 | 64 | yes |
| 2 | `ASUIComponent` | 0 | -1 | 0 | 8 | 64 | - |
| 3 | `ASMovieClip` | 0 | -1 | 0 | 7 | 64 | - |
| 4 | `ASSprite` | 0 | -1 | 0 | 6 | 64 | - |
| 5 | `ASDisplayObjectContainer` | 0 | -1 | 0 | 5 | 64 | - |
| 6 | `ASInteractiveObject` | 0 | -1 | 0 | 4 | 64 | - |
| 7 | `ASDisplayObject` | 0 | -1 | 0 | 3 | 64 | - |
| 8 | `ASEventDispatcher` | 0 | -1 | 0 | 2 | 64 | - |
| 9 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 10 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x98 | `__int64` | `m_nMeso` |  |
| - | `__int64` | `m_nExp` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 25 | own | `vfunc_25` | - | `virtual void vfunc_25(Scaleform::`<br>`GFx::Value** ppOut)` |

### Vftable `0x142e43660` · subobject +0x0 · 26 slots

COL `0x143276a00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e16b80` | `ASWeeklyRewardItemSlot::`<br>`~ASWeeklyRewardItemSlot` | - |
| 1 | `0x1422bf8c0` | `ASDisplayObject::vfunc_1` | yes |
| 2 | `0x1422bf840` | `ASDisplayObject::vfunc_2` | yes |
| 3 | `0x1422c7260` | `ASDragSlot::vfunc_3` | yes |
| 4 | `0x1422c7230` | `ASItemSlot::vfunc_4` | yes |
| 5 | `0x1422c1560` | `ASDisplayObject::vfunc_5` | yes |
| 6 | `0x1422c20a0` | `ASMovieClip::vfunc_6` | yes |
| 7 | `0x1422c20e0` | `ASMovieClip::vfunc_7` | yes |
| 8 | `0x1422c2120` | `ASMovieClip::vfunc_8` | yes |
| 9 | `0x1422c2160` | `ASMovieClip::vfunc_9` | yes |
| 10 | `0x1422c21a0` | `ASMovieClip::vfunc_10` | yes |
| 11 | `0x1422c21e0` | `ASMovieClip::vfunc_11` | yes |
| 12 | `0x1422c2260` | `ASMovieClip::vfunc_12` | yes |
| 13 | `0x1422c2220` | `ASMovieClip::vfunc_13` | yes |
| 14 | `0x1422c22d0` | `ASMovieClip::vfunc_14` | yes |
| 15 | `0x1422c2290` | `ASMovieClip::vfunc_15` | yes |
| 16 | `0x1422c7ec0` | `ASDragSlot::vfunc_16` | yes |
| 17 | `0x1422c7f00` | `ASDragSlot::vfunc_17` | yes |
| 18 | `0x1422c7f40` | `ASDragSlot::vfunc_18` | yes |
| 19 | `0x1422c7f80` | `ASDragSlot::vfunc_19` | yes |
| 20 | `0x1422c7fc0` | `ASDragSlot::vfunc_20` | yes |
| 21 | `0x1422c8000` | `ASDragSlot::vfunc_21` | yes |
| 22 | `0x1422c8040` | `ASDragSlot::vfunc_22` | yes |
| 23 | `0x1422c8080` | `ASDragSlot::vfunc_23` | yes |
| 24 | `0x1422c80c0` | `ASDragSlot::vfunc_24` | yes |
| 25 | `0x140e127d0` | `ASWeeklyRewardItemSlot::vfunc_25` | yes |

Vftable symbol(s): `??_7ASWeeklyRewardItemSlot@@6B@`

## ATiGPU

**class** · size 0x98 (pin) · bases `GPUBass` (source) · vftable `0x142dbf990` · source `src/ms2/client/ms2/gpumanager.h:38` · status partial

RTTI `name` · TD `0x143a69df8` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

> // Vendor helper interface (RTTI name GPUBass; base of NvidiaGPU / ATiGPU, ?\atigpu.cpp). The no-GPU default bodies return 0.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GPUBass` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `FARPROC` | `m_pfnMainControlCreate` | ADL_Main_Control_Create |
| +0x10 | `FARPROC` | `m_pfnMainControlDestroy` |  |
| +0x18 | `FARPROC` | `m_pfnNumberOfAdaptersGet` |  |
| +0x20 | `FARPROC` | `m_pfnDisplayInfoGet` |  |
| +0x28 | `FARPROC` | `m_pfnTemperatureGet` |  |
| +0x30 | `FARPROC` | `m_pfnFanSpeedInfoGet` |  |
| +0x38 | `FARPROC` | `m_pfnMemoryInfoGet` |  |
| +0x40 | `FARPROC` | `m_pfnSpeedGet` |  |
| +0x48 | `FARPROC` | `m_pfnFanSpeedGet` |  |
| +0x50 | `FARPROC` | `m_pfnCurrentActivityGet` |  |
| +0x58 | `FARPROC` | `m_pfnAdapterInfoGet` |  |
| +0x60 | `FARPROC` | `m_pfnAdapterActiveGet` |  |
| +0x68 | `FARPROC` | `m_pfnColorCapsGet` |  |
| +0x70 | `FARPROC` | `m_pfnColorGet` |  |
| +0x78 | `FARPROC` | `m_pfnColorSet` |  |
| +0x80 | `HMODULE` | `m_hModule` |  |
| +0x88 | `Unk_ADLPMActivity*` | `m_pActivity` |  |
| +0x90 | `Unk_ADLMemoryInfo*` | `m_pMemoryInfo` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ATiGPU` | `0x1409f0a40` | `virtual ~ATiGPU()` |
| 1 | own | `vfunc_1` | `0x1409f0a70` | `virtual int vfunc_1() override` |
| 2 | own | `vfunc_2` | `0x1409f0dd0` | `virtual void vfunc_2() override` |
| 3 | own | `vfunc_3` | `0x1409f1040` | `virtual int vfunc_3(int* a, int*`<br>`b) override` |
| 4 | own | `vfunc_4` | `0x1409f0e80` | `virtual unsigned __int64 vfunc_4(`<br>`) override` |
| 5 | own | `vfunc_5` | `0x1409f1000` | `virtual int vfunc_5(unsigned`<br>`__int64* a, unsigned __int64* b)`<br>`override` |

### Vftable `0x142dbf990` · subobject +0x0 · 6 slots

COL `0x143257510` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409f0f70` | `ATiGPU::~ATiGPU` | yes |
| 1 | `0x1409f0a70` | `ATiGPU::vfunc_1` | yes |
| 2 | `0x1409f0dd0` | `ATiGPU::vfunc_2` | yes |
| 3 | `0x1409f1040` | `ATiGPU::vfunc_3` | yes |
| 4 | `0x1409f0e80` | `ATiGPU::vfunc_4` | yes |
| 5 | `0x1409f1000` | `ATiGPU::vfunc_5` | yes |

Vftable symbol(s): `??_7ATiGPU@@6B@`

## ATL::CComPtrBase

**class** · size unknown · namespace `ATL` · vftable unknown · source `src/ms2/client/ms2/randomtargeteffect.cpp:76` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_RtePlayer*` | `p` |  |

## ATL::CElementTraits

**class** · size unknown · bases `CPrimitiveElementTraits<Unk_TrigHandle>` (source) · namespace `ATL` · vftable unknown · source `src/ms2/client/ms2/triggerservice.h:56` · status partial

flags: size-unknown, no-fields

## AutomaticCreateCubeInfo

**class** · size 0x50 (pin) · bases `CPtred` (source) · vftable `0x142eb3a18` · source `src/ms2/client/ms2/cubemapinformationservice_tail.h:47` · status partial

RTTI `AutomaticCreateCubeInfo` · TD `0x143a82a80` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nId` |  |
| +0x1c | `Unk_Int3` | `m_cell` |  |
| +0x28 | `float` | `m_fAngle` |  |
| +0x2c | `int` | `m_nFlag` |  |
| +0x30 | `Unk_GuildArray` | `m_arr` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~AutomaticCreateCubeInfo` | `0x141125e20` | `virtual`<br>`~AutomaticCreateCubeInfo(`<br>`) = default` |

### Vftable `0x142eb3a18` · subobject +0x0 · 1 slots

COL `0x143288a60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14112d560` | `FUN_14112d560` | - |

Vftable symbol(s): `??_7AutomaticCreateCubeInfo@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/cubemapinformationservice_3.cpp:75`

## AvatarCube

**class** · size 0x1a0 (pin) · bases `CloneCube` (source) · vftable `0x142dbfd68` (base subobject) · source `src/ms2/client/ms2/avatarcube.h:10` · status partial

RTTI `AvatarCube` · TD `0x143a69f80` · 2 RTTI vftables, 68 slots · flags: vtable-base-only, no-fields, rtti-vftables

> // avatarcube.h - AvatarCube (RTTI "AvatarCube", efd class id 0x06200047, size 0x1a0 = CloneCube): the cube/furnishing

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CloneCube` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `GameObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 5 | `NiActorManager::`<br>`CallbackObject` | 8 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~AvatarCube` | `0x1409f27e0` | `virtual ~AvatarCube()` |
| 12 | own | `vfunc_12` | `0x1409f2820` | `virtual void vfunc_12()` |
| 59 | own | `vfunc_59` | `0x1409f2a00` | `virtual void vfunc_59(MS2Ptr<`<br>`CItem> spItem)` |

### Vftable `0x142dbfd68` · subobject +0x0 · 62 slots

COL `0x143257860` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409f2f00` | `GameObject::DeleteThis` | - |
| 1 | `0x1409f2fe0` | `GameObject::IncRefCount` | yes |
| 2 | `0x1409f2ec0` | `GameObject::DecRefCount` | - |
| 3 | `0x1409f2fc0` | `GameObject::GetRefCount` | - |
| 4 | `0x1409f3180` | `AvatarCube::TypeCast` | - |
| 5 | `0x1409f3130` | `AvatarCube::TypeCast` | - |
| 6 | `0x1409f2f50` | `AvatarCube::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x1409f2db0` | `AvatarCube::~AvatarCube` | yes |
| 9 | `0x1410858d0` | `CloneCube::vfunc_9` | yes |
| 10 | `0x141085910` | `CloneCube::vfunc_10` | yes |
| 11 | `0x14123b9b0` | `GameObject::vfunc_11` | yes |
| 12 | `0x1409f2820` | `AvatarCube::vfunc_12` | yes |
| 13 | `0x1410859e0` | `CloneCube::vfunc_13` | yes |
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
| 49 | `0x141085c70` | `CloneCube::vfunc_49` | yes |
| 50 | `0x14123dd10` | `GameObject::vfunc_50` | yes |
| 51 | `0x14123de70` | `GameObject::vfunc_51` | yes |
| 52 | `0x14123dec0` | `GameObject::vfunc_52` | yes |
| 53 | `0x141085c80` | `CloneCube::vfunc_53` | yes |
| 54 | `0x14123e220` | `GameObject::vfunc_54` | yes |
| 55 | `0x141085d10` | `CloneCube::vfunc_55` | yes |
| 56 | `0x141085cd0` | `CloneCube::vfunc_56` | yes |
| 57 | `0x141084be0` | `CloneCube::vfunc_57` | yes |
| 58 | `0x141084d80` | `CloneCube::vfunc_58` | yes |
| 59 | `0x1409f2a00` | `AvatarCube::vfunc_59` | yes |
| 60 | `0x141085d90` | `CloneCube::vfunc_60` | yes |
| 61 | `0x141085e50` | `CloneCube::vfunc_61` | yes |

### Vftable `0x142dbff60` · subobject +0x8 · 6 slots

COL `0x143257a00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409f2d9c` | `AvatarCube::~AvatarCube` | yes |
| 1 | `0x14123d5a0` | `GameObject::AnimActivated` | yes |
| 2 | `0x14123d5c0` | `GameObject::AnimDeactivated` | yes |
| 3 | `0x14123d5e0` | `GameObject::AnimCompleted` | yes |
| 4 | `0x14123d600` | `GameObject::TextKeyEvent` | yes |
| 5 | `0x14123d620` | `GameObject::EndOfSequence` | yes |

Vftable symbol(s): `??_7AvatarCube@@6BIBase@efd@@@`, `??_7AvatarCube@@6BCallbackObject@NiActorManager@@@`

## AvatarPC

**class** · size 0x1398 (pin) · bases `ClonePC`, `IAvatarObjectEventListener` (source) · vftable `0x142dc0a18` · source `src/ms2/client/ms2/avatarpc.h:89` · status full

RTTI `AvatarPC` · TD `0x143a6a028` · 3 RTTI vftables, 164 slots · 5 recovered slots · flags: rtti-vftables

> // avatarpc.h - AvatarPC (efd RTTI "AvatarPC", class id 0x06200044, size 0x1398), AvatarPet (0x0620006c, 0x1a8) and

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ClonePC` | 0 | -1 | 0 | 6 | 64 | yes |
| 2 | `PC` | 0 | -1 | 0 | 5 | 64 | - |
| 3 | `PCBase` | 0 | -1 | 0 | 4 | 64 | - |
| 4 | `GameObject` | 0 | -1 | 0 | 3 | 64 | - |
| 5 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 6 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 7 | `NiActorManager::`<br>`CallbackObject` | 8 | -1 | 0 | 0 | 64 | - |
| 8 | `IAvatarObjectEventListener` | 4928 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x1348 | `IAvatarObjectEventListener*` | `m_pListener` | the UI owner |
| +0x1350 | `int` | `m_nType` |  |
| +0x1358 | `NiNodePtr` | `m_spExternalRoot` | "UI External Root" |
| +0x1360 | `NiNodePtr` | `m_spEffectRoot` | "UI Effect Root" |
| +0x1368 | `efd::SmartPointer<`<br>`AvatarRidee>` | `m_spRidee` |  |
| +0x1370 | `efd::Point3` | `m_kPos` |  |
| +0x137c | `efd::Point3` | `m_kDir` |  |
| +0x1388 | `bool` | `m_bDirty` | view must be rebuilt<br>(vfunc_53) |
| +0x1389 | `bool` | `m_bEnabled` | = 1 |
| +0x138a | `bool` | `m_bFishing` |  |
| +0x138c | `int` | `m_nTimer` | timer handle |
| +0x1390 | `efd::SmartPointer<`<br>`CFishingGuideObject>` | `m_spFishing` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | `0x1409f6610` | `virtual int vfunc_0(GameObject*`<br>`pObj)` |
| 1 | own | `vfunc_1` | `0x1409f65c0` | `virtual int vfunc_1(GameObject*`<br>`pObj)` |
| 2 | own | `~AvatarPC` | `0x1409f3370` | `virtual ~AvatarPC()` |
| 3 | own | `vfunc_3` | `0x1409f6660` | `virtual int vfunc_3(GameObject*`<br>`pObj)` |
| 4 | own | `vfunc_4` | `0x1409f6750` | `virtual int vfunc_4(GameObject*`<br>`pObj)` |
| 10 | own | `vfunc_10` | `0x1409f59f0` | `virtual int vfunc_10()` |
| 12 | own | `vfunc_12` | `0x1409f5b70` | `virtual void vfunc_12()` |
| 14 | own | `vfunc_14` | `0x1409f5090` | `virtual void vfunc_14()` |
| 53 | own | `vfunc_53` | `0x1409f5c00` | `virtual void vfunc_53(float f)` |
| 58 | own | `vfunc_58` | `0x1409f5540` | `virtual int vfunc_58()` |
| 59 | own | `vfunc_59` | `0x1409f5210` | `virtual void vfunc_59(int`<br>`nState, StateData* pData, int`<br>`nSub, int bForce)` |
| 95 | own | `vfunc_95` | `0x1409f5510` | `virtual float vfunc_95()` |
| 102 | own | `vfunc_102` | `0x1409f5340` | `virtual bool vfunc_102(MS2Ptr<`<br>`CSkillRecord> skill)` |
| 127 | own | `vfunc_127` | `0x1409f5150` | `virtual void vfunc_127(CItem*`<br>`pItem, int n)` |
| 128 | own | `vfunc_128` | `0x1409f51d0` | `virtual void vfunc_128(CItem*`<br>`pItem, int n)` |
| 142 | own | `vfunc_142` | `0x1409f52e0` | `virtual void vfunc_142()` |
| 147 | own | `vfunc_147` | `0x1409f4fa0` | `virtual void vfunc_147(`<br>`UIModelView* pView)` |

### Vftable `0x142dc0510` · subobject +0x0 · 153 slots

COL `0x143257aa0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409f2f00` | `GameObject::DeleteThis` | - |
| 1 | `0x1409f2fe0` | `GameObject::IncRefCount` | yes |
| 2 | `0x1409f2ec0` | `GameObject::DecRefCount` | - |
| 3 | `0x1409f2fc0` | `GameObject::GetRefCount` | - |
| 4 | `0x1409f8130` | `AvatarPC::TypeCast` | - |
| 5 | `0x1409f80e0` | `AvatarPC::TypeCast` | - |
| 6 | `0x1409f7c60` | `AvatarPC::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x1409f7a40` | `AvatarPC::~AvatarPC` | yes |
| 9 | `0x141086b70` | `ClonePC::vfunc_9` | yes |
| 10 | `0x1409f59f0` | `AvatarPC::vfunc_10` | yes |
| 11 | `0x14123b9b0` | `GameObject::vfunc_11` | yes |
| 12 | `0x1409f5b70` | `AvatarPC::vfunc_12` | yes |
| 13 | `0x14123b9f0` | `GameObject::vfunc_13` | yes |
| 14 | `0x1409f5090` | `AvatarPC::vfunc_14` | yes |
| 15 | `0x141651d00` | `PC::vfunc_15` | yes |
| 16 | `0x141651d40` | `PC::vfunc_16` | yes |
| 17 | `0x14123bec0` | `GameObject::vfunc_17` | yes |
| 18 | `0x14166bbe0` | `PCBase::vfunc_18` | yes |
| 19 | `0x14166bb10` | `PCBase::vfunc_19` | yes |
| 20 | `0x14166bc50` | `PCBase::vfunc_20` | yes |
| 21 | `0x14166bb60` | `PCBase::vfunc_21` | yes |
| 22 | `0x14123c3a0` | `GameObject::vfunc_22` | yes |
| 23 | `0x14165c320` | `PC::vfunc_23` | yes |
| 24 | `0x1409f7f40` | `ClonePC::vfunc_24` | - |
| 25 | `0x1409f2fb0` | `GameObject::vfunc_25` | - |
| 26 | `0x141086e60` | `ClonePC::vfunc_26` | yes |
| 27 | `0x14123c750` | `GameObject::vfunc_27` | yes |
| 28 | `0x14123c770` | `GameObject::vfunc_28` | yes |
| 29 | `0x14123c790` | `GameObject::vfunc_29` | yes |
| 30 | `0x14123c9f0` | `GameObject::vfunc_30` | yes |
| 31 | `0x141652030` | `PC::vfunc_31` | yes |
| 32 | `0x14166bdd0` | `PCBase::vfunc_32` | yes |
| 33 | `0x141652080` | `PC::vfunc_33` | yes |
| 34 | `0x1416529f0` | `PC::vfunc_34` | yes |
| 35 | `0x141652e20` | `PC::vfunc_35` | yes |
| 36 | `0x14123d0e0` | `GameObject::vfunc_36` | yes |
| 37 | `0x14166bcc0` | `PCBase::vfunc_37` | yes |
| 38 | `0x14123d250` | `GameObject::vfunc_38` | yes |
| 39 | `0x14123d640` | `GameObject::vfunc_39` | yes |
| 40 | `0x14165d8d0` | `PC::vfunc_40` | yes |
| 41 | `0x14123d750` | `GameObject::vfunc_41` | yes |
| 42 | `0x14165dad0` | `PC::vfunc_42` | yes |
| 43 | `0x14123d9c0` | `GameObject::vfunc_43` | yes |
| 44 | `0x14165dd80` | `PC::vfunc_44` | yes |
| 45 | `0x1409f3000` | `GameObject::vfunc_45` | - |
| 46 | `0x14123da30` | `GameObject::vfunc_46` | yes |
| 47 | `0x14123db10` | `GameObject::vfunc_47` | yes |
| 48 | `0x14123dc10` | `GameObject::vfunc_48` | yes |
| 49 | `0x141086cb0` | `ClonePC::vfunc_49` | yes |
| 50 | `0x14123dd10` | `GameObject::vfunc_50` | yes |
| 51 | `0x14123de70` | `GameObject::vfunc_51` | yes |
| 52 | `0x141651d80` | `PC::vfunc_52` | yes |
| 53 | `0x1409f5c00` | `AvatarPC::vfunc_53` | yes |
| 54 | `0x14123e220` | `GameObject::vfunc_54` | yes |
| 55 | `0x141087cd0` | `ClonePC::vfunc_55` | yes |
| 56 | `0x141087c90` | `ClonePC::vfunc_56` | yes |
| 57 | `0x141653ce0` | `PC::vfunc_57` | yes |
| 58 | `0x1409f5540` | `AvatarPC::vfunc_58` | yes |
| 59 | `0x1409f5210` | `AvatarPC::vfunc_59` | yes |
| 60 | `0x141658a30` | `PC::vfunc_60` | yes |
| 61 | `0x141658b80` | `PC::vfunc_61` | yes |
| 62 | `0x141658c40` | `PC::vfunc_62` | yes |
| 63 | `0x14166ce00` | `PCBase::vfunc_63` | yes |
| 64 | `0x141654840` | `PC::vfunc_64` | yes |
| 65 | `0x14166ced0` | `PCBase::vfunc_65` | yes |
| 66 | `0x1416544f0` | `PC::vfunc_66` | yes |
| 67 | `0x14166cf40` | `PCBase::vfunc_67` | yes |
| 68 | `0x141086ea0` | `ClonePC::vfunc_68` | yes |
| 69 | `0x14165f480` | `PC::vfunc_69` | yes |
| 70 | `0x14166fa00` | `PCBase::vfunc_70` | yes |
| 71 | `0x14165ff00` | `PC::vfunc_71` | yes |
| 72 | `0x14165ff80` | `PC::vfunc_72` | yes |
| 73 | `0x14166fa70` | `PCBase::vfunc_73` | yes |
| 74 | `0x141656af0` | `PC::vfunc_74` | yes |
| 75 | `0x14166fc70` | `PCBase::vfunc_75` | yes |
| 76 | `0x14166fcf0` | `PCBase::vfunc_76` | yes |
| 77 | `0x141656c70` | `PC::vfunc_77` | yes |
| 78 | `0x1416578f0` | `PC::vfunc_78` | yes |
| 79 | `0x14166fdb0` | `PCBase::vfunc_79` | yes |
| 80 | `0x141086ce0` | `ClonePC::vfunc_80` | yes |
| 81 | `0x141656f80` | `PC::vfunc_81` | yes |
| 82 | `0x141086d20` | `ClonePC::vfunc_82` | yes |
| 83 | `0x141086d60` | `ClonePC::vfunc_83` | yes |
| 84 | `0x1416572b0` | `PC::vfunc_84` | yes |
| 85 | `0x141086da0` | `ClonePC::vfunc_85` | yes |
| 86 | `0x141086de0` | `ClonePC::vfunc_86` | yes |
| 87 | `0x141086e20` | `ClonePC::vfunc_87` | yes |
| 88 | `0x141086e70` | `ClonePC::vfunc_88` | yes |
| 89 | `0x141670450` | `PCBase::vfunc_89` | yes |
| 90 | `0x141657910` | `PC::vfunc_90` | yes |
| 91 | `0x141657c40` | `PC::vfunc_91` | yes |
| 92 | `0x141670d10` | `PCBase::vfunc_92` | yes |
| 93 | `0x141087290` | `ClonePC::vfunc_93` | yes |
| 94 | `0x141671380` | `PCBase::vfunc_94` | yes |
| 95 | `0x1409f5510` | `AvatarPC::vfunc_95` | yes |
| 96 | `0x141671680` | `PCBase::vfunc_96` | yes |
| 97 | `0x141671720` | `PCBase::vfunc_97` | yes |
| 98 | `0x1416718d0` | `PCBase::vfunc_98` | yes |
| 99 | `0x141654850` | `PC::vfunc_99` | yes |
| 100 | `0x141672910` | `PCBase::vfunc_100` | yes |
| 101 | `0x141672de0` | `PCBase::vfunc_101` | yes |
| 102 | `0x1409f5340` | `AvatarPC::vfunc_102` | yes |
| 103 | `0x1416738c0` | `PCBase::vfunc_103` | yes |
| 104 | `0x1416739c0` | `PCBase::vfunc_104` | yes |
| 105 | `0x141673a10` | `PCBase::vfunc_105` | yes |
| 106 | `0x141674750` | `PCBase::vfunc_106` | yes |
| 107 | `0x14165f720` | `PC::vfunc_107` | yes |
| 108 | `0x141674bf0` | `PCBase::vfunc_108` | yes |
| 109 | `0x141674c00` | `PCBase::vfunc_109` | yes |
| 110 | `0x141674c50` | `PCBase::vfunc_110` | yes |
| 111 | `0x141674c60` | `PCBase::vfunc_111` | yes |
| 112 | `0x141674d80` | `PCBase::vfunc_112` | yes |
| 113 | `0x14165fec0` | `PC::vfunc_113` | yes |
| 114 | `0x14165c4e0` | `PC::vfunc_114` | yes |
| 115 | `0x14165e500` | `PC::vfunc_115` | yes |
| 116 | `0x14165ebe0` | `PC::vfunc_116` | yes |
| 117 | `0x1416752a0` | `PCBase::vfunc_117` | yes |
| 118 | `0x141655a30` | `PC::vfunc_118` | yes |
| 119 | `0x141675450` | `PCBase::vfunc_119` | yes |
| 120 | `0x1416561e0` | `PC::vfunc_120` | yes |
| 121 | `0x1416562d0` | `PC::vfunc_121` | yes |
| 122 | `0x14165f5d0` | `PC::vfunc_122` | yes |
| 123 | `0x1416790b0` | `PCBase::vfunc_123` | yes |
| 124 | `0x141653840` | `PC::vfunc_124` | yes |
| 125 | `0x141654900` | `PC::vfunc_125` | yes |
| 126 | `0x141655230` | `PC::vfunc_126` | yes |
| 127 | `0x1409f5150` | `AvatarPC::vfunc_127` | yes |
| 128 | `0x1409f51d0` | `AvatarPC::vfunc_128` | yes |
| 129 | `0x141656ba0` | `PC::vfunc_129` | yes |
| 130 | `0x141656c00` | `PC::vfunc_130` | yes |
| 131 | `0x141657820` | `PC::vfunc_131` | yes |
| 132 | `0x141657e20` | `PC::vfunc_132` | yes |
| 133 | `0x141086e80` | `ClonePC::vfunc_133` | yes |
| 134 | `0x141658cd0` | `PC::vfunc_134` | yes |
| 135 | `0x141659450` | `PC::vfunc_135` | yes |
| 136 | `0x14165c240` | `PC::vfunc_136` | yes |
| 137 | `0x14165d6d0` | `PC::vfunc_137` | yes |
| 138 | `0x14165f050` | `PC::vfunc_138` | yes |
| 139 | `0x141086c30` | `ClonePC::vfunc_139` | yes |
| 140 | `0x1416600c0` | `PC::vfunc_140` | yes |
| 141 | `0x141660100` | `PC::vfunc_141` | yes |
| 142 | `0x1409f52e0` | `AvatarPC::vfunc_142` | yes |
| 143 | `0x141086cc0` | `ClonePC::vfunc_143` | yes |
| 144 | `0x141660f80` | `PC::vfunc_144` | yes |
| 145 | `0x1410872a0` | `ClonePC::vfunc_145` | yes |
| 146 | `0x141662e50` | `PC::vfunc_146` | yes |
| 147 | `0x1409f4fa0` | `AvatarPC::vfunc_147` | yes |
| 148 | `0x141086c00` | `ClonePC::vfunc_148` | yes |
| 149 | `0x141086ec0` | `ClonePC::vfunc_149` | yes |
| 150 | `0x141087280` | `ClonePC::vfunc_150` | yes |
| 151 | `0x141087d20` | `ClonePC::vfunc_151` | yes |
| 152 | `0x1410884f0` | `ClonePC::vfunc_152` | yes |

### Vftable `0x142dc09e0` · subobject +0x8 · 6 slots

COL `0x143257ce8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409f79cc` | `AvatarPC::~AvatarPC` | yes |
| 1 | `0x14166bec0` | `PCBase::AnimActivated` | yes |
| 2 | `0x14123d5c0` | `GameObject::AnimDeactivated` | yes |
| 3 | `0x14123d5e0` | `GameObject::AnimCompleted` | yes |
| 4 | `0x14166bf40` | `PCBase::TextKeyEvent` | yes |
| 5 | `0x14166c550` | `PCBase::EndOfSequence` | yes |

### Vftable `0x142dc0a18` · subobject +0x1340 · 5 slots

COL `0x143257d10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409f6610` | `AvatarPC::vfunc_0` | yes |
| 1 | `0x1409f65c0` | `AvatarPC::vfunc_1` | yes |
| 2 | `0x1409f7eb0` | `IAvatarObjectEventListener::vfunc_2` | - |
| 3 | `0x1409f6660` | `AvatarPC::vfunc_3` | yes |
| 4 | `0x1409f6750` | `AvatarPC::vfunc_4` | yes |

Vftable symbol(s): `??_7AvatarPC@@6B@`, `??_7AvatarPC@@6BIBase@efd@@@`, `??_7AvatarPC@@6BCallbackObject@NiActorManager@@@`

## AvatarPet

**class** · size 0x1a8 (pin) · bases `CloneCube` (source) · vftable `0x142dc0c28` (base subobject) · source `src/ms2/client/ms2/avatarpc.h:65` · status partial

RTTI `AvatarPC` · TD `0x143a6a088` · 2 RTTI vftables, 69 slots · flags: vtable-base-only, rtti-vftables

> // avatarpc.h - AvatarPC (efd RTTI "AvatarPC", class id 0x06200044, size 0x1398), AvatarPet (0x0620006c, 0x1a8) and

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CloneCube` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `GameObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 5 | `NiActorManager::`<br>`CallbackObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x1a0 | `int` | `m_nEffect` | effect handle |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~AvatarPet` | `0x1409f8680` | `virtual ~AvatarPet()` |
| 12 | own | `vfunc_12` | `0x1409f8c00` | `virtual void vfunc_12()` |
| 57 | own | `vfunc_57` | `0x1409f86e0` | `virtual bool vfunc_57()` |
| 62 | own | `vfunc_62` | `0x1409f8760` | `virtual void vfunc_62(MS2Ptr<`<br>`CItemData> spData)` |

### Vftable `0x142dc0c28` · subobject +0x0 · 63 slots

COL `0x143257d38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409f2f00` | `GameObject::DeleteThis` | - |
| 1 | `0x1409f2fe0` | `GameObject::IncRefCount` | yes |
| 2 | `0x1409f2ec0` | `GameObject::DecRefCount` | - |
| 3 | `0x1409f2fc0` | `GameObject::GetRefCount` | - |
| 4 | `0x1409f9280` | `AvatarPet::TypeCast` | - |
| 5 | `0x1409f9230` | `AvatarPet::TypeCast` | - |
| 6 | `0x1409f91c0` | `AvatarPet::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x1409f9160` | `AvatarPet::~AvatarPet` | yes |
| 9 | `0x1410858d0` | `CloneCube::vfunc_9` | yes |
| 10 | `0x141085910` | `CloneCube::vfunc_10` | yes |
| 11 | `0x14123b9b0` | `GameObject::vfunc_11` | yes |
| 12 | `0x1409f8c00` | `AvatarPet::vfunc_12` | yes |
| 13 | `0x1410859e0` | `CloneCube::vfunc_13` | yes |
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
| 49 | `0x141085c70` | `CloneCube::vfunc_49` | yes |
| 50 | `0x14123dd10` | `GameObject::vfunc_50` | yes |
| 51 | `0x14123de70` | `GameObject::vfunc_51` | yes |
| 52 | `0x14123dec0` | `GameObject::vfunc_52` | yes |
| 53 | `0x141085c80` | `CloneCube::vfunc_53` | yes |
| 54 | `0x14123e220` | `GameObject::vfunc_54` | yes |
| 55 | `0x141085d10` | `CloneCube::vfunc_55` | yes |
| 56 | `0x141085cd0` | `CloneCube::vfunc_56` | yes |
| 57 | `0x1409f86e0` | `AvatarPet::vfunc_57` | yes |
| 58 | `0x141084d80` | `CloneCube::vfunc_58` | yes |
| 59 | `0x141085d60` | `CloneCube::vfunc_59` | yes |
| 60 | `0x141085d90` | `CloneCube::vfunc_60` | yes |
| 61 | `0x141085e50` | `CloneCube::vfunc_61` | yes |
| 62 | `0x1409f8760` | `AvatarPet::vfunc_62` | yes |

### Vftable `0x142dc0e28` · subobject +0x8 · 6 slots

COL `0x143257dd8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409f9150` | `AvatarPet::~AvatarPet` | yes |
| 1 | `0x14123d5a0` | `GameObject::AnimActivated` | yes |
| 2 | `0x14123d5c0` | `GameObject::AnimDeactivated` | yes |
| 3 | `0x14123d5e0` | `GameObject::AnimCompleted` | yes |
| 4 | `0x14123d600` | `GameObject::TextKeyEvent` | yes |
| 5 | `0x14123d620` | `GameObject::EndOfSequence` | yes |

Vftable symbol(s): `??_7AvatarPet@@6BIBase@efd@@@`, `??_7AvatarPet@@6BCallbackObject@NiActorManager@@@`

## AvatarRidee

**class** · size 0x1c8 (pin) · bases `CloneCube` (source) · vftable `0x142dc1180` (base subobject) · source `src/ms2/client/ms2/avatarpc.h:27` · status partial

RTTI `AvatarRidee` · TD `0x143a6a0a8` · 2 RTTI vftables, 68 slots · flags: vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CloneCube` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `GameObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 5 | `NiActorManager::`<br>`CallbackObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x1a0 | `int` | `m_nEffect` | effect handle (1411a49c0<br>creates, 1411a6060 frees) |
| +0x1a8 | `MS2SvrPtr<CRideeData>` | `m_spRow` |  |
| +0x1b8 | `PCBase*` | `m_pRider` | raw (no reference held) |
| +0x1c0 | `NiAVObjectPtr` | `m_spAttach` | the "seat" node of the model |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~AvatarRidee` | `0x1409f9530` | `virtual ~AvatarRidee()` |
| 9 | own | `vfunc_9` | `0x1409f98b0` | `virtual void vfunc_9(void* p)` |
| 12 | own | `vfunc_12` | `0x1409f98e0` | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | `0x1409f9d50` | `virtual void vfunc_13(void*`<br>`a, efd::Category cat)` |
| 53 | own | `vfunc_53` | `0x1409f9dc0` | `virtual void vfunc_53(float`<br>`f)` |
| 57 | own | `vfunc_57` | `0x1409f9e20` | `virtual bool vfunc_57()` |
| 58 | own | `vfunc_58` | `0x1409f9600` | `virtual bool vfunc_58(MS2Ptr<`<br>`CItemData> spData, MS2Ptr<`<br>`CItem> spItem)` |
| 59 | own | `vfunc_59` | `0x1409fa4f0` | `virtual void vfunc_59(MS2Ptr<`<br>`CItem> spItem)` |

### Vftable `0x142dc1180` · subobject +0x0 · 62 slots

COL `0x143257e00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409f2f00` | `GameObject::DeleteThis` | - |
| 1 | `0x1409f2fe0` | `GameObject::IncRefCount` | yes |
| 2 | `0x1409f2ec0` | `GameObject::DecRefCount` | - |
| 3 | `0x1409f2fc0` | `GameObject::GetRefCount` | - |
| 4 | `0x1409faf10` | `AvatarRidee::TypeCast` | - |
| 5 | `0x1409faec0` | `AvatarRidee::TypeCast` | - |
| 6 | `0x1409fad20` | `AvatarRidee::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x1409facc0` | `AvatarRidee::~AvatarRidee` | yes |
| 9 | `0x1409f98b0` | `AvatarRidee::vfunc_9` | yes |
| 10 | `0x141085910` | `CloneCube::vfunc_10` | yes |
| 11 | `0x14123b9b0` | `GameObject::vfunc_11` | yes |
| 12 | `0x1409f98e0` | `AvatarRidee::vfunc_12` | yes |
| 13 | `0x1409f9d50` | `AvatarRidee::vfunc_13` | yes |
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
| 49 | `0x141085c70` | `CloneCube::vfunc_49` | yes |
| 50 | `0x14123dd10` | `GameObject::vfunc_50` | yes |
| 51 | `0x14123de70` | `GameObject::vfunc_51` | yes |
| 52 | `0x14123dec0` | `GameObject::vfunc_52` | yes |
| 53 | `0x1409f9dc0` | `AvatarRidee::vfunc_53` | yes |
| 54 | `0x14123e220` | `GameObject::vfunc_54` | yes |
| 55 | `0x141085d10` | `CloneCube::vfunc_55` | yes |
| 56 | `0x141085cd0` | `CloneCube::vfunc_56` | yes |
| 57 | `0x1409f9e20` | `AvatarRidee::vfunc_57` | yes |
| 58 | `0x1409f9600` | `AvatarRidee::vfunc_58` | yes |
| 59 | `0x1409fa4f0` | `AvatarRidee::vfunc_59` | yes |
| 60 | `0x141085d90` | `CloneCube::vfunc_60` | yes |
| 61 | `0x141085e50` | `CloneCube::vfunc_61` | yes |

### Vftable `0x142dc1378` · subobject +0x8 · 6 slots

COL `0x143257ea0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409facb4` | `AvatarRidee::~AvatarRidee` | yes |
| 1 | `0x14123d5a0` | `GameObject::AnimActivated` | yes |
| 2 | `0x14123d5c0` | `GameObject::AnimDeactivated` | yes |
| 3 | `0x14123d5e0` | `GameObject::AnimCompleted` | yes |
| 4 | `0x14123d600` | `GameObject::TextKeyEvent` | yes |
| 5 | `0x14123d620` | `GameObject::EndOfSequence` | yes |

Vftable symbol(s): `??_7AvatarRidee@@6BIBase@efd@@@`, `??_7AvatarRidee@@6BCallbackObject@NiActorManager@@@`

## BannerAction

**class** · size 0x20 (pin) · bases `ActionKeyObject` (source) · vftable `0x142db0b28` · source `src/ms2/client/ms2/actionkeyobject.h:456` · status full

RTTI `BannerAction` · TD `0x143a68610` · 1 RTTI vftables, 13 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ActionKeyObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_n18` |  |
| +0x1c | `int` | `m_n1c` |  |

### Vftable `0x142db0b28` · subobject +0x0 · 13 slots

COL `0x143253978` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140965f40` | `BannerAction::~BannerAction` | - |
| 1 | `0x14095eb80` | `BannerAction::vfunc_1` | - |
| 2 | `0x14095ec70` | `BannerAction::vfunc_2` | - |
| 3 | `0x140954ff0` | `ActionKeyObject::vfunc_3` | yes |
| 4 | `0x140955000` | `ActionKeyObject::vfunc_4` | yes |
| 5 | `0x14095ed00` | `BannerAction::vfunc_5` | - |
| 6 | `0x14095ed20` | `BannerAction::vfunc_6` | - |
| 7 | `0x140955090` | `ActionKeyObject::vfunc_7` | yes |
| 8 | `0x1409550e0` | `ActionKeyObject::vfunc_8` | yes |
| 9 | `0x140955130` | `ActionKeyObject::vfunc_9` | yes |
| 10 | `0x140955140` | `ActionKeyObject::vfunc_10` | yes |
| 11 | `0x140954140` | `ActionKeyObject::vfunc_11` | yes |
| 12 | `0x140955150` | `ActionKeyObject::vfunc_12` | yes |

Vftable symbol(s): `??_7BannerAction@@6B@`

## BeamDirectionCurveInfo

**class** · size 0x28 (pin) · bases `BeamInfo` (source) · vftable `0x142dc2ce8` · source `src/ms2/client/ms2/beameffectparam.h:36` · status partial

RTTI `BeamDirectionCurveInfo` · TD `0x143a6a440` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `BeamInfo` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `float` | `m_fDirectionRate` |  |
| +0x24 | `float` | `m_fLengthRate` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x140a0c800` | `virtual bool vfunc_1(`<br>`Unk_140165cf0* pNode)` |

### Vftable `0x142dc2ce8` · subobject +0x0 · 2 slots

COL `0x143258738` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a0cc30` | `BeamDirectionCurveInfo::`<br>`~BeamDirectionCurveInfo` | - |
| 1 | `0x140a0c800` | `BeamDirectionCurveInfo::vfunc_1` | yes |

Vftable symbol(s): `??_7BeamDirectionCurveInfo@@6B@`

## BeamInfo

**class** · size 0x20 (pin) · bases `CPtred` (source) · vftable `0x142dc2cb8` · source `src/ms2/client/ms2/beameffectparam.h:13` · status partial

RTTI `BeamInfo` · TD `0x143a6a3c8` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `long` | `m_nType` | 1 = pointCurve, 2 = directionCurve |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x140a0c770` | `virtual bool vfunc_1(`<br>`Unk_140165cf0* pNode)` |

### Vftable `0x142dc2cb8` · subobject +0x0 · 2 slots

COL `0x1432585a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a0cc70` | `BeamInfo::~BeamInfo` | - |
| 1 | `0x140a0c770` | `BeamInfo::vfunc_1` | yes |

Vftable symbol(s): `??_7BeamInfo@@6B@`

## BeamPointCurveInfo

**class** · size 0x30 (pin) · bases `BeamInfo` (source) · vftable `0x142dc2cd0` · source `src/ms2/client/ms2/beameffectparam.h:25` · status partial

RTTI `BeamPointCurveInfo` · TD `0x143a6a410` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `BeamInfo` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `Vector3` | `m_kPassThroughPoint` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x140a0c790` | `virtual bool vfunc_1(`<br>`Unk_140165cf0* pNode)` |

### Vftable `0x142dc2cd0` · subobject +0x0 · 2 slots

COL `0x1432586b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a0ccb0` | `BeamPointCurveInfo::~BeamPointCurveInfo` | - |
| 1 | `0x140a0c790` | `BeamPointCurveInfo::vfunc_1` | yes |

Vftable symbol(s): `??_7BeamPointCurveInfo@@6B@`

## BGTransparencyMgr

**class** · size 0x98 (pin) · bases `TSingleton<BGTransparencyMgr>`, `IWorldServiceCallback` (source) · vftable `0x142dc3ae8` (base subobject) · source `src/ms2/client/ms2/bgtransparencymgr.h:78` · status partial

RTTI `BGTransparencyMgr` · TD `0x143a6a4d0` · 2 RTTI vftables, 10 slots · flags: vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`BGTransparencyMgr>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `IWorldServiceCallback` | 8 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `efd::SmartPointer<`<br>`ecr::PickService>` | `m_spService` |  |
| +0x18 | `efd::SmartPointer<`<br>`ecr::SceneGraphService>` | `m_spSceneGraph` |  |
| +0x20 | `std::set<efd::`<br>`SmartPointer<`<br>`GameObject> >` | `m_set20` | the players that must<br>stay visible |
| +0x30 | `Unk_BGTElementMap` | `m_map30` | fading out |
| +0x40 | `Unk_BGTElementMap` | `m_map40` | fading back in |
| +0x50 | `Timer` | `m_timer` |  |
| +0x88 | `int` | `m_nFlags` |  |
| +0x8c | `int` | `m_nUserFlags` |  |
| +0x90 | `int` | `m_nWorldFlags` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~BGTransparencyMgr` | `0x140a17800` | `virtual`<br>`~BGTransparencyMgr()` |
| 1 | own | `vfunc_1` | `0x140a0db00` | `virtual void vfunc_1()` |
| 3 | own | `vfunc_3` | `0x140a0d230` | `virtual void vfunc_3(`<br>`int)` |

### Vftable `0x142dc3ae8` · subobject +0x0 · 2 slots

COL `0x1432588c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a17800` | `BGTransparencyMgr::~BGTransparencyMgr` | yes |
| 1 | `0x140a0db00` | `BGTransparencyMgr::vfunc_1` | yes |

### Vftable `0x142dc3b00` · subobject +0x8 · 8 slots

COL `0x1432589c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a184c0` | `IWorldServiceCallback::vfunc_0` | - |
| 1 | `0x140a184d0` | `IWorldServiceCallback::vfunc_1` | - |
| 2 | `0x140a184f0` | `IWorldServiceCallback::vfunc_2` | - |
| 3 | `0x140a0d230` | `BGTransparencyMgr::vfunc_3` | yes |
| 4 | `0x140a18540` | `IWorldServiceCallback::vfunc_4` | - |
| 5 | `0x140a184e0` | `IWorldServiceCallback::vfunc_5` | - |
| 6 | `0x140a18550` | `IWorldServiceCallback::vfunc_6` | - |
| 7 | `0x140a18520` | `IWorldServiceCallback::vfunc_7` | - |

Vftable symbol(s): `??_7BGTransparencyMgr@@6B?$TSingleton@VBGTransparencyMgr@@@@@`, `??_7BGTransparencyMgr@@6BIWorldServiceCallback@@@`

## BillBoardInteractAction

**class** · size 0x28 (pin) · bases `InteractAction` (source) · vftable `0x142db09d0` · source `src/ms2/client/ms2/actionkeyobject.h:408` · status full

RTTI `BillBoardInteractAction` · TD `0x143a68580` · 1 RTTI vftables, 14 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `InteractAction` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ActionKeyObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142db09d0` · subobject +0x0 · 14 slots

COL `0x1432537c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140965f80` | `BillBoardInteractAction::`<br>`~BillBoardInteractAction` | - |
| 1 | `0x140958120` | `InteractAction::vfunc_1` | - |
| 2 | `0x1409582b0` | `InteractAction::vfunc_2` | - |
| 3 | `0x140958cb0` | `InteractAction::vfunc_3` | - |
| 4 | `0x140955000` | `ActionKeyObject::vfunc_4` | yes |
| 5 | `0x14095d980` | `BillBoardInteractAction::vfunc_5` | - |
| 6 | `0x14095d9a0` | `BillBoardInteractAction::vfunc_6` | - |
| 7 | `0x140958c50` | `InteractAction::vfunc_7` | - |
| 8 | `0x1409550e0` | `ActionKeyObject::vfunc_8` | yes |
| 9 | `0x140955130` | `ActionKeyObject::vfunc_9` | yes |
| 10 | `0x140955140` | `ActionKeyObject::vfunc_10` | yes |
| 11 | `0x140954140` | `ActionKeyObject::vfunc_11` | yes |
| 12 | `0x140958d50` | `InteractAction::vfunc_12` | - |
| 13 | `0x14095dc90` | `BillBoardInteractAction::vfunc_13` | - |

Vftable symbol(s): `??_7BillBoardInteractAction@@6B@`

## BlackMarketPage

**class** · size 0x60 (pin) · bases `CPtred` (source) · vftable `0x142e6fc00` · source `src/ms2/client/ms2/uiblackmarketpage.h:41` · status full

RTTI `BlackMarketPage` · TD `0x143a7d2d0` · 1 RTTI vftables, 7 slots · 7 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `bool` | `m_bShown` | the page was filled once (slot<br>3) |
| +0x20 | `MS2Ptr<AScript>` | `m_20` | the dialog's root object |
| +0x30 | `MS2Ptr<ASMovieClip>` | `m_30` | the page's display object |
| +0x40 | `MS2Ptr<ASTileList>` | `m_itemList` | "m_itemList" |
| +0x50 | `int` | `m_50` | movie id (2) |
| +0x58 | `CString` | `m_58` | child name |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~BlackMarketPage` | `0x140f0c090` | `virtual ~BlackMarketPage(`<br>`)` |
| 1 | own | `OnInit` | `0x140f0c1c0` | `virtual void OnInit()` |
| 2 | own | `vfunc_2` | `0x140f0c340` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3() =`<br>`0` |
| 4 | own | `vfunc_4` | - | `virtual int vfunc_4(`<br>`const char* szMethod,`<br>`const Scaleform::GFx::`<br>`Value* pArgs, unsigned int`<br>`nArgs) = 0` |
| 5 | own | `vfunc_5` | `0x140f0c3a0` | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | `0x140f0c3b0` | `virtual MS2Ptr<`<br>`CBlackMarketProduct>`<br>`vfunc_6(unsigned __int64`<br>`nId)` |

### Vftable `0x142e6fc00` · subobject +0x0 · 7 slots

COL `0x14327e590` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f0c680` | `BlackMarketPage::~BlackMarketPage` | yes |
| 1 | `0x140f0c1c0` | `BlackMarketPage::OnInit` | yes |
| 2 | `0x140f0c340` | `BlackMarketPage::vfunc_2` | yes |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 4 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 5 | `0x140f0c3a0` | `BlackMarketPage::vfunc_5` | yes |
| 6 | `0x140f0c3b0` | `BlackMarketPage::vfunc_6` | yes |

Vftable symbol(s): `??_7BlackMarketPage@@6B@`

## BlackMarketPageItemRegister

**class** · size 0xd0 (pin) · bases `BlackMarketPage` (source) · vftable `0x142e71238` · source `src/ms2/client/ms2/uiblackmarketpage.h:152` · status partial

RTTI `BlackMarketPageItemRegister` · TD `0x143a7d508` · 1 RTTI vftables, 7 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `BlackMarketPage` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x60 | `bool` | `m_bFilled` |  |
| +0x68 | `BlackMarketRegisterItem` | `m_item` |  |
| +0x80 | `BlackMarketRequest` | `m_request` |  |
| +0xa0 | `MS2Ptr<ASTextField>` | `m_spCounter` | "m_counter" |
| +0xb0 | `MS2Ptr<ASTextField>` | `m_spTotalPrice` | "m_totalprice" |
| +0xc0 | `MS2Ptr<ASTextField>` | `m_spTotalPriceNumber` | "m_totalpriceNumberString" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~BlackMarketPageItemRegister` | `0x140f177f0` | `virtual`<br>`~BlackMarketPageItemRegister(`<br>`) = default` |
| 1 | own | `OnInit` | `0x140f11910` | `virtual void OnInit(`<br>`)` |
| 2 | own | `vfunc_2` | `0x140f12090` | `virtual void vfunc_2(`<br>`)` |
| 3 | own | `vfunc_3` | `0x140f12120` | `virtual void vfunc_3(`<br>`)` |
| 4 | own | `vfunc_4` | `0x140f12170` | `virtual int vfunc_4(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 5 | own | `vfunc_5` | `0x140f12c60` | `virtual void vfunc_5(`<br>`)` |
| 6 | own | `vfunc_6` | `0x140f12c10` | `virtual MS2Ptr<`<br>`CBlackMarketProduct>`<br>`vfunc_6(unsigned`<br>`__int64 nId)` |

### Vftable `0x142e71238` · subobject +0x0 · 7 slots

COL `0x14327e610` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f17b50` | `BlackMarketPageItemRegister::`<br>`~BlackMarketPageItemRegister` | yes |
| 1 | `0x140f11910` | `BlackMarketPageItemRegister::OnInit` | yes |
| 2 | `0x140f12090` | `BlackMarketPageItemRegister::vfunc_2` | yes |
| 3 | `0x140f12120` | `BlackMarketPageItemRegister::vfunc_3` | yes |
| 4 | `0x140f12170` | `BlackMarketPageItemRegister::vfunc_4` | yes |
| 5 | `0x140f12c60` | `BlackMarketPageItemRegister::vfunc_5` | yes |
| 6 | `0x140f12c10` | `BlackMarketPageItemRegister::vfunc_6` | yes |

Vftable symbol(s): `??_7BlackMarketPageItemRegister@@6B@`

## BlackMarketPageItemSearch

**class** · size 0x100 (pin) · bases `BlackMarketPage` (source) · vftable `0x142e711f8` · source `src/ms2/client/ms2/uiblackmarketpage.h:85` · status partial

RTTI `BlackMarketPageItemSearch` · TD `0x143a7d540` · 1 RTTI vftables, 7 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `BlackMarketPage` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x60 | `int` | `m_nOptionId` | option id of the shown<br>option lists (-1) |
| +0x64 | `int` | `m_nCategory` | category of the last<br>search |
| +0x68 | `unsigned int` | `m_dwSearchTick` | tick of the last sent<br>search |
| +0x6c | `bool` | `m_bAutoCompleteName` | the category completes<br>item names |
| +0x70 | `int` | `m_nPending` | category of the<br>pending search |
| +0x74 | `bool` | `m_bSendPending` |  |
| +0x78 | `BlackMarketRequest` | `m_request` |  |
| +0x98 | `MS2Ptr<ASTextInput>` | `m_spInputName` | "m_inputName" |
| +0xa8 | `MS2Ptr<`<br>`CBlackMarketSchCond>` | `m_spCond` |  |
| +0xb8 | `CBlackMarketTable::`<br>`TabMap` | `m_tabs` | every shown tab by its<br>id |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~BlackMarketPageItemSearch` | `0x140f17860` | `virtual`<br>`~BlackMarketPageItemSearch(`<br>`) = default` |
| 1 | own | `OnInit` | `0x140f0c900` | `virtual void OnInit(`<br>`)` |
| 2 | own | `vfunc_2` | `0x140f0caa0` | `virtual void vfunc_2(`<br>`)` |
| 3 | own | `vfunc_3` | `0x140f0cb50` | `virtual void vfunc_3(`<br>`)` |
| 4 | own | `vfunc_4` | `0x140f0cb90` | `virtual int vfunc_4(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 5 | own | `vfunc_5` | `0x140f0d550` | `virtual void vfunc_5(`<br>`)` |
| 6 | own | `vfunc_6` | `0x140f0d500` | `virtual MS2Ptr<`<br>`CBlackMarketProduct>`<br>`vfunc_6(unsigned`<br>`__int64 nId)` |

### Vftable `0x142e711f8` · subobject +0x0 · 7 slots

COL `0x14327e698` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f17b90` | `BlackMarketPageItemSearch::`<br>`~BlackMarketPageItemSearch` | yes |
| 1 | `0x140f0c900` | `BlackMarketPageItemSearch::OnInit` | yes |
| 2 | `0x140f0caa0` | `BlackMarketPageItemSearch::vfunc_2` | yes |
| 3 | `0x140f0cb50` | `BlackMarketPageItemSearch::vfunc_3` | yes |
| 4 | `0x140f0cb90` | `BlackMarketPageItemSearch::vfunc_4` | yes |
| 5 | `0x140f0d550` | `BlackMarketPageItemSearch::vfunc_5` | yes |
| 6 | `0x140f0d500` | `BlackMarketPageItemSearch::vfunc_6` | yes |

Vftable symbol(s): `??_7BlackMarketPageItemSearch@@6B@`

## BlackMarketPageMesoRegister

**class** · size 0xe0 (pin) · bases `BlackMarketPage`, `UIStatusEventListener` (source) · vftable `0x142e729b0` (base subobject) · source `src/ms2/client/ms2/uiblackmarketpage.h:239` · status partial

RTTI `BlackMarketPageMesoRegister` · TD `0x143a7da78` · 2 RTTI vftables, 39 slots · flags: vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `BlackMarketPage` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `UIStatusEventListener` | 96 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x68 | `MS2Ptr<ASDropdownMenu>` | `m_spMesoDropdown` | "m_mesoDropdown" |
| +0x78 | `MS2Ptr<ASTextInput>` | `m_spSingleRange` | "m_mesoSingleRange" |
| +0x88 | `MS2Ptr<ASTextInput>` | `m_spBuyMerat` | "m_buyMerat" |
| +0x98 | `MS2Ptr<ASTextInput>` | `m_spAfterTaxMerat` | "m_afterTaxMerat" |
| +0xa8 | `MS2Ptr<ASButton>` | `m_spRegister` | "m_register" |
| +0xb8 | `MS2Ptr<ASButton>` | `m_spPrevPage` | "m_prevPage" |
| +0xc8 | `MS2Ptr<ASButton>` | `m_spNextPage` | "m_nextPage" |
| +0xd8 | `int` | `m_nPage` |  |
| +0xdc | `int` | `m_nLastPage` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~BlackMarketPageMesoRegister` | `0x140f1af00` | `virtual`<br>`~BlackMarketPageMesoRegister(`<br>`)` |
| 1 | own | `OnInit` | `0x140f1afd0` | `virtual void OnInit(`<br>`)` |
| 2 | own | `vfunc_2` | `0x140f1bdc0` | `virtual void vfunc_2(`<br>`)` |
| 3 | own | `vfunc_3` | `0x140f1bf80` | `virtual void vfunc_3(`<br>`)` |
| 4 | own | `vfunc_4` | `0x140f1bfa0` | `virtual int vfunc_4(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 11 | own | `vfunc_oa0_11` | `0x140f1c2d0` | `virtual void`<br>`vfunc_oa0_11(void*`<br>`a1)` |

### Vftable `0x142e729b0` · subobject +0x0 · 7 slots

COL `0x14327e980` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f20b10` | `BlackMarketPageMesoRegister::`<br>`~BlackMarketPageMesoRegister` | yes |
| 1 | `0x140f1afd0` | `BlackMarketPageMesoRegister::OnInit` | yes |
| 2 | `0x140f1bdc0` | `BlackMarketPageMesoRegister::vfunc_2` | yes |
| 3 | `0x140f1bf80` | `BlackMarketPageMesoRegister::vfunc_3` | yes |
| 4 | `0x140f1bfa0` | `BlackMarketPageMesoRegister::vfunc_4` | yes |
| 5 | `0x140f0c3a0` | `BlackMarketPage::vfunc_5` | yes |
| 6 | `0x140f0c3b0` | `BlackMarketPage::vfunc_6` | yes |

### Vftable `0x142e729f0` · subobject +0x60 · 32 slots

COL `0x14327ea10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f20930` | `BlackMarketPageMesoRegister::`<br>`~BlackMarketPageMesoRegister` | yes |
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
| 11 | `0x140f1c2d0` | `BlackMarketPageMesoRegister::vfunc_oa0_11` | yes |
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

Vftable symbol(s): `??_7BlackMarketPageMesoRegister@@6BBlackMarketPage@@@`, `??_7BlackMarketPageMesoRegister@@6BUIStatusEventListener@@@`

## BlackMarketPageMesoSearch

**class** · size 0xc8 (pin) · bases `BlackMarketPage`, `UIStatusEventListener` (source) · vftable `0x142e72860` (base subobject) · source `src/ms2/client/ms2/uiblackmarketpage.h:198` · status full

RTTI `BlackMarketPageMesoSearch` · TD `0x143a7da48` · 2 RTTI vftables, 40 slots · 8 recovered slots · flags: assumed-names, vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `BlackMarketPage` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `UIStatusEventListener` | 96 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x68 | `MS2Ptr<ASDropdownMenu>` | `m_spSearchBegin` | "m_searchBegin" |
| +0x78 | `MS2Ptr<ASDropdownMenu>` | `m_spSearchEnd` | "m_searchEnd" |
| +0x88 | `MS2Ptr<ASButton>` | `m_spSearchButton` | "m_searchButton" |
| +0x98 | `MS2Ptr<ASButton>` | `m_spPrevPage` | "m_prevPage" |
| +0xa8 | `MS2Ptr<ASButton>` | `m_spNextPage` | "m_nextPage" |
| +0xb8 | `bool` | `m_bSearched` | a search was sent |
| +0xbc | `int` | `m_nPage` |  |
| +0xc0 | `int` | `m_nLastPage` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `OnInit` | `0x140f18720` | `virtual void OnInit()` |
| 2 | own | `vfunc_2` | `0x140f19320` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x140f19550` | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | `0x140f195d0` | `virtual int vfunc_4(const`<br>`char* szMethod, const`<br>`Scaleform::GFx::Value*`<br>`pArgs, unsigned int nArgs)` |
| 7 | own | `vfunc_7` | `0x140f19a80` | `virtual void vfunc_7(`<br>`NotifyObject* pNotify)` |
| 14 | own | `vfunc_oa0_14` | `0x140f19a50` | `virtual void vfunc_oa0_14(`<br>`void* a1, int a2)` |

### Vftable `0x142e72860` · subobject +0x0 · 8 slots

COL `0x14327e8a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f20b50` | `BlackMarketPageMesoSearch::`<br>`~BlackMarketPageMesoSearch` | - |
| 1 | `0x140f18720` | `BlackMarketPageMesoSearch::OnInit` | yes |
| 2 | `0x140f19320` | `BlackMarketPageMesoSearch::vfunc_2` | yes |
| 3 | `0x140f19550` | `BlackMarketPageMesoSearch::vfunc_3` | yes |
| 4 | `0x140f195d0` | `BlackMarketPageMesoSearch::vfunc_4` | yes |
| 5 | `0x140f0c3a0` | `BlackMarketPage::vfunc_5` | yes |
| 6 | `0x140f0c3b0` | `BlackMarketPage::vfunc_6` | yes |
| 7 | `0x140f19a80` | `BlackMarketPageMesoSearch::vfunc_7` | yes |

### Vftable `0x142e728a8` · subobject +0x60 · 32 slots

COL `0x14327e958` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f2093c` | `BlackMarketPageMesoSearch::`<br>`~BlackMarketPageMesoSearch` | - |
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
| 14 | `0x140f19a50` | `BlackMarketPageMesoSearch::vfunc_oa0_14` | yes |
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

Vftable symbol(s): `??_7BlackMarketPageMesoSearch@@6BBlackMarketPage@@@`, `??_7BlackMarketPageMesoSearch@@6BUIStatusEventListener@@@`

## BlackMarketRegisterItem

**struct** · size 0x18 (pin) · vftable unknown · source `src/ms2/client/ms2/uiblackmarketpage.h:136` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nItemId` |  |
| +0x04 | `int` | `m_nRank` |  |
| +0x08 | `unsigned __int64` | `m_nPrice` |  |
| +0x10 | `int` | `m_nDefault` | FUN_1401bcd30() |

## BlackMarketRequest

**struct** · size 0x20 (pin) · vftable unknown · source `src/ms2/client/ms2/uiblackmarketpage.h:70` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nAction` | (3 cancel, 5 buy, ...) |
| +0x08 | `unsigned __int64` | `m_nKey` | product id |
| +0x10 | `int` | `m_nCount` |  |
| +0x18 | `CStringW` | `m_strKeyword` |  |

## BloomRenderStep

**class** · size 0xc8 (scan) · bases `PostProcessEffect` (source) · vftable `0x142f4f7e8` · source `src/ms2/client/ms2/postprocessing/postprocessingservice.h:208` · status partial

RTTI `BloomRenderStep` · TD `0x143a92f60` · 1 RTTI vftables, 23 slots · flags: offsets-incomplete, rtti-vftables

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
| - | `unsigned int` | `m_a0` | tick count when the targets<br>were created |
| - | `efd::SmartPointer<`<br>`NiRenderedTexture>` | `m_a8` |  |
| - | `efd::SmartPointer<`<br>`NiRenderedTexture>` | `m_b0` |  |
| +0xb8 | `efd::SmartPointer<`<br>`NiRenderedTexture>` | `m_b8[2]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~BloomRenderStep` | `0x14169df70` | `virtual ~BloomRenderStep(`<br>`)` |
| 1 | own | `GetRTTI` | `0x14169f340` | `virtual const NiRTTI*`<br>`GetRTTI() const` |
| 13 | own | `vfunc_13` | `0x14169f360` | `virtual bool vfunc_13()` |
| 14 | own | `vfunc_14` | `0x14169f350` | `virtual bool vfunc_14()` |
| 15 | own | `vfunc_15` | `0x14169e000` | `virtual bool vfunc_15(`<br>`unsigned int a, void* b)` |
| 16 | own | `vfunc_16` | `0x14169e9b0` | `virtual void vfunc_16()` |
| 21 | own | `vfunc_21` | `0x14169ea40` | `virtual void vfunc_21()` |

### Vftable `0x142f4f7e8` · subobject +0x0 · 23 slots

COL `0x1432af128` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14169f2e0` | `BloomRenderStep::~BloomRenderStep` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x14169f340` | `BloomRenderStep::GetRTTI` | yes |
| 3 | `0x141d44560` | `NiClickRenderStep::`<br>`SetOutputRenderTargetGroup` | - |
| 4 | `0x141d44380` | `NiClickRenderStep::`<br>`GetOutputRenderTargetGroup` | - |
| 5 | `0x141d44370` | `NiClickRenderStep::GetNumObjectsDrawn` | - |
| 6 | `0x141d44360` | `NiClickRenderStep::GetCullTime` | - |
| 7 | `0x141d443e0` | `NiClickRenderStep::GetRenderTime` | - |
| 8 | `0x141d44460` | `NiClickRenderStep::ReleaseCaches` | - |
| 9 | `0x141d443f0` | `NiClickRenderStep::PerformRendering` | - |
| 10 | `0x141d441d0` | `NiRenderStep::GetFrameID` | - |
| 11 | `0x141d2b3c0` | `NiDefaultClickRenderStep::GetRenderClicks` | - |
| 12 | `0x141d444a0` | `NiClickRenderStep::RenderClicks` | - |
| 13 | `0x14169f360` | `BloomRenderStep::vfunc_13` | yes |
| 14 | `0x14169f350` | `BloomRenderStep::vfunc_14` | yes |
| 15 | `0x14169e000` | `BloomRenderStep::vfunc_15` | yes |
| 16 | `0x14169e9b0` | `BloomRenderStep::vfunc_16` | yes |
| 17 | `0x140c8f840` | `PostProcessEffect::vfunc_17` | yes |
| 18 | `0x140c8f810` | `PostProcessEffect::vfunc_18` | yes |
| 19 | `0x140c8f920` | `PostProcessEffect::vfunc_19` | yes |
| 20 | `0x140c8f930` | `PostProcessEffect::vfunc_20` | yes |
| 21 | `0x14169ea40` | `BloomRenderStep::vfunc_21` | yes |
| 22 | `0x140c8f940` | `PostProcessEffect::vfunc_22` | yes |

Vftable symbol(s): `??_7BloomRenderStep@@6B@`

## BoneRotateInterpolator

**class** · size 0x178 (pin) · bases `NiTransformInterpolator` (source) · vftable `0x142dc5290` · source `src/ms2/client/ms2/bonerotateinterpolator.h:33` · status partial

RTTI `BoneRotateInterpolator` · TD `0x143a6a748` · 1 RTTI vftables, 42 slots · flags: rtti-vftables

> // bonerotateinterpolator.h - BoneRotateInterpolator (RTTI "BoneRotateInterpolator" 0x143ab5d68, 0x178 bytes,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiTransformInterpolator` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `NiKeyBasedInterpolator` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `NiInterpolator` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `NiObject` | 0 | -1 | 0 | 2 | 64 | - |
| 5 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 6 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x50 | `efd::Point3` | `m_kEye` | look-at start point |
| +0x5c | `efd::Point3` | `m_kBone` | bone position |
| +0x68 | `efd::Point3` | `m_kEuler` | bone euler offset (degrees) |
| +0x74 | `bool` | `m_bAlwaysUpdate` |  |
| +0x75 | `bool` | `m_bActive` | true while looking at the target |
| +0x78 | `float` | `m_fLastYaw` |  |
| +0x7c | `float` | `m_fLastPitch` |  |
| +0x80 | `bool` | `m_b80` |  |
| +0x84 | `float` | `m_f84` |  |
| +0x88 | `bool` | `m_bSmooth` | blend timer is restarted on a<br>changed aim |
| +0x90 | `Timer` | `m_tmLookIn` | blend into the look-at |
| +0xc8 | `efd::Matrix3` | `m_kLastRotate` | rotation applied last frame |
| +0xf0 | `NiAVObject*` | `m_pTarget` | the node being driven |
| +0xf8 | `Timer` | `m_tmLookOut` | blend back to the animation |
| +0x130 | `Timer` | `m_tmAim` | smooth aim changes |
| +0x168 | `float` | `m_fPitchBias` |  |
| +0x16c | `float` | `m_fYawBias` |  |
| +0x170 | `int` | `m_nObjectId` | game object whose entity owns<br>the model |
| +0x174 | `bool` | `m_bHasValue` | a look-at value was written |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `Update` | `0x140a31f80` | `virtual bool Update(float`<br>`fTime, NiObjectNET*`<br>`pkInterpTarget,`<br>`NiQuatTransform& kValue)` |
| 1 | own | `AlwaysUpdate` | `0x140a32e50` | `virtual bool AlwaysUpdate()`<br>`const` |

### Vftable `0x142dc5290` · subobject +0x0 · 42 slots

COL `0x143258ee0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a33f30` | `BoneRotateInterpolator::`<br>`~BoneRotateInterpolator` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x140a33fa0` | `BoneRotateInterpolator::GetRTTI` | - |
| 3 | `0x141c49af0` | `NiTransformInterpolator::CreateClone` | - |
| 4 | `0x141c4a230` | `NiTransformInterpolator::LoadBinary` | - |
| 5 | `0x141c4a220` | `NiTransformInterpolator::LinkObject` | - |
| 6 | `0x141c4a2a0` | `NiTransformInterpolator::`<br>`RegisterStreamables` | - |
| 7 | `0x141c4a2f0` | `NiTransformInterpolator::SaveBinary` | - |
| 8 | `0x141c4a150` | `NiTransformInterpolator::IsEqual` | - |
| 9 | `0x141c4a0e0` | `NiTransformInterpolator::GetViewerStrings` | - |
| 10 | `0x1409801d0` | `NiObject::AddViewerStrings` | - |
| 11 | `0x141d17250` | `NiObject::ProcessClone` | - |
| 12 | `0x141d17240` | `NiObject::PostLinkObject` | - |
| 13 | `0x141d17340` | `NiObject::StreamCanSkip` | - |
| 14 | `0x141d17090` | `NiObject::GetStreamableRTTIName` | - |
| 15 | `0x141d17070` | `NiObject::GetBlockAllocationSize` | - |
| 16 | `0x141d17080` | `NiObject::GetGroup` | - |
| 17 | `0x141d17330` | `NiObject::SetGroup` | - |
| 18 | `0x140a31f80` | `BoneRotateInterpolator::Update` | yes |
| 19 | `0x141c490c0` | `NiInterpolator::Update` | - |
| 20 | `0x141c490d0` | `NiInterpolator::Update` | - |
| 21 | `0x141c490f0` | `NiInterpolator::Update` | - |
| 22 | `0x141c490b0` | `NiInterpolator::Update` | - |
| 23 | `0x141c49100` | `NiInterpolator::Update` | - |
| 24 | `0x141c48f90` | `NiInterpolator::IsBoolValueSupported` | - |
| 25 | `0x141c48fc0` | `NiInterpolator::IsFloatValueSupported` | - |
| 26 | `0x141c48fe0` | `NiInterpolator::IsQuaternionValueSupported` | - |
| 27 | `0x141c48fd0` | `NiInterpolator::IsPoint3ValueSupported` | - |
| 28 | `0x141c48fa0` | `NiInterpolator::IsColorAValueSupported` | - |
| 29 | `0x141c4a210` | `NiTransformInterpolator::`<br>`IsTransformValueSupported` | - |
| 30 | `0x141c497a0` | `NiTransformInterpolator::Collapse` | - |
| 31 | `0x141c49c80` | `NiTransformInterpolator::GetActiveTimeRange` | - |
| 32 | `0x141c4a140` | `NiTransformInterpolator::GuaranteeTimeRange` | - |
| 33 | `0x141c4a010` | `NiTransformInterpolator::`<br>`GetSequenceInterpolator` | - |
| 34 | `0x140a32e50` | `BoneRotateInterpolator::AlwaysUpdate` | yes |
| 35 | `0x141c49f00` | `NiTransformInterpolator::GetKeyChannelCount` | - |
| 36 | `0x141c49f40` | `NiTransformInterpolator::GetKeyCount` | - |
| 37 | `0x141c49fc0` | `NiTransformInterpolator::GetKeyType` | - |
| 38 | `0x141c49f10` | `NiTransformInterpolator::GetKeyContent` | - |
| 39 | `0x141c49ec0` | `NiTransformInterpolator::GetKeyArray` | - |
| 40 | `0x141c49f80` | `NiTransformInterpolator::GetKeyStride` | - |
| 41 | `0x141c49e30` | `NiTransformInterpolator::GetChannelPosed` | - |

Vftable symbol(s): `??_7BoneRotateInterpolator@@6B@`

## BookSlot

**class** · size 0xa0 (pin) · bases `MS2DragSlot` (source) · vftable `0x142dc56a0` (base subobject) · source `src/ms2/client/ms2/bookslot.h:17` · status full

RTTI `BookSlot` · TD `0x143a6a830` · 2 RTTI vftables, 27 slots · 26 recovered slots · flags: vtable-base-only, rtti-vftables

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
| +0x90 | `MS2Ptr<JobSkill>` | `m_spSkill` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | `0x140a36780` | `virtual int vfunc_0(void* p)` |
| 1 | own | `~BookSlot` | `0x140a36650` | `virtual ~BookSlot()` |
| 8 | own | `vfunc_8` | `0x140a367a0` | `virtual int vfunc_8(void* p)` |
| 11 | own | `vfunc_11` | `0x140a366f0` | `virtual int vfunc_11()` |
| 18 | own | `vfunc_18` | `0x140a36730` | `virtual int vfunc_18(void* p)` |

### Vftable `0x142dc56a0` · subobject +0x0 · 26 slots

COL `0x143259158` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a368a0` | `BookSlot::~BookSlot` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x140a36900` | `BookSlot::GetClassDesc` | - |
| 3 | `0x140a36a70` | `BookSlot::TypeCast` | - |
| 4 | `0x140a36ac0` | `BookSlot::TypeCast` | - |
| 5 | `0x1422cc4c0` | `DragSlot::vfunc_5` | - |
| 6 | `0x1422c8d70` | `NotifyContext::BindData::vfunc_6` | - |
| 7 | `0x1422cc660` | `DragSlot::vfunc_7` | - |
| 8 | `0x140a367a0` | `BookSlot::vfunc_8` | yes |
| 9 | `0x1422c8dd0` | `NotifyContext::BindData::vfunc_9` | - |
| 10 | `0x1422cc430` | `DragSlot::vfunc_10` | - |
| 11 | `0x140a366f0` | `BookSlot::vfunc_11` | yes |
| 12 | `0x1422cc490` | `DragSlot::vfunc_12` | - |
| 13 | `0x1422cc500` | `DragSlot::vfunc_13` | - |
| 14 | `0x1422cc530` | `DragSlot::vfunc_14` | - |
| 15 | `0x1422cc560` | `DragSlot::vfunc_15` | - |
| 16 | `0x140a7bbd0` | `MS2DragSlot::vfunc_16` | yes |
| 17 | `0x1422cc5c0` | `DragSlot::vfunc_17` | - |
| 18 | `0x140a36730` | `BookSlot::vfunc_18` | yes |
| 19 | `0x140a7bcc0` | `MS2DragSlot::vfunc_19` | yes |
| 20 | `0x1422cc620` | `DragSlot::vfunc_20` | - |
| 21 | `0x1422cc640` | `DragSlot::vfunc_21` | - |
| 22 | `0x1422cc6b0` | `DragSlot::vfunc_22` | - |
| 23 | `0x1422cc700` | `DragSlot::vfunc_23` | - |
| 24 | `0x1422cc720` | `DragSlot::vfunc_24` | - |
| 25 | `0x140a7bd20` | `MS2DragSlot::vfunc_25` | yes |

### Vftable `0x142dc5778` · subobject +0x78 · 1 slots

COL `0x1432593c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a36780` | `BookSlot::vfunc_0` | yes |

Vftable symbol(s): `??_7BookSlot@@6BBindData@NotifyContext@@@`, `??_7BookSlot@@6BITooltip@@@`

## BookSlotBag

**class** · size 0xa8 (pin) · bases `DragSlotBag` (source) · vftable `0x142dc5850` · source `src/ms2/client/ms2/bookslot.h:42` · status full

RTTI `BookSlotBag` · TD `0x143a6a8e8` · 1 RTTI vftables, 17 slots · 16 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `DragSlotBag` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `NotifyContext::`<br>`BindData` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x88 | `ATL::CAtlArray<MS2Ptr<JobSkill> >` | `m_skills` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~BookSlotBag` | `0x140a36e20` | `virtual ~BookSlotBag()` |
| 15 | own | `vfunc_15` | `0x140a36e60` | `virtual CString vfunc_15(int`<br>`nIndex)` |
| 16 | own | `vfunc_16` | `0x140a36f20` | `virtual DragSlot* vfunc_16(`<br>`int nIndex)` |

### Vftable `0x142dc5850` · subobject +0x0 · 17 slots

COL `0x1432593e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a371d0` | `BookSlotBag::~BookSlotBag` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x140a37380` | `BookSlotBag::GetClassDesc` | - |
| 3 | `0x140a37640` | `BookSlotBag::TypeCast` | - |
| 4 | `0x140a37690` | `BookSlotBag::TypeCast` | - |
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
| 15 | `0x140a36e60` | `BookSlotBag::vfunc_15` | yes |
| 16 | `0x140a36f20` | `BookSlotBag::vfunc_16` | yes |

Vftable symbol(s): `??_7BookSlotBag@@6B@`

## BuyCubeAction

**class** · size 0x28 (pin) · bases `ActionKeyObject` (source) · vftable `0x142db0330` · source `src/ms2/client/ms2/actionkeyobject.h:147` · status full

RTTI `BuyCubeAction` · TD `0x143a68308` · 1 RTTI vftables, 13 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ActionKeyObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_n18` |  |
| +0x20 | `egf::EntityID` | `m_id` |  |

### Vftable `0x142db0330` · subobject +0x0 · 13 slots

COL `0x143252fc8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140965fc0` | `BuyCubeAction::~BuyCubeAction` | - |
| 1 | `0x140956f50` | `BuyCubeAction::vfunc_1` | - |
| 2 | `0x140956f60` | `BuyCubeAction::vfunc_2` | - |
| 3 | `0x1409570c0` | `BuyCubeAction::vfunc_3` | - |
| 4 | `0x140955000` | `ActionKeyObject::vfunc_4` | yes |
| 5 | `0x140957140` | `BuyCubeAction::vfunc_5` | - |
| 6 | `0x140957160` | `BuyCubeAction::vfunc_6` | - |
| 7 | `0x140955090` | `ActionKeyObject::vfunc_7` | yes |
| 8 | `0x1409550e0` | `ActionKeyObject::vfunc_8` | yes |
| 9 | `0x140955130` | `ActionKeyObject::vfunc_9` | yes |
| 10 | `0x140955140` | `ActionKeyObject::vfunc_10` | yes |
| 11 | `0x140954140` | `ActionKeyObject::vfunc_11` | yes |
| 12 | `0x140955150` | `ActionKeyObject::vfunc_12` | yes |

Vftable symbol(s): `??_7BuyCubeAction@@6B@`

## CAchieveCategory

**class** · size 0x68 (pin) · bases `CPtred`, `CValidData<CAchieveCategory>` (source) · vftable `0x142dad018` (base subobject) · source `src/ms2/client/ms2/achievemanager.h:127` · status partial

RTTI `CAchieveCategory` · TD `0x143a67d98` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // One node of achieveCategory.xml (RTTI CAchieveCategory, 0x68 bytes; CValidData<CAchieveCategory> at +0x18).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CAchieveCategory>` | 24 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` |  |
| +0x20 | `int` | `m_nId` | "id" |
| +0x24 | `int` | `m_nTab` | "tab" (summary / emblem<br>/ trophy) |
| +0x28 | `int` | `m_nTree` | "tree" (expand /<br>collapse / fixed) |
| +0x30 | `CStringA` | `m_strCategoryTag` | "categoryTag" |
| +0x38 | `CStringA` | `m_strContentsTag` | "contentsTag" |
| +0x40 | `CStringW` | `m_strEventFilter` | "eventFilter" |
| +0x48 | `ATL::CAtlArray<`<br>`MS2Ptr<`<br>`CAchieveCategory> >` | `m_aChildren` | "child" rows |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CAchieveCategory` | `0x14093e570` | `virtual`<br>`~CAchieveCategory()` |

### Vftable `0x142dad018` · subobject +0x0 · 1 slots

COL `0x143252720` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140940f90` | `CAchieveCategory::~CAchieveCategory` | yes |

### Vftable `0x142dad028` · subobject +0x18 · 1 slots

COL `0x143252820` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140940eb0` | `CAchieveCategory::~CAchieveCategory` | yes |

Vftable symbol(s): `??_7CAchieveCategory@@6BCPtred@@@`, `??_7CAchieveCategory@@6B?$CValidData@VCAchieveCategory@@@@@`

## CAchieveManager

**class** · size 0x48 (pin) · bases `TSingleton<CAchieveManager>` (source) · vftable `0x142dac0f0` · source `src/ms2/client/ms2/achievemanager.h:42` · status partial

RTTI `CAchieveManager` · TD `0x143a67d08` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // achievemanager.h - CAchieveManager (RTTI): the client's achievement list (id -> CAchieve) with the packet handler and the

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CAchieveManager>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `Map` | `m_map` | id -> achievement (ATL red-black tree) |
| +0x38 | `Unk_AchieveTab` | `m_tally` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CAchieveManager` | `0x140935c90` | `virtual ~CAchieveManager(`<br>`)` |

### Vftable `0x142dac0f0` · subobject +0x0 · 1 slots

COL `0x1432523c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409394d0` | `CAchieveManager::~CAchieveManager` | yes |

Vftable symbol(s): `??_7CAchieveManager@@6B@`

## CAchieveUIData

**class** · size 0x48 (pin) · bases `CPtred`, `CValidData<CAchieveUIData>` (source) · vftable `0x142dacfe8` (base subobject) · source `src/ms2/client/ms2/achievemanager.h:89` · status partial

RTTI `CAchieveUIData` · TD `0x143a67dc0` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // One row of achieveDescription.xml (RTTI CAchieveUIData, 0x48 bytes; CValidData<CAchieveUIData> at +0x18).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CAchieveUIData>` | 24 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` |  |
| +0x20 | `int` | `m_nId` | "id" |
| +0x28 | `CStringW` | `m_strDesc` | "desc" |
| +0x30 | `CStringW` | `m_strComplete` | "complete" |
| +0x38 | `CStringW` | `m_strManualDesc` | "manualDesc" |
| +0x40 | `CStringW` | `m_strManualComplete` | "manualComplete" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CAchieveUIData` | `0x14093ae90` | `virtual ~CAchieveUIData(`<br>`)` |

### Vftable `0x142dacfe8` · subobject +0x0 · 1 slots

COL `0x143252550` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140940fd0` | `CAchieveUIData::~CAchieveUIData` | yes |

### Vftable `0x142dacff8` · subobject +0x18 · 1 slots

COL `0x143252650` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140940ebc` | `CAchieveUIData::~CAchieveUIData` | yes |

Vftable symbol(s): `??_7CAchieveUIData@@6BCPtred@@@`, `??_7CAchieveUIData@@6B?$CValidData@VCAchieveUIData@@@@@`

*Nested types:* `SpecialRewardDesc`

## CActionCameraData

**class** · size 0x38 (pin) · bases `CCacheData` (source) · vftable `0x142dad1e8` · source `src/ms2/client/ms2/actioncameradata.h:22` · status partial

RTTI `CActionCameraData` · TD `0x143a67e90` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // actioncameradata.h - CActionCameraData (RTTI CActionCameraData, 0x38 bytes, CCacheData-derived): one Camera/<name>.xml

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CCacheData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `ActionCameraInfo` | `m_info` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CActionCameraData` | `0x140943700` | `virtual`<br>`~CActionCameraData()` |

### Vftable `0x142dad1e8` · subobject +0x0 · 1 slots

COL `0x143252870` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140944070` | `CActionCameraData::~CActionCameraData` | yes |

Vftable symbol(s): `??_7CActionCameraData@@6B@`

## CActionCameraMode

**class** · size 0x80 (pin) · bases `CCameraMode` (source) · vftable `0x142dad3e0` · source `src/ms2/client/ms2/actioncameramode.h:12` · status full

RTTI `CActionCameraMode` · TD `0x143a67eb8` · 1 RTTI vftables, 37 slots · 37 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CCameraMode` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x78 | `float` | `m_78` | (never set) |
| +0x7c | `float` | `m_fTime` | time since the mode started |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CActionCameraMode` | `0x140944fb0` | `virtual`<br>`~CActionCameraMode()` |
| 6 | own | `vfunc_6` | `0x140944fe0` | `virtual void vfunc_6(`<br>`int n)` |
| 7 | own | `vfunc_7` | `0x140945030` | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | `0x140945060` | `virtual void vfunc_8(`<br>`double fTime)` |
| 9 | own | `vfunc_9` | `0x140945450` | `virtual void vfunc_9()` |
| 26 | own | `vfunc_26` | `0x140945470` | `virtual Vector3`<br>`vfunc_26()` |
| 28 | own | `vfunc_28` | `0x140945460` | `virtual int vfunc_28()` |

### Vftable `0x142dad3e0` · subobject +0x0 · 37 slots

COL `0x1432528f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140947820` | `CActionCameraMode::~CActionCameraMode` | yes |
| 1 | `0x140947890` | `CActionCameraMode::vfunc_1` | - |
| 2 | `0x140947920` | `CActionCameraMode::vfunc_2` | - |
| 3 | `0x140afd570` | `CCameraMode::vfunc_3` | yes |
| 4 | `0x140afd5d0` | `CCameraMode::vfunc_4` | yes |
| 5 | `0x140afd630` | `CCameraMode::vfunc_5` | yes |
| 6 | `0x140944fe0` | `CActionCameraMode::vfunc_6` | yes |
| 7 | `0x140945030` | `CActionCameraMode::vfunc_7` | yes |
| 8 | `0x140945060` | `CActionCameraMode::vfunc_8` | yes |
| 9 | `0x140945450` | `CActionCameraMode::vfunc_9` | yes |
| 10 | `0x140afd780` | `CCameraMode::vfunc_10` | yes |
| 11 | `0x140afd790` | `CCameraMode::vfunc_11` | yes |
| 12 | `0x140afd7f0` | `CCameraMode::vfunc_12` | yes |
| 13 | `0x140afd830` | `CCameraMode::vfunc_13` | yes |
| 14 | `0x140afd870` | `CCameraMode::vfunc_14` | yes |
| 15 | `0x140afd8a0` | `CCameraMode::vfunc_15` | yes |
| 16 | `0x140afd8c0` | `CCameraMode::vfunc_16` | yes |
| 17 | `0x140afd8f0` | `CCameraMode::vfunc_17` | yes |
| 18 | `0x140afd910` | `CCameraMode::vfunc_18` | yes |
| 19 | `0x140afd950` | `CCameraMode::vfunc_19` | yes |
| 20 | `0x140afd970` | `CCameraMode::vfunc_20` | yes |
| 21 | `0x140afd9a0` | `CCameraMode::vfunc_21` | yes |
| 22 | `0x140afd9d0` | `CCameraMode::vfunc_22` | yes |
| 23 | `0x140afd9e0` | `CCameraMode::vfunc_23` | yes |
| 24 | `0x140afd9f0` | `CCameraMode::vfunc_24` | yes |
| 25 | `0x140afda10` | `CCameraMode::vfunc_25` | yes |
| 26 | `0x140945470` | `CActionCameraMode::vfunc_26` | yes |
| 27 | `0x140afda50` | `CCameraMode::vfunc_27` | yes |
| 28 | `0x140945460` | `CActionCameraMode::vfunc_28` | yes |
| 29 | `0x140afda80` | `CCameraMode::vfunc_29` | yes |
| 30 | `0x140947930` | `CCameraMode::vfunc_30` | - |
| 31 | `0x140afe2c0` | `CCameraMode::vfunc_31` | yes |
| 32 | `0x140afe320` | `CCameraMode::vfunc_32` | yes |
| 33 | `0x140afe350` | `CCameraMode::vfunc_33` | yes |
| 34 | `0x1409478d0` | `CCameraMode::vfunc_34` | - |
| 35 | `0x140afe360` | `CCameraMode::vfunc_35` | yes |
| 36 | `0x140afe410` | `CCameraMode::vfunc_36` | yes |

Vftable symbol(s): `??_7CActionCameraMode@@6B@`

## CAdditionalEffectMeterData

**class** · size 0x58 (pin) · bases `CPtred` (source) · vftable `0x142eb83d8` · source `src/ms2/client/ms2/dpsmetersystem.h:87` · status full

RTTI `CAdditionalEffectMeterData` · TD `0x143a82ff0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `SYSTEMTIME` | `m_time` |  |
| +0x28 | `CStringW` | `m_strEvent` |  |
| +0x30 | `__int64` | `m_n30` |  |
| +0x38 | `int` | `m_nEffectId` |  |
| +0x3c | `short` | `m_nLevel` |  |
| +0x40 | `int` | `m_nCasterId` |  |
| +0x44 | `int` | `m_nTargetId` |  |
| +0x48 | `CStringW` | `m_strCaster` |  |
| +0x50 | `CStringW` | `m_strTarget` |  |

### Vftable `0x142eb83d8` · subobject +0x0 · 1 slots

COL `0x1432897e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141186680` | `CAdditionalEffectMeterData::`<br>`~CAdditionalEffectMeterData` | - |

Vftable symbol(s): `??_7CAdditionalEffectMeterData@@6B@`

## CAddressData

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142db1d30` · source `src/ms2/client/ms2/addresstable.h:42` · status partial

RTTI `CAddressData` · TD `0x143a688b8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nMapCode` | "mapcode" |
| +0x1c | `int` | `m_nBlockCode` | "blockCode" |
| +0x20 | `CStringW` | `m_strBlockName` | "blockNameKor" |
| +0x28 | `CStringW` | `m_strBlockModifier` | "blockModifierKor" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CAddressData` | `0x14097a020` | `virtual ~CAddressData()` |

### Vftable `0x142db1d30` · subobject +0x0 · 1 slots

COL `0x143253f18` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14097a270` | `CAddressData::~CAddressData` | yes |

Vftable symbol(s): `??_7CAddressData@@6B@`

## CAddressTable

**class** · size 0x8 (pin) · bases `CValidData<CAddressTable>` (source) · vftable `0x142db1d50` · source `src/ms2/client/ms2/addresstable.h:105` · status partial

RTTI `CAddressTable` · TD `0x143a68890` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CValidData<class`<br>`CAddressTable>` | 0 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CAddressTable` | `0x140978f80` | `virtual ~CAddressTable()` |

### Vftable `0x142db1d50` · subobject +0x0 · 1 slots

COL `0x143253f98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14097a2b0` | `CAddressTable::~CAddressTable` | yes |

Vftable symbol(s): `??_7CAddressTable@@6B@`

## CAfterImageEffect

**class** · size 0x98 (pin) · bases `CEffect` (source) · vftable `0x142db27b0` · source `src/ms2/client/ms2/afterimageitem.h:76` · status partial

RTTI `CAfterImageEffect` · TD `0x143a68b90` · 1 RTTI vftables, 13 slots · flags: rtti-vftables

> // 0x98 bytes; the runtime effect. vftable 0x142ee..., dtor 0x14097d100, ??_G 0x14097fec0. RTTI "CAfterImageEffect".

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CEffect` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `Unk_AfterImageRef` | `m_kParam` |  |
| +0x40 | `int` | `m_nTarget` | the owner's id |
| +0x48 | `NiAVObjectPtr` | `m_spTarget` | the owner's scene node |
| +0x50 | `std::vector<`<br>`AfterImageItemPtr>` | `m_vecItems` | live snapshots |
| +0x68 | `unsigned` | `m_nLastCapture` | tick count of the last<br>snapshot |
| +0x6c | `int` | `m_unk_6c` |  |
| +0x70 | `Unk_Rect4` | `m_rcScreen` | screen rect of the owner |
| +0x80 | `NiPoint3` | `m_kPos` | owner position at the<br>last capture |
| +0x8c | `float` | `m_fRadius` | bound radius |
| +0x90 | `bool` | `m_bPending` | a capture is wanted |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CAfterImageEffect` | `0x14097d100` | `virtual`<br>`~CAfterImageEffect()` |
| 3 | own | `vfunc_3` | `0x14097d160` | `virtual bool vfunc_3(`<br>`const CEffectParam*`<br>`pParam,`<br>`Unk_EffectTarget*`<br>`pTarget)` |
| 4 | own | `vfunc_4` | `0x14097d3b0` | `virtual void vfunc_4()` |
| 7 | own | `vfunc_7` | `0x14097d430` | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | `0x14097d4d0` | `virtual int vfunc_8(`<br>`void* p)` |
| 9 | own | `vfunc_9` | `0x14097d1e0` | `virtual bool vfunc_9()` |
| 10 | own | `vfunc_10` | `0x14097d4c0` | `virtual void vfunc_10(`<br>`bool b)` |
| 12 | own | `vfunc_12` | `0x140980370` | `virtual int vfunc_12()` |

### Vftable `0x142db27b0` · subobject +0x0 · 13 slots

COL `0x143254758` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14097fec0` | `CAfterImageEffect::~CAfterImageEffect` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x140980390` | `CAfterImageEffect::GetRTTI` | - |
| 3 | `0x14097d160` | `CAfterImageEffect::vfunc_3` | yes |
| 4 | `0x14097d3b0` | `CAfterImageEffect::vfunc_4` | yes |
| 5 | `0x14119f1b0` | `CEffect::vfunc_5` | yes |
| 6 | `0x14119f1d0` | `CEffect::vfunc_6` | yes |
| 7 | `0x14097d430` | `CAfterImageEffect::vfunc_7` | yes |
| 8 | `0x14097d4d0` | `CAfterImageEffect::vfunc_8` | yes |
| 9 | `0x14097d1e0` | `CAfterImageEffect::vfunc_9` | yes |
| 10 | `0x14097d4c0` | `CAfterImageEffect::vfunc_10` | yes |
| 11 | `0x14119f300` | `CEffect::vfunc_11` | yes |
| 12 | `0x140980370` | `CAfterImageEffect::vfunc_12` | yes |

Vftable symbol(s): `??_7CAfterImageEffect@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/addresstable.cpp:69`

## CAfterImageEffectManager

**class** · size 0x38 (pin) · bases `TSingleton<CAfterImageEffectManager>` (source) · vftable `0x142db2cf8` · source `src/ms2/client/ms2/afterimageitem.h:136` · status partial

RTTI `CAfterImageEffectManager` · TD `0x143a68bd8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CAfterImageEffectManager>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `RenderedTextureClickPtr` | `m_spClick` |  |
| +0x10 | `std::set<`<br>`NiDynamicTexturePtr>` | `m_setTextures` | free textures |
| +0x20 | `std::set<CEffectPtr>` | `m_setEffects` | registered effects |
| +0x30 | `CEffectPtr` | `m_spCurrent` | the effect being captured |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CAfterImageEffectManager` | `0x140981d50` | `virtual`<br>`~CAfterImageEffectManager(`<br>`)` |

### Vftable `0x142db2cf8` · subobject +0x0 · 1 slots

COL `0x143254848` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140984fd0` | `CAfterImageEffectManager::`<br>`~CAfterImageEffectManager` | yes |

Vftable symbol(s): `??_7CAfterImageEffectManager@@6B@`

## CAfterImageEffectParam

**class** · size 0x70 (scan) · bases `CEffectParam` (source) · vftable `0x142db2dd8` · source `src/ms2/client/ms2/afterimageeffectparam.h:37` · status partial

RTTI `CAfterImageEffectParam` · TD `0x143a68c48` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CEffectParam` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x48 | `int` | `m_nImageSize` | "imageSize" (0x100) |
| +0x4c | `bool` | `m_bLightenMode` | "lightenMode" (true) |
| +0x50 | `Unk_AfterImageColor` | `m_kColor` | "color" (white) |
| +0x60 | `unsigned` | `m_nTimeInterval` | "timeInterval" seconds *<br>1000 (250 default) |
| +0x64 | `float` | `m_fMoveInterval` | "moveInterval" (100.0) |
| +0x68 | `unsigned` | `m_nTimeLife` | "timeLife" seconds * 1000<br>(1000) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CAfterImageEffectParam` | `0x1409874f0` | `virtual`<br>`~CAfterImageEffectParam(`<br>`)` |
| 1 | own | `vfunc_1` | `0x140987520` | `virtual void vfunc_1(`<br>`Unk_140165cf0* pNode)` |
| 6 | own | `vfunc_6` | `0x140987740` | `virtual CEffectPtr`<br>`vfunc_6()` |

### Vftable `0x142db2dd8` · subobject +0x0 · 8 slots

COL `0x143254940` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140987990` | `CAfterImageEffectParam::`<br>`~CAfterImageEffectParam` | yes |
| 1 | `0x140987520` | `CAfterImageEffectParam::vfunc_1` | yes |
| 2 | `0x1411a03d0` | `CEffectParam::vfunc_2` | yes |
| 3 | `0x14119e920` | `CEffectParam::vfunc_3` | yes |
| 4 | `0x14119e930` | `CEffectParam::vfunc_4` | yes |
| 5 | `0x1411a0480` | `CEffectParam::vfunc_5` | yes |
| 6 | `0x140987740` | `CAfterImageEffectParam::vfunc_6` | yes |
| 7 | `0x14119e940` | `CEffectParam::vfunc_7` | yes |

Vftable symbol(s): `??_7CAfterImageEffectParam@@6B@`

## CAlphaAnimation

**class** · size 0x30 (pin) · bases `NiRefObject` (source) · vftable `0x142db4298` · source `src/ms2/client/ms2/alphaanimation.h:140` · status partial

RTTI `CAlphaAnimation` · TD `0x143a68f50` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `float` | `m_fEndTime` |  |
| +0x18 | `NiAVObjectPtr` | `m_spTarget` |  |
| +0x20 | `AlphaTourControllerPtr` | `m_spController` |  |
| +0x28 | `egf::EntityID` | `m_idOwner` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CAlphaAnimation` | - | `virtual ~CAlphaAnimation()` |
| 2 | own | `vfunc_2` | - | `virtual bool vfunc_2()` |

### Vftable `0x142db4298` · subobject +0x0 · 3 slots

COL `0x143255310` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14098d360` | `CAlphaAnimation::~CAlphaAnimation` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x14098b110` | `CAlphaAnimation::vfunc_2` | yes |

Vftable symbol(s): `??_7CAlphaAnimation@@6B@`

## Camera

**class** · size 0x18 (pin) · bases `efd::IBase` (source) · vftable `0x142dd5a70` · source `src/ms2/client/ms2/camera.h:52` · status partial

RTTI `Camera` · TD `0x143a6c768` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x0c | `int` | `m_c` |  |
| +0x10 | `egf::Entity*` | `m_10` | (the camera entity) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~Camera` | `0x140ae79b0` | `virtual ~Camera()` |

### Vftable `0x142dd5a70` · subobject +0x0 · 9 slots

COL `0x14325d9c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ae7b40` | `Camera::DeleteThis` | - |
| 1 | `0x140ae7bc0` | `Camera::IncRefCount` | - |
| 2 | `0x140ae7b00` | `Camera::DecRefCount` | - |
| 3 | `0x140ae7ba0` | `Camera::GetRefCount` | - |
| 4 | `0x140ae7c90` | `Camera::TypeCast` | - |
| 5 | `0x140ae7c40` | `Camera::TypeCast` | - |
| 6 | `0x140ae7b90` | `Camera::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x140ae7a40` | `Camera::~Camera` | yes |

Vftable symbol(s): `??_7Camera@@6B@`, `??_7Camera@fl_media@ClassTraits@AS3@GFx@Scaleform@@6B@`, `??_7Camera@fl_media@Classes@AS3@GFx@Scaleform@@6B@`

## CameraMgr

**class** · size 0x330 (pin) · bases `TSingleton<CameraMgr>` (source) · vftable `0x142dd6980` · source `src/ms2/client/ms2/camera.h:159` · status partial

RTTI `CameraMgr` · TD `0x143a6c840` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CameraMgr>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `int` | `m_bFlyBy` |  |
| +0x0c | `Unk_CameraSetting` | `m_setting` |  |
| +0x34 | `Unk_CameraFlyBy` | `m_flyBy` |  |
| +0xb4 | `int` | `m_nPendingMode` |  |
| +0xb8 | `std::map<egf::EntityID,`<br>`Unk_CameraSetting>` | `m_savedSettings` |  |
| +0xc8 | `Unk_NiPoint3` | `m_c8` |  |
| +0xd4 | `Unk_NiPoint3` | `m_d4` |  |
| +0xe0 | `Unk_CameraSetting` | `m_homeSetting` |  |
| +0x108 | `int` | `m_108` |  |
| +0x110 | `Camera*` | `m_pCamera` |  |
| +0x118 | `MS2Ptr<CCameraMode>` | `m_spMode` |  |
| +0x128 | `MS2Ptr<CCameraMode>` | `m_spTargetMode` |  |
| +0x138 | `Vector3` | `m_ptMove` |  |
| +0x144 | `NiFrustumPlanes` | `m_frustumPlanes` |  |
| +0x1a8 | `int` | `m_1a8` |  |
| +0x1ac | `int` | `m_1ac` |  |
| +0x1b0 | `int` | `m_1b0` |  |
| +0x1b4 | `int` | `m_1b4` |  |
| +0x1b8 | `int` | `m_1b8` |  |
| +0x1c0 | `Unk_CameraTargetEntity*` | `m_pTarget` |  |
| +0x1c8 | `efd::SmartPointer<GameObject>` | `m_spTargetObject` |  |
| +0x1d0 | `int` | `m_1d0` |  |
| +0x1d8 | `Unk_CameraEffectState` | `m_effect` |  |
| +0x240 | `int` | `m_240` |  |
| +0x244 | `int` | `m_244` |  |
| +0x248 | `int` | `m_248` |  |
| +0x24c | `bool` | `m_24c` |  |
| +0x250 | `Unk_CameraSetting` | `m_savedSetting` |  |
| +0x278 | `float` | `m_278` |  |
| +0x27c | `bool` | `m_27c` |  |
| +0x280 | `std::map<DWORD, std::vector<`<br>`Unk_CameraSetup>>` | `m_setups` |  |
| +0x290 | `std::map<DWORD, DWORD>` | `m_290` |  |
| +0x2a0 | `MS2Ptr<CMapCameraData>` | `m_spMapCameraData` |  |
| +0x2b0 | `Unk_EntityCameraSetupMap` | `m_entitySetups` |  |
| +0x2e0 | `CCacheData` | `m_testCache` |  |
| +0x308 | `CCacheData` | `m_mapCache` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CameraMgr` | `0x140ae9db0` | `virtual ~CameraMgr()` |

### Vftable `0x142dd6980` · subobject +0x0 · 1 slots

COL `0x14325dc58` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140af7b60` | `CameraMgr::~CameraMgr` | yes |

Vftable symbol(s): `??_7CameraMgr@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/guideaction.cpp:129`

## CAnimationCallbackItem

**class** · size 0x40 (pin) · bases `CPtred` (source) · vftable `0x142db4d20` · source `src/ms2/client/ms2/animationcallbackmanager.h:49` · status full

RTTI `CAnimationCallbackItem` · TD `0x143a69118` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // RTTI CAnimationCallbackItem, 0x40 bytes, CPtred (0x18) + CAtlArray<CString> at +0x18 + the height at +0x38.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `ATL::CAtlArray<CString>` | `m_texts` | key texts to register as<br>TEXT_KEY_EVENT |
| +0x38 | `float` | `m_fHeight` | "HeightFromGround_<f>" (0 =<br>unset) |
| - | `int` | `m_pad_3c` |  |

### Vftable `0x142db4d20` · subobject +0x0 · 1 slots

COL `0x143255730` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409990f0` | `CAnimationCallbackItem::`<br>`~CAnimationCallbackItem` | - |

Vftable symbol(s): `??_7CAnimationCallbackItem@@6B@`

## CAnimationManager

**class** · size 0xa0 (pin) · bases `CPtred` (source) · vftable `0x142db53e0` · source `src/ms2/client/ms2/animationmanager.h:19` · status partial

RTTI `CAnimationManager` · TD `0x143a691b8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // animationmanager.h - CAnimationManager (RTTI "CAnimationManager", 0xa0 bytes, base CPtred, vftable 0x142db53e0 with

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `GameObject*` | `m_pOwner` |  |
| +0x20 | `Unk_AnimTable` | `m_table` |  |
| +0x70 | `Unk_AnimSvc*` | `m_pModelCache` | = FUN_141b6f910() |
| +0x78 | `Unk_AnimRef` | `m_78` |  |
| +0x98 | `float` | `m_fScale98` | = 1.0 |
| +0x9c | `int` | `m_pad_9c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CAnimationManager` | `0x14099dc80` | `virtual`<br>`~CAnimationManager()` |

### Vftable `0x142db53e0` · subobject +0x0 · 1 slots

COL `0x1432559a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409a15e0` | `CAnimationManager::~CAnimationManager` | yes |

Vftable symbol(s): `??_7CAnimationManager@@6B@`

## CAntiHackManager

**class** · size 0x8 (pin) · bases `TSingleton<CAntiHackManager>` (source) · vftable `0x142db5538` · source `src/ms2/client/ms2/antihackmanager.cpp:51` · status partial

RTTI `CAntiHackManager` · TD `0x143a691e0` · 1 RTTI vftables, 1 slots · flags: unit-local-view, no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CAntiHackManager>` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CAntiHackManager` | - | `virtual ~CAntiHackManager()` |

### Vftable `0x142db5538` · subobject +0x0 · 1 slots

COL `0x143255a20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409a3680` | `CAntiHackManager::~CAntiHackManager` | yes |

Vftable symbol(s): `??_7CAntiHackManager@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/ms2clientplatformbase.cpp:89`, `src/ms2/placeholder/cantihackmanager.h:8`

## CArcController

**class** · size 0x68 (pin) · bases `NiRefObject` (source) · vftable `0x142db5bf0` · source `src/ms2/client/ms2/arccontroller.h:29` · status full

RTTI `CArcController` · TD `0x143a694c8` · 1 RTTI vftables, 3 slots · 3 recovered slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const NiRTTI` | `ms_RTTI` |  |
| +0x10 | `Unk_ArcFlight` | `m_arc` |  |
| +0x48 | `float` | `m_elapsed` |  |
| +0x4c | `Vector3` | `m_offset` | offset from the origin |
| +0x58 | `bool` | `m_bRising` |  |
| +0x5c | `Vector3` | `m_position` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CArcController` | `0x1409ab180` | `virtual ~CArcController(`<br>`)` |
| 2 | own | `GetRTTI` | `0x1409ab690` | `virtual const NiRTTI*`<br>`GetRTTI() const` |

### Vftable `0x142db5bf0` · subobject +0x0 · 3 slots

COL `0x143256140` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409ab630` | `CArcController::~CArcController` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x1409ab690` | `CArcController::GetRTTI` | yes |

Vftable symbol(s): `??_7CArcController@@6B@`

## CArcMotionController

**class** · size 0xa8 (pin) · bases `CMotionController` (source) · vftable `0x142f19b50` · source `src/ms2/client/ms2/motioncontroller.h:75` · status partial

RTTI `CArcMotionController` · TD `0x143a8b940` · 1 RTTI vftables, 7 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CMotionController` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const NiRTTI` | `ms_RTTI` |  |
| +0x58 | `Vector3` | `m_kHeading` | last step direction |
| +0x64 | `Vector3` | `m_kStartPos` | actor position when armed |
| +0x70 | `Vector3` | `m_kEndPos` | destination |
| - | `int` | `m_nPad7c` |  |
| +0x80 | `double` | `m_dDuration` |  |
| +0x88 | `double` | `m_dElapsed` |  |
| +0x90 | `Vector3` | `m_kCtrlPos` | bezier control point |
| +0x9c | `float` | `m_fCtrlWeight` |  |
| +0xa0 | `float` | `m_fCtrlHeight` | added to the control point's z |
| +0xa4 | `float` | `m_fSpeedLimit` | bezier length |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x141489960` | `virtual const NiRTTI* vfunc_1()` |
| 2 | own | `vfunc_2` | `0x141488520` | `virtual int vfunc_2(`<br>`Unk_MotionData* pData, PCBase*`<br>`pTarget)` |
| 3 | own | `vfunc_3` | `0x141488b40` | `virtual Vector3 vfunc_3()` |
| 4 | own | `vfunc_4` | `0x141488b80` | `virtual int vfunc_4()` |
| 5 | own | `vfunc_5` | `0x141488ba0` | `virtual bool vfunc_5(double fTime)` |

### Vftable `0x142f19b50` · subobject +0x0 · 7 slots

COL `0x14329c360` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414898c0` | `CArcMotionController::~CArcMotionController` | - |
| 1 | `0x141489960` | `CArcMotionController::vfunc_1` | yes |
| 2 | `0x141488520` | `CArcMotionController::vfunc_2` | yes |
| 3 | `0x141488b40` | `CArcMotionController::vfunc_3` | yes |
| 4 | `0x141488b80` | `CArcMotionController::vfunc_4` | yes |
| 5 | `0x141488ba0` | `CArcMotionController::vfunc_5` | yes |
| 6 | `0x141488470` | `CMotionController::vfunc_6` | yes |

Vftable symbol(s): `??_7CArcMotionController@@6B@`

## CArrowFillTargetContext

**class** · size 0xa8 (pin) · bases `CPtred` (source) · vftable `0x142f16de8` · source `src/ms2/client/ms2/magicdata.h:260` · status partial

RTTI `CArrowFillTargetContext` · TD `0x143a8b1d0` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `Unk_MagicTagPtr` | `m_spOwner` |  |
| - | `void*` | `m_p28` |  |
| +0x30 | `ATL::CAtlArray<efd::`<br>`SmartPointer<GameObject>`<br>`>` | `m_arr30` | the picked objects<br>(StateSkill appends them) |
| +0x50 | `Vector3` | `m_ptFrom` |  |
| +0x5c | `Vector3` | `m_ptTo` |  |
| +0x68 | `Unk_NiMatrix3` | `m_matAim` |  |
| - | `int` | `m_n8C` |  |
| +0x90 | `Unk_MagicValPtr` | `m_spVal` |  |
| - | `int` | `m_nA0` |  |
| - | `int` | `m_nA4` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CArrowFillTargetContext` | `0x141468d30` | `virtual`<br>`~CArrowFillTargetContext(`<br>`) = default` |

### Vftable `0x142f16de8` · subobject +0x0 · 1 slots

COL `0x14329b1a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141469430` | `CArrowFillTargetContext::`<br>`~CArrowFillTargetContext` | yes |

Vftable symbol(s): `??_7CArrowFillTargetContext@@6B@`

## CashBannerInfo

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142ea20b8` · source `src/ms2/client/ms2/uicashshopdialog.h:33` · status full

RTTI `CashBannerInfo` · TD `0x143a81ae0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CString` | `m_strImage` | the image name of the record |
| +0x20 | `CString` | `m_strPath` | the resolved banner path |
| +0x28 | `CString` | `m_strType` | "url" / "product" |
| +0x30 | `CString` | `m_strValue` | the url or the product id |

### Vftable `0x142ea20b8` · subobject +0x0 · 1 slots

COL `0x143285d58` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14103c3e0` | `CashBannerInfo::~CashBannerInfo` | - |

Vftable symbol(s): `??_7CashBannerInfo@@6B@`

## CashInventoryBag

**class** · size 0x90 (pin) · bases `DragSlotBag` (source) · vftable `0x142dd80f8` · source `src/ms2/client/ms2/cashinventorybag.h:16` · status full

RTTI `CashInventoryBag` · TD `0x143a6cb58` · 1 RTTI vftables, 17 slots · 17 recovered slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `DragSlotBag` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `NotifyContext::`<br>`BindData` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x88 | `int` | `m_nType` |  |
| - | `int` | `m_pad_8c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CashInventoryBag` | `0x140b05720` | `virtual`<br>`~CashInventoryBag()` |
| 15 | own | `vfunc_15` | `0x140b05750` | `virtual CString`<br>`vfunc_15(int nIndex)` |
| 16 | own | `vfunc_16` | `0x140b057a0` | `virtual DragSlot*`<br>`vfunc_16(int nIndex)` |

### Vftable `0x142dd80f8` · subobject +0x0 · 17 slots

COL `0x14325e538` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b05b70` | `CashInventoryBag::~CashInventoryBag` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x140b05bd0` | `CashInventoryBag::GetClassDesc` | - |
| 3 | `0x140b05c80` | `CashInventoryBag::TypeCast` | - |
| 4 | `0x140b05cd0` | `CashInventoryBag::TypeCast` | - |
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
| 15 | `0x140b05750` | `CashInventoryBag::vfunc_15` | yes |
| 16 | `0x140b057a0` | `CashInventoryBag::vfunc_16` | yes |

Vftable symbol(s): `??_7CashInventoryBag@@6B@`

## CashInventorySlot

**class** · size 0xa8 (pin) · bases `MS2DragSlot` (source) · vftable `0x142dd8b58` (base subobject) · source `src/ms2/client/ms2/cashinventorybag.h:38` · status full

RTTI `CashInventorySlot` · TD `0x143a6cca0` · 2 RTTI vftables, 27 slots · 26 recovered slots · flags: vtable-base-only, rtti-vftables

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
| +0x90 | `int` | `m_nProductId` | CCashInventoryProduct::m_n1c |
| +0x94 | `int` | `m_nType` |  |
| +0x98 | `MS2Ptr<CItem>` | `m_spItem` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | `0x140b0d0a0` | `virtual int vfunc_0(`<br>`void* p)` |
| 1 | own | `~CashInventorySlot` | `0x140b0cf90` | `virtual`<br>`~CashInventorySlot()` |
| 8 | own | `vfunc_8` | `0x140b0d1a0` | `virtual int vfunc_8(`<br>`void* p)` |
| 13 | own | `vfunc_13` | `0x140b0d040` | `virtual int vfunc_13()` |
| 14 | own | `vfunc_14` | `0x140b0d070` | `virtual int vfunc_14()` |
| 18 | own | `vfunc_18` | `0x140b0d010` | `virtual int vfunc_18(`<br>`void* p)` |
| 25 | own | `vfunc_25` | `0x140b0d290` | `virtual MS2Ptr<CItem>`<br>`vfunc_25()` |

### Vftable `0x142dd8b58` · subobject +0x0 · 26 slots

COL `0x14325e748` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b0dad0` | `CashInventorySlot::~CashInventorySlot` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x140b0db30` | `CashInventorySlot::GetClassDesc` | - |
| 3 | `0x140b0dba0` | `CashInventorySlot::TypeCast` | - |
| 4 | `0x140b0dbf0` | `CashInventorySlot::TypeCast` | - |
| 5 | `0x1422cc4c0` | `DragSlot::vfunc_5` | - |
| 6 | `0x1422c8d70` | `NotifyContext::BindData::vfunc_6` | - |
| 7 | `0x1422cc660` | `DragSlot::vfunc_7` | - |
| 8 | `0x140b0d1a0` | `CashInventorySlot::vfunc_8` | yes |
| 9 | `0x1422c8dd0` | `NotifyContext::BindData::vfunc_9` | - |
| 10 | `0x1422cc430` | `DragSlot::vfunc_10` | - |
| 11 | `0x1422cc460` | `DragSlot::vfunc_11` | - |
| 12 | `0x1422cc490` | `DragSlot::vfunc_12` | - |
| 13 | `0x140b0d040` | `CashInventorySlot::vfunc_13` | yes |
| 14 | `0x140b0d070` | `CashInventorySlot::vfunc_14` | yes |
| 15 | `0x1422cc560` | `DragSlot::vfunc_15` | - |
| 16 | `0x140a7bbd0` | `MS2DragSlot::vfunc_16` | yes |
| 17 | `0x1422cc5c0` | `DragSlot::vfunc_17` | - |
| 18 | `0x140b0d010` | `CashInventorySlot::vfunc_18` | yes |
| 19 | `0x140a7bcc0` | `MS2DragSlot::vfunc_19` | yes |
| 20 | `0x1422cc620` | `DragSlot::vfunc_20` | - |
| 21 | `0x1422cc640` | `DragSlot::vfunc_21` | - |
| 22 | `0x1422cc6b0` | `DragSlot::vfunc_22` | - |
| 23 | `0x1422cc700` | `DragSlot::vfunc_23` | - |
| 24 | `0x1422cc720` | `DragSlot::vfunc_24` | - |
| 25 | `0x140b0d290` | `CashInventorySlot::vfunc_25` | yes |

### Vftable `0x142dd8c30` · subobject +0x78 · 1 slots

COL `0x14325e7f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b0d0a0` | `CashInventorySlot::vfunc_0` | yes |

Vftable symbol(s): `??_7CashInventorySlot@@6BBindData@NotifyContext@@@`, `??_7CashInventorySlot@@6BITooltip@@@`

## CAutoActionPricePackage

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142d95210` · source `src/ms2/client/ms2/smartpushtable.h:35` · status full

RTTI `CAutoActionPricePackage` · TD `0x143a65790` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // One <package> row of AutoActionPricePackage.xml. RTTI CAutoActionPricePackage, 0x38 bytes, base CPtred.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CStringW` | `m_strContent` | "content" |
| +0x20 | `unsigned` | `m_nId` | "id" |
| +0x24 | `unsigned` | `m_nDuration` | "duration" (minutes) |
| +0x28 | `__int64` | `m_nMerat` | "merat" |
| +0x30 | `__int64` | `m_nMeso` | "meso" |

### Vftable `0x142d95210` · subobject +0x0 · 1 slots

COL `0x14324c308` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140812790` | `CAutoActionPricePackage::`<br>`~CAutoActionPricePackage` | - |

Vftable symbol(s): `??_7CAutoActionPricePackage@@6B@`

## CAutoFindTaxiStation

**class** · size 0x18 (pin) · bases `TSingleton<CAutoFindTaxiStation>` (source) · vftable `0x142dbfb98` · source `src/ms2/client/ms2/autofindtaxistation.h:11` · status partial

RTTI `CAutoFindTaxiStation` · TD `0x143a69e18` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CAutoFindTaxiStation>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `int` | `m_nActive` |  |
| +0x0c | `int` | `m_nDone` |  |
| +0x10 | `int` | `m_nPaused` |  |
| +0x14 | `int` | `m_nPending` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CAutoFindTaxiStation` | `0x1409f1210` | `virtual`<br>`~CAutoFindTaxiStation(`<br>`)` |

### Vftable `0x142dbfb98` · subobject +0x0 · 1 slots

COL `0x143257590` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409f22d0` | `CAutoFindTaxiStation::~CAutoFindTaxiStation` | yes |

Vftable symbol(s): `??_7CAutoFindTaxiStation@@6B@`

## CAvatarPackageEquip

**class** · size 0x60 (pin) · bases `CPtred` (source) · vftable `0x142f92860` · source `src/ms2/client/ms2/uiavatarbase.h:47` · status full

RTTI `CAvatarPackageEquip` · TD `0x143a98210` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `ATL::CAtlMap<Unk_InventoryEquipSlot,`<br>`MS2Ptr<CItem> >` | `m_mapItems` |  |

### Vftable `0x142f92860` · subobject +0x0 · 1 slots

COL `0x1432bd188` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418c18c0` | `CAvatarPackageEquip::~CAvatarPackageEquip` | - |

Vftable symbol(s): `??_7CAvatarPackageEquip@@6B@`

## CBaseOption

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142dc19a0` · source `src/ms2/client/ms2/baseoption.h:12` · status partial

RTTI `CBaseOption` · TD `0x143a6a230` · 1 RTTI vftables, 15 slots · flags: offsets-incomplete, rtti-vftables

> // baseoption.h - CBaseOption (RTTI .?AVCBaseOption@@): base of the game-option rows (CGameOptionAccount,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nPending` | a change arrived before the option was active |
| +0x1c | `int` | `m_nActive` |  |
| +0x20 | `int` | `m_nId` |  |
| +0x24 | `int` | `m_nType` |  |
| +0x28 | `bool` | `m_bEnabled` |  |
| - | `bool` | `m_pad_29` |  |
| - | `short` | `m_pad_2a` |  |
| - | `int` | `m_pad_2c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CBaseOption` | `0x140a02b40` | `virtual ~CBaseOption()` |
| 1 | own | `GetTypeName` | - | `virtual CString GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3(int n)` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4(int n)` |
| 5 | own | `vfunc_5` | - | `virtual int vfunc_5(const`<br>`char* pszName, void* pArg, int`<br>`nArg)` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual int vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13()` |
| 14 | own | `vfunc_14` | - | `virtual int vfunc_14()` |

### Vftable `0x142dc19a0` · subobject +0x0 · 15 slots

COL `0x1432580c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a02f00` | `CBaseOption::~CBaseOption` | yes |
| 1 | `0x140a02b70` | `CBaseOption::GetTypeName` | yes |
| 2 | `0x140a02bc0` | `CBaseOption::vfunc_2` | yes |
| 3 | `0x140a02c10` | `CBaseOption::vfunc_3` | yes |
| 4 | `0x140a02c60` | `CBaseOption::vfunc_4` | yes |
| 5 | `0x140a02ca0` | `CBaseOption::vfunc_5` | yes |
| 6 | `0x140a02cc0` | `CBaseOption::vfunc_6` | yes |
| 7 | `0x140a02cd0` | `CBaseOption::vfunc_7` | yes |
| 8 | `0x140a02ce0` | `CBaseOption::vfunc_8` | yes |
| 9 | `0x140a02cf0` | `CBaseOption::vfunc_9` | yes |
| 10 | `0x140a02d00` | `CBaseOption::vfunc_10` | yes |
| 11 | `0x140a02d30` | `CBaseOption::vfunc_11` | yes |
| 12 | `0x140a02d40` | `CBaseOption::vfunc_12` | yes |
| 13 | `0x140a02d50` | `CBaseOption::vfunc_13` | yes |
| 14 | `0x140a02d60` | `CBaseOption::vfunc_14` | yes |

Vftable symbol(s): `??_7CBaseOption@@6B@`

## CBattleRecord

**class** · size 0x60 (pin) · bases `CPtred` (source) · vftable `0x142dc2160` · source `src/ms2/client/ms2/battlerecordmanager.h:28` · status partial

RTTI `CBattleRecord` · TD `0x143a6a258` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `id` |  |
| +0x20 | `__int64` | `counts[8]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CBattleRecord` | - | `virtual ~CBattleRecord()` |

### Vftable `0x142dc2160` · subobject +0x0 · 1 slots

COL `0x143258140` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a05c90` | `CBattleRecord::~CBattleRecord` | yes |

Vftable symbol(s): `??_7CBattleRecord@@6B@`

## CBattleRecordGroup

**class** · size 0x80 (pin) · bases `CPtred` (source) · vftable `0x142dc2170` · source `src/ms2/client/ms2/battlerecordmanager.h:38` · status partial

RTTI `CBattleRecordGroup` · TD `0x143a6a280` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `active` |  |
| - | `unsigned` | `start` |  |
| +0x20 | `ATL::CAtlMap<__int64,Ptr>` | `records` |  |
| +0x68 | `int` | `type` |  |
| +0x70 | `ATL::CAtlFile` | `file` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CBattleRecordGroup` | - | `virtual ~CBattleRecordGroup(`<br>`)` |

### Vftable `0x142dc2170` · subobject +0x0 · 1 slots

COL `0x1432581c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a05cd0` | `CBattleRecordGroup::~CBattleRecordGroup` | yes |

Vftable symbol(s): `??_7CBattleRecordGroup@@6B@`

## CBattleRecordManager

**class** · size 0x38 (pin) · bases `TSingleton<CBattleRecordManager>` (source) · vftable `0x142dc2190` · source `src/ms2/client/ms2/battlerecordmanager.h:55` · status partial

RTTI `CBattleRecordManager` · TD `0x143a6a2b0` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CBattleRecordManager>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Ptr` | `groups[3]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CBattleRecordManager` | - | `virtual`<br>`~CBattleRecordManager()` |

### Vftable `0x142dc2190` · subobject +0x0 · 1 slots

COL `0x143258240` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a05d10` | `CBattleRecordManager::~CBattleRecordManager` | yes |

Vftable symbol(s): `??_7CBattleRecordManager@@6B@`

## CBeamEffect

**class** · size 0x78 (pin) · bases `CEffect` (source) · vftable `0x142dc2980` · source `src/ms2/client/ms2/beameffect.h:32` · status full

RTTI `CBeamEffect` · TD `0x143a6a3a0` · 1 RTTI vftables, 13 slots · 13 recovered slots · flags: rtti-vftables

> // 0x78 bytes. vftable 13 slots. dtor 0x140a07280, ??_G 0x140a0ac50. RTTI "CBeamEffect" 0x143ab5bb8.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CEffect` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `NiPointer<CMesh>` | `m_spMesh` | "BeamEffect" |
| +0x38 | `efd::SmartPointer<`<br>`NiNode>` | `m_spRoot` | "Effect Root" EffectNode |
| +0x40 | `NiPointer<`<br>`NiTexturingProperty>` | `m_spTexProp` |  |
| +0x48 | `efd::SmartPointer<`<br>`NiNode>` | `m_spTarget` | node the effect follows<br>(resolved from the target<br>handle) |
| +0x50 | `float` | `m_fHalfWidth` | param width / 2 |
| +0x54 | `int` | `m_nQuality` | param quality (samples per<br>curve segment) |
| +0x58 | `int` | `m_nUVSets` | = 1 |
| +0x60 | `ATL::CAtlArray<`<br>`Vector3>*` | `m_pPoints` | the target's point list |
| +0x68 | `MS2Ptr<CBeamEffectParam>` | `m_spParam` | (pointer at +0x70) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CBeamEffect` | `0x140a07280` | `virtual ~CBeamEffect()` |
| 3 | own | `vfunc_3` | `0x140a07320` | `virtual bool vfunc_3(const`<br>`CEffectParam* pParam,`<br>`Unk_EffectTarget* pTarget)` |
| 4 | own | `vfunc_4` | `0x140a07f80` | `virtual void vfunc_4()` |
| 7 | own | `vfunc_7` | `0x140a08090` | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | `0x140a08150` | `virtual int vfunc_8(void* p)` |
| 9 | own | `vfunc_9` | `0x140a07ef0` | `virtual bool vfunc_9()` |
| 10 | own | `vfunc_10` | `0x140a080c0` | `virtual void vfunc_10(bool`<br>`bVisible)` |
| 12 | own | `vfunc_12` | `0x140a0afc0` | `virtual int vfunc_12()` |

### Vftable `0x142dc2980` · subobject +0x0 · 13 slots

COL `0x143258518` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a0ac50` | `CBeamEffect::~CBeamEffect` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x140a0b010` | `CBeamEffect::GetRTTI` | - |
| 3 | `0x140a07320` | `CBeamEffect::vfunc_3` | yes |
| 4 | `0x140a07f80` | `CBeamEffect::vfunc_4` | yes |
| 5 | `0x14119f1b0` | `CEffect::vfunc_5` | yes |
| 6 | `0x14119f1d0` | `CEffect::vfunc_6` | yes |
| 7 | `0x140a08090` | `CBeamEffect::vfunc_7` | yes |
| 8 | `0x140a08150` | `CBeamEffect::vfunc_8` | yes |
| 9 | `0x140a07ef0` | `CBeamEffect::vfunc_9` | yes |
| 10 | `0x140a080c0` | `CBeamEffect::vfunc_10` | yes |
| 11 | `0x14119f300` | `CEffect::vfunc_11` | yes |
| 12 | `0x140a0afc0` | `CBeamEffect::vfunc_12` | yes |

Vftable symbol(s): `??_7CBeamEffect@@6B@`

## CBeamEffectParam

**class** · size 0x88 (pin) · bases `CEffectParam` (source) · vftable `0x142dc2c70` · source `src/ms2/client/ms2/beameffectparam.h:48` · status partial

RTTI `CBeamEffectParam` · TD `0x143a6a3e8` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CEffectParam` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x48 | `float` | `m_fWidth` | "width" = 10 |
| +0x4c | `int` | `m_nQuality` | "quality" = 4 |
| +0x50 | `int` | `m_nAlphaMode` | "alphaMode": SWOOSH 0,<br>STANDARD 1, ADD 2 |
| +0x58 | `ATL::CAtlArray<`<br>`CString>` | `m_arrTexturePath` | "texturePath" (split<br>list) |
| +0x78 | `MS2Ptr<BeamInfo>` | `m_pBeamInfo` | (pointer at +0x80) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x140a0c3a0` | `virtual void vfunc_1(`<br>`Unk_140165cf0* pNode)` |
| 6 | own | `vfunc_6` | `0x140a0c6d0` | `virtual CEffectPtr vfunc_6()` |

### Vftable `0x142dc2c70` · subobject +0x0 · 8 slots

COL `0x143258628` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a0ccf0` | `CBeamEffectParam::~CBeamEffectParam` | - |
| 1 | `0x140a0c3a0` | `CBeamEffectParam::vfunc_1` | yes |
| 2 | `0x1411a03d0` | `CEffectParam::vfunc_2` | yes |
| 3 | `0x14119e920` | `CEffectParam::vfunc_3` | yes |
| 4 | `0x14119e930` | `CEffectParam::vfunc_4` | yes |
| 5 | `0x1411a0480` | `CEffectParam::vfunc_5` | yes |
| 6 | `0x140a0c6d0` | `CBeamEffectParam::vfunc_6` | yes |
| 7 | `0x14119e940` | `CEffectParam::vfunc_7` | yes |

Vftable symbol(s): `??_7CBeamEffectParam@@6B@`

## CBeautyShopDataCli

**class** · size 0xa8 (pin) · bases `CBeautyShopDataCommon`, `CPtred` (RTTI) · vftable `0x142d7e758` · source `src/ms2/client/ms2/uibeautyshopstyledialog.h:105` · status partial

RTTI `CBeautyShopDataCli` · TD `0x143a61d50` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CBeautyShopDataCommon` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_08[0x10]` |  |
| +0x18 | `int` | `m_18` | the sale event id |
| +0x1c | `int` | `m_1c` | shop kind (1: hair) |
| +0x20 | `int` | `m_20` | the beauty coupon item id<br>(0: none) |
| - | `int` | `m_24` |  |
| +0x28 | `int` | `m_28` | the returned coupon item id |
| +0x2c | `int` | `m_2c` | the coupon's event id |
| +0x30 | `unsigned char` | `m_30` | the page selects a style<br>first (the exe reads it with<br>movzx) |
| - | `char` | `m_pad_31[0x88 - 0x11]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CBeautyShopDataCli` | - | `virtual ~CBeautyShopDataCli(`<br>`)` |

### Vftable `0x142d7e758` · subobject +0x0 · 1 slots

COL `0x143245958` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406f0d80` | `CBeautyShopDataCli::~CBeautyShopDataCli` | yes |

Vftable symbol(s): `??_7CBeautyShopDataCli@@6B@`

*Other unit-local views:* `src/ms2/commonfiles/npcshopdata.h:313`

## CBigDataLogSystem

**class** · size 0xe8 (pin) · bases `TSingleton<CBigDataLogSystem>` (source) · vftable `0x142dc3dd8` · source `src/ms2/client/ms2/bigdatalogsystem.h:14` · status partial

RTTI `CBigDataLogSystem` · TD `0x143a6a598` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // bigdatalogsystem.h - CBigDataLogSystem (RTTI .?AVCBigDataLogSystem@@, 0xe8 bytes, TSingleton<CBigDataLogSystem> at +0): the

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CBigDataLogSystem>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `CSampleList` | `m_samples[SAMPLE_MAX]` |  |
| +0xe0 | `unsigned` | `m_dwLastSendTick` |  |
| +0xe4 | `bool` | `m_bEnable` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CBigDataLogSystem` | `0x140a1f720` | `virtual`<br>`~CBigDataLogSystem()` |

### Vftable `0x142dc3dd8` · subobject +0x0 · 1 slots

COL `0x143258b00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a20200` | `CBigDataLogSystem::~CBigDataLogSystem` | yes |

Vftable symbol(s): `??_7CBigDataLogSystem@@6B@`

*Nested types:* `CSampleList`

## CBirdMovement

**class** · size 0x60 (pin) · bases `CPtred` (source) · vftable `0x142f45d18` · source `src/ms2/client/ms2/nifeffectparam.h:113` · status full

RTTI `CBirdMovement` · TD `0x143a91c88` · 1 RTTI vftables, 3 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `INodeMovement` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_18[0x38]` |  |
| +0x50 | `float` | `m_fVelocity` | (setter 0x141550030) |
| +0x54 | `float` | `m_fMaxLength` | (setter 0x14154ff50) |
| +0x58 | `float` | `m_fMinLength` | (setter 0x14154ff70) |
| - | `char` | `m_pad_5c[4]` |  |

### Vftable `0x142f45d18` · subobject +0x0 · 3 slots

COL `0x1432acc30` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141626270` | `CBirdMovement::~CBirdMovement` | - |
| 1 | `0x1416259d0` | `CBirdMovement::vfunc_1` | - |
| 2 | `0x141625a40` | `CBirdMovement::vfunc_2` | - |

Vftable symbol(s): `??_7CBirdMovement@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/orbmovement.h:47`

## CBlinkMotionController

**class** · size 0x60 (pin) · bases `CMotionController` (source) · vftable `0x142f732a8` · source `src/ms2/client/ms2/motioncontroller.h:123` · status partial

RTTI `CBlinkMotionController` · TD `0x143a96380` · 1 RTTI vftables, 7 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CMotionController` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const NiRTTI` | `ms_RTTI` |  |
| +0x58 | `char` | `m_pad58[8]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x1417f5ed0` | `virtual const NiRTTI* vfunc_1()` |
| 2 | own | `vfunc_2` | `0x141489100` | `virtual int vfunc_2(`<br>`Unk_MotionData* pData, PCBase*`<br>`pTarget)` |
| 3 | own | `vfunc_3` | `0x141489140` | `virtual Vector3 vfunc_3()` |
| 4 | own | `vfunc_4` | `0x141489170` | `virtual int vfunc_4()` |
| 5 | own | `vfunc_5` | `0x141489190` | `virtual bool vfunc_5(double fTime)` |

### Vftable `0x142f732a8` · subobject +0x0 · 7 slots

COL `0x1432b7788` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417f5cf0` | `CBlinkMotionController::`<br>`~CBlinkMotionController` | - |
| 1 | `0x1417f5ed0` | `CBlinkMotionController::vfunc_1` | yes |
| 2 | `0x141489100` | `CBlinkMotionController::vfunc_2` | yes |
| 3 | `0x141489140` | `CBlinkMotionController::vfunc_3` | yes |
| 4 | `0x141489170` | `CBlinkMotionController::vfunc_4` | yes |
| 5 | `0x141489190` | `CBlinkMotionController::vfunc_5` | yes |
| 6 | `0x141488470` | `CMotionController::vfunc_6` | yes |

Vftable symbol(s): `??_7CBlinkMotionController@@6B@`

## cBlockConnections

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/pathengine/pathengineglue.h:83` · status stub

flags: assumed-names, size-unknown, no-fields

## cBlockId

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/pathengine/blockconnections.cpp:27` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned short` | `c[2]` |  |

## CBlockManager

**class** · size 0x18 (pin) · bases `TSingleton<CBlockManager>` (source) · vftable `0x142dc4ff8` · source `src/ms2/client/ms2/blockmanager.h:40` · status partial

RTTI `CBlockManager` · TD `0x143a6a6e8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CBlockManager>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `Unk_BlockPtr<CBlockChecker>` | `m_checker` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CBlockManager` | `0x140a2f5e0` | `virtual ~CBlockManager()` |

### Vftable `0x142dc4ff8` · subobject +0x0 · 1 slots

COL `0x143258de8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a319a0` | `CBlockManager::~CBlockManager` | yes |

Vftable symbol(s): `??_7CBlockManager@@6B@`

## CBoneRotateManager

**class** · size 0x220 (pin) · bases `CPtred` (source) · vftable `0x142dc5610` · source `src/ms2/client/ms2/bonerotateinterpolator.h:83` · status partial

RTTI `CBoneRotateManager` · TD `0x143a6a800` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `bool` | `m_bEnabled` |  |
| +0x1c | `efd::Point3` | `m_kLookPos` | point being looked at |
| +0x28 | `Timer` | `m_tmLook` | how long the look lasts |
| +0x60 | `Timer` | `m_tmApply` | delay before the<br>interpolator is switched |
| +0x98 | `CString` | `m_strBone` | "Bip01 Head" |
| +0xa0 | `float` | `m_fIdleMs` | idle time before the<br>next automatic action |
| +0xa8 | `Timer` | `m_tmReserved1[2]` |  |
| +0x118 | `Timer` | `m_tmReserved2[2]` |  |
| +0x188 | `Timer` | `m_tmIdle` |  |
| +0x1c0 | `int` | `m_nStart` | blend time into the look |
| +0x1c4 | `int` | `m_nEnd` | blend time out of the<br>look |
| +0x1c8 | `BoneRotateInterpolator*` | `m_pInterp` |  |
| +0x1d0 | `GameObject*` | `m_pOwner` |  |
| +0x1d8 | `egf::EntityID` | `m_kTargetId` |  |
| +0x1e0 | `NiAVObject*` | `m_pRootNode` |  |
| +0x1e8 | `Unk_BrMode` | `m_nCurrent` | mode of the running<br>action |
| +0x1f0 | `Unk_BrActionMap` | `m_actions` | mode -> action |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CBoneRotateManager` | `0x140a34a70` | `virtual`<br>`~CBoneRotateManager()` |

### Vftable `0x142dc5610` · subobject +0x0 · 1 slots

COL `0x1432590d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a35cc0` | `CBoneRotateManager::~CBoneRotateManager` | yes |

Vftable symbol(s): `??_7CBoneRotateManager@@6B@`

## CBossTargetCamera

**class** · size 0x168 (pin) · bases `CTargetCameraMode` (source) · vftable `0x142dc59b0` · source `src/ms2/client/ms2/bosstargetcamera.h:12` · status full

RTTI `CBossTargetCamera` · TD `0x143a6a990` · 1 RTTI vftables, 40 slots · 40 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CTargetCameraMode` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `CCameraMode` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x108 | `int` | `m_108` | object id of the boss |
| +0x110 | `CBossTargetCameraData` | `m_data` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CBossTargetCamera` | `0x140a377a0` | `virtual`<br>`~CBossTargetCamera()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6(`<br>`int n)` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8(`<br>`double fTime)` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24(`<br>`Unk_CameraTargetEntity*`<br>`p, int n)` |
| 27 | own | `vfunc_27` | - | `virtual float vfunc_27(`<br>`)` |
| 36 | own | `vfunc_36` | - | `virtual void vfunc_36(`<br>`Unk_CameraPreset*`<br>`pPreset)` |
| 39 | own | `vfunc_39` | - | `virtual void vfunc_39(`<br>`double fTime)` |

### Vftable `0x142dc59b0` · subobject +0x0 · 40 slots

COL `0x1432594e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a38c90` | `CBossTargetCamera::~CBossTargetCamera` | yes |
| 1 | `0x140a38cf0` | `CBossTargetCamera::vfunc_1` | - |
| 2 | `0x140a38d80` | `CBossTargetCamera::vfunc_2` | - |
| 3 | `0x14183bcd0` | `CTargetCameraMode::vfunc_3` | yes |
| 4 | `0x14183bd60` | `CTargetCameraMode::vfunc_4` | yes |
| 5 | `0x140afd630` | `CCameraMode::vfunc_5` | yes |
| 6 | `0x140a377e0` | `CBossTargetCamera::vfunc_6` | yes |
| 7 | `0x14183a510` | `CTargetCameraMode::vfunc_7` | yes |
| 8 | `0x140a37ac0` | `CBossTargetCamera::vfunc_8` | yes |
| 9 | `0x14183b270` | `CTargetCameraMode::vfunc_9` | yes |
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
| 24 | `0x140a38400` | `CBossTargetCamera::vfunc_24` | yes |
| 25 | `0x14183b600` | `CTargetCameraMode::vfunc_25` | yes |
| 26 | `0x14183b9f0` | `CTargetCameraMode::vfunc_26` | yes |
| 27 | `0x140a38460` | `CBossTargetCamera::vfunc_27` | yes |
| 28 | `0x140afda60` | `CCameraMode::vfunc_28` | yes |
| 29 | `0x14183cca0` | `CTargetCameraMode::vfunc_29` | yes |
| 30 | `0x140947930` | `CCameraMode::vfunc_30` | - |
| 31 | `0x14183d970` | `CTargetCameraMode::vfunc_31` | yes |
| 32 | `0x140afe320` | `CCameraMode::vfunc_32` | yes |
| 33 | `0x14183be70` | `CTargetCameraMode::vfunc_33` | yes |
| 34 | `0x1409478d0` | `CCameraMode::vfunc_34` | - |
| 35 | `0x140a38d30` | `CTargetCameraMode::vfunc_35` | - |
| 36 | `0x140a38480` | `CBossTargetCamera::vfunc_36` | yes |
| 37 | `0x14183cd00` | `CTargetCameraMode::vfunc_37` | yes |
| 38 | `0x14183cec0` | `CTargetCameraMode::vfunc_38` | yes |
| 39 | `0x140a37dd0` | `CBossTargetCamera::vfunc_39` | yes |

Vftable symbol(s): `??_7CBossTargetCamera@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_14108e1e0_npcactorandvibrate.cpp:382`

## CBreedingCubeObject

**class** · size 0xd8 (pin) · bases `CHomemadeCubeObject` (source) · vftable `0x142ec4ef0` (base subobject) · source `src/ms2/client/ms2/functioncubeobject.h:356` · status partial

RTTI `CBreedingCubeObject` · TD `0x143a84860` · 2 RTTI vftables, 24 slots · flags: vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CHomemadeCubeObject` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `CFunctionCubeObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `CGlobalKeyTextCallback` | 24 | -1 | 0 | 1 | 64 | - |
| 5 | `NiActorManager::`<br>`CallbackObject` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xc8 | `CString` | `m_strAnim` |  |
| +0xd0 | `egf::EntityPtr` | `m_entPet` | the pet entity |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CBreedingCubeObject` | `0x141229270` | `virtual`<br>`~CBreedingCubeObject(`<br>`)` |
| 2 | own | `vfunc_2` | `0x141229360` | `virtual int vfunc_2(`<br>`Unk_Entity* pEntity,`<br>`const Unk_FcRow* pRow,`<br>`int nCubeId, __int64`<br>`nArg, CubeItemInfo*`<br>`pItem)` |
| 3 | own | `vfunc_3` | `0x1412299f0` | `virtual void vfunc_3(`<br>`)` |
| 5 | own | `vfunc_5` | `0x141229b70` | `virtual void vfunc_5(`<br>`float fArg)` |
| 6 | own | `vfunc_6` | `0x141229c10` | `virtual CStringW`<br>`vfunc_6()` |
| 10 | own | `vfunc_10` | `0x14122a370` | `virtual void vfunc_10(`<br>`int nState, bool`<br>`bFlag)` |
| 16 | own | `vfunc_16` | `0x14122a350` | `virtual int vfunc_16(`<br>`)` |
| 17 | own | `vfunc_17` | `0x14122a670` | `virtual int vfunc_17(`<br>`)` |

### Vftable `0x142ec4ef0` · subobject +0x0 · 18 slots

COL `0x14328cdf8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14122e180` | `CBreedingCubeObject::~CBreedingCubeObject` | yes |
| 1 | `0x1412255c0` | `CFunctionCubeObject::vfunc_1` | yes |
| 2 | `0x141229360` | `CBreedingCubeObject::vfunc_2` | yes |
| 3 | `0x1412299f0` | `CBreedingCubeObject::vfunc_3` | yes |
| 4 | `0x1412284d0` | `CHomemadeCubeObject::vfunc_4` | yes |
| 5 | `0x141229b70` | `CBreedingCubeObject::vfunc_5` | yes |
| 6 | `0x141229c10` | `CBreedingCubeObject::vfunc_6` | yes |
| 7 | `0x141228720` | `CHomemadeCubeObject::vfunc_7` | yes |
| 8 | `0x141228810` | `CHomemadeCubeObject::vfunc_8` | yes |
| 9 | `0x1412266c0` | `CFunctionCubeObject::vfunc_9` | yes |
| 10 | `0x14122a370` | `CBreedingCubeObject::vfunc_10` | yes |
| 11 | `0x141228e40` | `CHomemadeCubeObject::vfunc_11` | yes |
| 12 | `0x141226a90` | `CFunctionCubeObject::vfunc_12` | yes |
| 13 | `0x141228640` | `CHomemadeCubeObject::vfunc_13` | yes |
| 14 | `0x141226b20` | `CFunctionCubeObject::vfunc_14` | yes |
| 15 | `0x141228680` | `CHomemadeCubeObject::vfunc_15` | yes |
| 16 | `0x14122a350` | `CBreedingCubeObject::vfunc_16` | yes |
| 17 | `0x14122a670` | `CBreedingCubeObject::vfunc_17` | yes |

### Vftable `0x142ec4f88` · subobject +0x18 · 6 slots

COL `0x14328ce98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14122e100` | `CBreedingCubeObject::~CBreedingCubeObject` | yes |
| 1 | `0x140997f20` | `CGlobalKeyTextCallback::AnimActivated` | yes |
| 2 | `0x140997f40` | `CGlobalKeyTextCallback::AnimDeactivated` | yes |
| 3 | `0x140997f60` | `CGlobalKeyTextCallback::AnimCompleted` | yes |
| 4 | `0x140997f80` | `CGlobalKeyTextCallback::TextKeyEvent` | yes |
| 5 | `0x141226d70` | `CFunctionCubeObject::EndOfSequence` | yes |

Vftable symbol(s): `??_7CBreedingCubeObject@@6BCPtred@@@`, `??_7CBreedingCubeObject@@6BCGlobalKeyTextCallback@@@`

## CBuddy

**class** · size 0xd8 (pin) · bases `CPtred` (source) · vftable `0x142cee3b8` · source `src/ms2/client/ms2/buddymanager.h:13` · status full

RTTI `CBuddy` · TD `0x143a546a0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `POSITION` | `position` | node in CBuddyManager::list |
| +0x20 | `CStringW` | `name` | (4th read) |
| +0x28 | `CStringA` | `m_28` | (13th read; HomeBlockManager<br>0x140a47d10 copies a CStringA<br>here) |
| +0x30 | `CStringW` | `m_30` | (5th read) |
| +0x38 | `__int64 id,` | `account` | , +0x40 (1st, 2nd read) |
| +0x48 | `__int64` | `m_48` | (3rd read) |
| +0x50 | `unsigned __int64 m_50,` | `m_58` | , +0x58 (u32 reads,<br>zero-extended) |
| +0x60 | `CStringW` | `m_60` |  |
| +0x68 | `CStringW` | `memo` |  |
| +0x70 | `Unk_GuildArray` | `m_70` | 0x20-byte array object (ctor<br>0x1401bfbd0, dtor 0x1401bff10) |
| +0x90 | `__int64` | `m_90` |  |
| +0x98 | `unsigned short` | `m_98` |  |
| +0x9c | `int` | `m_9c` |  |
| +0xa0 | `int` | `m_a0` | ctor 1 |
| +0xa4 | `int` | `m_a4` |  |
| +0xa8 | `int` | `m_a8` | (u16 read) |
| +0xac | `Unk_UserProxyColor` | `m_ac` | 12-byte triple (ctor<br>0x140267ba0, reader<br>0x140267e70) |
| +0xb8 | `int m_b8, m_bc,` | `m_c0` | ..+0xc0 |
| +0xc8 | `CStringW` | `m_c8` |  |
| +0xd0 | `int` | `m_d0` |  |

### Vftable `0x142cee3b8` · subobject +0x0 · 1 slots

COL `0x143226c68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401cd1b0` | `CBuddy::~CBuddy` | - |

Vftable symbol(s): `??_7CBuddy@@6B@`

## CBuddyManager

**class** · size 0xf8 (pin) · bases `TSingleton<CBuddyManager>` (source) · vftable `0x142dd59d0` · source `src/ms2/client/ms2/buddymanager.h:83` · status partial

RTTI `CBuddyManager` · TD `0x143a6c708` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CBuddyManager>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `ATL::CAtlList<Ptr>` | `list` |  |
| +0xc8 | `CLockCriticalSection` | `lock` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CBuddyManager` | - | `virtual ~CBuddyManager()` |

### Vftable `0x142dd59d0` · subobject +0x0 · 1 slots

COL `0x14325d8a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ae6060` | `CBuddyManager::~CBuddyManager` | yes |

Vftable symbol(s): `??_7CBuddyManager@@6B@`

## CCached

**class** · size unknown · bases `NiRefObject` (source) · vftable unknown · source `src/ms2/client/ms2/nifeffectparam.h:307` · status partial

RTTI `CCached` · flags: size-unknown

> // One cached resource (RTTI "CCached<...>"): the resource, the time it was last handed out, the cache class (0 NotCache,

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `T` | `m_spData` |  |
| +0x18 | `double` | `m_dLastUse` |  |
| +0x20 | `int` | `m_nClass` |  |
| +0x28 | `CCacheData` | `m_kFile` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CCached` | `0x14155b410` | `virtual ~CCached() = default` |

## CCachedNif

**class** · size 0x78 (pin) · bases `CCachedNifBase` (source) · vftable `0x142f2e180` · source `src/ms2/client/ms2/nifeffectparam.h:322` · status full

RTTI `CCachedNif` · TD `0x143a8dd58` · 1 RTTI vftables, 2 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CCached<class efd::`<br>`SmartPointer<class`<br>`NiAVObject>>` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x50 | `ATL::CAtlArray<NiAVObjectPtr>` | `m_aClones` |  |
| - | `char` | `m_pad_70[8]` |  |

### Vftable `0x142f2e180` · subobject +0x0 · 2 slots

COL `0x1432a18b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14155c860` | `CCachedNif::~CCachedNif` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |

Vftable symbol(s): `??_7CCachedNif@@6B@`

## CCameraEffect

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142dd5ce8` · source `src/ms2/client/ms2/camera.h:78` · status partial

RTTI `CCameraEffect` · TD `0x143a6c788` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `double` | `m_fStart` |  |
| +0x20 | `double` | `m_fEnd` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CCameraEffect` | `0x140ae93d0` | `virtual ~CCameraEffect()` |
| 1 | own | `vfunc_1` | `0x140ae9400` | `virtual bool vfunc_1(`<br>`double fTime, Vector3&`<br>`ptLook, Vector3& ptUp)` |

### Vftable `0x142dd5ce8` · subobject +0x0 · 2 slots

COL `0x14325db50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ae9820` | `CCameraEffect::~CCameraEffect` | yes |
| 1 | `0x140ae9400` | `CCameraEffect::vfunc_1` | yes |

Vftable symbol(s): `??_7CCameraEffect@@6B@`

## CCameraMode

**class** · size 0x78 (pin) · bases `CPtred` (source) · vftable `0x142dd6ab8` · source `src/ms2/client/ms2/cameramode.h:170` · status full

RTTI `CCameraMode` · TD `0x143a67ee0` · 1 RTTI vftables, 37 slots · 37 recovered slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `Unk_CameraOwner*` | `m_pOwner` |  |
| +0x20 | `Unk_CameraSetting` | `m_setting` |  |
| +0x48 | `float` | `m_48` | (radians; vfunc_12 adds pi) |
| +0x4c | `float` | `m_4c` | (radians) |
| - | `float` | `m_50` |  |
| - | `float` | `m_54` |  |
| - | `float` | `m_58` |  |
| - | `float` | `m_5c` |  |
| - | `float` | `m_60` |  |
| - | `float` | `m_64` |  |
| - | `float` | `m_68` |  |
| - | `float` | `m_6c` |  |
| +0x70 | `float` | `m_70` | (ctor 1.0) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CCameraMode` | `0x140afd540` | `virtual ~CCameraMode()` |
| 1 | own | `vfunc_1` | - | `virtual int vfunc_1() = 0` |
| 2 | own | `vfunc_2` | - | `virtual bool vfunc_2() = 0` |
| 3 | own | `vfunc_3` | `0x140afd570` | `virtual void vfunc_3(Vector3`<br>`pt)` |
| 4 | own | `vfunc_4` | `0x140afd5d0` | `virtual void vfunc_4(Vector3`<br>`pt)` |
| 5 | own | `vfunc_5` | `0x140afd630` | `virtual void vfunc_5(bool b)` |
| 6 | own | `vfunc_6` | `0x140afd670` | `virtual void vfunc_6(int n)` |
| 7 | own | `vfunc_7` | `0x140afd740` | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | `0x140afd750` | `virtual void vfunc_8(double`<br>`fTime)` |
| 9 | own | `vfunc_9` | `0x140afd770` | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | `0x140afd780` | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | `0x140afd790` | `virtual void vfunc_11(float`<br>`f)` |
| 12 | own | `vfunc_12` | `0x140afd7f0` | `virtual void vfunc_12(float`<br>`fDegree)` |
| 13 | own | `vfunc_13` | `0x140afd830` | `virtual void vfunc_13(float`<br>`fDegree)` |
| 14 | own | `vfunc_14` | `0x140afd870` | `virtual void vfunc_14(float`<br>`f)` |
| 15 | own | `vfunc_15` | `0x140afd8a0` | `virtual float vfunc_15()` |
| 16 | own | `vfunc_16` | `0x140afd8c0` | `virtual void vfunc_16(float`<br>`f)` |
| 17 | own | `vfunc_17` | `0x140afd8f0` | `virtual float vfunc_17()` |
| 18 | own | `vfunc_18` | `0x140afd910` | `virtual void vfunc_18(float`<br>`f1, float f2)` |
| 19 | own | `vfunc_19` | `0x140afd950` | `virtual float vfunc_19()` |
| 20 | own | `vfunc_20` | `0x140afd970` | `virtual void vfunc_20(float`<br>`f)` |
| 21 | own | `vfunc_21` | `0x140afd9a0` | `virtual void vfunc_21(float`<br>`f, int n)` |
| 22 | own | `vfunc_22` | `0x140afd9d0` | `virtual float vfunc_22()` |
| 23 | own | `vfunc_23` | `0x140afd9e0` | `virtual float vfunc_23()` |
| 24 | own | `vfunc_24` | `0x140afd9f0` | `virtual void vfunc_24(`<br>`Unk_CameraTargetEntity* p,`<br>`int n)` |
| 25 | own | `vfunc_25` | `0x140afda10` | `virtual Unk_CameraTargetEntity*`<br>`vfunc_25()` |
| 26 | own | `vfunc_26` | `0x140afda20` | `virtual Vector3 vfunc_26()` |
| 27 | own | `vfunc_27` | `0x140afda50` | `virtual float vfunc_27()` |
| 28 | own | `vfunc_28` | `0x140afda60` | `virtual int vfunc_28()` |
| 29 | own | `vfunc_29` | `0x140afda80` | `virtual void vfunc_29(float`<br>`f1, float f2, float f3)` |
| 31 | own | `vfunc_31` | `0x140afe2c0` | `virtual BOOL vfunc_31()` |
| 32 | own | `vfunc_32` | `0x140afe320` | `virtual void vfunc_32(float`<br>`f)` |
| 33 | own | `vfunc_33` | `0x140afe350` | `virtual void vfunc_33()` |
| 35 | own | `vfunc_35` | `0x140afe360` | `virtual Vector3 vfunc_35()` |
| 36 | own | `vfunc_36` | `0x140afe410` | `virtual void vfunc_36(`<br>`Unk_CameraPreset* pPreset)` |

### Vftable `0x142dd6ab8` · subobject +0x0 · 37 slots

COL `0x14325dd50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140afe6e0` | `CCameraMode::~CCameraMode` | yes |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x140afd570` | `CCameraMode::vfunc_3` | yes |
| 4 | `0x140afd5d0` | `CCameraMode::vfunc_4` | yes |
| 5 | `0x140afd630` | `CCameraMode::vfunc_5` | yes |
| 6 | `0x140afd670` | `CCameraMode::vfunc_6` | yes |
| 7 | `0x140afd740` | `CCameraMode::vfunc_7` | yes |
| 8 | `0x140afd750` | `CCameraMode::vfunc_8` | yes |
| 9 | `0x140afd770` | `CCameraMode::vfunc_9` | yes |
| 10 | `0x140afd780` | `CCameraMode::vfunc_10` | yes |
| 11 | `0x140afd790` | `CCameraMode::vfunc_11` | yes |
| 12 | `0x140afd7f0` | `CCameraMode::vfunc_12` | yes |
| 13 | `0x140afd830` | `CCameraMode::vfunc_13` | yes |
| 14 | `0x140afd870` | `CCameraMode::vfunc_14` | yes |
| 15 | `0x140afd8a0` | `CCameraMode::vfunc_15` | yes |
| 16 | `0x140afd8c0` | `CCameraMode::vfunc_16` | yes |
| 17 | `0x140afd8f0` | `CCameraMode::vfunc_17` | yes |
| 18 | `0x140afd910` | `CCameraMode::vfunc_18` | yes |
| 19 | `0x140afd950` | `CCameraMode::vfunc_19` | yes |
| 20 | `0x140afd970` | `CCameraMode::vfunc_20` | yes |
| 21 | `0x140afd9a0` | `CCameraMode::vfunc_21` | yes |
| 22 | `0x140afd9d0` | `CCameraMode::vfunc_22` | yes |
| 23 | `0x140afd9e0` | `CCameraMode::vfunc_23` | yes |
| 24 | `0x140afd9f0` | `CCameraMode::vfunc_24` | yes |
| 25 | `0x140afda10` | `CCameraMode::vfunc_25` | yes |
| 26 | `0x140afda20` | `CCameraMode::vfunc_26` | yes |
| 27 | `0x140afda50` | `CCameraMode::vfunc_27` | yes |
| 28 | `0x140afda60` | `CCameraMode::vfunc_28` | yes |
| 29 | `0x140afda80` | `CCameraMode::vfunc_29` | yes |
| 30 | `0x140947930` | `CCameraMode::vfunc_30` | - |
| 31 | `0x140afe2c0` | `CCameraMode::vfunc_31` | yes |
| 32 | `0x140afe320` | `CCameraMode::vfunc_32` | yes |
| 33 | `0x140afe350` | `CCameraMode::vfunc_33` | yes |
| 34 | `0x1409478d0` | `CCameraMode::vfunc_34` | - |
| 35 | `0x140afe360` | `CCameraMode::vfunc_35` | yes |
| 36 | `0x140afe410` | `CCameraMode::vfunc_36` | yes |

Vftable symbol(s): `??_7CCameraMode@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_14108e1e0_npcactorandvibrate.cpp:380`

## CCameraMoveEffect

**class** · size 0x30 (pin) · bases `CEffect` (source) · vftable `0x142dd6de0` · source `src/ms2/client/ms2/cameramoveeffectparam.h:73` · status full

RTTI `CCameraMoveEffect` · TD `0x143a6c8c0` · 1 RTTI vftables, 13 slots · 13 recovered slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CEffect` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CCameraMoveEffect` | `0x140afec20` | `virtual`<br>`~CCameraMoveEffect()` |
| 3 | own | `vfunc_3` | `0x140afec50` | `virtual bool vfunc_3(`<br>`const CEffectParam*`<br>`pParam,`<br>`Unk_EffectTarget*`<br>`pTarget)` |
| 7 | own | `vfunc_7` | `0x140afed50` | `virtual void vfunc_7()` |
| 9 | own | `vfunc_9` | `0x140afece0` | `virtual bool vfunc_9()` |
| 12 | own | `vfunc_12` | `0x140afee70` | `virtual int vfunc_12()` |

### Vftable `0x142dd6de0` · subobject +0x0 · 13 slots

COL `0x14325de00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140afedd0` | `CCameraMoveEffect::~CCameraMoveEffect` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x140afee80` | `CCameraMoveEffect::GetRTTI` | - |
| 3 | `0x140afec50` | `CCameraMoveEffect::vfunc_3` | yes |
| 4 | `0x14119f190` | `CEffect::vfunc_4` | yes |
| 5 | `0x14119f1b0` | `CEffect::vfunc_5` | yes |
| 6 | `0x14119f1d0` | `CEffect::vfunc_6` | yes |
| 7 | `0x140afed50` | `CCameraMoveEffect::vfunc_7` | yes |
| 8 | `0x14119f220` | `CEffect::vfunc_8` | yes |
| 9 | `0x140afece0` | `CCameraMoveEffect::vfunc_9` | yes |
| 10 | `0x14119f2f0` | `CEffect::vfunc_10` | yes |
| 11 | `0x14119f300` | `CEffect::vfunc_11` | yes |
| 12 | `0x140afee70` | `CCameraMoveEffect::vfunc_12` | yes |

Vftable symbol(s): `??_7CCameraMoveEffect@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1400c6730_cameraheaderstatics.cpp:15`

## CCameraMoveEffectParam

**class** · size 0x88 (scan) · bases `CEffectParam` (source) · vftable `0x142dd6d98` · source `src/ms2/client/ms2/cameramoveeffectparam.h:49` · status full

RTTI `CCameraMoveEffectParam` · TD `0x143a6c890` · 1 RTTI vftables, 8 slots · 8 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CEffectParam` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x48 | `CString` | `m_strFilePath` | "filePath" |
| +0x50 | `CString` | `m_str50` |  |
| +0x58 | `Vector3` | `m_kTranslate` | transform "translate" |
| +0x64 | `Vector3` | `m_kRotation` | transform "rotation" |
| +0x70 | `bool` | `m_bAttachToNode` | attachInfo<br>"attachToNode" = true |
| +0x71 | `bool` | `m_bApplyNodeTransform` | attachInfo<br>"applyNodeTransform" |
| +0x78 | `CString` | `m_strParentNode` | attachInfo "parentNode" |
| +0x80 | `Unk_CamMoveBits` | `m_update` | bit 0 update translate,<br>bit 1 update rotation |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x140afe8f0` | `virtual void vfunc_1(`<br>`Unk_140165cf0* pNode)` |
| 6 | own | `vfunc_6` | `0x140afeaf0` | `virtual CEffectPtr vfunc_6()` |
| 7 | own | `vfunc_7` | `0x140afeb90` | `virtual bool vfunc_7(`<br>`Unk_EffectTarget* p)` |

### Vftable `0x142dd6d98` · subobject +0x0 · 8 slots

COL `0x14325dd78` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140afee30` | `CCameraMoveEffectParam::`<br>`~CCameraMoveEffectParam` | - |
| 1 | `0x140afe8f0` | `CCameraMoveEffectParam::vfunc_1` | yes |
| 2 | `0x1411a03d0` | `CEffectParam::vfunc_2` | yes |
| 3 | `0x14119e920` | `CEffectParam::vfunc_3` | yes |
| 4 | `0x14119e930` | `CEffectParam::vfunc_4` | yes |
| 5 | `0x1411a0480` | `CEffectParam::vfunc_5` | yes |
| 6 | `0x140afeaf0` | `CCameraMoveEffectParam::vfunc_6` | yes |
| 7 | `0x140afeb90` | `CCameraMoveEffectParam::vfunc_7` | yes |

Vftable symbol(s): `??_7CCameraMoveEffectParam@@6B@`

## CCameraTargetBounding

**class** · size 0x20 (pin) · bases `CPtred` (source) · vftable `0x142dd6ec8` · source `src/ms2/client/ms2/cameratargetboundingbox.h:53` · status full

RTTI `CCameraTargetBounding` · TD `0x143a6c8e8` · 1 RTTI vftables, 5 slots · 5 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned __int64` | `m_entityId` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CCameraTargetBounding` | - | `virtual`<br>`~CCameraTargetBounding(`<br>`) = default` |
| 1 | own | `InitFromEntity` | - | `virtual int`<br>`InitFromEntity(egf::`<br>`Entity* pEntity) = 0` |
| 2 | own | `Contains` | - | `virtual int Contains(`<br>`Vector3 pt) = 0` |
| 3 | own | `GetDistance` | - | `virtual float`<br>`GetDistance(const`<br>`Vector3& pt)` |
| 4 | own | `GetClosest` | - | `virtual Vector3`<br>`GetClosest(const`<br>`Vector3& pt) = 0` |

### Vftable `0x142dd6ec8` · subobject +0x0 · 5 slots

COL `0x14325de90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140affd40` | `CCameraTargetBounding::`<br>`~CCameraTargetBounding` | yes |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x140afef30` | `CCameraTargetBounding::GetDistance` | yes |
| 4 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

Vftable symbol(s): `??_7CCameraTargetBounding@@6B@`

## CCameraTargetBoundingBox

**class** · size 0xd8 (pin) · bases `CCameraTargetBounding` (source) · vftable `0x142dd6ef8` · source `src/ms2/client/ms2/cameratargetboundingbox.h:71` · status partial

RTTI `CCameraTargetBoundingBox` · TD `0x143a6c918` · 1 RTTI vftables, 5 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CCameraTargetBounding` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `NxBounds3` | `m_bounds` | local box |
| +0x38 | `NxBox` | `m_obb` | the box in world space |
| +0x74 | `Unk_CtbMat34` | `m_pose` |  |
| +0xa4 | `Unk_CtbMat34` | `m_inverse` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CCameraTargetBoundingBox` | `0x140aff070` | `virtual`<br>`~CCameraTargetBoundingBox(`<br>`)` |
| 1 | own | `InitFromEntity` | - | `virtual int`<br>`InitFromEntity(egf:`<br>`:Entity* pEntity)` |
| 2 | own | `Contains` | - | `virtual int Contains(`<br>`Vector3 pt)` |
| 3 | own | `GetClosest` | - | `virtual Vector3`<br>`GetClosest(const`<br>`Vector3& pt)` |

### Vftable `0x142dd6ef8` · subobject +0x0 · 5 slots

COL `0x14325df10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140affd80` | `CCameraTargetBoundingBox::`<br>`~CCameraTargetBoundingBox` | yes |
| 1 | `0x140aff0f0` | `CCameraTargetBoundingBox::InitFromEntity` | yes |
| 2 | `0x140aff330` | `CCameraTargetBoundingBox::Contains` | yes |
| 3 | `0x140afef30` | `CCameraTargetBounding::GetDistance` | yes |
| 4 | `0x140aff3a0` | `CCameraTargetBoundingBox::GetClosest` | yes |

Vftable symbol(s): `??_7CCameraTargetBoundingBox@@6B@`

## CCameraTargetBoundingCylinder

**class** · size 0x38 (pin) · bases `CCameraTargetBounding` (source) · vftable `0x142dd6f58` · source `src/ms2/client/ms2/cameratargetboundingbox.h:107` · status partial

RTTI `CCameraTargetBoundingCylinder` · TD `0x143a6c980` · 1 RTTI vftables, 5 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CCameraTargetBounding` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `Vector3` | `m_center` |  |
| +0x2c | `float` | `m_radius` |  |
| +0x30 | `float` | `m_halfHeight` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CCameraTargetBoundingCylinder` | `0x140aff890` | `virtual`<br>`~CCameraTargetBoundingCylinder(`<br>`)` |
| 1 | own | `InitFromEntity` | - | `virtual int`<br>`InitFromEntity(egf:`<br>`:Entity* pEntity)` |
| 2 | own | `Contains` | - | `virtual int Contains(`<br>`Vector3 pt)` |
| 3 | own | `GetClosest` | - | `virtual Vector3`<br>`GetClosest(const`<br>`Vector3& pt)` |

### Vftable `0x142dd6f58` · subobject +0x0 · 5 slots

COL `0x14325e020` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140affdc0` | `CCameraTargetBoundingCylinder::`<br>`~CCameraTargetBoundingCylinder` | yes |
| 1 | `0x140aff8c0` | `CCameraTargetBoundingCylinder::`<br>`InitFromEntity` | yes |
| 2 | `0x140aff970` | `CCameraTargetBoundingCylinder::Contains` | yes |
| 3 | `0x140afef30` | `CCameraTargetBounding::GetDistance` | yes |
| 4 | `0x140affa40` | `CCameraTargetBoundingCylinder::GetClosest` | yes |

Vftable symbol(s): `??_7CCameraTargetBoundingCylinder@@6B@`

## CCameraTargetBoundingSphere

**class** · size 0x30 (pin) · bases `CCameraTargetBounding` (source) · vftable `0x142dd6f28` · source `src/ms2/client/ms2/cameratargetboundingbox.h:91` · status partial

RTTI `CCameraTargetBoundingSphere` · TD `0x143a6c948` · 1 RTTI vftables, 5 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CCameraTargetBounding` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `Vector3` | `m_center` |  |
| +0x2c | `float` | `m_radius` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CCameraTargetBoundingSphere` | `0x140aff600` | `virtual`<br>`~CCameraTargetBoundingSphere(`<br>`)` |
| 1 | own | `InitFromEntity` | - | `virtual int`<br>`InitFromEntity(egf:`<br>`:Entity* pEntity)` |
| 2 | own | `Contains` | - | `virtual int Contains(`<br>`Vector3 pt)` |
| 3 | own | `GetClosest` | - | `virtual Vector3`<br>`GetClosest(const`<br>`Vector3& pt)` |

### Vftable `0x142dd6f28` · subobject +0x0 · 5 slots

COL `0x14325df98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140affe00` | `CCameraTargetBoundingSphere::`<br>`~CCameraTargetBoundingSphere` | yes |
| 1 | `0x140aff630` | `CCameraTargetBoundingSphere::InitFromEntity` | yes |
| 2 | `0x140aff6d0` | `CCameraTargetBoundingSphere::Contains` | yes |
| 3 | `0x140afef30` | `CCameraTargetBounding::GetDistance` | yes |
| 4 | `0x140aff730` | `CCameraTargetBoundingSphere::GetClosest` | yes |

Vftable symbol(s): `??_7CCameraTargetBoundingSphere@@6B@`

## CCapRotationController

**class** · size 0x140 (pin) · bases `CItemCustomizeController` (source) · vftable `0x142dd7260` · source `src/ms2/client/ms2/caprotationcontroller.h:16` · status partial

RTTI `CCapRotationController` · TD `0x143a6c9b8` · 1 RTTI vftables, 42 slots · flags: rtti-vftables

> // caprotationcontroller.h - CCapRotationController (RTTI .?AVCCapRotationController@@, 0x140 bytes): the customize

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CItemCustomizeController` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xb8 | `efd::SmartPointer<NiMesh>` | `m_spMesh` | the cap mesh |
| +0xc0 | `MS2Ptr<Unk_PickTarget>` | `m_spPart` | the cap attach part |
| +0xd0 | `float` | `m_fSpeed` | = 0.5 |
| +0xd4 | `float` | `m_fRadius` |  |
| +0xd8 | `Vector3` | `m_kDragDir` |  |
| +0xe4 | `Vector3` | `m_kMinEuler` |  |
| +0xf0 | `Vector3` | `m_kMaxEuler` |  |
| +0xfc | `Vector3` | `m_kCurEuler` |  |
| +0x108 | `Vector3` | `m_kInitEuler` |  |
| +0x114 | `Unk_EfdMatrix3` | `m_kInitRot` |  |
| +0x138 | `efd::Point2` | `m_kDragStart` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CCapRotationController` | `0x140b006a0` | `virtual`<br>`~CCapRotationController(`<br>`)` |
| 3 | own | `vfunc_3` | `0x140b00730` | `virtual int vfunc_3(`<br>`)` |
| 6 | own | `vfunc_6` | `0x140b007e0` | `virtual void vfunc_6(`<br>`)` |
| 28 | own | `vfunc_28` | `0x140b00960` | `virtual void vfunc_28(`<br>`)` |
| 29 | own | `vfunc_29` | `0x140b00830` | `virtual int vfunc_29(`<br>`)` |
| 30 | own | `vfunc_30` | `0x140b00d30` | `virtual void vfunc_30(`<br>`const NiPoint3& kPos)` |
| 31 | own | `vfunc_31` | `0x140b00f20` | `virtual void vfunc_31(`<br>`)` |
| 32 | own | `vfunc_32` | - | `virtual void vfunc_32(`<br>`const NiPoint3& kHit,`<br>`const NiPoint3&`<br>`kNormal, const`<br>`NiPoint2& kUV, float`<br>`fValue)` |
| 33 | own | `vfunc_33` | `0x140b01870` | `virtual void vfunc_33(`<br>`)` |
| 34 | own | `vfunc_34` | `0x140b01920` | `virtual void vfunc_34(`<br>`const NiPoint3& kPos)` |
| 35 | own | `vfunc_35` | `0x140b019a0` | `virtual void vfunc_35(`<br>`)` |
| 36 | own | `vfunc_36` | `0x140b01b80` | `virtual void vfunc_36(`<br>`)` |

### Vftable `0x142dd7260` · subobject +0x0 · 42 slots

COL `0x14325e0a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b02b30` | `CCapRotationController::`<br>`~CCapRotationController` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x140b02c30` | `CCapRotationController::GetRTTI` | - |
| 3 | `0x140b00730` | `CCapRotationController::vfunc_3` | yes |
| 4 | `0x1414111f0` | `CItemCustomizeController::vfunc_4` | yes |
| 5 | `0x140b02d50` | `CItemCustomizeController::vfunc_5` | - |
| 6 | `0x140b007e0` | `CCapRotationController::vfunc_6` | yes |
| 7 | `0x141411340` | `CItemCustomizeController::vfunc_7` | yes |
| 8 | `0x1414113c0` | `CItemCustomizeController::vfunc_8` | yes |
| 9 | `0x140b02dc0` | `CItemCustomizeController::vfunc_9` | - |
| 10 | `0x140b02db0` | `CItemCustomizeController::vfunc_10` | - |
| 11 | `0x141411450` | `CItemCustomizeController::vfunc_11` | yes |
| 12 | `0x1414114c0` | `CItemCustomizeController::vfunc_12` | yes |
| 13 | `0x141411580` | `CItemCustomizeController::vfunc_13` | yes |
| 14 | `0x140b02d70` | `CItemCustomizeController::vfunc_14` | - |
| 15 | `0x140b02d80` | `CItemCustomizeController::vfunc_15` | - |
| 16 | `0x140b02d60` | `CItemCustomizeController::vfunc_16` | - |
| 17 | `0x140b02c20` | `CItemCustomizeController::vfunc_17` | - |
| 18 | `0x140b02bf0` | `CItemCustomizeController::vfunc_18` | - |
| 19 | `0x140b02cd0` | `CItemCustomizeController::vfunc_19` | - |
| 20 | `0x140b02cc0` | `CItemCustomizeController::vfunc_20` | - |
| 21 | `0x140b02c40` | `CItemCustomizeController::vfunc_21` | - |
| 22 | `0x140b02c60` | `CItemCustomizeController::vfunc_22` | - |
| 23 | `0x1414115f0` | `CItemCustomizeController::vfunc_23` | yes |
| 24 | `0x141411680` | `CItemCustomizeController::vfunc_24` | yes |
| 25 | `0x140b02ce0` | `CItemCustomizeController::vfunc_25` | - |
| 26 | `0x140b02d10` | `CItemCustomizeController::vfunc_26` | - |
| 27 | `0x140b02c00` | `CItemCustomizeController::vfunc_27` | - |
| 28 | `0x140b00960` | `CCapRotationController::vfunc_28` | yes |
| 29 | `0x140b00830` | `CCapRotationController::vfunc_29` | yes |
| 30 | `0x140b00d30` | `CCapRotationController::vfunc_30` | yes |
| 31 | `0x140b00f20` | `CCapRotationController::vfunc_31` | yes |
| 32 | `0x140b01310` | `CCapRotationController::vfunc_32` | yes |
| 33 | `0x140b01870` | `CCapRotationController::vfunc_33` | yes |
| 34 | `0x140b01920` | `CCapRotationController::vfunc_34` | yes |
| 35 | `0x140b019a0` | `CCapRotationController::vfunc_35` | yes |
| 36 | `0x140b01b80` | `CCapRotationController::vfunc_36` | yes |
| 37 | `0x140b02be0` | `CItemCustomizeController::vfunc_37` | - |
| 38 | `0x141411b20` | `CItemCustomizeController::vfunc_38` | yes |
| 39 | `0x141412500` | `CItemCustomizeController::vfunc_39` | yes |
| 40 | `0x140b02c10` | `CItemCustomizeController::vfunc_40` | - |
| 41 | `0x1414126d0` | `CItemCustomizeController::vfunc_41` | yes |

Vftable symbol(s): `??_7CCapRotationController@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1400c6730_cameraheaderstatics.cpp:16`, `src/ms2/placeholder/ccaprotationcontroller.h:7`

## CCashChargeDialog

**class** · size 0x288 (pin) · bases `CDialogEx` (source) · vftable `0x142dd7ca0` · source `src/ms2/client/ms2/cashchargedialog.h:9` · status partial

RTTI `CCashChargeDialog` · TD `0x143a6cb10` · 1 RTTI vftables, 101 slots · flags: rtti-vftables

> // cashchargedialog.h - CCashChargeDialog (RTTI .?AVCCashChargeDialog@@): the modal dialog (resource 0x94) that hosts an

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
| +0x178 | `CExplorer1` | `m_explorer` | DDX 0x4d4 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CCashChargeDialog` | `0x140b04af0` | `virtual`<br>`~CCashChargeDialog()` |
| 66 | own | `DoDataExchange` | - | `virtual void`<br>`DoDataExchange(`<br>`CDataExchange* pDX)` |
| 69 | own | `PreTranslateMessage` | - | `virtual BOOL`<br>`PreTranslateMessage(`<br>`MSG* pMsg)` |
| 96 | own | `OnInitDialog` | - | `virtual BOOL`<br>`OnInitDialog()` |

### Vftable `0x142dd7ca0` · subobject +0x0 · 101 slots

COL `0x14325e428` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b04a50` | `CCashChargeDialog::GetRuntimeClass` | - |
| 1 | `0x140b05240` | `CCashChargeDialog::~CCashChargeDialog` | yes |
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
| 12 | `0x140b04e40` | `CCashChargeDialog::GetMessageMap` | - |
| 13 | `0x142748922` | `FUN_142748922` | - |
| 14 | `0x142748928` | `FUN_142748928` | - |
| 15 | `0x14274892e` | `FUN_14274892e` | - |
| 16 | `0x1427489ca` | `FUN_1427489ca` | - |
| 17 | `0x140b04e70` | `CCashChargeDialog::GetEventSinkMap` | - |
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
| 66 | `0x140b04de0` | `CCashChargeDialog::DoDataExchange` | yes |
| 67 | `0x14098a3f0` | `CWnd::BeginModalState` | - |
| 68 | `0x14098a460` | `CWnd::EndModalState` | - |
| 69 | `0x140b04bf0` | `CCashChargeDialog::PreTranslateMessage` | yes |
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
| 96 | `0x140b04b50` | `CCashChargeDialog::OnInitDialog` | yes |
| 97 | `0x142748b32` | `FUN_142748b32` | - |
| 98 | `0x142748b38` | `FUN_142748b38` | - |
| 99 | `0x142748b3e` | `FUN_142748b3e` | - |
| 100 | `0x142748b68` | `FUN_142748b68` | - |

Vftable symbol(s): `??_7CCashChargeDialog@@6B@`

## CCashUnlockDialog

**class** · size 0x288 (pin) · bases `CDialogEx` (source) · vftable `0x142dd8e70` · source `src/ms2/client/ms2/cashunlockdialog.h:9` · status partial

RTTI `CCashUnlockDialog` · TD `0x143a6ccc8` · 1 RTTI vftables, 101 slots · flags: rtti-vftables

> // cashunlockdialog.h - CCashUnlockDialog (RTTI .?AVCCashUnlockDialog@@): the modal dialog (resource 0x96) that hosts an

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
| +0x178 | `CExplorer1` | `m_explorer` | DDX 0x4d5 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CCashUnlockDialog` | `0x140b0dd10` | `virtual`<br>`~CCashUnlockDialog()` |
| 66 | own | `DoDataExchange` | - | `virtual void`<br>`DoDataExchange(`<br>`CDataExchange* pDX)` |
| 69 | own | `PreTranslateMessage` | - | `virtual BOOL`<br>`PreTranslateMessage(`<br>`MSG* pMsg)` |
| 96 | own | `OnInitDialog` | - | `virtual BOOL`<br>`OnInitDialog()` |

### Vftable `0x142dd8e70` · subobject +0x0 · 101 slots

COL `0x14325e818` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b0dc70` | `CCashUnlockDialog::GetRuntimeClass` | - |
| 1 | `0x140b0e320` | `CCashUnlockDialog::~CCashUnlockDialog` | yes |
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
| 12 | `0x140b0e060` | `CCashUnlockDialog::GetMessageMap` | - |
| 13 | `0x142748922` | `FUN_142748922` | - |
| 14 | `0x142748928` | `FUN_142748928` | - |
| 15 | `0x14274892e` | `FUN_14274892e` | - |
| 16 | `0x1427489ca` | `FUN_1427489ca` | - |
| 17 | `0x140b0e100` | `CCashUnlockDialog::GetEventSinkMap` | - |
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
| 66 | `0x140b0e000` | `CCashUnlockDialog::DoDataExchange` | yes |
| 67 | `0x14098a3f0` | `CWnd::BeginModalState` | - |
| 68 | `0x14098a460` | `CWnd::EndModalState` | - |
| 69 | `0x140b0de10` | `CCashUnlockDialog::PreTranslateMessage` | yes |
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
| 96 | `0x140b0dd70` | `CCashUnlockDialog::OnInitDialog` | yes |
| 97 | `0x142748b32` | `FUN_142748b32` | - |
| 98 | `0x142748b38` | `FUN_142748b38` | - |
| 99 | `0x142748b3e` | `FUN_142748b3e` | - |
| 100 | `0x142748b68` | `FUN_142748b68` | - |

Vftable symbol(s): `??_7CCashUnlockDialog@@6B@`

## CCCharacterManagementPacket

**class** · size 0x78 (comment) · vftable unknown · source `src/ms2/client/ms2/uicameraeditdialog.cpp:1201` · status full

RTTI `CCCharacterManagementPacket` · flags: unit-local-view, no-fields

> // The packet of the create request (RTTI CCCharacterManagementPacket::Create, CPtred-derived, 0x78 bytes).

*Nested types:* `Create`

## CChangeJobComponent

**class** · size 0x40 (scan) · bases `CDistractorCinematicComponent`, `IMessageListener` (source) · vftable `0x142ea6ce8` (base subobject) · source `src/ms2/client/ms2/cinematiccomponent.h:179` · status partial

RTTI `CChangeJobComponent` · TD `0x143a82190` · 2 RTTI vftables, 8 slots · flags: vtable-base-only, no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CDistractorCinematicComponent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `CCinematicComponent` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `IMessageListener` | 56 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `OnMessage` | `0x141080780` | `virtual int OnMessage(`<br>`UISwfEntity* pSender,`<br>`UIMsg* pMsg)` |
| 1 | own | `~CChangeJobComponent` | `0x141080610` | `virtual`<br>`~CChangeJobComponent(`<br>`)` |
| 2 | own | `vfunc_2` | `0x141080680` | `virtual int vfunc_2(`<br>`int nMsg)` |
| 3 | own | `vfunc_3` | `0x141082d70` | `virtual int vfunc_3(`<br>`)` |
| 5 | own | `vfunc_5` | `0x141080890` | `virtual void vfunc_5(`<br>`ASObj& obj)` |

### Vftable `0x142ea6ce8` · subobject +0x0 · 7 slots

COL `0x143286fd8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1410826c0` | `CChangeJobComponent::~CChangeJobComponent` | yes |
| 1 | `0x141083070` | `CCinematicComponent::vfunc_1` | yes |
| 2 | `0x141080680` | `CChangeJobComponent::vfunc_2` | yes |
| 3 | `0x141082d70` | `CChangeJobComponent::vfunc_3` | yes |
| 4 | `0x1410830c0` | `CCinematicComponent::vfunc_4` | yes |
| 5 | `0x141080890` | `CChangeJobComponent::vfunc_5` | yes |
| 6 | `0x14107e600` | `CDistractorCinematicComponent::vfunc_6` | yes |

### Vftable `0x142ea6d28` · subobject +0x38 · 1 slots

COL `0x143287098` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141080780` | `CChangeJobComponent::OnMessage` | yes |

Vftable symbol(s): `??_7CChangeJobComponent@@6BCDistractorCinematicComponent@@@`, `??_7CChangeJobComponent@@6BIMessageListener@@@`

## CChapterUIData

**class** · size 0x38 (pin) · bases `CPtred`, `CValidData<CChapterUIData>` (source) · vftable `0x142f58548` (base subobject) · source `src/ms2/client/ms2/questuidata.h:60` · status partial

RTTI `CChapterUIData` · TD `0x143a94688` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // questuidata.h - CQuestUIData (RTTI, 0x90 bytes) and CChapterUIData (RTTI, 0x38 bytes): the quest / chapter texts

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CChapterUIData>` | 24 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` |  |
| +0x20 | `int` | `m_nId` | "id" |
| +0x28 | `CStringW` | `m_strName` | "name" |
| +0x30 | `int` | `m_bTutorial` | "isTutorial" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CChapterUIData` | `0x1416e7980` | `virtual ~CChapterUIData(`<br>`)` |

### Vftable `0x142f58548` · subobject +0x0 · 1 slots

COL `0x1432b2090` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416e8d80` | `CChapterUIData::~CChapterUIData` | yes |

### Vftable `0x142f58558` · subobject +0x18 · 1 slots

COL `0x1432b2190` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416e8ce0` | `CChapterUIData::~CChapterUIData` | yes |

Vftable symbol(s): `??_7CChapterUIData@@6BCPtred@@@`, `??_7CChapterUIData@@6B?$CValidData@VCChapterUIData@@@@@`

## CCharacterMeshMerger

**class** · size 0x38 (comment) · vftable unknown · source `src/ms2/client/ms2/charactermeshmerger.h:25` · status full

flags: no-fields

*Nested types:* `TexNode`

## CChatEmoticonCli

**class** · size 0x48 (pin) · bases `CPtred` (source) · vftable `0x142e34698` · source `src/ms2/client/ms2/chatemoticoncli.h:30` · status partial

RTTI `CChatEmoticonCli` · TD `0x143a777e8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // chatemoticoncli.h - CChatEmoticonCli (RTTI .?AVCChatEmoticonCli@@, vftable 0x142e34698, CPtred-derived client state of

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `std::list<unsigned>` | `m_ids` |  |
| +0x28 | `std::list<MS2Ptr<ChatEmoticonGroupInfo>`<br>`>` | `m_groups` |  |
| +0x38 | `std::map<unsigned, MS2Ptr<`<br>`ChatEmoticonGroupInfo> >` | `m_groupById` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CChatEmoticonCli` | - | `virtual ~CChatEmoticonCli()` |

### Vftable `0x142e34698` · subobject +0x0 · 1 slots

COL `0x143272b10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140da25f0` | `CChatEmoticonCli::~CChatEmoticonCli` | yes |

Vftable symbol(s): `??_7CChatEmoticonCli@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:925`

## CCinematicComponent

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142ea6a58` · source `src/ms2/client/ms2/cinematiccomponent.h:51` · status partial

RTTI `CCinematicComponent` · TD `0x143a81f20` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

> // CCinematicComponent (RTTI, base CPtred) and its 20 derived classes. One component drives one page of the

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `UITalkCinematic*` | `m_pOwner` |  |
| +0x20 | `MS2Ptr<CCinematicContent>` | `m_spContent` |  |
| +0x30 | `int` | `m_nStarted` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CCinematicComponent` | `0x14107cec0` | `virtual`<br>`~CCinematicComponent(`<br>`)` |
| 1 | own | `vfunc_1` | `0x141083070` | `virtual void vfunc_1(`<br>`int nSelect)` |
| 2 | own | `vfunc_2` | `0x14107cf00` | `virtual int vfunc_2(`<br>`int nMsg)` |
| 3 | own | `vfunc_3` | `0x141082d80` | `virtual int vfunc_3(`<br>`)` |
| 4 | own | `vfunc_4` | `0x1410830c0` | `virtual void vfunc_4(`<br>`MS2Ptr<`<br>`CCinematicContent>`<br>`spContent)` |
| 5 | own | `vfunc_5` | `0x14107cf90` | `virtual void vfunc_5(`<br>`ASObj& obj)` |

### Vftable `0x142ea6a58` · subobject +0x0 · 6 slots

COL `0x1432869d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141082700` | `CCinematicComponent::~CCinematicComponent` | yes |
| 1 | `0x141083070` | `CCinematicComponent::vfunc_1` | yes |
| 2 | `0x14107cf00` | `CCinematicComponent::vfunc_2` | yes |
| 3 | `0x141082d80` | `CCinematicComponent::vfunc_3` | yes |
| 4 | `0x1410830c0` | `CCinematicComponent::vfunc_4` | yes |
| 5 | `0x14107cf90` | `CCinematicComponent::vfunc_5` | yes |

Vftable symbol(s): `??_7CCinematicComponent@@6B@`

---
[Class Atlas](Class-Atlas) · [Class Atlas - client-ms2](Class-Atlas---client-ms2)

