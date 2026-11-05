# Shared game data (src/ms2/commonfiles) (0-9 - C)

[Class Atlas](Class-Atlas) · [Class Atlas - commonfiles](Class-Atlas---commonfiles) · 196 classes.

The vftable tables are the exe RTTI slot tables, one per subobject offset. `In source` is yes when the target VA is an explicit source slot address or the symbol names a virtual declared by the source class. Source virtual declarations are kept on their own table; inherited slots are not repeated.

## _CTaxiPathInfo

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142d9af20` · source `src/ms2/commonfiles/taximanager.cpp:80` · status full

RTTI `_CTaxiPathInfo` · TD `0x143a66308` · 1 RTTI vftables, 1 slots · flags: unit-local-view, rtti-vftables

> // One station of the search (0x38, RTTI _CTaxiPathInfo).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nStation` |  |
| +0x20 | `Unk_TaxiPtr<_CTaxiPathInfo>` | `m_spPrev` |  |
| +0x30 | `int` | `m_nHops` |  |

### Vftable `0x142d9af20` · subobject +0x0 · 1 slots

COL `0x14324dbf8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140862d00` | `_CTaxiPathInfo::~_CTaxiPathInfo` | - |

Vftable symbol(s): `??_7_CTaxiPathInfo@@6B@`

## AdBannerData

**class** · size 0x60 (pin) · bases `CPtred` (source) · vftable `0x142ce6ac0` · source `src/ms2/commonfiles/adbannerdata.h:30` · status partial

RTTI `AdBannerData` · TD `0x143a53a68` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // adbannerdata.h - AdBannerData (RTTI .?AVAdBannerData@@, CPtred-derived, 0x60 bytes) and CAdBannerManager (RTTI

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nType` |  |
| +0x20 | `CStringW` | `m_strTypeName` |  |
| +0x28 | `CStringW` | `m_strName` |  |
| +0x30 | `CStringW` | `m_str30` |  |
| +0x38 | `CStringW` | `m_str38` |  |
| +0x40 | `CStringW` | `m_str40` |  |
| +0x48 | `int` | `m_nSlot` | (-1 = any) |
| +0x50 | `__int64` | `m_nBegin` |  |
| +0x58 | `__int64` | `m_nEnd` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~AdBannerData` | `0x14016e460` | `virtual ~AdBannerData() =`<br>`default` |

### Vftable `0x142ce6ac0` · subobject +0x0 · 1 slots

COL `0x143225350` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14016e5f0` | `AdBannerData::~AdBannerData` | yes |

Vftable symbol(s): `??_7AdBannerData@@6B@`

## AdditionalActionAdditional

**class** · size 0x150 (pin) · bases `CPtred` (source) · vftable `0x142ceaaa0` · source `src/ms2/commonfiles/additionalactionadditional.h:47` · status partial

RTTI `AdditionalActionAdditional` · TD `0x143a53c80` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nRandomCast` | "randomCast" |
| +0x20 | `ATL::CAtlArray<unsigned`<br>`short>` | `m_arrLevel` | "level" |
| +0x40 | `ATL::CAtlArray<unsigned>` | `m_arrSkillID` | "skillID" |
| +0x60 | `ATL::CAtlArray<unsigned>` | `m_arrLinkSkillID` | "linkSkillID" |
| +0x80 | `int` | `m_nSkillTarget` |  |
| +0x84 | `int` | `m_nSkillOwner` | (1 when 0) |
| +0x88 | `bool` | `m_bActiveByIntervalTick` |  |
| +0x8c | `float` | `m_fProbability` | (1.0) |
| +0x90 | `bool` | `m_bIsAllowDead` |  |
| +0x94 | `EventConditionType` | `m_eOwnerEvent` |  |
| +0x98 | `bool` | `m_bOwnerEventIgnore` |  |
| +0xa0 | `std::vector<unsigned>` | `m_vOwnerEventSkillID` |  |
| +0xb8 | `std::vector<unsigned>` | `m_vOwnerEventNoSkillID` |  |
| +0xd0 | `std::vector<unsigned>` | `m_vOwnerEventAdditionalID` |  |
| +0xe8 | `unsigned` | `m_nOwnerAdditionalID` |  |
| +0xec | `unsigned short` | `m_nOwnerAdditionalLevel` |  |
| +0xf0 | `unsigned` | `m_nOwnerAdditionalCount` |  |
| +0xf4 | `bool` | `m_bOwnerAdditionalMine` |  |
| +0xf8 | `unsigned` | `m_nOwnerNoAdditionalID` |  |
| +0xfc | `float` | `m_fOwnerHpLess` |  |
| +0x100 | `float` | `m_fOwnerHpOver` |  |
| +0x104 | `float` | `m_fOwnerSpLess` |  |
| +0x108 | `int` | `m_nOwnerRange` |  |
| +0x10c | `int` | `m_nOwnerRangeCountLess` |  |
| +0x110 | `int` | `m_nOwnerRangeCountOver` |  |
| +0x114 | `unsigned` | `m_nCasterAdditionalID` |  |
| +0x118 | `unsigned` | `m_nCasterAdditionalCount` |  |
| +0x11c | `unsigned` | `m_nCasterNoAdditionalID` |  |
| +0x120 | `EventConditionType` | `m_eCasterEvent` |  |
| +0x124 | `unsigned` | `m_nTargetAdditionalID` |  |
| +0x128 | `unsigned` | `m_nTargetAdditionalCount` |  |
| +0x12c | `bool` | `m_bTargetAdditionalMine` |  |
| +0x130 | `unsigned` | `m_nTargetNoAdditionalID` |  |
| +0x138 | `std::set<unsigned>` | `m_setTargetNpcIDs` |  |
| +0x148 | `float` | `m_fTargetHpLess` |  |
| +0x14c | `bool` | `m_bTargetNpcOnly` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~AdditionalActionAdditional` | `0x140185340` | `virtual`<br>`~AdditionalActionAdditional(`<br>`) = default` |

### Vftable `0x142ceaaa0` · subobject +0x0 · 1 slots

COL `0x143225748` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140185340` | `AdditionalActionAdditional::`<br>`~AdditionalActionAdditional` | yes |

Vftable symbol(s): `??_7AdditionalActionAdditional@@6B@`

## AdditionalActionSkill

**class** · size 0x48 (pin) · bases `CPtred` (source) · vftable `0x142ceaab0` · source `src/ms2/commonfiles/additionalactionadditional.h:98` · status full

RTTI `AdditionalActionSkill` · TD `0x143a53cb8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_nSkillID` |  |
| +0x1c | `unsigned short` | `m_nLevel` | (1) |
| +0x20 | `unsigned` | `m_nLinkSkillID` |  |
| +0x24 | `unsigned` | `m_nDelay` | (tick) |
| +0x28 | `unsigned` | `m_nRemoveDelay` | (tick) |
| +0x2c | `unsigned` | `m_nInterval` | (tick) |
| +0x30 | `int` | `m_nImmediateActive` |  |
| +0x34 | `int` | `m_nFireCount` | (1) |
| +0x38 | `int` | `m_nUseDirection` |  |
| +0x3c | `int` | `m_nUnk3c` | (compared, never read) |
| +0x40 | `int` | `m_nChainDistance` |  |

### Vftable `0x142ceaab0` · subobject +0x0 · 1 slots

COL `0x1432257c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140185380` | `AdditionalActionSkill::~AdditionalActionSkill` | - |

Vftable symbol(s): `??_7AdditionalActionSkill@@6B@`

## AdditionalData

**class** · size 0x50 (pin) · bases `CPtred` (source) · vftable `0x142ceaac0` · source `src/ms2/commonfiles/additionalactionadditional.h:125` · status partial

RTTI `AdditionalData` · TD `0x143a53d58` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_nID` | "id" |
| +0x1c | `BuffMainType` | `m_eMainType` |  |
| +0x20 | `bool` | `m_bIsDebuff` |  |
| +0x24 | `unsigned` | `m_nCategory` |  |
| +0x28 | `SkillGroupType` | `m_eSkillGroupType` |  |
| +0x30 | `std::vector<MS2Ptr<`<br>`AdditionalLevelData> >` | `m_vLevel` | (sorted by level) |
| +0x48 | `bool` | `m_b48` | FUN_140829c80(id) |
| +0x49 | `bool` | `m_b49` | FUN_140829cf0(id) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~AdditionalData` | `0x1401853c0` | `virtual ~AdditionalData(`<br>`) = default` |
| 1 | own | `ReadLevel` | `0x140171050` | `virtual void ReadLevel(`<br>`Unk_140165cf0* pElem)` |

### Vftable `0x142ceaac0` · subobject +0x0 · 2 slots

COL `0x143225948` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401853c0` | `AdditionalData::~AdditionalData` | yes |
| 1 | `0x140171050` | `AdditionalData::ReadLevel` | yes |

Vftable symbol(s): `??_7AdditionalData@@6B@`

## AdditionalLevelData

**class** · size 0x6b0 (pin) · bases `CObjectCount<AdditionalLevelData>`, `CPtred` (source) · vftable `0x142ceaad8` · source `src/ms2/commonfiles/additionalactionadditional.h:226` · status partial

RTTI `AdditionalLevelData` · TD `0x143a53ce8` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CObjectCount<class`<br>`AdditionalLevelData>` | 24 | -1 | 0 | 0 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `AdditionalData*` | `m_pParent` |  |
| +0x20 | `unsigned short` | `m_nLevel` |  |
| +0x24 | `int` | `m_nGroup` |  |
| +0x28 | `CStringW` | `m_strStringParam` |  |
| +0x30 | `unsigned` | `m_nEventBuffType` |  |
| +0x34 | `unsigned` | `m_nDurationTick` |  |
| +0x38 | `unsigned` | `m_nIntervalTick` |  |
| +0x3c | `unsigned` | `m_nDelayTick` |  |
| +0x40 | `int` | `m_nKeepCondition` |  |
| +0x44 | `int` | `m_nResetCondition` |  |
| +0x48 | `unsigned` | `m_nMaxBuffCount` | (1) |
| +0x4c | `int` | `m_nDotCondition` |  |
| +0x50 | `int` | `m_nInvokeEvent` |  |
| +0x54 | `float` | `m_f54` | (100.0, compared, not<br>read) |
| +0x58 | `float` | `m_fCoolDownTime` |  |
| +0x5c | `float` | `m_fClearDistanceFromCaster` |  |
| +0x60 | `bool` | `m_bUseInGameTime` |  |
| +0x61 | `bool` | `m_bDeadKeepEffect` |  |
| +0x62 | `bool` | `m_bLogoutClearEffect` |  |
| +0x63 | `bool` | `m_bLeaveFieldClearEffect` |  |
| +0x64 | `bool` | `m_bPvpOnOff` |  |
| +0x65 | `bool` | `m_bCasterKeepEffect` |  |
| +0x66 | `bool` | `m_bCasterIndividualEffect` |  |
| +0x67 | `bool` | `m_bClearEffectFromPVPZone` |  |
| +0x68 | `bool` | `m_bDoNotClearEffectFro`<br>`mEnterPVPZone` |  |
| +0x69 | `bool` | `m_bClearCooldownFromPVPZone` |  |
| +0x6a | `bool` | `m_bIgnoreReduceTimeCondition` |  |
| +0x6b | `bool` | `m_bDisableRevivalHere` |  |
| +0x6c | `bool` | `m_bImmediateActiveRequireSkill` |  |
| +0x70 | `int` | `m_nForceApplyTarget` |  |
| +0x74 | `unsigned` | `m_nSkillSetID` |  |
| +0x78 | `unsigned` | `m_nCostumeSetID` |  |
| +0x7c | `unsigned` | `m_nStatSetID` |  |
| +0x80 | `unsigned` | `m_nAttackPossibleEffectID` |  |
| +0x84 | `unsigned` | `m_nAttackPossibleIndiv`<br>`idualEffectID` |  |
| +0x88 | `std::set<unsigned>` | `m_setAttackPossibleSkillIDs` |  |
| +0x98 | `std::set<unsigned>` | `m_setAttackPossibleDotEffectIDs` |  |
| +0xa8 | `unsigned` | `m_nGroupIDs` |  |
| +0xac | `unsigned` | `m_nItemSlotDisable` |  |
| +0xb0 | `int` | `m_nTailEffect` |  |
| +0xb8 | `UIProperty` | `m_ui` |  |
| +0xd0 | `StatusProperty` | `m_status` |  |
| +0x130 | `MotionProperty` | `m_motion` |  |
| +0x1f8 | `DotDamageProperty` | `m_dotDamage` |  |
| +0x220 | `DotBuffProperty` | `m_dotBuff` |  |
| +0x22c | `ConsumeProperty` | `m_consume` |  |
| +0x238 | `ReflectProperty` | `m_reflect` |  |
| +0x268 | `RecoveryProperty` | `m_recovery` |  |
| +0x298 | `int` | `m_nHitImmuneBreak` | <Offensive> |
| +0x29c | `int` | `m_nInvincible` | <Defensive> |
| +0x2a0 | `ShieldProperty` | `m_shield` |  |
| +0x2b8 | `InvokeEffectProperty` | `m_invokeEffect` |  |
| +0x310 | `SpecialEffectProperty` | `m_specialEffect` |  |
| +0x338 | `SpreadProperty` | `m_spread` |  |
| +0x3b8 | `std::vector<MS2Ptr<`<br>`AdditionalActionAdditional>`<br>`>` | `m_vAdditional` | <Additional> |
| +0x3d0 | `std::vector<MS2Ptr<`<br>`AdditionalActionSkill>`<br>`>` | `m_vSkill` | <Skill> |
| +0x3e8 | `int` | `m_nExpValue` | <Exp value> |
| +0x3ec | `unsigned` | `m_nRideeID` | <Ridee> |
| +0x3f0 | `unsigned` | `m_nRemoveRechargingSkillID` | <RemoveRechargingCount> |
| +0x3f4 | `unsigned` | `m_nRemoveRechargingCount` |  |
| +0x3f8 | `bool` | `m_bCancelCheckSameCaster` | <CancelEffect> |
| +0x3f9 | `bool` | `m_bCancelPassiveEffect` |  |
| +0x400 | `ATL::CAtlArray<`<br>`unsigned>` | `m_arrCancelEffectCodes` |  |
| +0x420 | `ATL::CAtlArray<`<br>`unsigned>` | `m_arrCancelBuffCategories` |  |
| +0x440 | `ATL::CAtlMap<`<br>`unsigned, int>` | `m_mapModifyOverlapCount` | <ModifyOverlapCount><br>effect -> offset |
| +0x488 | `ATL::CAtlArray<`<br>`unsigned>` | `m_arrImmuneEffectCodes` | <ImmuneEffect> |
| +0x4a8 | `ATL::CAtlArray<`<br>`unsigned>` | `m_arrImmuneBuffCategories` |  |
| +0x4c8 | `ATL::CAtlArray<`<br>`unsigned>` | `m_arrResetSkillCodes` | <ResetSkillCoolDownTime> |
| +0x4e8 | `ATL::CAtlMap<`<br>`unsigned, std::pair<`<br>`float, float> >` | `m_mapModifyEffectDuration` | effect -> (factor,<br>value) |
| +0x530 | `ATL::CAtlMap<`<br>`unsigned, float>` | `m_mapModifySkillCooldown` | skill -> value |
| +0x578 | `bool` | `m_bAllowDeadState` |  |
| +0x579 | `bool` | `m_bOnlyShadowWorld` |  |
| +0x57a | `bool` | `m_bAllowBattleRidingState` |  |
| +0x57b | `bool` | `m_bOnlyBattleRidingState` |  |
| +0x57c | `float` | `m_fRequireDurationWithoutMove` |  |
| +0x580 | `int` | `m_nApplyPvPZoneType` |  |
| +0x584 | `unsigned` | `m_nJobCode` |  |
| +0x588 | `std::set<unsigned>` | `m_setFieldIDs` |  |
| +0x598 | `unsigned` | `m_nMapCategory` |  |
| +0x59c | `int` | `m_nMapContinent` |  |
| +0x5a0 | `Unk_DungeonGroupType` | `m_eDungeonGroupType` |  |
| +0x5a8 | `std::set<unsigned>` | `m_setUsedSkillIDs` |  |
| +0x5b8 | `int` | `m_nEquipHandL` |  |
| +0x5bc | `int` | `m_nEquipHandR` |  |
| +0x5c0 | `unsigned` | `m_nHasBuffID` |  |
| +0x5c4 | `unsigned short` | `m_nHasBuffLevel` |  |
| +0x5c8 | `unsigned` | `m_nHasBuffCount` |  |
| +0x5cc | `unsigned` | `m_nHasNotBuffID` |  |
| +0x5d0 | `bool` | `m_bCheckActivateBuff` |  |
| +0x5d4 | `EventConditionType` | `m_eEventCondition` |  |
| +0x5d8 | `int` | `m_nIgnoreOwnerEvent` |  |
| +0x5e0 | `ATL::CAtlArray<`<br>`Unk_CompareStat>` | `m_arrCompareStat` | <owner><compareStat> |
| +0x600 | `Unk_SkillOverlapCondition` | `m_overlapCondition` |  |
| +0x618 | `ATL::CAtlArray<`<br>`Unk_RequireState>` | `m_arrRequireStates` |  |
| +0x638 | `ATL::CAtlArray<`<br>`Unk_RequireSubState>` | `m_arrRequireSubStates` |  |
| +0x658 | `ATL::CAtlArray<`<br>`Unk_SkillMasteryType>` | `m_arrRequireMasteryTypes` |  |
| +0x678 | `ATL::CAtlArray<`<br>`unsigned>` | `m_arrRequireMasteryValues` |  |
| +0x698 | `unsigned` | `m_nCasterAdditionalID` |  |
| +0x69c | `unsigned` | `m_nCasterAdditionalCount` |  |
| +0x6a0 | `float` | `m_fCasterHpRate` |  |
| +0x6a4 | `Unk_CompareOp` | `m_eCasterHpOp` |  |
| +0x6a8 | `unsigned` | `m_nTargetAdditionalID` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~AdditionalLevelData` | `0x140185400` | `virtual`<br>`~AdditionalLevelData(`<br>`) = default` |
| 1 | own | `Load` | `0x140172a30` | `virtual bool Load(`<br>`Unk_140165cf0* pElem)` |

### Vftable `0x142ceaad8` · subobject +0x0 · 2 slots

COL `0x143225848` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140185400` | `AdditionalLevelData::~AdditionalLevelData` | yes |
| 1 | `0x140172a30` | `AdditionalLevelData::Load` | yes |

Vftable symbol(s): `??_7AdditionalLevelData@@6B@`

*Nested types:* `UIProperty`, `StatusProperty`, `OverlapKeepEffectProperty`, `MotionProperty`, `DotDamageProperty`, `DotBuffProperty`, `ConsumeProperty`, `ReflectProperty`, `RecoveryProperty`, `ShieldProperty`, `InvokeEffectProperty`, `SpecialEffectProperty`, `SpreadProperty`

## ArcadeOpenContext

**class** · size 0x40 (pin) · bases `CPtred` (source) · vftable `0x142d44210` · source `src/ms2/commonfiles/gameeventcontext.h:307` · status full

RTTI `ArcadeOpenContext` · TD `0x143a5b878` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_eventId` |  |
| +0x1c | `int` | `m_arcadeId` | "arcadeId" |
| +0x20 | `int` | `m_rewardCountPerDay` | "rewardCountPerDay" |
| - | `int` | `m_pad_24` |  |
| +0x28 | `std::vector<`<br>`ItemEntity>` | `m_rewards` |  |

### Vftable `0x142d44210` · subobject +0x0 · 1 slots

COL `0x143237750` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140411a00` | `ArcadeOpenContext::~ArcadeOpenContext` | - |

Vftable symbol(s): `??_7ArcadeOpenContext@@6B@`

## AttendGiftData

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142cec8a8` · source `src/ms2/commonfiles/attendgiftdatagroup.h:78` · status full

RTTI `AttendGiftData` · TD `0x143a53f98` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_nGiftId` | "giftID" |
| +0x20 | `std::vector<AttendGiftDataGroupPtr>` | `m_groups` |  |

### Vftable `0x142cec8a8` · subobject +0x0 · 1 slots

COL `0x143225e88` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401b1600` | `AttendGiftData::~AttendGiftData` | - |

Vftable symbol(s): `??_7AttendGiftData@@6B@`

## AttendGiftDataGroup

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142cec898` · source `src/ms2/commonfiles/attendgiftdatagroup.h:65` · status full

RTTI `AttendGiftDataGroup` · TD `0x143a53f68` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `std::vector<Unk_AttendPtr<ItemGift> >` | `m_gifts` |  |

### Vftable `0x142cec898` · subobject +0x0 · 1 slots

COL `0x143225e08` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401b1640` | `AttendGiftDataGroup::~AttendGiftDataGroup` | - |

Vftable symbol(s): `??_7AttendGiftDataGroup@@6B@`

## BannedWordData

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142d29558` · source `src/ms2/commonfiles/dynamicbanwordmanager.h:11` · status partial

RTTI `BannedWordData` · TD `0x143a57368` · 1 RTTI vftables, 1 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~BannedWordData` | - | `virtual ~BannedWordData() =`<br>`default` |

### Vftable `0x142d29558` · subobject +0x0 · 1 slots

COL `0x14322d3e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14034af30` | `BannedWordData::~BannedWordData` | yes |

Vftable symbol(s): `??_7BannedWordData@@6B@`

## BanTestMask

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstringtable.cpp:1558` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CStringW` | `m_src` |  |
| - | `CStringW` | `m_masked` |  |

## BanTestWord

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstringtable.cpp:1552` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CStringW` | `m_str` |  |
| - | `bool` | `m_bOk` |  |

## BingoContext

**class** · size 0x88 (pin) · bases `CPtred` (source) · vftable `0x142d44220` · source `src/ms2/commonfiles/gameeventcontext.h:390` · status full

RTTI `BingoContext` · TD `0x143a5b8a0` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const size_t` | `kBoardSize` | 5x5 board |
| +0x18 | `int` | `m_eventId` |  |
| - | `int` | `m_pad_1c` |  |
| +0x20 | `CMsTime` | `m_beginTime` |  |
| +0x30 | `CMsTime` | `m_endTime` |  |
| +0x40 | `int` | `m_freeItemId` |  |
| +0x44 | `int` | `m_cashItemId` |  |
| +0x48 | `ATL::CAtlArray<`<br>`RewardPtr>` | `m_rewards` | one item list per line<br>count |
| +0x68 | `ATL::CAtlArray<`<br>`NumbersPtr>` | `m_numbers` | one board per day |

### Vftable `0x142d44220` · subobject +0x0 · 1 slots

COL `0x1432377d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140411a40` | `BingoContext::~BingoContext` | - |

Vftable symbol(s): `??_7BingoContext@@6B@`

## BlueMarbleEventContext

**class** · size 0x80 (pin) · bases `CPtred` (source) · vftable `0x142d44140` · source `src/ms2/commonfiles/gameeventcontext.h:92` · status full

RTTI `BlueMarbleEventContext` · TD `0x143a5b658` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_eventId` |  |
| +0x20 | `CMsTime` | `m_endTime` |  |
| +0x30 | `unsigned` | `m_consumeItemID` | "consumeItemID" |
| +0x34 | `int` | `m_consumeItemCount` | "consumeItemCount" |
| +0x38 | `ATL::CRBMap<int, MS2Ptr<`<br>`ItemEntity> >` | `m_rewards` | by "round" |
| +0x68 | `std::vector<MS2Ptr<`<br>`BonusGameBlueMarbleSlot>`<br>`>` | `m_slots` |  |

### Vftable `0x142d44140` · subobject +0x0 · 1 slots

COL `0x1432370c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140411a80` | `BlueMarbleEventContext::`<br>`~BlueMarbleEventContext` | - |

Vftable symbol(s): `??_7BlueMarbleEventContext@@6B@`

## BonusGameBlueMarbleSlot

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142d44130` · source `src/ms2/commonfiles/gameevent.h:1991` · status full

RTTI `BonusGameBlueMarbleSlot` · TD `0x143a5b628` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `Unk_BlueMarbleSlotType` | `m_type` | "type" |
| +0x1c | `int` | `m_arg1` | "arg1" |
| +0x20 | `int` | `m_arg2` | "arg2" |

### Vftable `0x142d44130` · subobject +0x0 · 1 slots

COL `0x143237048` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140411ac0` | `BonusGameBlueMarbleSlot::`<br>`~BonusGameBlueMarbleSlot` | - |

Vftable symbol(s): `??_7BonusGameBlueMarbleSlot@@6B@`

## BurningLevelupContext

**class** · size 0xb8 (pin) · bases `CPtred` (source) · vftable `0x142d41600` · source `src/ms2/commonfiles/gameevent.h:194` · status full

RTTI `vftable` · TD `0x143a59e30` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // Generated from the exe RTTI: vftable slot lists (overridden slots declared, VAs in the comments) and the sizes of the

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_eventId` | (unsigned: the jumping<br>item log formats it as<br>one) |
| - | `int` | `m_pad_1c` |  |
| +0x20 | `__int64` | `m_endTime` |  |
| +0x28 | `std::set<int>` | `m_28` | the comma list of the<br>event's m_78 |
| +0x38 | `unsigned short` | `m_beginLevel` | "beginLevel" |
| +0x3a | `unsigned short` | `m_endLevel` | "endLevel" |
| +0x3c | `unsigned` | `m_burningBonus` | "burningBonus" |
| +0x40 | `int` | `m_additionalEffectId` | "additionalEffectId" |
| - | `int` | `m_pad_44` |  |
| +0x48 | `CStringW` | `m_setCharacterPopupStringKey` | "setCharacterPopupStringKey" |
| +0x50 | `CStringW` | `m_setCharacterPopupBottomStringKey` | "setCharacterPopupBottomStringKey" |
| +0x58 | `CStringW` | `m_descPopupStringKey` | "descPopupStringKey" |
| +0x60 | `CStringW` | `m_rewardUiTitleStringKey` | "rewardUiTitleStringKey" |
| +0x68 | `unsigned short` | `m_equipNametagSymbolId` | "equipNametagSymbolID" |
| - | `short` | `m_pad_6a[3]` |  |
| +0x70 | `std::vector<`<br>`ItemEntity>` | `m_rewardItems` | the items of the m_70<br>xml |
| +0x88 | `int` | `m_tutorialEndFieldId` | jumpingOption<br>"tutorialEndFieldId" |
| +0x8c | `unsigned short` | `m_8c` | the jumping item's<br>"targetLevel" function<br>parameter |
| - | `short` | `m_pad_8e` |  |
| +0x90 | `MS2Ptr<ItemEntity>` | `m_spJumpingItem` | the jumpingOption item<br>(a LevelPotion) |
| +0xa0 | `CStringW` | `m_jumpingItemDescPopupStringKey` | "jumpingItemDescPopupStringKey" |
| +0xa8 | `CStringW` | `m_jumpingItemNotifyStringKey` | "jumpingItemNotifyStringKey" |
| +0xb0 | `CStringW` | `m_jumpingCompleteStringKey` | "jumpingCompleteStringKey" |

### Vftable `0x142d41600` · subobject +0x0 · 1 slots

COL `0x143232d10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403e9850` | `BurningLevelupContext::~BurningLevelupContext` | - |

Vftable symbol(s): `??_7BurningLevelupContext@@6B@`

## CAchieve

**class** · size 0xe0 (pin) · bases `CObjectCount<CAchieve>`, `CPtred` (source) · vftable `0x142ce54f8` · source `src/ms2/commonfiles/achievecondition.h:32` · status full

RTTI `CAchieve` · TD `0x143a53860` · 1 RTTI vftables, 1 slots · 1 recovered slots · flags: rtti-vftables

> // One achievement of the player. RTTI .?AVCAchieve@@ (0xe0 bytes, vftable 0x142ce54f8, 1 slot).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CObjectCount<class`<br>`CAchieve>` | 24 | -1 | 0 | 0 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `float` | `m_18` |  |
| +0x20 | `MS2Ptr<CAchieveData>` | `m_pData` |  |
| +0x30 | `__int64` | `m_30` |  |
| +0x38 | `__int64` | `m_38` |  |
| +0x40 | `__int64` | `m_40` |  |
| +0x48 | `int` | `m_nId` |  |
| +0x4c | `int` | `m_nState` | (3 = completed) |
| +0x50 | `CAchieveCondition` | `m_cond` |  |
| +0x80 | `int` | `m_80` |  |
| +0x84 | `int` | `m_nStartGrade` |  |
| +0x88 | `int` | `m_nCurGrade` |  |
| +0x90 | `ATL::CAtlMap<DWORD,`<br>`__int64>` | `m_mapValue` | (key type: see the note in<br>achievecondition.cpp) |
| +0xd8 | `int` | `m_d8` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CAchieve` | `0x1401582b0` | `virtual ~CAchieve()` |

### Vftable `0x142ce54f8` · subobject +0x0 · 1 slots

COL `0x143224d78` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140159ab0` | `CAchieve::~CAchieve` | yes |

Vftable symbol(s): `??_7CAchieve@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/uibeautyshopdialog.cpp:250`, `src/ms2/client/ms2/uibeautyshopstyledialog.cpp:199`

## CAchieveCondition

**class** · size 0x30 (pin) · bases `CObjectCount<CAchieveCondition>`, `CConditionCommon` (source) · vftable `0x142ce54b0` · source `src/ms2/commonfiles/achievecondition.h:18` · status partial

RTTI `CAchieveCondition` · TD `0x143a537d0` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

> // Progress counter of one achievement grade. RTTI .?AVCAchieveCondition@@ (0x30 bytes, vftable 0x142ce54b0: the

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CObjectCount<class`<br>`CAchieveCondition>` | 40 | -1 | 0 | 0 | 64 | yes |
| 2 | `CConditionCommon` | 0 | -1 | 0 | 1 | 64 | yes |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `__int64` | `m_nGoal` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CAchieveCondition` | `0x1401580f0` | `virtual`<br>`~CAchieveCondition()` |

### Vftable `0x142ce54b0` · subobject +0x0 · 8 slots

COL `0x143224c18` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140159af0` | `CAchieveCondition::~CAchieveCondition` | yes |
| 1 | `0x14029f040` | `CConditionCommon::vfunc_1` | yes |
| 2 | `0x14029f070` | `CConditionCommon::vfunc_2` | yes |
| 3 | `0x14029f090` | `CConditionCommon::vfunc_3` | yes |
| 4 | `0x14029f0d0` | `CConditionCommon::vfunc_4` | yes |
| 5 | `0x14029f110` | `CConditionCommon::vfunc_5` | yes |
| 6 | `0x14029f180` | `CConditionCommon::vfunc_6` | yes |
| 7 | `0x14029f1f0` | `CConditionCommon::vfunc_7` | yes |

Vftable symbol(s): `??_7CAchieveCondition@@6B@`

## CAchieveData

**class** · size 0xf8 (pin) · bases `CObjectCount<CAchieveData>`, `CCacheData`, `CValidData<CAchieveData>` (source) · vftable `0x142ce68c0` (base subobject) · source `src/ms2/commonfiles/achievedata.h:54` · status partial

RTTI `CAchieveData` · TD `0x143a53980` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // One achievement. RTTI .?AVCAchieveData@@, 0xf8 bytes; bases CObjectCount<CAchieveData> (empty, +0x30),

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CObjectCount<class`<br>`CAchieveData>` | 48 | -1 | 0 | 0 | 64 | yes |
| 2 | `CCacheData` | 0 | -1 | 0 | 1 | 64 | yes |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `CValidData<class`<br>`CAchieveData>` | 40 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` |  |
| +0x30 | `int` | `m_nAccount` | ("account") |
| +0x34 | `unsigned` | `m_nId` | ("id") |
| +0x38 | `int` | `m_nType` | (id / 10000000) |
| +0x3c | `int` | `m_nMaxGrade` |  |
| +0x40 | `int` | `m_nFirstGrade` | (ctor: 0x7fffffff) |
| - | `int` | `m_pad_44` |  |
| +0x48 | `CString` | `m_strIcon` | ("icon") |
| +0x50 | `int` | `m_nNoticePercent` | ("noticePercent", ctor:<br>1) |
| - | `int` | `m_pad_54` |  |
| +0x58 | `CStringW` | `m_strFeature` | ("feature") |
| +0x60 | `CString` | `m_strLocale` | ("locale") |
| +0x68 | `int` | `m_nLocking` | ("locking") |
| +0x6c | `int` | `m_nSurvival` | (1 when contentsTag<br>contains "Survival") |
| +0x70 | `int` | `m_nCategory` | ((id / 1000000) % 10) |
| - | `int` | `m_pad_74` |  |
| +0x78 | `CString` | `m_strCategoryTag` | ("categoryTag") |
| +0x80 | `CString` | `m_strContentsTag` | ("contentsTag") |
| +0x88 | `int` | `m_nRequireType` | ("uiFilterType": 1<br>event name, 2 event id) |
| - | `int` | `m_pad_8c` |  |
| +0x90 | `ATL::CAtlArray<`<br>`CStringW>` | `m_aRequire` | ("uiFilterValue") |
| +0xb0 | `ATL::CAtlMap<int,`<br>`MS2Ptr<`<br>`CAchieveGradeData> >` | `m_mapGrade` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CAchieveData` | `0x14015b7d0` | `virtual ~CAchieveData()` |

### Vftable `0x142ce68c0` · subobject +0x0 · 1 slots

COL `0x143225120` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140165070` | `CAchieveData::~CAchieveData` | yes |

### Vftable `0x142ce68d0` · subobject +0x28 · 1 slots

COL `0x143225300` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140164f98` | `CAchieveData::~CAchieveData` | yes |

Vftable symbol(s): `??_7CAchieveData@@6BCCacheData@@@`, `??_7CAchieveData@@6B?$CValidData@VCAchieveData@@@@@`

## CAchieveGradeData

**class** · size 0x90 (pin) · bases `CPtred` (source) · vftable `0x142ce68a0` · source `src/ms2/commonfiles/achievedata.h:35` · status partial

RTTI `CAchieveGradeData` · TD `0x143a539a8` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // One grade (step) of an achievement. RTTI .?AVCAchieveGradeData@@, 0x90 bytes, vftable 0x142ce68a0.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nGrade` |  |
| - | `int` | `m_pad_1c` |  |
| +0x20 | `Unk_AchieveReward` | `m_reward` |  |
| +0x80 | `MS2Ptr<CConditionCommonData>` | `m_pCondition` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CAchieveGradeData` | `0x14015b540` | `virtual`<br>`~CAchieveGradeData()` |

### Vftable `0x142ce68a0` · subobject +0x0 · 1 slots

COL `0x1432250a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401650b0` | `CAchieveGradeData::~CAchieveGradeData` | yes |

Vftable symbol(s): `??_7CAchieveGradeData@@6B@`

## CAdBannerManager

**class** · size 0x68 (pin) · vftable unknown · source `src/ms2/commonfiles/adbannerdata.h:84` · status full

RTTI `AdBannerData` · TD `0x143a686f0`

> // adbannerdata.h - AdBannerData (RTTI .?AVAdBannerData@@, CPtred-derived, 0x60 bytes) and CAdBannerManager (RTTI

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `Unk_AdbArray` | `m_banners` |  |
| +0x20 | `ATL::CAtlMap<`<br>`EAdBannerType, CStringW>` | `m_typeNames` | 1 cash, 2 merat, 3 pcbang,<br>4 playgift, 5 title |

## CAdventureLevelAbility

**struct** · size 0x1c (pin) · vftable unknown · source `src/ms2/commonfiles/adventureleveltablehelper.h:39` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `unsigned` | `m_nEffectId` |  |
| +0x04 | `int` | `m_nId` | "id"; 0 means no ability |
| +0x08 | `unsigned` | `m_nRequireLevel` |  |
| +0x0c | `int` | `m_nInterval` | level step per extra count |
| +0x10 | `int` | `m_nMaxCount` | (read as a ushort) |
| +0x14 | `float` | `m_fStartValue` |  |
| +0x18 | `float` | `m_fAddValue` |  |

## CAdventureLevelMission

**struct** · size 0x14 (pin) · vftable unknown · source `src/ms2/commonfiles/adventureleveltablehelper.h:56` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_nCount` | missionCount |
| - | `int` | `m_nOne` | always 1 |
| - | `unsigned` | `m_nItemId` |  |
| - | `int` | `m_nItemRank` |  |
| - | `int` | `m_nItemCount` |  |

## CAdventureLevelReward

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/commonfiles/adventureleveltablehelper.h:29` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_nType` | 0 none, 1 "item", 2 "statPoint" |
| - | `int` | `m_nId` |  |
| - | `int` | `m_nRank` |  |
| - | `int` | `m_nValue` |  |

## CAdventureLevelTable

**class** · size 0x90 (pin) · bases `TSingleton<CAdventureLevelTable>`, `CValidData<CAdventureLevelTable>` (source) · vftable `0x142ceb9d8` (base subobject) · source `src/ms2/commonfiles/adventureleveltablehelper.h:86` · status partial

RTTI `names` · TD `0x143a53e40` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, rtti-vftables

> // adventureleveltablehelper.h - CAdventureLevelTableHelper / CAdventureLevelTable / CAdventureLevelMissionData (RTTI names).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CAdventureLevelTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CAdventureLevelTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `std::map<unsigned`<br>`long long, unsigned`<br>`long long>` | `m_map10` | placeholder, never<br>filled (a 16-byte map:<br>_Tidy takes the iterator<br>conversion) |
| +0x20 | `std::map<unsigned,`<br>`Unk_ALValue>` | `m_map20` | placeholder, never<br>filled |
| +0x30 | `std::vector<unsigned>` | `m_vecLevels` | reward levels in file<br>order |
| +0x48 | `std::map<unsigned,`<br>`CAdventureLevelReward>` | `m_mapReward` |  |
| +0x58 | `std::vector<unsigned>` | `m_vecAbilityIds` | sorted by required level |
| +0x70 | `std::map<unsigned,`<br>`CAdventureLevelAbility>` | `m_mapAbility` |  |
| +0x80 | `std::map<unsigned,`<br>`CAdventureLevelMission>` | `m_mapMission` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CAdventureLevelTable` | `0x140195c60` | `virtual`<br>`~CAdventureLevelTable(`<br>`)` |

### Vftable `0x142ceb9d8` · subobject +0x0 · 1 slots

COL `0x143225b40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14019d430` | `CAdventureLevelTable::~CAdventureLevelTable` | yes |

### Vftable `0x142ceb9e8` · subobject +0x8 · 1 slots

COL `0x143225c90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14019d3a0` | `CAdventureLevelTable::~CAdventureLevelTable` | yes |

Vftable symbol(s): `??_7CAdventureLevelTable@@6B?$TSingleton@VCAdventureLevelTable@@@@@`, `??_7CAdventureLevelTable@@6B?$CValidData@VCAdventureLevelTable@@@@@`

## CAdventureLevelTableHelper

**class** · size 0x10 (pin) · bases `TSingleton<CAdventureLevelTableHelper>` (source) · vftable `0x142ceae80` · source `src/ms2/commonfiles/adventureleveltablehelper.h:67` · status partial

RTTI `names` · TD `0x143a53d80` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // adventureleveltablehelper.h - CAdventureLevelTableHelper / CAdventureLevelTable / CAdventureLevelMissionData (RTTI names).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CAdventureLevelTableHelper>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `CAdventureLevelAbility*` | `m_pCurrent` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CAdventureLevelTableHelper` | `0x1401954b0` | `virtual`<br>`~CAdventureLevelTableHelper(`<br>`)` |

### Vftable `0x142ceae80` · subobject +0x0 · 1 slots

COL `0x1432259c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140195860` | `CAdventureLevelTableHelper::`<br>`~CAdventureLevelTableHelper` | yes |

Vftable symbol(s): `??_7CAdventureLevelTableHelper@@6B@`

## CBankData

**class** · size 0x48 (pin) · bases `CPtred` (source) · vftable `0x142cecd90` · source `src/ms2/commonfiles/banktable.h:32` · status partial

RTTI `CBankData` · TD `0x143a54080` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nId` | "id" |
| +0x1c | `int` | `m_nSlotCount` | "slotCount" |
| +0x20 | `int` | `m_nUseCash` | "useCash" |
| +0x28 | `ATL::CAtlArray<int>` | `m_slots` | allowed flag per bank id (0<br>.. max id) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CBankData` | `0x1401b3df0` | `virtual ~CBankData()` |

### Vftable `0x142cecd90` · subobject +0x0 · 1 slots

COL `0x143226080` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401b5340` | `CBankData::~CBankData` | yes |

Vftable symbol(s): `??_7CBankData@@6B@`

## CBankItemDefine

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142cecd80` · source `src/ms2/commonfiles/banktable.h:17` · status partial

RTTI `CBankItemDefine` · TD `0x143a54058` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nId` | "id" (the bank id) |
| +0x1c | `int` | `m_nSlot` | "slot" (enum parsed from its name) |
| +0x20 | `int` | `m_nType` | "type" |
| +0x24 | `int` | `m_nSubType` | "subType" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CBankItemDefine` | `0x1401b3ce0` | `virtual ~CBankItemDefine(`<br>`)` |

### Vftable `0x142cecd80` · subobject +0x0 · 1 slots

COL `0x143226000` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401b5380` | `CBankItemDefine::~CBankItemDefine` | yes |

Vftable symbol(s): `??_7CBankItemDefine@@6B@`

## CBankTable

**class** · size 0xa8 (pin) · bases `TSingleton<CBankTable>`, `CValidData<CBankTable>` (source) · vftable `0x142cecdc0` (base subobject) · source `src/ms2/commonfiles/banktable.h:53` · status partial

RTTI `CBankTable` · TD `0x143a54030` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // RTTI CBankTable, 0xa8 bytes: TSingleton at +0, CValidData at +8.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CBankTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CBankTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` |  |
| +0x10 | `CLockCriticalSection` | `m_lock` |  |
| +0x40 | `DataMap` | `m_banks` |  |
| +0x70 | `DefineList` | `m_defines` |  |
| +0xa0 | `int` | `m_nMaxId` | largest itemDefine id |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CBankTable` | `0x1401b4060` | `virtual ~CBankTable()` |

### Vftable `0x142cecdc0` · subobject +0x0 · 1 slots

COL `0x143226100` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401b53c0` | `CBankTable::~CBankTable` | yes |

### Vftable `0x142cecdd0` · subobject +0x8 · 1 slots

COL `0x143226250` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401b52b0` | `CBankTable::~CBankTable` | yes |

Vftable symbol(s): `??_7CBankTable@@6B?$TSingleton@VCBankTable@@@@@`, `??_7CBankTable@@6B?$CValidData@VCBankTable@@@@@`

## CBannedWordFilter

**class** · size 0xc8 (pin) · bases `CPtred` (source) · vftable `0x142d29568` · source `src/ms2/commonfiles/dynamicbanwordmanager.h:46` · status partial

RTTI `CBannedWordFilter` · TD `0x143a57390` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `version` |  |
| - | `Map` | `words` |  |
| - | `TextFilterUnit` | `filter` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CBannedWordFilter` | - | `virtual ~CBannedWordFilter(`<br>`) = default` |

### Vftable `0x142d29568` · subobject +0x0 · 1 slots

COL `0x14322d460` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14034afb0` | `CBannedWordFilter::~CBannedWordFilter` | yes |

Vftable symbol(s): `??_7CBannedWordFilter@@6B@`

## CBanTextChecker

**class** · size 0x3e8 (pin) · bases `CPtred`, `CValidData<CBanTextChecker>` (source) · vftable `0x142d129a8` (base subobject) · source `src/ms2/commonfiles/commonstringtable.h:75` · status partial

RTTI `CBanTextChecker` · TD `0x143a551c0` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CBanTextChecker>` | 24 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `TextFilterUnit` | `m_trieBanUrl` | Table/banUrl.xml |
| +0x98 | `TextFilterUnit` | `m_trieBanWord` | Table/banWord.xml |
| +0x110 | `TextFilterUnit` | `m_trieBanWordAll` | Table/banWordAll.xml |
| +0x188 | `TextFilterUnit` | `m_trieReserveWord` | Table/reserveWord.xml |
| +0x200 | `TextFilterUnit` | `m_trieReserveIdAny` | Table/reserveIDAny.xml |
| +0x278 | `TextFilterUnit` | `m_trieUgcBanWord` | Table/ugcBanWord.xml |
| +0x2f0 | `TextFilterUnit` | `m_trieStartWith` | Table/startWithWord.xml |
| +0x368 | `std::set<CStringW>` | `m_setReserveIdAll` | Table/reserveIDAll.xml<br>(lower-cased) |
| +0x378 | `ATL::CRBMap<`<br>`CStringW, CStringW>` | `m_mapUrlHash` | url prefix -> its hash<br>as text |
| +0x3a8 | `ATL::CRBMap<`<br>`unsigned,`<br>`Unk_BanWordPtr>` | `m_mapBanWords` |  |
| +0x3d8 | `std::map<unsigned,`<br>`int>` | `m_mapCharClass` |  |
| static | `bool` | `s_bInit` | DAT_143aacc48 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CBanTextChecker` | `0x1402249e0` | `virtual ~CBanTextChecker(`<br>`)` |

### Vftable `0x142d129a8` · subobject +0x0 · 1 slots

COL `0x143228ab8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14025d3f0` | `CBanTextChecker::~CBanTextChecker` | yes |

### Vftable `0x142d129b8` · subobject +0x18 · 1 slots

COL `0x143228b68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14025d2a8` | `CBanTextChecker::~CBanTextChecker` | yes |

Vftable symbol(s): `??_7CBanTextChecker@@6BCPtred@@@`, `??_7CBanTextChecker@@6B?$CValidData@VCBanTextChecker@@@@@`

*Nested types:* `CheckerErrStringPackage`, `CheckerOption`, `CheckerLimit`

## CBeautyShopData

**class** · size 0xb8 (pin) · bases `CBeautyShopDataCommon` (source) · vftable `0x142d7e748` · source `src/ms2/commonfiles/npcshopdata.h:297` · status full

RTTI `CBeautyShopData` · TD `0x143a61d28` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // A beauty shop (RTTI .?AVCBeautyShopData@@, 0xb8 bytes, ctor 0x1406e4500).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CBeautyShopDataCommon` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xa8 | `MS2Ptr<CBeautyShopItemGroups>` | `m_spGroups` |  |

### Vftable `0x142d7e748` · subobject +0x0 · 1 slots

COL `0x1432458d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406f0d40` | `CBeautyShopData::~CBeautyShopData` | - |

Vftable symbol(s): `??_7CBeautyShopData@@6B@`

## CBeautyShopDataCommon

**class** · size 0xa8 (pin) · bases `CPtred` (source) · vftable `0x142d7e718` · source `src/ms2/commonfiles/npcshopdata.h:201` · status full

RTTI `CBeautyShopDataCommon` · TD `0x143a61c98` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // The beauty shop data both sides share (RTTI .?AVCBeautyShopDataCommon@@, 0xa8 bytes, ctor 0x1406e3c50).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_nShopId` |  |
| +0x1c | `unsigned` | `m_nCategory` |  |
| +0x20 | `unsigned` | `m_nDisplayCouponId` |  |
| +0x24 | `bool` | `m_b24` |  |
| +0x28 | `unsigned` | `m_nReturnCouponId` |  |
| +0x2c | `unsigned` | `m_n2c` |  |
| +0x30 | `bool` | `m_b30` |  |
| +0x38 | `TShopPaymentAttr` | `m_payment` |  |
| +0x70 | `TShopPaymentAttr` | `m_recolorPayment` |  |

### Vftable `0x142d7e718` · subobject +0x0 · 1 slots

COL `0x143245750` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406f0dc0` | `CBeautyShopDataCommon::~CBeautyShopDataCommon` | - |

Vftable symbol(s): `??_7CBeautyShopDataCommon@@6B@`

## CBeautyShopItem

**class** · size 0x68 (pin) · bases `CPtred` (source) · vftable `0x142d7e708` · source `src/ms2/commonfiles/npcshopdata.h:179` · status full

RTTI `CBeautyShopItem` · TD `0x143a61c70` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // One beauty shop product (RTTI .?AVCBeautyShopItem@@, 0x68 bytes, ctor 0x1406e3690).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_nItemId` | id |
| +0x1c | `unsigned` | `m_nWeight` | weight |
| +0x20 | `int` | `m_nSaleTag` | saleTag |
| +0x24 | `unsigned short` | `m_nRequireLevel` | requireLevel |
| +0x28 | `unsigned` | `m_nAchieveId` | achieveID |
| +0x2c | `int` | `m_nAchieveGrade` | achieveGrade |
| +0x30 | `TShopPaymentAttr` | `m_payment` |  |

### Vftable `0x142d7e708` · subobject +0x0 · 1 slots

COL `0x1432456d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406f0e00` | `CBeautyShopItem::~CBeautyShopItem` | - |

Vftable symbol(s): `??_7CBeautyShopItem@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/uibeautyshopdialog.cpp:277`

## CBeautyShopItemGroup

**class** · size 0x78 (pin) · bases `CPtred` (source) · vftable `0x142d7e728` · source `src/ms2/commonfiles/npcshopdata.h:225` · status full

RTTI `CBeautyShopItemGroup` · TD `0x143a61cc8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // Products of one sale period, per gender (RTTI .?AVCBeautyShopItemGroup@@, 0x78 bytes, ctor 0x1406e3e40).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_nKey` |  |
| +0x20 | `CString` | `m_strName` |  |
| +0x28 | `unsigned` | `m_nValue` |  |
| +0x2c | `unsigned` | `m_aWeight[2]` |  |
| +0x38 | `ATL::CAtlArray<MS2Ptr<CBeautyShopItem> >` | `m_aItems[2]` |  |

### Vftable `0x142d7e728` · subobject +0x0 · 1 slots

COL `0x1432457d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406f0e40` | `CBeautyShopItemGroup::~CBeautyShopItemGroup` | - |

Vftable symbol(s): `??_7CBeautyShopItemGroup@@6B@`

## CBeautyShopItemGroups

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142d7e738` · source `src/ms2/commonfiles/npcshopdata.h:245` · status full

RTTI `CBeautyShopItemGroups` · TD `0x143a61cf8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // The item groups by start time (RTTI .?AVCBeautyShopItemGroups@@, 0x28 bytes, ctor 0x1406eea20).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `std::map<__int64, MS2Ptr<CBeautyShopItemGroup>`<br>`>` | `m_groups` |  |

### Vftable `0x142d7e738` · subobject +0x0 · 1 slots

COL `0x143245850` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406f0e80` | `CBeautyShopItemGroups::~CBeautyShopItemGroups` | - |

Vftable symbol(s): `??_7CBeautyShopItemGroups@@6B@`

## CBlackMarketItemOption

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142ced930` · source `src/ms2/commonfiles/blackmarketitemoption.h:183` · status partial

RTTI `CBlackMarketItemOption` · TD `0x143a54258` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned long long` | `m_qw18` |  |
| +0x20 | `unsigned long long` | `m_qw20` |  |
| +0x28 | `unsigned int` | `m_dw28` |  |
| +0x2c | `unsigned int` | `m_dw2c` |  |
| +0x30 | `unsigned int` | `m_dw30` |  |
| - | `unsigned int` | `m_pad34` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CBlackMarketItemOption` | `0x1401bdb30` | `virtual`<br>`~CBlackMarketItemOption(`<br>`)` |

### Vftable `0x142ced930` · subobject +0x0 · 1 slots

COL `0x143226518` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401c0230` | `CBlackMarketItemOption::`<br>`~CBlackMarketItemOption` | yes |

Vftable symbol(s): `??_7CBlackMarketItemOption@@6B@`

## CBlackMarketProduct

**class** · size 0x90 (scan) · bases `CPtred` (source) · vftable `0x142ced940` · source `src/ms2/commonfiles/blackmarketitemoption.h:240` · status partial

RTTI `CBlackMarketProduct` · TD `0x143a54288` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned long long` | `m_qw18` |  |
| +0x20 | `unsigned long long` | `m_qw20` |  |
| +0x28 | `unsigned long long` | `m_qw28` |  |
| +0x30 | `long long` | `m_nExpire` | end of the sale |
| +0x38 | `MS2Ptr<CItem>` | `m_item` |  |
| +0x48 | `int` | `m_nCount` |  |
| +0x4c | `int` | `m_nBought` |  |
| +0x50 | `long long` | `m_nUnitPrice` |  |
| +0x58 | `unsigned long long` | `m_qw58` |  |
| +0x60 | `int` | `m_n60` |  |
| - | `int` | `m_pad64` |  |
| +0x68 | `unsigned long long` | `m_qw68` |  |
| +0x70 | `unsigned long long` | `m_qw70` |  |
| +0x78 | `unsigned long long` | `m_qw78` |  |
| +0x80 | `int` | `m_nStateA` |  |
| +0x84 | `int` | `m_nStateB` |  |
| +0x88 | `int` | `m_n88` |  |
| +0x8c | `int` | `m_n8c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CBlackMarketProduct` | `0x1401bdc30` | `virtual`<br>`~CBlackMarketProduct(`<br>`)` |

### Vftable `0x142ced940` · subobject +0x0 · 1 slots

COL `0x143226598` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401c0270` | `CBlackMarketProduct::~CBlackMarketProduct` | yes |

Vftable symbol(s): `??_7CBlackMarketProduct@@6B@`

## CBlackMarketSchCond

**class** · size 0x80 (scan) · bases `CPtred` (source) · vftable `0x142ced950` · source `src/ms2/commonfiles/blackmarketitemoption.h:279` · status partial

RTTI `CBlackMarketSchCond` · TD `0x143a542b8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned int` | `m_dw18` |  |
| +0x1c | `unsigned int` | `m_dw1c` |  |
| +0x20 | `unsigned int` | `m_dw20` |  |
| +0x24 | `unsigned int` | `m_dw24` |  |
| +0x28 | `unsigned int` | `m_dw28` |  |
| +0x2c | `unsigned int` | `m_dw2c` |  |
| +0x30 | `unsigned int` | `m_dw30` |  |
| +0x34 | `unsigned int` | `m_dw34` |  |
| +0x38 | `unsigned int` | `m_dw38` |  |
| +0x3c | `unsigned int` | `m_dw3c` |  |
| +0x40 | `CStringW` | `m_strName` |  |
| +0x48 | `unsigned int` | `m_dw48` |  |
| +0x4c | `unsigned int` | `m_dw4c` |  |
| +0x50 | `unsigned int` | `m_dw50` |  |
| +0x54 | `unsigned int` | `m_dw54` |  |
| +0x58 | `unsigned int` | `m_dw58` |  |
| +0x5c | `unsigned int` | `m_dw5c` |  |
| +0x60 | `unsigned int` | `m_dw60` |  |
| +0x64 | `unsigned int` | `m_aMin[3]` |  |
| +0x70 | `unsigned int` | `m_aMax[3]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CBlackMarketSchCond` | `0x1401be570` | `virtual`<br>`~CBlackMarketSchCond(`<br>`)` |

### Vftable `0x142ced950` · subobject +0x0 · 1 slots

COL `0x143226618` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401c02b0` | `CBlackMarketSchCond::~CBlackMarketSchCond` | yes |

Vftable symbol(s): `??_7CBlackMarketSchCond@@6B@`

## CBlackMarketTable

**class** · size 0x120 (pin) · bases `TSingleton<CBlackMarketTable>`, `CCacheData`, `CValidData<CBlackMarketTable>` (source) · vftable `0x142cedee0` (base subobject) · source `src/ms2/commonfiles/blackmarketitemoption.h:328` · status partial

RTTI `CBlackMarketTable` · TD `0x143a543d8` · 3 RTTI vftables, 3 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // RTTI CBlackMarketTable, 0x120 bytes: TSingleton at +0, the CCacheData base at +8 (path of the loaded file),

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CBlackMarketTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CCacheData` | 8 | -1 | 0 | 1 | 64 | yes |
| 3 | `CPtred` | 8 | -1 | 0 | 0 | 64 | - |
| 4 | `CValidData<class`<br>`CBlackMarketTable>` | 48 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `class` | `TabInfo` |  |
| static | `bool` | `s_bInit` |  |
| +0x38 | `TabListPtr` | `m_tabs` | top level tabs |
| +0x48 | `OptionMap` | `m_options` | option id -> stat table ids |
| +0x90 | `StatTableMap` | `m_statTables` | stat table id -> stats |
| +0xd8 | `TabMap` | `m_tabById` | every tab by its id |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CBlackMarketTable` | `0x1401c3cc0` | `virtual`<br>`~CBlackMarketTable()` |

### Vftable `0x142cedee0` · subobject +0x0 · 1 slots

COL `0x143226718` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401c5da0` | `CBlackMarketTable::~CBlackMarketTable` | yes |

### Vftable `0x142cedef0` · subobject +0x8 · 1 slots

COL `0x1432268c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401c5c00` | `CBlackMarketTable::~CBlackMarketTable` | yes |

### Vftable `0x142cedf00` · subobject +0x30 · 1 slots

COL `0x1432268f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401c5c0c` | `CBlackMarketTable::~CBlackMarketTable` | yes |

Vftable symbol(s): `??_7CBlackMarketTable@@6B?$TSingleton@VCBlackMarketTable@@@@@`, `??_7CBlackMarketTable@@6BCCacheData@@@`, `??_7CBlackMarketTable@@6B?$CValidData@VCBlackMarketTable@@@@@`

*Nested types:* `StatInfo`, `TabInfo`

## CBlackMarketUtil

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/blackmarketitemoption.h:407` · status partial

RTTI `CBlackMarketUtil` · flags: size-unknown, offsets-incomplete

> // RTTI CBlackMarketUtil: static helpers (only the init guard lives in the class).

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` |  |

## CBlockChecker

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142cee2e8` · source `src/ms2/commonfiles/blockchecker.h:42` · status partial

RTTI `CBlockChecker` · TD `0x143a54678` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // CBlockChecker recovered from RTTI; helper and field names inferred.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `ATL::CAtlArray<BlockPtr>` | `m_records` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CBlockChecker` | - | `virtual ~CBlockChecker()` |

### Vftable `0x142cee2e8` · subobject +0x0 · 1 slots

COL `0x143226be8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401cb460` | `CBlockChecker::~CBlockChecker` | yes |

Vftable symbol(s): `??_7CBlockChecker@@6B@`

## CByteBuffer

**class** · size 0x40 (pin) · bases `CIOBuffer`, `CInputStream`, `COutputStream` (source) · vftable `0x142d53c88` (base subobject) · source `src/ms2/commonfiles/stream.h:63` · status partial

RTTI `CByteBuffer` · TD `0x143a5cae8` · 3 RTTI vftables, 37 slots · flags: vtable-base-only, rtti-vftables

> // CByteBuffer and stream base names recovered from RTTI; helper names inferred.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CIOBuffer` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CInputStream` | 8 | -1 | 0 | 0 | 64 | yes |
| 3 | `COutputStream` | 16 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `ATL::CAtlArray<unsigned char>` | `m_aByteBuff` |  |
| +0x38 | `unsigned` | `m_uOffset` |  |
| +0x3c | `unsigned` | `m_uLength` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2(int n,unsigned`<br>`uOffset)` |

### Vftable `0x142d53c88` · subobject +0x0 · 3 slots

COL `0x14323a628` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140518920` | `CByteBuffer::GetOffset` | - |
| 1 | `0x140518a50` | `CByteBuffer::GetType` | - |
| 2 | `0x14083a300` | `CByteBuffer::vfunc_2` | yes |

### Vftable `0x142d53ca8` · subobject +0x8 · 17 slots

COL `0x14323a6e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14083a580` | `CByteBuffer::ReadBool` | - |
| 1 | `0x14083a5d0` | `CByteBuffer::ReadUInt8` | - |
| 2 | `0x14083a650` | `CByteBuffer::ReadInt16` | - |
| 3 | `0x14083a6d0` | `CByteBuffer::ReadInt32` | - |
| 4 | `0x14083a750` | `CByteBuffer::ReadInt64` | - |
| 5 | `0x14083a7d0` | `CByteBuffer::ReadFloat` | - |
| 6 | `0x14083a850` | `CByteBuffer::ReadUnicodeStringA` | - |
| 7 | `0x14083a920` | `CByteBuffer::ReadString` | - |
| 8 | `0x14083a9e0` | `CByteBuffer::ReadUnicodeString` | - |
| 9 | `0x14083aaa0` | `CByteBuffer::ReadBytes` | - |
| 10 | `0x14083ab30` | `CByteBuffer::ReadVector3` | - |
| 11 | `0x14083abe0` | `CByteBuffer::ReadVector3Short` | - |
| 12 | `0x14083aca0` | `CByteBuffer::ReadShortX10` | - |
| 13 | `0x14083acf0` | `CByteBuffer::ReadShortX100` | - |
| 14 | `0x14083ad40` | `CByteBuffer::ReadShortScaled` | - |
| 15 | `0x14083ad90` | `CByteBuffer::ReadShortDiv10` | - |
| 16 | `0x14083ade0` | `CByteBuffer::ReadShortDivScaled` | - |

### Vftable `0x142d53d38` · subobject +0x10 · 17 slots

COL `0x14323a708` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140839bd0` | `CByteBuffer::WriteBool` | - |
| 1 | `0x140839c30` | `CByteBuffer::WriteUInt8` | - |
| 2 | `0x140839ca0` | `CByteBuffer::WriteInt16` | - |
| 3 | `0x140839d10` | `CByteBuffer::WriteInt32` | - |
| 4 | `0x140839d80` | `CByteBuffer::WriteInt64` | - |
| 5 | `0x140839df0` | `CByteBuffer::WriteFloat` | - |
| 6 | `0x140839e70` | `CByteBuffer::WriteUnicodeStringA` | - |
| 7 | `0x140839f70` | `CByteBuffer::WriteString` | - |
| 8 | `0x14083a060` | `CByteBuffer::WriteUnicodeString` | - |
| 9 | `0x14083a150` | `CByteBuffer::WriteBytes` | - |
| 10 | `0x14083a1d0` | `CByteBuffer::WriteVector3` | - |
| 11 | `0x14083a260` | `CByteBuffer::WriteVector3Short` | - |
| 12 | `0x14083a3a0` | `CByteBuffer::WriteShortX10` | - |
| 13 | `0x14083a400` | `CByteBuffer::WriteShortX100` | - |
| 14 | `0x14083a460` | `CByteBuffer::WriteShortScaled` | - |
| 15 | `0x14083a4c0` | `CByteBuffer::WriteShortDiv10` | - |
| 16 | `0x14083a520` | `CByteBuffer::WriteShortDivScaled` | - |

Vftable symbol(s): `??_7CByteBuffer@@6BCIOBuffer@@@`, `??_7CByteBuffer@@6BCInputStream@@@`, `??_7CByteBuffer@@6BCOutputStream@@@`

## CCashInventoryProduct

**class** · size 0xc0 (pin) · bases `CPtred` (source) · vftable `0x142ceefd0` · source `src/ms2/commonfiles/cashproductdata.h:68` · status partial

RTTI `CCashInventoryProduct` · TD `0x143a54918` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // RTTI CCashInventoryProduct, 0xc0 bytes.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_n18` |  |
| - | `int` | `m_n1c` |  |
| - | `int` | `m_n20` |  |
| - | `int` | `m_n24` |  |
| +0x28 | `CCashProductData` | `m_data` |  |
| +0xa8 | `CStringW` | `m_strA8` |  |
| - | `CStringW` | `m_strB0` |  |
| +0xb8 | `int` | `m_nB8` | byte |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CCashInventoryProduct` | `0x1401d56d0` | `virtual`<br>`~CCashInventoryProduct(`<br>`)` |

### Vftable `0x142ceefd0` · subobject +0x0 · 1 slots

COL `0x143227340` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401d5d30` | `CCashInventoryProduct::~CCashInventoryProduct` | yes |

Vftable symbol(s): `??_7CCashInventoryProduct@@6B@`

## CCashProductData

**class** · size 0x80 (pin) · bases `CPtred` (source) · vftable `0x142ceefb0` · source `src/ms2/commonfiles/cashproductdata.h:14` · status partial

RTTI `CCashProductData` · TD `0x143a548f0` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_n18` |  |
| +0x20 | `CString` | `m_str20` |  |
| - | `int` | `m_n28` |  |
| - | `int` | `m_n2c` | written as a byte |
| - | `int` | `m_n30` | written as a 64-bit value |
| - | `int` | `m_n34` | written as a 64-bit value |
| - | `int` | `m_n38` | byte |
| - | `int` | `m_n3c` | byte |
| - | `int` | `m_n40` | byte |
| - | `int` | `m_n44` |  |
| - | `int` | `m_n48` |  |
| - | `int` | `m_n4c` | byte |
| - | `int` | `m_n50` | byte |
| +0x58 | `__int64` | `m_n58` |  |
| - | `__int64` | `m_n60` |  |
| - | `__int64` | `m_n68` |  |
| - | `int` | `m_n70` | byte |
| - | `int` | `m_n74` |  |
| +0x78 | `int` | `m_n78` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CCashProductData` | `0x1401d4b50` | `virtual`<br>`~CCashProductData()` |

### Vftable `0x142ceefb0` · subobject +0x0 · 1 slots

COL `0x1432272c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401d5d70` | `CCashProductData::~CCashProductData` | yes |

Vftable symbol(s): `??_7CCashProductData@@6B@`

## CCashSaleProduct

**class** · size 0xa0 (pin) · bases `CPtred` (source) · vftable `0x142ceefc0` · source `src/ms2/commonfiles/cashproductdata.h:51` · status partial

RTTI `CCashSaleProduct` · TD `0x143a548c8` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // RTTI CCashSaleProduct, 0xa0 bytes.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_n18` |  |
| - | `int` | `m_n1c` |  |
| +0x20 | `CCashProductData` | `m_data` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CCashSaleProduct` | `0x1401d54e0` | `virtual`<br>`~CCashSaleProduct()` |

### Vftable `0x142ceefc0` · subobject +0x0 · 1 slots

COL `0x143227240` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401d5db0` | `CCashSaleProduct::~CCashSaleProduct` | yes |

Vftable symbol(s): `??_7CCashSaleProduct@@6B@`

## CChangeableHistoryInfo

**class** · size 0x68 (pin) · bases `CPtred` (source) · vftable `0x142d15ba8` · source `src/ms2/commonfiles/commonstruct_wa.h:311` · status partial

RTTI `CChangeableHistoryInfo` · TD `0x143a55780` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CLockCriticalSection` | `m_lock` |  |
| - | `int m_48, m_4c,` | `m_total` |  |
| - | `int` | `m_54` |  |
| +0x58 | `Unk_HistList` | `m_list` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CChangeableHistoryInfo` | `0x14026fa50` | `virtual`<br>`~CChangeableHistoryInfo(`<br>`)` |

### Vftable `0x142d15ba8` · subobject +0x0 · 1 slots

COL `0x143229a48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14027faf0` | `Unk_ScalarDeletingDtor` | - |

Vftable symbol(s): `??_7CChangeableHistoryInfo@@6B@`

## CChangeBeautyData

**class** · size 0x50 (pin) · bases `CPtred` (source) · vftable `0x142d58cd0` · source `src/ms2/commonfiles/itemdata.h:25` · status partial

RTTI `CChangeBeautyData` · TD `0x143a5d128` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nId` | "id" |
| +0x1c | `int` | `m_nUnk1c` |  |
| +0x20 | `std::vector<unsigned>` | `m_lists[2]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CChangeBeautyData` | `0x14053a130` | `virtual`<br>`~CChangeBeautyData()` |

### Vftable `0x142d58cd0` · subobject +0x0 · 1 slots

COL `0x14323b3f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14053a330` | `CChangeBeautyData::~CChangeBeautyData` | yes |

Vftable symbol(s): `??_7CChangeBeautyData@@6B@`

## CChangeJobTable

**class** · size 0x50 (pin) · bases `TSingleton<CChangeJobTable>` (source) · vftable `0x142cef2b8` · source `src/ms2/commonfiles/changejobtable.h:67` · status partial

RTTI `CChangeJobTable` · TD `0x143a54948` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI CChangeJobTable, 0x50 bytes. A TSingleton that CGameApp::InitInstance (?\ms2.cpp) creates.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CChangeJobTable>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `DataMap` | `m_map` | subJobCode -> row |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CChangeJobTable` | `0x1401d6510` | `virtual ~CChangeJobTable(`<br>`)` |

### Vftable `0x142cef2b8` · subobject +0x0 · 1 slots

COL `0x1432273c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401d7660` | `CChangeJobTable::~CChangeJobTable` | yes |

Vftable symbol(s): `??_7CChangeJobTable@@6B@`

*Other unit-local views:* `src/ms2/placeholder/cchangejobtable.h:10`

## CChapterBookData

**class** · size 0x50 (pin) · bases `CPtred` (source) · vftable `0x142cef8f0` · source `src/ms2/commonfiles/chapterbooktable.h:32` · status full

RTTI `CChapterBookData` · TD `0x143a54a28` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nId` | "id" |
| +0x1c | `unsigned` | `m_nPrologue` | "prologue" |
| +0x20 | `unsigned` | `m_nEpilogue` | "epilogue" |
| +0x28 | `CStringA` | `m_strUnused` |  |
| +0x30 | `ATL::CAtlArray<Unk_ChapterReward>` | `m_rewards` |  |

### Vftable `0x142cef8f0` · subobject +0x0 · 1 slots

COL `0x143227688` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401dc5b0` | `CChapterBookData::~CChapterBookData` | - |

Vftable symbol(s): `??_7CChapterBookData@@6B@`

## CChapterBookTable

**class** · size 0xa8 (pin) · bases `TSingleton<CChapterBookTable>` (source) · vftable `0x142cef910` · source `src/ms2/commonfiles/chapterbooktable.h:51` · status partial

RTTI `CChapterBookTable` · TD `0x143a54a50` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI CChapterBookTable, 0xa8 bytes (+ TSingleton).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CChapterBookTable>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `DataMap` | `m_books` | id -> row |
| +0x50 | `SkillMap` | `m_skill` | epilogue -> (kind, points) |
| +0x60 | `StatMap` | `m_stat` | epilogue -> points |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CChapterBookTable` | `0x1401d8f90` | `virtual`<br>`~CChapterBookTable()` |

### Vftable `0x142cef910` · subobject +0x0 · 1 slots

COL `0x143227708` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401dc630` | `CChapterBookTable::~CChapterBookTable` | yes |

Vftable symbol(s): `??_7CChapterBookTable@@6B@`

## CCharacterAbility

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142cefde0` · source `src/ms2/commonfiles/characterability.h:18` · status full

RTTI `CCharacterAbilityTable` · TD `0x143a54ae0` · 1 RTTI vftables, 1 slots · flags: assumed-names, offsets-incomplete, rtti-vftables

> // characterability.h - PLACEHOLDER for the character ability table (RTTI .?AVCCharacterAbilityTable@@ 0xf0 bytes, with its rows

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned int` | `m_nId` | "id" |
| +0x1c | `unsigned int` | `m_nCategoryId` | "categoryID" |
| +0x20 | `unsigned short` | `m_nRequireLevel` | "requireLevel" |
| - | `unsigned short` | `m_pad_22` |  |
| +0x24 | `unsigned int` | `m_nAdditionalEffectId` | "additionalEffectID" |
| +0x28 | `unsigned short` | `m_nAdditionalEffectLevel` | "additionalEffectLevel" |

### Vftable `0x142cefde0` · subobject +0x0 · 1 slots

COL `0x143227800` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401e1450` | `CCharacterAbility::~CCharacterAbility` | - |

Vftable symbol(s): `??_7CCharacterAbility@@6B@`

## CCharacterAbilityCategory

**class** · size 0x78 (pin) · bases `CPtred` (source) · vftable `0x142cefdf0` · source `src/ms2/commonfiles/characterability.h:33` · status full

RTTI `CCharacterAbilityCategory` · TD `0x143a54b08` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned int` | `m_nId` | "id" |
| +0x20 | `CStringW` | `m_strName` | "name" |
| +0x28 | `CStringW` | `m_strTooltip` | "tooltip" |
| +0x30 | `ATL::CAtlMap<unsigned int, MS2Ptr<`<br>`CCharacterAbility> >` | `m_abilities` |  |

### Vftable `0x142cefdf0` · subobject +0x0 · 1 slots

COL `0x143227880` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401e1490` | `CCharacterAbilityCategory::`<br>`~CCharacterAbilityCategory` | - |

Vftable symbol(s): `??_7CCharacterAbilityCategory@@6B@`

## CCharacterAbilityTable

**class** · size 0xf0 (pin) · bases `TSingleton<CCharacterAbilityTable>`, `CValidData<CCharacterAbilityTable>` (source) · vftable `0x142cefe20` (base subobject) · source `src/ms2/commonfiles/characterability.h:45` · status partial

RTTI `CCharacterAbilityTable` · TD `0x143a54ab0` · 2 RTTI vftables, 2 slots · flags: assumed-names, vtable-base-only, offsets-incomplete, rtti-vftables

> // characterability.h - PLACEHOLDER for the character ability table (RTTI .?AVCCharacterAbilityTable@@ 0xf0 bytes, with its rows

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CCharacterAbilityTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CCharacterAbilityTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` |  |
| +0x10 | `CLockCriticalSection` | `m_lock` |  |
| +0x40 | `MS2Ptr<CCacheData>` | `m_spCategoryCache` |  |
| +0x50 | `MS2Ptr<CCacheData>` | `m_spAbilityCache` |  |
| +0x60 | `ATL::CAtlMap<unsigned int, MS2Ptr<`<br>`CCharacterAbilityCategory> >` | `m_categories` |  |
| +0xa8 | `ATL::CAtlMap<unsigned int, MS2Ptr<`<br>`CCharacterAbility> >` | `m_abilities` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CCharacterAbilityTable` | `0x1401df700` | `virtual`<br>`~CCharacterAbilityTable(`<br>`)` |

### Vftable `0x142cefe20` · subobject +0x0 · 1 slots

COL `0x143227900` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401e14d0` | `CCharacterAbilityTable::`<br>`~CCharacterAbilityTable` | yes |

### Vftable `0x142cefe30` · subobject +0x8 · 1 slots

COL `0x143227a50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401e13c0` | `CCharacterAbilityTable::`<br>`~CCharacterAbilityTable` | yes |

Vftable symbol(s): `??_7CCharacterAbilityTable@@6B?$TSingleton@VCCharacterAbilityTable@@@@@`, `??_7CCharacterAbilityTable@@6B?$CValidData@VCCharacterAbilityTable@@@@@`

*Other unit-local views:* `src/ms2/placeholder/ccharacterabilitytable.h:11`

## CChatballonContent

**class** · size 0x30 (scan) · bases `CScriptContent` (source) · vftable `0x142d9a9e8` · source `src/ms2/commonfiles/scriptcontent.h:37` · status partial

RTTI `CChatballonContent` · TD `0x143a66128` · 1 RTTI vftables, 7 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CScriptContent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CChatballonContent` | `0x14085a190` | `virtual`<br>`~CChatballonContent()` |
| 1 | own | `vfunc_1` | `0x14078d2a0` | `virtual int vfunc_1()` |
| 2 | own | `vfunc_2` | `0x14078d2c0` | `virtual int vfunc_2(`<br>`Unk_ScriptXmlNode*`<br>`pNode)` |

### Vftable `0x142d9a9e8` · subobject +0x0 · 7 slots

COL `0x14324d828` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14085a780` | `CChatballonContent::~CChatballonContent` | yes |
| 1 | `0x14078d2a0` | `CChatballonContent::vfunc_1` | yes |
| 2 | `0x14078d2c0` | `CChatballonContent::vfunc_2` | yes |
| 3 | `0x1407906b0` | `CScriptContent::vfunc_3` | - |
| 4 | `0x1407906c0` | `CScriptContent::vfunc_4` | - |
| 5 | `0x14078d080` | `CScriptContent::vfunc_5` | - |
| 6 | `0x14078d140` | `CScriptContent::vfunc_6` | - |

Vftable symbol(s): `??_7CChatballonContent@@6B@`

## CChatEmoticonTable

**class** · size 0x20 (pin) · bases `TSingleton<CChatEmoticonTable>`, `CValidData<CChatEmoticonTable>` (source) · vftable `0x142cf1328` (base subobject) · source `src/ms2/commonfiles/chatemoticontable.h:102` · status partial

RTTI `CChatEmoticonTable` · TD `0x143a54be8` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // The table. RTTI CChatEmoticonTable, 0x20 bytes: TSingleton +0 (vftable 0x142cf1328), CValidData +8 (0x142cf1338),

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CChatEmoticonTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CChatEmoticonTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` | DAT_143aac660 |
| +0x10 | `ChatEmoticonCachedDataPtr` | `m_spData` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CChatEmoticonTable` | `0x1401e6fe0` | `virtual`<br>`~CChatEmoticonTable()` |

### Vftable `0x142cf1328` · subobject +0x0 · 1 slots

COL `0x143227cc8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401f1df0` | `CChatEmoticonTable::~CChatEmoticonTable` | yes |

### Vftable `0x142cf1338` · subobject +0x8 · 1 slots

COL `0x143227e18` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401f1bd8` | `CChatEmoticonTable::~CChatEmoticonTable` | yes |

Vftable symbol(s): `??_7CChatEmoticonTable@@6B?$TSingleton@VCChatEmoticonTable@@@@@`, `??_7CChatEmoticonTable@@6B?$CValidData@VCChatEmoticonTable@@@@@`

## CCinematicDistractor

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142d8ae90` · source `src/ms2/commonfiles/scriptcontent.h:46` · status partial

RTTI `CCinematicDistractor` · TD `0x143a634f8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // The choices of a talk page (RTTI CCinematicDistractor, 0x38).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `ATL::CAtlArray<Unk_ScriptChoice>` | `m_choices` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CCinematicDistractor` | `0x14078d350` | `virtual`<br>`~CCinematicDistractor(`<br>`)` |

### Vftable `0x142d8ae90` · subobject +0x0 · 1 slots

COL `0x143249a68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14078f4a0` | `CCinematicDistractor::~CCinematicDistractor` | yes |

Vftable symbol(s): `??_7CCinematicDistractor@@6B@`

*Other unit-local views:* `src/ms2/placeholder/cinematiccontent.h:15`

## CCinematicEventScript

**class** · size 0x40 (pin) · bases `CPtred` (source) · vftable `0x142d8aea0` · source `src/ms2/commonfiles/scriptcontent.h:60` · status partial

RTTI `CCinematicEventScript` · TD `0x143a63528` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // An event of a talk page: a list of contents, one is picked at random (RTTI CCinematicEventScript, 0x40).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nId` | "id" |
| - | `int` | `m_pad1c` |  |
| +0x20 | `ATL::CAtlArray<Unk_ScriptPtr<`<br>`CScriptContent> >` | `m_contents` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CCinematicEventScript` | `0x14078d770` | `virtual`<br>`~CCinematicEventScript(`<br>`)` |

### Vftable `0x142d8aea0` · subobject +0x0 · 1 slots

COL `0x143249ae8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14078f4e0` | `CCinematicEventScript::~CCinematicEventScript` | yes |

Vftable symbol(s): `??_7CCinematicEventScript@@6B@`

## CClub

**class** · size 0xd8 (pin) · vftable `0x142cf3978` · source `src/ms2/commonfiles/clubcommon.h:115` · status full

RTTI `CClub` · TD `0x143a54f48` · 1 RTTI vftables, 6 slots · 6 recovered slots · flags: rtti-vftables

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `CLockCriticalSection` | `m_lock` |  |
| +0x38 | `__int64` | `m_clubId` |  |
| +0x40 | `CStringW` | `m_name` |  |
| +0x48 | `int` | `m_48` | reset 10 |
| +0x4c | `int` | `m_state` | (read as a byte) |
| +0x50 | `int` | `m_50` |  |
| +0x54 | `int` | `m_54` |  |
| +0x58 | `__int64` | `m_creationTime` |  |
| +0x60 | `__int64` | `m_leaderAccountId` |  |
| +0x68 | `__int64` | `m_leaderCharacterId` |  |
| +0x70 | `CStringW` | `m_leaderName` |  |
| +0x78 | `__int64` | `m_78` |  |
| +0x80 | `__int64` | `m_80` |  |
| +0x88 | `CStringW` | `m_88` |  |
| +0x90 | `__int64` | `m_90` |  |
| +0x98 | `MS2Ptr<CClubMember>` | `m_leader` | null ctor 0x140211ee0,<br>reset(0) 0x140212520,<br>dtor 0x140212330 |
| +0xa8 | `MemberMap` | `m_members` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | `0x14020efb0` | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | `0x140216b50` | `virtual void vfunc_1(int n)` |
| 2 | own | `vfunc_2` | `0x140216e40` | `virtual void vfunc_2(int n)` |
| 3 | own | `vfunc_3` | `0x1402133d0` | `virtual int vfunc_3()` |
| 4 | own | `vfunc_4` | `0x140210340` | `virtual int vfunc_4(MS2Ptr<`<br>`CClubMember> spMember)` |
| 5 | own | `vfunc_5` | `0x1402104e0` | `virtual void vfunc_5(CStringW`<br>`strName)` |

### Vftable `0x142cf3978` · subobject +0x0 · 6 slots

COL `0x1432283e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14020efb0` | `CClub::vfunc_0` | yes |
| 1 | `0x140216b50` | `CClub::vfunc_1` | yes |
| 2 | `0x140216e40` | `CClub::vfunc_2` | yes |
| 3 | `0x1402133d0` | `CClub::vfunc_3` | yes |
| 4 | `0x140210340` | `CClub::vfunc_4` | yes |
| 5 | `0x1402104e0` | `CClub::vfunc_5` | yes |

Vftable symbol(s): `??_7CClub@@6B@`

## CClubCli

**class** · size 0xf0 (pin) · bases `CClub`, `CPtred` (source) · vftable `0x142ddacd0` (base subobject) · source `src/ms2/commonfiles/clubcommon.h:240` · status partial

RTTI `CClubCli` · TD `0x143a6ce20` · 2 RTTI vftables, 7 slots · flags: vtable-base-only, no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CClub` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CPtred` | 216 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CClubCli` | - | `virtual ~CClubCli()` |

### Vftable `0x142ddacd0` · subobject +0x0 · 6 slots

COL `0x14325ea80` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14020efb0` | `CClub::vfunc_0` | yes |
| 1 | `0x140216b50` | `CClub::vfunc_1` | yes |
| 2 | `0x140216e40` | `CClub::vfunc_2` | yes |
| 3 | `0x1402133d0` | `CClub::vfunc_3` | yes |
| 4 | `0x140210340` | `CClub::vfunc_4` | yes |
| 5 | `0x1402104e0` | `CClub::vfunc_5` | yes |

### Vftable `0x142ddad08` · subobject +0xd8 · 1 slots

COL `0x14325eb30` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b19e80` | `CClubCli::~CClubCli` | yes |

Vftable symbol(s): `??_7CClubCli@@6BCClub@@@`, `??_7CClubCli@@6BCPtred@@@`

## CClubDataTable

**class** · size 0x68 (pin) · bases `TSingleton<CClubDataTable>` (source) · vftable `0x142cf39d0` · source `src/ms2/commonfiles/clubcommon.h:270` · status partial

RTTI `CClubDataTable` · TD `0x143a55058` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI CClubDataTable (TSingleton, global instance 0x143aac6f8): Table/clubBuff.xml.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CClubDataTable>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `CLockCriticalSection` | `m_lock` |  |
| +0x38 | `BuffMap` | `m_buffs` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CClubDataTable` | `0x140211360` | `virtual ~CClubDataTable(`<br>`)` |

### Vftable `0x142cf39d0` · subobject +0x0 · 1 slots

COL `0x143228758` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140212720` | `CClubDataTable::~CClubDataTable` | yes |

Vftable symbol(s): `??_7CClubDataTable@@6B@`

*Nested types:* `ClubBuffData`, `Unk_BuffKeyTraits`

## CClubMember

**class** · size 0xf8 (pin) · bases `CPtred` (source) · vftable `0x142cf3968` · source `src/ms2/commonfiles/clubcommon.h:78` · status partial

RTTI `CClubMember` · TD `0x143a55030` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_18` |  |
| +0x20 | `CClubMemberProxy` | `m_info` | (character id at +0x40 is compared with<br>the club leader) |
| +0xc8 | `int` | `m_c8` |  |
| +0xcc | `int` | `m_cc` |  |
| +0xd0 | `__int64` | `m_d0` |  |
| +0xd8 | `__int64` | `m_d8` |  |
| +0xe0 | `int` | `m_e0` |  |
| +0xe8 | `CStringW` | `m_e8` |  |
| +0xf0 | `int` | `m_f0` | reset 1 |
| +0xf4 | `int` | `m_f4` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CClubMember` | `0x140212760` | `virtual ~CClubMember()` |

### Vftable `0x142cf3968` · subobject +0x0 · 1 slots

COL `0x1432286d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140212760` | `CClubMember::~CClubMember` | yes |

Vftable symbol(s): `??_7CClubMember@@6B@`

## CClubMemberProxy

**class** · size 0xa8 (pin) · bases `CPtred` (source) · vftable `0x142cf3958` · source `src/ms2/commonfiles/clubcommon.h:26` · status partial

RTTI `CClubMemberProxy` · TD `0x143a55008` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_accountId` |  |
| +0x20 | `__int64` | `m_characterId` |  |
| +0x28 | `unsigned char` | `m_gender` | reset 3 |
| +0x2c | `int` | `m_jobCode` |  |
| +0x30 | `int` | `m_job` |  |
| +0x34 | `short` | `m_level` |  |
| +0x38 | `int` | `m_mapId` |  |
| +0x3c | `int` | `m_channel` | (written as a short) |
| +0x40 | `int` | `m_40` |  |
| +0x44 | `int` | `m_44` |  |
| +0x48 | `int` | `m_48` |  |
| +0x50 | `__int64` | `m_50` |  |
| +0x58 | `Unk_IntTriple` | `m_trophy` | 12-byte triple (ctor<br>0x140267ba0, writer<br>0x140267f50; |
| +0x68 | `CLockCriticalSection` | `m_lock` |  |
| +0x98 | `CStringW` | `m_name` |  |
| +0xa0 | `CString` | `m_picture` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CClubMemberProxy` | `0x1402127a0` | `virtual`<br>`~CClubMemberProxy()` |

### Vftable `0x142cf3958` · subobject +0x0 · 1 slots

COL `0x143228658` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402127a0` | `CClubMemberProxy::~CClubMemberProxy` | yes |

Vftable symbol(s): `??_7CClubMemberProxy@@6B@`

## CColorPaletteInfo

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142d5f4b0` · source `src/ms2/commonfiles/itemdatatable.h:35` · status partial

RTTI `CColorPaletteInfo` · TD `0x143a5d3c8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `Unk_BmBoxPtr<ColorArray>` | `m_spColors` |  |
| +0x28 | `Unk_BmBoxPtr<ColorMap>` | `m_spColorMap` | by ItemColorEx::m_nColor |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CColorPaletteInfo` | - | `virtual ~CColorPaletteInfo(`<br>`) = default` |

### Vftable `0x142d5f4b0` · subobject +0x0 · 1 slots

COL `0x14323bc18` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14056efe0` | `CColorPaletteInfo::~CColorPaletteInfo` | yes |

Vftable symbol(s): `??_7CColorPaletteInfo@@6B@`

## CCompactControlSkill

**class** · size 0x20 (pin) · bases `CPtred` (source) · vftable `0x142e38eb8` · source `src/ms2/commonfiles/skillcompactcontroltable.h:19` · status full

RTTI `CCompactControlSkill` · TD `0x143a77fb8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_nSkillId` | "id" |
| +0x1c | `unsigned` | `m_nRepeatCount` | "repeatCount" |

### Vftable `0x142e38eb8` · subobject +0x0 · 1 slots

COL `0x1432742e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140dcba70` | `CCompactControlSkill::~CCompactControlSkill` | - |

Vftable symbol(s): `??_7CCompactControlSkill@@6B@`

## CContentShutdown

**class** · size 0x1d4 (pin) · vftable unknown · source `src/ms2/commonfiles/contentshutdown.h:7` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_flags[117]` | Actual indexed flag storage, not padding. |

## CContinentRegionTable

**class** · size 0x58 (pin) · bases `TSingleton<CContinentRegionTable>`, `CValidData<CContinentRegionTable>` (source) · vftable `0x142d203c8` (base subobject) · source `src/ms2/commonfiles/continentregiontable.h:28` · status partial

RTTI `name` · TD `0x143a563b8` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // continentregiontable.h - CContinentRegionTable (RTTI name): the continent table read from Table/MapContinentTable.xml.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CContinentRegionTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CContinentRegionTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` |  |
| +0x10 | `Map` | `m_map` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CContinentRegionTable` | `0x1402c5230` | `virtual`<br>`~CContinentRegionTable(`<br>`)` |

### Vftable `0x142d203c8` · subobject +0x0 · 1 slots

COL `0x14322b030` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402c5a90` | `CContinentRegionTable::~CContinentRegionTable` | yes |

### Vftable `0x142d203d8` · subobject +0x8 · 1 slots

COL `0x14322b180` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402c5a00` | `CContinentRegionTable::~CContinentRegionTable` | yes |

Vftable symbol(s): `??_7CContinentRegionTable@@6B?$TSingleton@VCContinentRegionTable@@@@@`, `??_7CContinentRegionTable@@6B?$CValidData@VCContinentRegionTable@@@@@`

## CCrashManager

**class** · size 0x68 (pin) · vftable `0x142ceeae0` · source `src/ms2/commonfiles/crashmanager.h:14` · status partial

RTTI `name` · TD `0x143a547f8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // crashmanager.h - CCrashManager (RTTI name): the client's crash-report setup. It owns the crash-report log id (a

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `int` | `m_nLogId` | CFileLogger id, -1 =<br>none |
| +0x10 | `CString` | `m_strProduct` | "MapleStory2" |
| +0x18 | `CString` | `m_str18` |  |
| +0x20 | `CString` | `m_strServer` |  |
| +0x28 | `CString` | `m_strName` | copy of the product name |
| +0x30 | `CString` | `m_strBuild` | "<compile date> <time>" |
| +0x38 | `CStringW` | `m_strDumpPath` |  |
| +0x40 | `std::list<TFunctor<`<br>`void, EmptyParam> >` | `m_callbacks` |  |
| +0x50 | `void*` | `m_pad_50` |  |
| +0x58 | `void*` | `m_pad_58` |  |
| +0x60 | `bool` | `m_bFilterHooked` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CCrashManager` | `0x1401ce1d0` | `virtual ~CCrashManager()` |

### Vftable `0x142ceeae0` · subobject +0x0 · 1 slots

COL `0x143226fd8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401d0260` | `CCrashManager::~CCrashManager` | yes |

Vftable symbol(s): `??_7CCrashManager@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/worldservice_1.cpp:10540`

## CDBBlackMarketProductInfo

**class** · size 0x98 (pin) · bases `CPtred` (source) · vftable `0x142ced920` · source `src/ms2/commonfiles/blackmarketitemoption.h:201` · status partial

RTTI `CDBBlackMarketProductInfo` · TD `0x143a54228` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned long long` | `m_qw18` |  |
| +0x20 | `unsigned long long` | `m_qw20` |  |
| +0x28 | `unsigned int` | `m_dw28` |  |
| +0x2c | `unsigned int` | `m_dw2c` |  |
| +0x30 | `unsigned int` | `m_dw30` |  |
| +0x34 | `unsigned int` | `m_dw34` |  |
| +0x38 | `unsigned int` | `m_dw38` |  |
| +0x3c | `unsigned int` | `m_dw3c` |  |
| +0x40 | `Unk_GuildArray` | `m_list` | byte array wrapper (shared with the<br>guild / buddy records) |
| +0x60 | `unsigned long long` | `m_qw60` |  |
| +0x68 | `unsigned long long` | `m_qw68` |  |
| +0x70 | `unsigned long long` | `m_qw70` |  |
| +0x78 | `unsigned long long` | `m_qw78` |  |
| +0x80 | `unsigned long long` | `m_qw80` |  |
| +0x88 | `unsigned long long` | `m_qw88` |  |
| +0x90 | `unsigned int` | `m_dw90` |  |
| +0x94 | `unsigned int` | `m_dw94` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CDBBlackMarketProductInfo` | `0x1401bd980` | `virtual`<br>`~CDBBlackMarketProductInfo(`<br>`)` |

### Vftable `0x142ced920` · subobject +0x0 · 1 slots

COL `0x143226498` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401c02f0` | `CDBBlackMarketProductInfo::`<br>`~CDBBlackMarketProductInfo` | yes |

Vftable symbol(s): `??_7CDBBlackMarketProductInfo@@6B@`

## CDBMarketBuyLimitHistory

**class** · size 0x40 (pin) · bases `CPtred` (source) · vftable `0x142d15a68` · source `src/ms2/commonfiles/cmarketbuylimithistory.h:16` · status full

RTTI `CDBMarketBuyLimitHistory` · TD `0x143a554a0` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // RTTI CDBMarketBuyLimitHistory: the DB row (members/ctor/stream methods are defined in unit_140268010.cpp; this

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_n18` |  |
| +0x20 | `__int64` | `m_n20` |  |
| +0x28 | `int` | `m_nFlag` | (one byte on the wire) |
| +0x2c | `int` | `m_n2c` |  |
| +0x30 | `int` | `m_n30` |  |
| - | `int` | `m_pad_34` |  |
| +0x38 | `__int64` | `m_n38` |  |

### Vftable `0x142d15a68` · subobject +0x0 · 1 slots

COL `0x143229248` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14027fb70` | `Unk_ScalarDeletingDtor` | - |

Vftable symbol(s): `??_7CDBMarketBuyLimitHistory@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_140268010_sharedstatemap.cpp:36`

## CDBPremiumProduct

**class** · size 0x1c8 (pin) · bases `CPtred` (source) · vftable `0x142d78208` · source `src/ms2/commonfiles/meratmarketbasketinfo.h:56` · status partial

RTTI `CDBPremiumProduct` · TD `0x143a614a0` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nId` | "sn" |
| +0x1c | `int` | `m_n1c` | (8) |
| +0x20 | `CStringW` | `m_strName` |  |
| +0x28 | `int` | `m_nType` | 1 bundle, 3 limited, 6 home,<br>7/8 random |
| +0x2c | `int` | `m_n2c` |  |
| +0x30 | `int` | `m_nChartOrder` |  |
| +0x34 | `int` | `m_nCouponFlags` |  |
| +0x38 | `int` | `m_bVisible` |  |
| +0x3c | `int` | `m_nSaleTag` |  |
| +0x40 | `int` | `m_nCurrency` |  |
| +0x48 | `__int64` | `m_nPrice` |  |
| +0x50 | `__int64` | `m_nSalePrice` |  |
| +0x58 | `int` | `m_n58` |  |
| +0x60 | `CMsTime` | `m_startDate` |  |
| +0x70 | `CMsTime` | `m_endDate` |  |
| +0x80 | `int` | `m_n80` |  |
| +0x84 | `int` | `m_n84` |  |
| +0x88 | `int` | `m_nBuyLimit` |  |
| +0x8c | `int` | `m_nBuyLimitMax` |  |
| +0x90 | `int` | `m_n90` |  |
| +0x94 | `short` | `m_n94` |  |
| +0x96 | `short` | `m_n96` |  |
| +0x98 | `int` | `m_n98` | (0xfff) |
| +0x9c | `int` | `m_n9c` |  |
| +0xa0 | `CStringA` | `m_strCategory` |  |
| +0xa8 | `unsigned` | `m_nItemId` | "id" |
| +0xac | `int` | `m_nGrade` |  |
| +0xb0 | `int` | `m_nb0` |  |
| +0xb4 | `int` | `m_nb4` |  |
| +0xb8 | `int` | `m_nb8` |  |
| +0xbc | `int` | `m_nCategoryId` |  |
| +0xc0 | `int` | `m_nLimitCount` |  |
| +0xc4 | `int` | `m_nc4` |  |
| +0xc8 | `CAtlArray<int>` | `m_arrc8` |  |
| +0xe8 | `CStringA` | `m_strIcon` |  |
| +0xf0 | `bool` | `m_bf0` |  |
| +0xf4 | `int` | `m_nf4` |  |
| +0xf8 | `int` | `m_nf8` |  |
| +0xfc | `int` | `m_nfc` |  |
| +0x100 | `int` | `m_n100` |  |
| +0x104 | `int` | `m_n104` |  |
| +0x108 | `bool` | `m_b108` |  |
| +0x10c | `int` | `m_n10c` |  |
| +0x110 | `bool` | `m_bPoint` |  |
| +0x118 | `__int64` | `m_nPoint` |  |
| +0x120 | `int` | `m_n120` |  |
| +0x124 | `int` | `m_n124` |  |
| +0x128 | `int` | `m_n128` |  |
| +0x130 | `CMsTime` | `m_eventStart` |  |
| +0x140 | `CMsTime` | `m_eventEnd` |  |
| +0x150 | `CStringA` | `m_strEventCategory` |  |
| +0x158 | `int` | `m_n158` |  |
| +0x160 | `CStringA` | `m_str160` |  |
| +0x168 | `bool` | `m_b168` |  |
| +0x16c | `int` | `m_n16c` |  |
| +0x170 | `int` | `m_n170` |  |
| +0x174 | `int` | `m_n174` |  |
| +0x178 | `CMsTime` | `m_time178` |  |
| +0x188 | `CMsTime` | `m_time188` |  |
| +0x198 | `CMsTime` | `m_time198` |  |
| +0x1a8 | `int` | `m_n1a8` |  |
| +0x1ac | `int` | `m_n1ac` | random sale |
| +0x1b0 | `int` | `m_n1b0` | random sale rate |
| +0x1b4 | `int` | `m_n1b4` |  |
| +0x1b8 | `CMsTime` | `m_randomSaleDay` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CDBPremiumProduct` | `0x14069c9c0` | `virtual`<br>`~CDBPremiumProduct()` |
| 1 | own | `Reset` | - | `virtual void Reset()` |
| 2 | own | `CopyFrom` | - | `virtual void CopyFrom(`<br>`const CDBPremiumProduct*`<br>`pOther)` |
| 3 | own | `Write` | - | `virtual void Write(`<br>`COutputStream& stream)` |
| 4 | own | `Read` | - | `virtual void Read(`<br>`CInPacket& packet)` |
| 5 | own | `WriteBrief` | - | `virtual void WriteBrief(`<br>`COutputStream& stream)` |
| 6 | own | `ReadBrief` | - | `virtual void ReadBrief(`<br>`CInPacket& packet)` |
| 7 | own | `GetSalePrice` | - | `virtual __int64`<br>`GetSalePrice(const`<br>`CDBPremiumProduct*`<br>`pParent)` |
| 8 | own | `GetPoint` | - | `virtual __int64`<br>`GetPoint()` |

### Vftable `0x142d78208` · subobject +0x0 · 9 slots

COL `0x143244158` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406a9290` | `CDBPremiumProduct::~CDBPremiumProduct` | yes |
| 1 | `0x14069ca70` | `CDBPremiumProduct::Reset` | yes |
| 2 | `0x14069ce50` | `CDBPremiumProduct::CopyFrom` | yes |
| 3 | `0x14069d460` | `CDBPremiumProduct::Write` | yes |
| 4 | `0x14069de70` | `CDBPremiumProduct::Read` | yes |
| 5 | `0x14069eeb0` | `CDBPremiumProduct::WriteBrief` | yes |
| 6 | `0x14069f210` | `CDBPremiumProduct::ReadBrief` | yes |
| 7 | `0x14069f980` | `CDBPremiumProduct::GetSalePrice` | yes |
| 8 | `0x14069fe10` | `CDBPremiumProduct::GetPoint` | yes |

Vftable symbol(s): `??_7CDBPremiumProduct@@6B@`

## CDynamicActionData

**class** · size 0x58 (pin) · bases `CCacheData`, `CValidData<CDynamicActionData>` (source) · vftable `0x142d29098` (base subobject) · source `src/ms2/commonfiles/dynamicactiondata.h:51` · status partial

RTTI `CDynamicActionData` · TD `0x143a572a0` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // RTTI CDynamicActionData, 0x58 bytes.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CCacheData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `CValidData<class`<br>`CDynamicActionData>` | 40 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_nDefault` | "default" |
| +0x34 | `unsigned` | `m_nSkillId` | "skillID" |
| +0x38 | `ATL::CAtlArray<`<br>`CStringW>` | `m_reserved` | the "reserved" entries<br>as "/<entry>" |
| static | `bool` | `s_bInit` |  |
| static | `CLockCriticalSection` | `s_lock` |  |
| static | `ATL::CAtlList<MS2Ptr<`<br>`CDynamicActionData> >` | `s_rows` |  |
| static | `SkillSet` | `s_defaultSkills` |  |
| static | `SkillSet` | `s_allSkills` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CDynamicActionData` | `0x140346ff0` | `virtual`<br>`~CDynamicActionData()` |

### Vftable `0x142d29098` · subobject +0x0 · 1 slots

COL `0x14322d208` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140348000` | `CDynamicActionData::~CDynamicActionData` | yes |

### Vftable `0x142d290a8` · subobject +0x28 · 1 slots

COL `0x14322d310` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140347f70` | `CDynamicActionData::~CDynamicActionData` | yes |

Vftable symbol(s): `??_7CDynamicActionData@@6BCCacheData@@@`, `??_7CDynamicActionData@@6B?$CValidData@VCDynamicActionData@@@@@`

## CDynamicBanWordManager

**class** · size 0x58 (pin) · bases `TSingleton<CDynamicBanWordManager>` (source) · vftable `0x142d29588` · source `src/ms2/commonfiles/dynamicbanwordmanager.h:63` · status partial

RTTI `CDynamicBanWordManager` · TD `0x143a573b8` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CDynamicBanWordManager>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CLockCriticalSection` | `lock` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CDynamicBanWordManager` | - | `virtual`<br>`~CDynamicBanWordManager(`<br>`) = default` |

### Vftable `0x142d29588` · subobject +0x0 · 1 slots

COL `0x14322d4e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14034aff0` | `CDynamicBanWordManager::`<br>`~CDynamicBanWordManager` | yes |

Vftable symbol(s): `??_7CDynamicBanWordManager@@6B@`

## CEnchantScrollData

**class** · size 0xc0 (pin) · bases `CPtred` (source) · vftable `0x142d29b38` · source `src/ms2/commonfiles/enchantscrolldata.h:17` · status partial

RTTI `CEnchantScrollData` · TD `0x143a57428` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nScrollType` | "scrollType" (0 =<br>invalid) |
| +0x1c | `int` | `m_nGrade` | "grade" |
| +0x20 | `unsigned short` | `m_nMinLv` | "minLv" |
| +0x22 | `unsigned short` | `m_nMaxLv` | "maxLv" |
| +0x24 | `int` | `m_nField24` |  |
| +0x28 | `bool` | `m_bLockTrade` | "isLockTrade" |
| +0x29 | `bool` | `m_bDisableBreak` | "disableBreak" |
| +0x2c | `int` | `m_nMinGrade` | "minGrade" |
| +0x30 | `int` | `m_nMaxGrade` | "maxGrade" |
| +0x38 | `ATL::CAtlArray<`<br>`unsigned>` | `m_slots` | "slot" |
| +0x58 | `ATL::CAtlArray<`<br>`unsigned>` | `m_ranks` | "rank" |
| +0x78 | `ATL::CAtlMap<`<br>`unsigned, unsigned>` | `m_map` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CEnchantScrollData` | `0x14034d130` | `virtual`<br>`~CEnchantScrollData()` |

### Vftable `0x142d29b38` · subobject +0x0 · 1 slots

COL `0x14322d5d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14034ef80` | `CEnchantScrollData::~CEnchantScrollData` | yes |

Vftable symbol(s): `??_7CEnchantScrollData@@6B@`

## CEnchantScrollRecipe

**class** · size 0xb8 (pin) · bases `CPtred` (source) · vftable `0x142d29b48` · source `src/ms2/commonfiles/enchantscrolldata.h:65` · status partial

RTTI `CEnchantScrollRecipe` · TD `0x143a57458` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nId` | "id" |
| +0x1c | `int` | `m_nRecipeType` | "recipeType" |
| +0x20 | `int` | `m_nScrollId` | the scroll item's function<br>parameter 0 |
| +0x24 | `int` | `m_nSlot` | "slot" |
| +0x28 | `int` | `m_nMaxLv` | the scroll's maxLv |
| +0x30 | `ItemEntity` | `m_scroll` | "rewardScroll" |
| +0x60 | `__int64` | `m_nMeso` | "requireMeso" |
| +0x68 | `CIngredientContainer` | `m_ingredients` | "requireItem1..5" |
| +0x98 | `ATL::CAtlArray<`<br>`ItemEntity>` | `m_rewards` | "rewardItem1..5" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CEnchantScrollRecipe` | `0x14034d5f0` | `virtual`<br>`~CEnchantScrollRecipe(`<br>`)` |

### Vftable `0x142d29b48` · subobject +0x0 · 1 slots

COL `0x14322d658` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14034efc0` | `CEnchantScrollRecipe::~CEnchantScrollRecipe` | yes |

Vftable symbol(s): `??_7CEnchantScrollRecipe@@6B@`

## CEnchantScrollTable

**class** · size 0x98 (pin) · bases `TSingleton<CEnchantScrollTable>` (source) · vftable `0x142d29b68` · source `src/ms2/commonfiles/enchantscrolldata.h:91` · status partial

RTTI `CEnchantScrollTable` · TD `0x143a57488` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI CEnchantScrollTable, 0x98 bytes (+ TSingleton).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CEnchantScrollTable>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `ScrollMap` | `m_scrolls` | id -> <scroll> |
| +0x50 | `RecipeMap` | `m_recipes` | id -> <recipe> |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CEnchantScrollTable` | `0x14034dd60` | `virtual`<br>`~CEnchantScrollTable(`<br>`)` |

### Vftable `0x142d29b68` · subobject +0x0 · 1 slots

COL `0x14322d6d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14034f000` | `CEnchantScrollTable::~CEnchantScrollTable` | yes |

Vftable symbol(s): `??_7CEnchantScrollTable@@6B@`

## CEnchantTransformData

**class** · size 0x80 (pin) · bases `CPtred` (source) · vftable `0x142d60988` · source `src/ms2/commonfiles/itemenchanttransformtable.h:25` · status partial

RTTI `CEnchantTransformData` · TD `0x143a5dda0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // One <transform> row. RTTI CEnchantTransformData, 0x80 bytes, base CPtred, vftable 0x142d60988 (the deleting destructor).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_nNeedMeso` | "needMeso" |
| +0x20 | `ATL::CAtlArray<`<br>`unsigned int>` | `m_arrOutputId` | "output1Id" /<br>"output2Id" |
| +0x40 | `ATL::CAtlArray<`<br>`unsigned int>` | `m_arrOutputRank` | "output1Rank" /<br>"output2Rank" |
| +0x60 | `ATL::CAtlArray<`<br>`unsigned int>` | `m_arrOutputCount` | "output1Count" /<br>"output2Count" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CEnchantTransformData` | `0x1405913b0` | `virtual`<br>`~CEnchantTransformData(`<br>`)` |

### Vftable `0x142d60988` · subobject +0x0 · 1 slots

COL `0x14323c860` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140593130` | `CEnchantTransformData::~CEnchantTransformData` | yes |

Vftable symbol(s): `??_7CEnchantTransformData@@6B@`

## CExchangeItemInfo

**class** · size 0x90 (pin) · bases `CPtred` (source) · vftable `0x142d60db8` · source `src/ms2/commonfiles/itemexchangescrolltable.h:31` · status full

RTTI `CExchangeItemInfo` · TD `0x143a5def8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // One <exchange> row. RTTI CExchangeItemInfo, 0x90 bytes, base CPtred; vftable slot 0 the deleting destructor.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nId` | "id" |
| +0x1c | `ExchangeItemType` | `m_eType` | "type" |
| +0x20 | `int` | `m_nMaxGrade` | "maxGrade" |
| +0x28 | `__int64` | `m_nMeso` | <require meso> |
| +0x30 | `Unk_ExchangeItemRef` | `m_receipe` | <receipe> |
| +0x3c | `Unk_ExchangeItemRef` | `m_exchange` | <exchange> |
| +0x48 | `Unk_ExchangeItemRef` | `m_requireEquip` | <requireEquip> |
| +0x58 | `CIngredientContainer` | `m_require` | <require><item id/>... |
| +0x88 | `int` | `m_nTradableCountDeduction` | "tradableCountDeduction" |

### Vftable `0x142d60db8` · subobject +0x0 · 1 slots

COL `0x14323cba0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140595e20` | `CExchangeItemInfo::~CExchangeItemInfo` | - |

Vftable symbol(s): `??_7CExchangeItemInfo@@6B@`

## CExpTable

**class** · size 0x2450 (pin) · bases `TSingleton<CExpTable>`, `CValidData<CExpTable>` (source) · vftable `0x142d2a570` (base subobject) · source `src/ms2/commonfiles/exptable.h:57` · status partial

RTTI `CExpTable` · TD `0x143a574f8` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // exptable.h - CExpTable (commonfiles\exptable.cpp, RTTI .?AVCExpTable@@, 0x2450 bytes). Recovered from

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CExpTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CExpTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` | DAT_143aaeb08 |
| +0x10 | `__int64` | `m_nextExp[100]` | by level (1..99) |
| +0x330 | `Unk_ExpBase` | `m_base[100]` | by level |
| +0x12d0 | `std::map<unsigned,`<br>`Unk_ExpCurve>` | `m_curves` | by exp table id |
| +0x12e0 | `Unk_ExpCurve` | `m_typeCurves[0x30]` | by exp type |
| +0x2408 | `Unk_PetEvolutionMap` | `m_petEvolution` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CExpTable` | `0x1403526f0` | `virtual ~CExpTable()` |

### Vftable `0x142d2a570` · subobject +0x0 · 1 slots

COL `0x14322d7d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140356c00` | `CExpTable::~CExpTable` | yes |

### Vftable `0x142d2a580` · subobject +0x8 · 1 slots

COL `0x14322d920` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140356b28` | `CExpTable::~CExpTable` | yes |

Vftable symbol(s): `??_7CExpTable@@6B?$TSingleton@VCExpTable@@@@@`, `??_7CExpTable@@6B?$CValidData@VCExpTable@@@@@`

## CExtractionItemInfo

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142d61048` · source `src/ms2/commonfiles/itemextractiontable.h:15` · status full

RTTI `CExtractionItemInfo` · TD `0x143a5dfa0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // One <key> row. RTTI CExtractionItemInfo, 0x28 bytes, base CPtred; vftable slot 0 the deleting destructor.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned int` | `m_nScrollCount` | "ScrollCount" (zero is rejected by<br>the loader) |
| +0x1c | `unsigned int` | `m_nTargetItemId` | "TargetItemID" (the map key) |
| +0x20 | `unsigned int` | `m_nResultItemId` | "ResultItemID" |

### Vftable `0x142d61048` · subobject +0x0 · 1 slots

COL `0x14323cde8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140597a70` | `CExtractionItemInfo::~CExtractionItemInfo` | - |

Vftable symbol(s): `??_7CExtractionItemInfo@@6B@`

## CFameDef

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142d2b690` · source `src/ms2/commonfiles/famegradedata.h:125` · status partial

RTTI `CFameDef` · TD `0x143a57668` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `Unk_FameAlliance` | `m_nAlliance` | "alliance" (1..9) |
| +0x20 | `CStringA` | `m_strSymbol` | "symbol" |
| +0x28 | `int` | `m_nOfficerNpcKind` | "officerNpcKind" |
| +0x2c | `int` | `m_nIsExped` | "isExped" |
| +0x30 | `Unk_FameSeason` | `m_nSeason` | "season" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CFameDef` | `0x1403592b0` | `virtual ~CFameDef()` |

### Vftable `0x142d2b690` · subobject +0x0 · 1 slots

COL `0x14322dc18` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14035f0f0` | `CFameDef::~CFameDef` | yes |

Vftable symbol(s): `??_7CFameDef@@6B@`

## CFameGradeData

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142d2b640` · source `src/ms2/commonfiles/famegradedata.h:20` · status partial

RTTI `CFameGradeData` · TD `0x143a575a0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nGrade` | "grade" |
| +0x1c | `Unk_FameAlliance` | `m_nAlliance` | "alliance" (1..9) |
| +0x20 | `int` | `m_nRequirePoint` | "requirePoint" |
| +0x24 | `unsigned` | `m_nAdditionalEffectId` | "additionalEffectID" |
| +0x28 | `unsigned short` | `m_nAdditionalEffectLevel` | "additionalEffectLevel" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CFameGradeData` | `0x140358940` | `virtual ~CFameGradeData(`<br>`)` |

### Vftable `0x142d2b640` · subobject +0x0 · 1 slots

COL `0x14322d998` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14035f130` | `CFameGradeData::~CFameGradeData` | yes |

Vftable symbol(s): `??_7CFameGradeData@@6B@`

## CFameLimitData

**class** · size 0x68 (pin) · bases `CPtred` (source) · vftable `0x142d2b660` · source `src/ms2/commonfiles/famegradedata.h:55` · status partial

RTTI `CFameLimitData` · TD `0x143a575f0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `Unk_FameAlliance` | `m_nAlliance` | "alliance" |
| +0x20 | `ATL::CAtlMap<`<br>`Unk_FameAlliance, int>` | `m_mapGrade` | requireAlliance -><br>requireGrade |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CFameLimitData` | `0x140358bd0` | `virtual ~CFameLimitData(`<br>`)` |

### Vftable `0x142d2b660` · subobject +0x0 · 1 slots

COL `0x14322da98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14035f170` | `CFameLimitData::~CFameLimitData` | yes |

Vftable symbol(s): `??_7CFameLimitData@@6B@`

## CFameLogData

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142d2b650` · source `src/ms2/commonfiles/famegradedata.h:39` · status partial

RTTI `CFameLogData` · TD `0x143a575c8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nGrade` | "grade" |
| +0x1c | `unsigned` | `m_nId` | "id" |
| +0x20 | `Unk_FameAlliance` | `m_nAlliance` | "alliance" (1..9) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CFameLogData` | `0x140358aa0` | `virtual ~CFameLogData()` |

### Vftable `0x142d2b650` · subobject +0x0 · 1 slots

COL `0x14322da18` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14035f1b0` | `CFameLogData::~CFameLogData` | yes |

Vftable symbol(s): `??_7CFameLogData@@6B@`

## CFamePickAlliance

**class** · size 0x20 (pin) · bases `CPtred` (source) · vftable `0x142d2b670` · source `src/ms2/commonfiles/famegradedata.h:70` · status partial

RTTI `CFamePickAlliance` · TD `0x143a57618` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `Unk_FameAlliance` | `m_nAlliance` | "id" |
| +0x1c | `int` | `m_nMaxCount` | "maxCount" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CFamePickAlliance` | `0x140358e30` | `virtual`<br>`~CFamePickAlliance()` |

### Vftable `0x142d2b670` · subobject +0x0 · 1 slots

COL `0x14322db18` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14035f1f0` | `CFamePickAlliance::~CFamePickAlliance` | yes |

Vftable symbol(s): `??_7CFamePickAlliance@@6B@`

## CFamePickMethod

**class** · size 0x78 (pin) · bases `CPtred` (source) · vftable `0x142d2b680` · source `src/ms2/commonfiles/famegradedata.h:84` · status partial

RTTI `CFamePickMethod` · TD `0x143a57640` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nType` | "type": 1<br>rankalliancecombination,<br>2<br>fixedcountperalliance |
| +0x1c | `int` | `m_nRepeatType` | "repeatType" (default<br>2) |
| +0x20 | `unsigned` | `m_nReloadOnAccept` |  |
| +0x24 | `unsigned` | `m_nReloadOnComplete` |  |
| +0x28 | `ATL::CAtlArray<int>` | `m_aPickCountByRank` |  |
| +0x48 | `ATL::CAtlArray<`<br>`AlliancePtr>` | `m_aAlliances` |  |
| +0x68 | `std::set<`<br>`Unk_FameAlliance>` | `m_setAlliance` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CFamePickMethod` | `0x140358f90` | `virtual ~CFamePickMethod(`<br>`)` |

### Vftable `0x142d2b680` · subobject +0x0 · 1 slots

COL `0x14322db98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14035f230` | `CFamePickMethod::~CFamePickMethod` | yes |

Vftable symbol(s): `??_7CFamePickMethod@@6B@`

## CFameSeasonDef

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142d2b6a0` · source `src/ms2/commonfiles/famegradedata.h:108` · status partial

RTTI `CFameSeasonDef` · TD `0x143a57688` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `Unk_FameSeason` | `m_nSeason` | "name" |
| +0x1c | `unsigned` | `m_nRequireQuest` | "requireQuest" |
| +0x20 | `unsigned short` | `m_nRequireLv` | "requireLv" |
| +0x28 | `CStringA` | `m_strLimitNpcScriptTag` | "limitNpcScriptTag" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CFameSeasonDef` | `0x140359420` | `virtual ~CFameSeasonDef(`<br>`)` |

### Vftable `0x142d2b6a0` · subobject +0x0 · 1 slots

COL `0x14322dc98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14035f270` | `CFameSeasonDef::~CFameSeasonDef` | yes |

Vftable symbol(s): `??_7CFameSeasonDef@@6B@`

## CFameTable

**class** · size 0x390 (pin) · bases `TSingleton<CFameTable>`, `CValidData<CFameTable>` (source) · vftable `0x142d2b6d0` (base subobject) · source `src/ms2/commonfiles/famegradedata.h:144` · status partial

RTTI `CFameTable` · TD `0x143a57578` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // RTTI CFameTable (TSingleton at +0, CValidData at +8), 0x390 bytes.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CFameTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CFameTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` |  |
| +0x10 | `ATL::CRBMap<int,`<br>`GradePtr>` | `m_aGrades[10]` | per alliance (1..9):<br>grade -> row |
| +0x1f0 | `ATL::CRBMap<unsigned,`<br>`LogPtr>` | `m_mapLog` | id -> row |
| +0x220 | `ATL::CAtlMap<`<br>`Unk_FameAlliance,`<br>`LimitPtr>` | `m_mapLimit` |  |
| +0x268 | `ATL::CAtlArray<`<br>`PickPtr>` | `m_aPick` |  |
| +0x288 | `ATL::CAtlArray<`<br>`Unk_FameAlliance>` | `m_aAllianceId` | the alliances that have<br>grades |
| +0x2a8 | `ATL::CAtlMap<`<br>`Unk_FameAlliance,`<br>`DefPtr>` | `m_mapDef` | alliance -> def |
| +0x2f0 | `ATL::CAtlMap<`<br>`Unk_FameSeason,`<br>`SeasonPtr>` | `m_mapSeason` | season -> def |
| +0x338 | `std::set<int>` | `m_setOfficerNpc` |  |
| +0x348 | `ATL::CAtlMap<`<br>`unsigned, int>` | `m_mapReload` | pick method reload flags |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CFameTable` | `0x1403596e0` | `virtual ~CFameTable()` |

### Vftable `0x142d2b6d0` · subobject +0x0 · 1 slots

COL `0x14322dd18` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14035f2b0` | `CFameTable::~CFameTable` | yes |

### Vftable `0x142d2b6e0` · subobject +0x8 · 1 slots

COL `0x14322de68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14035efbc` | `CFameTable::~CFameTable` | yes |

Vftable symbol(s): `??_7CFameTable@@6B?$TSingleton@VCFameTable@@@@@`, `??_7CFameTable@@6B?$CValidData@VCFameTable@@@@@`

## CFeatureManager

**class** · size 0x100 (pin) · bases `TSingleton<CFeatureManager>`, `CValidData<CFeatureManager>` (source) · vftable `0x142d2e2b8` (base subobject) · source `src/ms2/commonfiles/featuremanager.h:46` · status partial

RTTI `CFeatureManager` · TD `0x143a577c8` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CFeatureManager>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CFeatureManager>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` | DAT_143aaeb38 |
| static | `CString` | `s_strServerType` | DAT_143aaeb28 ("Live") |
| static | `int` | `s_nServerType` | DAT_143aaeb20 |
| +0x10 | `int` | `m_nLevel` | the level of this locale<br>(feature_setting.xml) |
| +0x18 | `CString` | `m_str18` |  |
| +0x20 | `CString` | `m_strLocale` | the server type name,<br>lower case |
| +0x28 | `ATL::CAtlMap<`<br>`Unk_FeatureId, int>` | `m_idLevels` | feature id -> level |
| +0x70 | `ATL::CAtlMap<`<br>`CStringW, int, ATL::`<br>`CStringElementTraitsI<`<br>`CStringW> >` | `m_nameLevels` | feature name -> level |
| +0xb8 | `ATL::CAtlMap<`<br>`Unk_FeatureId,`<br>`CStringW>` | `m_idNames` | feature id -> name |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CFeatureManager` | `0x14036cbf0` | `virtual ~CFeatureManager(`<br>`)` |

### Vftable `0x142d2e2b8` · subobject +0x0 · 1 slots

COL `0x14322e0c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14036f350` | `CFeatureManager::~CFeatureManager` | yes |

### Vftable `0x142d2e2c8` · subobject +0x8 · 1 slots

COL `0x14322e178` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14036f280` | `CFeatureManager::~CFeatureManager` | yes |

Vftable symbol(s): `??_7CFeatureManager@@6B?$TSingleton@VCFeatureManager@@@@@`, `??_7CFeatureManager@@6B?$CValidData@VCFeatureManager@@@@@`

## CFeatureTable

**class** · size 0x50 (pin) · bases `TSingleton<CFeatureTable>` (source) · vftable `0x142d2e268` · source `src/ms2/commonfiles/featuremanager.h:29` · status full

RTTI `CFeatureTable` · TD `0x143a577f0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<struct`<br>`CFeatureTable>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `NameMap` | `m_map` |  |

### Vftable `0x142d2e268` · subobject +0x0 · 1 slots

COL `0x14322e048` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14036f390` | `CFeatureTable::~CFeatureTable` | - |

Vftable symbol(s): `??_7CFeatureTable@@6B@`

## CFieldData

**class** · size 0x160 (pin) · bases `CObjectCount<CFieldData>`, `CPtred` (source) · vftable `0x142d2ef78` · source `src/ms2/commonfiles/fielddata.h:50` · status partial

RTTI `CFieldData` · TD `0x143a57888` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

> // fielddata.h - CFieldData (RTTI .?AVCFieldData@@), the per-map record of ./Data/Xml/Table/fieldData.xml.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CObjectCount<class`<br>`CFieldData>` | 24 | -1 | 0 | 0 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nFieldID` | set by the loader from<br>the <fieldData> id<br>attribute |
| +0x1c | `int` | `m_unk_1c` | padding? (never<br>written by the ctor) |
| +0x20 | `CStringW` | `m_strFeature` | "feature" |
| +0x28 | `CString` | `m_strLocale` | "locale" |
| +0x30 | `CString` | `m_strXBlock` | <xblock> name (the<br>map's xblock; table<br>lookup key of<br>0x140374270) |
| +0x38 | `unsigned` | `m_nRevivalReturnId` | "revivalreturnid"<br>(defaults to<br>m_nFieldID when 0) |
| +0x3c | `unsigned` | `m_nEnterReturnId` | "enterreturnid" |
| +0x40 | `unsigned` | `m_nMapCategoryCode` | "mapCategoryCode" |
| +0x44 | `int` | `m_nContinentCode` | "continentCode" |
| +0x48 | `int` | `m_nRegionCode` | "regionCode" |
| +0x4c | `int` | `m_nMapType` | "mapType" (3 / 9<br>tested by 0x140374410<br>/ 0x1403744a0) |
| +0x50 | `int` | `m_nBigCity` | "bigCity" |
| +0x54 | `int` | `m_nGlobalSplit` | <split> "globalSplit" |
| +0x58 | `int` | `m_nIndoorMask` | 1, or 1 << <indoor><br>value (set by vfunc_1<br>only, not by the ctor) |
| +0x5c | `int` | `m_nHomeReturnable` | "homeReturnable" = 1 |
| +0x60 | `int` | `m_nDeathPenalty` | "deathPenalty" = 1 |
| +0x64 | `int` | `m_nMinimapInvisible` | "minimapInvisible" |
| +0x68 | `int` | `m_nAutoRevivalType` | "autoRevivalType"<br>(read into an int<br>local, then stored: an<br>enum?) |
| +0x6c | `int` | `m_nAutoRevivalTime` | "autoRevivalTime" |
| +0x70 | `int` | `m_nOnlyDarkTomb` | "onlyDarkTomb" |
| +0x74 | `unsigned` | `m_nMapLevel` | "maplevel" |
| +0x78 | `unsigned` | `m_nDropRank` | "dropRank" |
| +0x7c | `int` | `m_pad_7c` |  |
| +0x80 | `std::vector<`<br>`unsigned>` | `m_globalDropBoxIds` | "globalDropBoxID" |
| +0x98 | `unsigned` | `m_nLimitContent` | "limitContent" |
| +0x9c | `bool` | `m_bMapSearch` | "mapSearch" = true |
| +0xa0 | `int` | `m_nFallDamage` | = 1 (read by<br>CFieldDataCli:<br>"fallDamage") |
| +0xa4 | `int` | `m_nUseEPSkill` | = 1 ("useEPSkill",<br>CFieldDataCli) |
| +0xa8 | `int` | `m_nUsePet` | = 1 ("usePet",<br>CFieldDataCli) |
| +0xac | `int` | `m_nUseRidee` | = 1 ("useRidee",<br>CFieldDataCli) |
| +0xb0 | `int` | `m_nUseOptimalHide` | = 1 ("useOptimalHide",<br>CFieldDataCli) |
| +0xb4 | `int` | `m_nPkMode` | "pkMode" |
| +0xb8 | `int` | `m_nAutoFindTaxiStation` | = 1<br>("autoFindTaxiStation",<br>CFieldDataCli) |
| +0xbc | `bool` | `m_bBigDataCharacterSkillUseLog` | "bigDataCharacterSkillUseLog" |
| +0xbe | `short` | `m_nEnterMinLevel` | "enterMinLevel" |
| +0xc0 | `short` | `m_nEnterMaxLevel` | "enterMaxLevel" |
| +0xc4 | `int` | `m_nMassiveEventField` | "massiveEventField" |
| +0xc8 | `int` | `m_nRecoveryFullHP` | "recoveryFullHP" |
| +0xd0 | `std::vector<`<br>`unsigned>` | `m_enteranceBuffIds` | "enteranceBuffIDs" |
| +0xe8 | `std::vector<short>` | `m_enteranceBuffLevels` | "enteranceBuffLevels"<br>(count must equal<br>+0xd0's) |
| +0x100 | `int` | `m_nEnterAdminLevel` | "enterAdminLevel" |
| +0x104 | `int` | `m_nChannelGroupId` | "channelGroupID"<br>(0..7) |
| +0x108 | `int` | `m_nWebFinder` | "webFinder" |
| +0x10c | `int` | `m_nCashTaxiNotDeparture` | <cashCall><br>"cashTaxiNotDeparture" |
| +0x110 | `int` | `m_nCashTaxiNotDestination` | "cashTaxiNotDestination" |
| +0x114 | `int` | `m_nCashCallMedicProhibit` | "cashCallMedicProhibit" |
| +0x118 | `int` | `m_nCashCallMarketProhibit` | "cashCallMarketProhibit" |
| +0x11c | `int` | `m_nRecallOtherUserProhibit` | "RecallOtherUserProhibit" |
| +0x120 | `int` | `m_nCheckFly` | "checkFly" |
| +0x124 | `int` | `m_nCheckClimb` | "checkClimb" = 1 |
| +0x128 | `unsigned` | `m_nLimitMove` | "limitMove" |
| +0x12c | `int` | `m_nCheckPartyObserve` | "checkPartyObserve" |
| +0x130 | `int` | `m_nDoNotRevivalHere` | "doNotRevivalHere" |
| +0x134 | `float` | `m_fCubeSkillIntervalTime` | "cubeSkillIntervalTime"<br>(clamped to >= 0.1f<br>when non-zero) |
| +0x138 | `unsigned` | `m_nSkillUseDisableMask` | \|= 1 << each<br>"skillUseDisable"<br>entry |
| +0x13c | `int` | `m_nInfinityMeratRevival` | "infinityMeratRevival"<br>= 1 |
| +0x140 | `int` | `m_nExploreType` | "exploreType" (enum) |
| +0x144 | `int` | `m_nTutorialType` | "tutorialType" (enum) |
| +0x148 | `int` | `m_unk_148` | = 0, not read by<br>vfunc_1 |
| +0x14c | `unsigned` | `m_nRequireQuest` | "requireQuest" |
| +0x150 | `bool` | `m_bMinimapPing` | "minimapPing" |
| +0x151 | `bool` | `m_bPopupMenu` | "popupMenu" = true |
| +0x152 | `bool` | `m_bGemSystem` | "gemSystem" = true |
| +0x154 | `float` | `m_fCameraHAngle` | <camera> "hangle" =<br>45.0f |
| +0x158 | `unsigned` | `m_nSetItemRestrainId` | "setItemRestrainID" |
| +0x15c | `int` | `m_nCapacity` | "capacity" (vfunc_2) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CFieldData` | `0x1403779d0` | `virtual ~CFieldData()` |
| 1 | own | `vfunc_1` | - | `virtual bool vfunc_1(`<br>`Unk_140165cf0* node)` |
| 2 | own | `vfunc_2` | - | `virtual int vfunc_2()` |

### Vftable `0x142d2ef78` · subobject +0x0 · 3 slots

COL `0x14322e320` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403779d0` | `CFieldData::~CFieldData` | yes |
| 1 | `0x140374530` | `CFieldData::vfunc_1` | yes |
| 2 | `0x1403757a0` | `CFieldData::vfunc_2` | yes |

Vftable symbol(s): `??_7CFieldData@@6B@`

## CFieldFeatureChecker

**class** · size 0x20 (pin) · bases `CPtred`, `CValidData<CFieldFeatureChecker>` (source) · vftable `0x142d7f1c0` (base subobject) · source `src/ms2/commonfiles/fieldmetatable.h:127` · status full

RTTI `CFieldFeatureChecker` · TD `0x143a61f28` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CFieldFeatureChecker>` | 24 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` |  |

### Vftable `0x142d7f1c0` · subobject +0x0 · 1 slots

COL `0x143245b60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406ff920` | `CFieldFeatureChecker::~CFieldFeatureChecker` | - |

### Vftable `0x142d7f1d0` · subobject +0x18 · 1 slots

COL `0x143245c60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406ff848` | `CFieldFeatureChecker::~CFieldFeatureChecker` | - |

Vftable symbol(s): `??_7CFieldFeatureChecker@@6BCPtred@@@`, `??_7CFieldFeatureChecker@@6B?$CValidData@VCFieldFeatureChecker@@@@@`

## CFieldMetaTable

**class** · size 0x3b0 (pin) · bases `TSingleton<CFieldMetaTable>`, `CValidData<CFieldMetaTable>` (source) · vftable `0x142d7f210` (base subobject) · source `src/ms2/commonfiles/fieldmetatable.h:155` · status partial

RTTI `name` · TD `0x143a61f00` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // fieldmetatable.h - CFieldMetaTable (RTTI name): the Table/FieldMetaData.xml index (which fields an npc/pet/liftable/

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CFieldMetaTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CFieldMetaTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` |  |
| +0x10 | `Unk_FieldIdListMap` | `m_npcFields` | npc id -> field ids |
| +0x58 | `Unk_FieldIdListMap` | `m_fieldNpcs` | field id -> npc ids |
| +0xa0 | `ATL::CAtlMap<unsigned`<br>`int, Unk_FieldTaxi>` | `m_taxi` |  |
| +0xe8 | `Unk_FieldIdListMap` | `m_portalTargets` |  |
| +0x130 | `Unk_FieldIdListMap` | `m_portalTargets2` |  |
| +0x178 | `Unk_FieldIdListMap` | `m_portalType8` |  |
| +0x1c0 | `Unk_FieldIdListMap` | `m_indoorPortals` |  |
| +0x208 | `Unk_FieldIdListMap` | `m_indoorClosure` |  |
| +0x250 | `ATL::CAtlMap<unsigned`<br>`int, unsigned int>` | `m_reverse` |  |
| +0x298 | `ATL::CRBMap<int,`<br>`MS2Ptr<`<br>`CSpawnNpcGuaranteeInfo>`<br>`>` | `m_guarantee` |  |
| +0x2c8 | `ATL::CAtlMap<int,`<br>`Unk_FieldIdListPtr>` | `m_interact` | interact object id<br>(signed) -> field ids |
| +0x310 | `Unk_FieldIdListMap` | `m_pet` |  |
| +0x358 | `Unk_FieldIdListMap` | `m_liftable` |  |
| +0x3a0 | `std::map<NpcFieldKey,`<br>`Unk_FieldTimeSpan>` | `m_activeTimes` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CFieldMetaTable` | `0x1406f9c20` | `virtual ~CFieldMetaTable(`<br>`)` |

### Vftable `0x142d7f210` · subobject +0x0 · 1 slots

COL `0x143245d30` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406ff960` | `CFieldMetaTable::~CFieldMetaTable` | yes |

### Vftable `0x142d7f220` · subobject +0x8 · 1 slots

COL `0x143245e80` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406ff854` | `CFieldMetaTable::~CFieldMetaTable` | yes |

Vftable symbol(s): `??_7CFieldMetaTable@@6B?$TSingleton@VCFieldMetaTable@@@@@`, `??_7CFieldMetaTable@@6B?$CValidData@VCFieldMetaTable@@@@@`

## CFieldMissionReward

**class** · size 0x58 (pin) · bases `CPtred` (source) · vftable `0x142d2f350` · source `src/ms2/commonfiles/fieldmissiontable.h:22` · status partial

RTTI `CFieldMissionReward` · TD `0x143a57990` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nType` | "type" |
| +0x1c | `int` | `m_nValue` | "value" (types 2, 3) |
| +0x20 | `ItemEntity` | `m_item` | the item (type 1) |
| +0x50 | `Unk_SubJobLevel` | `m_nSubJob` | skill point kind (1 / 2) from<br>"subJobLevel" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CFieldMissionReward` | `0x14037eab0` | `virtual`<br>`~CFieldMissionReward(`<br>`)` |

### Vftable `0x142d2f350` · subobject +0x0 · 1 slots

COL `0x14322e4a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14037eea0` | `CFieldMissionReward::~CFieldMissionReward` | yes |

Vftable symbol(s): `??_7CFieldMissionReward@@6B@`

## CFieldMissionTable

**class** · size 0x38 (pin) · bases `TSingleton<CFieldMissionTable>` (source) · vftable `0x142d2f370` · source `src/ms2/commonfiles/fieldmissiontable.h:38` · status partial

RTTI `CFieldMissionTable` · TD `0x143a579c0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI CFieldMissionTable, 0x38 bytes (+ TSingleton). The rewards are keyed by the "mission" round number.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CFieldMissionTable>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `RewardMap` | `m_rewards` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CFieldMissionTable` | `0x14037bfd0` | `virtual`<br>`~CFieldMissionTable()` |

### Vftable `0x142d2f370` · subobject +0x0 · 1 slots

COL `0x14322e520` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14037eee0` | `CFieldMissionTable::~CFieldMissionTable` | yes |

Vftable symbol(s): `??_7CFieldMissionTable@@6B@`

*Other unit-local views:* `src/ms2/placeholder/cfieldmissiontable.h:10`

## CFileBuffer

**class** · size 0x48 (pin) · bases `CPtred` (source) · vftable `0x142d30630` · source `src/ms2/commonfiles/filebuffer_1.h:8` · status partial

RTTI `CFileBuffer` · TD `0x143a57fa8` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_ownership` |  |
| +0x20 | `void*` | `m_pBuffer` |  |
| +0x28 | `unsigned` | `m_nSize` |  |
| - | `int m_field2c, m_field30, m_field34,`<br>`m_field38,` | `m_field3c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CFileBuffer` | - | `virtual ~CFileBuffer()` |

### Vftable `0x142d30630` · subobject +0x0 · 1 slots

COL `0x14322efb8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14038fb10` | `CFileBuffer::~CFileBuffer` | yes |

Vftable symbol(s): `??_7CFileBuffer@@6B@`

## CFileLogger

**class** · size 0x8 (pin) · bases `TSingleton<CFileLogger>` (source) · vftable `0x142d315b0` · source `src/ms2/commonfiles/filebuffer_2.h:16` · status partial

RTTI `name` · TD `0x143a587e0` · 1 RTTI vftables, 1 slots · flags: assumed-names, offsets-incomplete, rtti-vftables

> // filebuffer_2.h - CFileLogger (RTTI name): the process-wide registry of crash-report log files. Files are opened by id,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CFileLogger>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `std::map<int, MS2Ptr<CTextLogFile> >` | `ms_files` |  |
| static | `std::set<CStringW>` | `ms_paths` |  |
| static | `CRITICAL_SECTION` | `ms_cs` |  |
| static | `int` | `ms_nLastId` |  |
| static | `int` | `ms_bInit` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CFileLogger` | `0x1403920e0` | `virtual ~CFileLogger()` |

### Vftable `0x142d315b0` · subobject +0x0 · 1 slots

COL `0x1432302a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140394b10` | `CFileLogger::~CFileLogger` | yes |

Vftable symbol(s): `??_7CFileLogger@@6B@`

## CFileSystem

**class** · size 0x1c8 (pin) · bases `TSingleton<CFileSystem>` (source) · vftable `0x142d32e58` · source `src/ms2/commonfiles/filesystem.h:59` · status partial

RTTI `CFileSystem` · TD `0x143a58960` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CFileSystem>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CLockCriticalSection` | `cacheLock` |  |
| +0x38 | `Cache` | `cache` |  |
| +0x68 | `bool` | `packed` |  |
| - | `bool` | `alternatePaths` |  |
| +0x6c | `unsigned` | `mode` |  |
| +0x70 | `std::string` | `workingDirectory` |  |
| +0x90 | `std::vector<Unk_FileArchive*>` | `archives` |  |
| +0xa8 | `std::vector<Unk_FileArchive*>` | `patchArchives` |  |
| +0xc0 | `std::vector<std::string>` | `paths` |  |
| +0xd8 | `CLockCriticalSection` | `characterLock` |  |
| +0x108 | `unsigned` | `characterMask` |  |
| +0x110 | `std::string` | `effectDirectory` |  |
| - | `std::string` | `mapDirectory` |  |
| - | `std::string` | `modelDirectory` |  |
| - | `std::string` | `stringDirectory` |  |
| +0x190 | `std::map<std::string, std::string>` | `texturePaths[3]` |  |
| +0x1c0 | `int` | `archiveMode` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CFileSystem` | - | `virtual ~CFileSystem()` |

### Vftable `0x142d32e58` · subobject +0x0 · 1 slots

COL `0x143230418` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403a8a70` | `CFileSystem::~CFileSystem` | yes |

Vftable symbol(s): `??_7CFileSystem@@6B@`

## CFishData

**class** · size 0x58 (pin) · bases `CPtred` (source) · vftable `0x142d346c0` · source `src/ms2/commonfiles/fishsimultedata.h:50` · status full

RTTI `CFishData` · TD `0x143a59a78` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // One <fish> row of fish.xml, 0x58 bytes (RTTI CFishData).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_nId` | "id" |
| +0x1c | `unsigned` | `m_nMastery` | "fishMastery" |
| +0x20 | `int` | `m_nHabitat` | "habitat" (0..8) |
| +0x24 | `int` | `m_nRank` | "rank" |
| +0x28 | `Unk_FishRange` | `m_aSize[4]` | "smallSize" / "bigSize"<br>classes |
| +0x48 | `int` | `m_nIgnoreSpotMastery` | "ignoreSpotMastery" |
| +0x4c | `int` | `m_nFishingBook` | "fishingBook" |
| +0x50 | `unsigned` | `m_nCompanion` | "companion" |

### Vftable `0x142d346c0` · subobject +0x0 · 1 slots

COL `0x1432322d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403b3d40` | `CFishData::~CFishData` | - |

Vftable symbol(s): `??_7CFishData@@6B@`

## CFishingRodData

**class** · size 0x40 (pin) · bases `CPtred` (source) · vftable `0x142d346d0` · source `src/ms2/commonfiles/fishsimultedata.h:77` · status full

RTTI `CFishingRodData` · TD `0x143a59a98` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // One <rod> row of fishingRod.xml, 0x40 bytes (RTTI CFishingRodData).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_nRodCode` | "rodCode" |
| +0x1c | `unsigned` | `m_nMasteryLimit` | "fishMasteryLimit" |
| +0x20 | `unsigned` | `m_nAddMastery` | "addFishMastery" |
| +0x24 | `unsigned` | `m_nReduceTime` | "reduceFishingTime" |
| +0x28 | `CString` | `m_strChair` | "chair" |
| +0x30 | `CString` | `m_strLureEffect` | "fishLureEffect" |
| +0x38 | `CString` | `m_strChairEffect` | "fishingChairEffect" |

### Vftable `0x142d346d0` · subobject +0x0 · 1 slots

COL `0x143232350` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403b3dc0` | `CFishingRodData::~CFishingRodData` | - |

Vftable symbol(s): `??_7CFishingRodData@@6B@`

## CFishingSpotData

**class** · size 0x48 (pin) · bases `CPtred` (source) · vftable `0x142d346e0` · source `src/ms2/commonfiles/fishsimultedata.h:95` · status full

RTTI `CFishingSpotData` · TD `0x143a59ac0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // One <spot> row of fishingSpot.xml, 0x48 bytes (RTTI CFishingSpotData).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_nId` | "id" |
| +0x1c | `unsigned` | `m_nMinMastery` | "minMastery" |
| +0x20 | `unsigned` | `m_nMaxMastery` | "maxMastery" |
| +0x28 | `ATL::CAtlArray<int>` | `m_arrLiquid` | "liquidType" (the habitat<br>ids) |

### Vftable `0x142d346e0` · subobject +0x0 · 1 slots

COL `0x1432323d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403b3e00` | `CFishingSpotData::~CFishingSpotData` | - |

Vftable symbol(s): `??_7CFishingSpotData@@6B@`

## CFishingTable

**class** · size 0x130 (pin) · bases `TSingleton<CFishingTable>`, `CValidData<CFishingTable>` (source) · vftable `0x142d34710` (base subobject) · source `src/ms2/commonfiles/fishsimultedata.h:119` · status partial

RTTI `CFishingTable` · TD `0x143a59a28` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // The table. RTTI CFishingTable, 0x130 bytes: TSingleton +0, CValidData +8 and the four maps. Created by

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CFishingTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CFishingTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` | DAT_143aaece8 |
| +0x10 | `ATL::CAtlMap<int,`<br>`CFishDataPtr>` | `m_mapFish` |  |
| +0x58 | `ATL::CAtlMap<int,`<br>`CFishingRodDataPtr>` | `m_mapRod` |  |
| +0xa0 | `ATL::CAtlMap<int,`<br>`CFishingSpotDataPtr>` | `m_mapSpot` |  |
| +0xe8 | `ATL::CAtlMap<unsigned`<br>`int, CFishMapIdsPtr>` | `m_mapMaps` | fish id -> the ids of its<br>maps |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CFishingTable` | `0x1403b1e60` | `virtual ~CFishingTable()` |

### Vftable `0x142d34710` · subobject +0x0 · 1 slots

COL `0x143232450` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403b3e40` | `CFishingTable::~CFishingTable` | yes |

### Vftable `0x142d34720` · subobject +0x8 · 1 slots

COL `0x1432325a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403b3cb0` | `CFishingTable::~CFishingTable` | yes |

Vftable symbol(s): `??_7CFishingTable@@6B?$TSingleton@VCFishingTable@@@@@`, `??_7CFishingTable@@6B?$CValidData@VCFishingTable@@@@@`

## CFishSimulteData

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142d346b0` · source `src/ms2/commonfiles/fishsimultedata.h:34` · status full

RTTI `CFishSimulteData` · TD `0x143a59a50` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // The catch record of a cast, 0x38 bytes (RTTI CFishSimulteData).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_n18` |  |
| +0x1c | `int` | `m_n1c` |  |
| +0x20 | `int` | `m_n20` |  |
| +0x24 | `int` | `m_aN24[4]` |  |

### Vftable `0x142d346b0` · subobject +0x0 · 1 slots

COL `0x143232250` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403b3d80` | `CFishSimulteData::~CFishSimulteData` | - |

Vftable symbol(s): `??_7CFishSimulteData@@6B@`

## CGameEventValueArcadeOpen

**class** · size 0x40 (pin) · vftable unknown · source `src/ms2/commonfiles/gameeventvalue.h:529` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CLockCriticalSection` | `m_lock` |  |
| +0x30 | `std::map<int, MS2Ptr<ArcadeOpenContext> >` | `m_contexts` |  |

## CGameEventValueBattlePetSpawn

**class** · size 0x140 (pin) · vftable unknown · source `src/ms2/commonfiles/gameeventvalue.h:241` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CLockCriticalSection` | `m_lock` |  |
| +0x30 | `ATL::CAtlMap<unsigned,`<br>`MS2Ptr<SpawnContext> >` | `m_spawns` | field id -> |
| +0x78 | `ATL::CAtlMap<unsigned,`<br>`std::pair<unsigned,`<br>`unsigned> >` | `m_improves` | field id -> (event id,<br>probability) |
| +0xc0 | `ATL::CRBMultiMap<`<br>`unsigned, unsigned>` | `m_petFields` | pet id -> field ids |
| +0xf0 | `__int64` | `m_time` |  |
| +0xf8 | `ATL::CAtlMap<unsigned,`<br>`__int64>` | `m_endTimes` |  |

*Nested types:* `SpawnContext`

## CGameEventValueBingo

**class** · size 0x40 (pin) · vftable unknown · source `src/ms2/commonfiles/gameeventvalue.h:542` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CLockCriticalSection` | `m_lock` |  |
| +0x30 | `MS2Ptr<BingoContext>` | `m_spContext` |  |

## CGameEventValueBurningLevelup

**class** · size 0x40 (pin) · vftable unknown · source `src/ms2/commonfiles/gameeventvalue.h:402` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CLockCriticalSection` | `m_lock` |  |
| +0x30 | `std::map<unsigned, MS2Ptr<`<br>`BurningLevelupContext> >` | `m_contexts` |  |

## CGameEventValueCollectItemGroup

**class** · size 0x40 (pin) · vftable unknown · source `src/ms2/commonfiles/gameeventvalue.h:515` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CLockCriticalSection` | `m_lock` |  |
| +0x30 | `std::map<unsigned, MS2Ptr<`<br>`CollectItemGroupContext> >` | `m_contexts` |  |

## CGameEventValueCoupleDance

**class** · size 0x40 (pin) · vftable unknown · source `src/ms2/commonfiles/gameeventvalue.h:417` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CLockCriticalSection` | `m_lock` |  |
| +0x30 | `MS2Ptr<CoupleDanceContext>` | `m_spContext` |  |

## CGameEventValueDungeonBuff

**class** · size 0x50 (pin) · vftable unknown · source `src/ms2/commonfiles/gameeventvalue.h:226` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CLockCriticalSection` | `m_lock` |  |
| +0x30 | `std::map<unsigned long, Counts>` | `m_buffs` |  |
| +0x40 | `std::map<unsigned long, Counts>` | `m_beginnerBuffs` |  |

## CGameEventValueDungeonHelperBonus

**class** · size 0x38 (pin) · vftable unknown · source `src/ms2/commonfiles/gameeventvalue.h:198` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CLockCriticalSection` | `m_lock` |  |
| +0x30 | `int` | `m_bonus` |  |

## CGameEventValueDungeonOpenPeriod

**class** · size 0x78 (pin) · vftable unknown · source `src/ms2/commonfiles/gameeventvalue.h:339` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CLockCriticalSection` | `m_lock` |  |
| +0x30 | `Periods` | `m_periods` |  |

## CGameEventValueEventShopNpc

**class** · size 0x50 (pin) · vftable unknown · source `src/ms2/commonfiles/gameeventvalue.h:570` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CLockCriticalSection` | `m_lock` |  |
| +0x30 | `std::map<unsigned, MS2Ptr<`<br>`EventShopNpcContext> >` | `m_contexts` | Get18 -> |
| +0x40 | `std::map<unsigned long, Contexts>` | `m_groups` | Get20 -> |

## CGameEventValueExchangeScrollSale

**class** · size 0x78 (pin) · vftable unknown · source `src/ms2/commonfiles/gameeventvalue.h:462` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CLockCriticalSection` | `m_lock` |  |
| +0x30 | `ATL::CAtlMap<unsigned long, int>` | `m_rates` |  |

## CGameEventValueFestival

**class** · size 0x78 (pin) · vftable unknown · source `src/ms2/commonfiles/gameeventvalue.h:439` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CLockCriticalSection` | `m_lock` |  |
| +0x30 | `ATL::CAtlMap<unsigned, MS2Ptr<`<br>`FestivalContext> >` | `m_contexts` |  |

## CGameEventValueFieldEffect

**class** · size 0x40 (pin) · vftable unknown · source `src/ms2/commonfiles/gameeventvalue.h:451` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CLockCriticalSection` | `m_lock` |  |
| +0x30 | `MS2Ptr<FieldEffectContext>` | `m_spContext` |  |

## CGameEventValueIDIPEvent

**class** · size 0x78 (pin) · vftable unknown · source `src/ms2/commonfiles/gameeventvalue.h:272` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CLockCriticalSection` | `m_lock` |  |
| +0x30 | `ATL::CAtlMap<unsigned, MS2Ptr<`<br>`IDIPEventContext> >` | `m_events` |  |

*Nested types:* `IDIPEventContext`

## CGameEventValueItemBox

**class** · size 0x40 (pin) · vftable unknown · source `src/ms2/commonfiles/gameeventvalue.h:156` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CLockCriticalSection` | `m_lock` |  |
| +0x30 | `std::map<unsigned, MS2Ptr<`<br>`ItemBoxEventContext> >` | `m_contexts` |  |

## CGameEventValueItemTradeRestriction

**class** · size 0x60 (pin) · vftable unknown · source `src/ms2/commonfiles/gameeventvalue.h:488` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CLockCriticalSection` | `m_lock` |  |
| +0x30 | `ATL::CRBMap<unsigned, MS2Ptr<RestrictionData>`<br>`>` | `m_events` |  |

*Other unit-local views:* `src/ms2/commonfiles/gameevent.cpp:250`

*Nested types:* `RestrictionData`

## CGameEventValueLimitedQuantity

**class** · size 0x50 (pin) · vftable unknown · source `src/ms2/commonfiles/gameeventvalue.h:555` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CLockCriticalSection` | `m_lock` |  |
| +0x30 | `std::map<unsigned, MS2Ptr<`<br>`LimitedQuantityContext> >` | `m_contexts` |  |
| +0x40 | `std::map<unsigned, unsigned>` | `m_keys` | key -> event id |

## CGameEventValueMasteryReduce

**class** · size 0x4 (pin) · vftable unknown · source `src/ms2/commonfiles/gameeventvalue.h:132` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_rate` |  |

## CGameEventValueMasteryReward

**class** · size 0x40 (pin) · vftable unknown · source `src/ms2/commonfiles/gameeventvalue.h:94` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CLockCriticalSection` | `m_lock` |  |
| +0x30 | `std::map<unsigned long, Rates>` | `m_events` |  |

## CGameEventValueMentoring

**class** · size 0x10 (pin) · vftable unknown · source `src/ms2/commonfiles/gameeventvalue.h:211` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `MS2Ptr<MentoringContext>` | `m_spContext` |  |

## CGameEventValueMeratMarketOpenTab

**class** · size 0x38 (pin) · vftable unknown · source `src/ms2/commonfiles/gameeventvalue.h:120` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CLockCriticalSection` | `m_lock` |  |
| +0x30 | `CStringW` | `m_tab` |  |

## CGameEventValueNpcShopGivePoint

**class** · size 0x78 (pin) · vftable unknown · source `src/ms2/commonfiles/gameeventvalue.h:315` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CLockCriticalSection` | `m_lock` |  |
| +0x30 | `ATL::CAtlMap<unsigned, MS2Ptr<`<br>`CNpcShopGivePointContextBase> >` | `m_contexts` |  |

## CGameEventValueNpcShopResetPriceSale

**class** · size 0x78 (pin) · vftable unknown · source `src/ms2/commonfiles/gameeventvalue.h:327` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CLockCriticalSection` | `m_lock` |  |
| +0x30 | `ATL::CAtlMap<unsigned, unsigned>` | `m_values` |  |

## CGameEventValueNpcShopTalk

**class** · size 0x78 (pin) · vftable unknown · source `src/ms2/commonfiles/gameeventvalue.h:303` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CLockCriticalSection` | `m_lock` |  |
| +0x30 | `ATL::CAtlMap<unsigned, unsigned>` | `m_values` |  |

## CGameEventValuePublicTest

**class** · size 0x4 (pin) · vftable unknown · source `src/ms2/commonfiles/gameeventvalue.h:429` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_value` |  |

## CGameEventValueSaleItemsRestricted

**class** · size 0x80 (pin) · vftable unknown · source `src/ms2/commonfiles/gameeventvalue.h:169` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CLockCriticalSection` | `m_lock` |  |
| +0x30 | `bool` | `m_active` |  |
| +0x38 | `ATL::CAtlMap<unsigned, bool>` | `m_items` |  |

## CGameEventValueStarShop

**class** · size 0x38 (pin) · vftable unknown · source `src/ms2/commonfiles/gameeventvalue.h:292` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CLockCriticalSection` | `m_lock` |  |
| +0x30 | `int` | `m_value` |  |

## CGameRule

**class** · size 0xf58 (pin) · bases `TSingleton<CGameRule>` (source) · vftable `0x142d4dec8` · source `src/ms2/commonfiles/gamerule.h:171` · status partial

RTTI `CGameRule` · TD `0x143a5c220` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // gamerule.h - CGameRule (commonfiles\gamerule.cpp; RTTI .?AVCGameRule@@, 0xf58 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CGameRule>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CLockCriticalSection` | `m_8` |  |
| +0x38 | `ATL::CAtlMap<int,`<br>`MS2Ptr<`<br>`SAHotTimeEventContext>`<br>`>` | `m_38` |  |
| - | `CLockCriticalSection` | `m_80` |  |
| - | `std::map<int, int>` | `m_b0` | SA hot time sums |
| - | `std::map<int, int>` | `m_c0` | ... of the PC bang<br>events |
| - | `int` | `m_d0` |  |
| - | `int` | `m_d4` |  |
| - | `CLockCriticalSection` | `m_d8` |  |
| - | `Unk_GameRuleRateMap<`<br>`unsigned long>` | `m_108` |  |
| - | `CLockCriticalSection` | `m_128` |  |
| +0x158 | `ATL::CAtlMap<`<br>`unsigned long, int>` | `m_158[2]` | beauty shop sales |
| - | `CLockCriticalSection` | `m_1e8` |  |
| - | `ATL::CAtlMap<int,`<br>`int>` | `m_218` |  |
| - | `CLockCriticalSection` | `m_260` |  |
| - | `Unk_GameRuleRateMap<`<br>`unsigned long>` | `m_290` | chat sales |
| - | `Unk_GameRuleRateMap<`<br>`unsigned long>` | `m_2b0` |  |
| - | `Unk_GameRuleRateMap<`<br>`unsigned long>` | `m_2d0` |  |
| +0x2f0 | `ATL::CAtlMap<int,`<br>`MS2Ptr<`<br>`MesoRevivalEventContext>`<br>`>` | `m_2f0` |  |
| - | `CLockCriticalSection` | `m_338` |  |
| - | `int` | `m_368` |  |
| - | `int` | `m_36c` |  |
| - | `CLockCriticalSection` | `m_370` |  |
| - | `std::set<unsigned>` | `m_3a0` | free air taxi |
| - | `int` | `m_3b0` |  |
| +0x3b8 | `std::map<`<br>`Unk_DungeonGroupType,`<br>`std::set<MS2Ptr<`<br>`DungeonBonusRewardCtx>`<br>`> >` | `m_3b8` |  |
| - | `std::map<unsigned,`<br>`std::set<MS2Ptr<`<br>`DungeonBonusRewardCtx>`<br>`> >` | `m_3c8` |  |
| - | `CLockCriticalSection` | `m_3d8` |  |
| - | `std::map<unsigned,`<br>`std::set<MS2Ptr<`<br>`DungeonBonusRewardCtx>`<br>`> >` | `m_408` |  |
| - | `CLockCriticalSection` | `m_418` |  |
| +0x448 | `std::map<int,`<br>`MS2Ptr<`<br>`NpcEventDropEventContext>`<br>`>` | `m_448` |  |
| - | `CLockCriticalSection` | `m_458` |  |
| - | `ATL::CAtlMap<int,`<br>`CStringW>` | `m_488` | user conditions |
| - | `CLockCriticalSection` | `m_4d0` |  |
| +0x500 | `ATL::CAtlMap<int,`<br>`MS2Ptr<`<br>`OntimeEventContext>`<br>`>` | `m_500` |  |
| - | `Unk_GameRuleRateMap<`<br>`unsigned long>` | `m_548` | enchant sale |
| - | `Unk_GameRuleRateMap<`<br>`Unk_RemakeSaleItemType>` | `m_568` | remake sale per item<br>type |
| - | `Unk_GameRuleRateMap<`<br>`unsigned long>` | `m_588` | gem stone upgrade sale |
| - | `CLockCriticalSection` | `m_5a8` |  |
| +0x5d8 | `ATL::CAtlMap<`<br>`CStringW, MS2Ptr<`<br>`EventQuestContext>,`<br>`ATL::`<br>`CStringElementTraits<`<br>`CStringW> >` | `m_5d8` |  |
| - | `CLockCriticalSection` | `m_620` |  |
| +0x650 | `std::unordered_map<`<br>`CStringW, MS2Ptr<`<br>`TermTagContext> >` | `m_650` |  |
| +0x690 | `int` | `m_690` | black market fee<br>discount |
| - | `__int64` | `m_698` |  |
| - | `__int64` | `m_6a0` |  |
| - | `int` | `m_6a8` |  |
| - | `Unk_GameRuleRateMap<`<br>`unsigned long>` | `m_6b0` | UGC map contract sale |
| - | `Unk_GameRuleRateMap<`<br>`unsigned long>` | `m_6d0` | UGC map extension sale |
| - | `int` | `m_6f0` |  |
| - | `int` | `m_6f4` |  |
| - | `CStringW` | `m_6f8` |  |
| - | `int` | `m_700` |  |
| - | `CStringW` | `m_708` |  |
| - | `CLockCriticalSection` | `m_710` |  |
| +0x740 | `MS2Ptr<`<br>`DungeonRoomShutdownContext>` | `m_740` |  |
| - | `CLockCriticalSection` | `m_750` |  |
| - | `MS2Ptr<`<br>`DungeonRoomShutdownContext>` | `m_780` |  |
| - | `CLockCriticalSection` | `m_790` |  |
| +0x7c0 | `std::multimap<`<br>`unsigned, MS2Ptr<`<br>`EventTimeLimitDungeonContext>`<br>`>` | `m_7c0` |  |
| - | `CLockCriticalSection` | `m_7d0` |  |
| - | `std::set<unsigned>` | `m_800` | field shutdown |
| - | `CLockCriticalSection` | `m_810` |  |
| +0x840 | `ATL::CAtlMap<`<br>`unsigned, MS2Ptr<`<br>`DungeonExtraRewardCountCtx>`<br>`>` | `m_840` |  |
| - | `CStringW` | `m_888` |  |
| +0x890 | `ATL::CAtlMap<`<br>`unsigned, MS2Ptr<`<br>`SkillUpgradeSaleEventContext>`<br>`>` | `m_890` |  |
| - | `MS2Ptr<`<br>`BlueMarbleEventContext>` | `m_8d8` |  |
| - | `int` | `m_8e8` |  |
| - | `Unk_GameRuleRateMap<`<br>`unsigned long>` | `m_8f0` | UGC design sale |
| - | `bool` | `m_910` |  |
| +0x918 | `CMsTime` | `m_918` |  |
| - | `CLockCriticalSection` | `m_928` |  |
| +0x958 | `std::multimap<`<br>`unsigned, MS2Ptr<`<br>`EnchantRateEventContext>`<br>`>` | `m_958` |  |
| - | `CLockCriticalSection` | `m_968` |  |
| - | `bool` | `m_998` |  |
| - | `CLockCriticalSection` | `m_9a0` |  |
| - | `bool` | `m_9d0` |  |
| - | `CLockCriticalSection` | `m_9d8` |  |
| +0xa08 | `ATL::CRBMap<int,`<br>`MS2Ptr<`<br>`UgcMapCommendationGMEvent>`<br>`>` | `m_a08` |  |
| - | `CLockCriticalSection` | `m_a38` |  |
| +0xa68 | `ATL::CRBMap<int,`<br>`IntMapBox>` | `m_a68` |  |
| - | `int` | `m_a98` |  |
| +0xa9c | `bool` | `m_transferItemBound` |  |
| - | `CLockCriticalSection` | `m_aa0` |  |
| +0xad0 | `ATL::CRBMap<`<br>`unsigned,`<br>`SaleCubeBox>` | `m_ad0` |  |
| - | `CLockCriticalSection` | `m_b00` |  |
| +0xb30 | `MS2Ptr<`<br>`EpicRestartContext>` | `m_b30` |  |
| - | `int` | `m_b40` |  |
| - | `ATL::CAtlArray<`<br>`unsigned>` | `m_b48` |  |
| +0xb68 | `ATL::CAtlMap<`<br>`Unk_StampKey, MS2Ptr<`<br>`StampEventContext> >` | `m_b68` |  |
| - | `MS2Ptr<`<br>`GalleryContext>` | `m_bb0` |  |
| - | `MS2Ptr<`<br>`SnowmanContext>` | `m_bc0` |  |
| - | `MS2Ptr<RpsContext>` | `m_bd0` |  |
| - | `MS2Ptr<`<br>`ReactorContext>` | `m_be0` |  |
| - | `MS2Ptr<`<br>`TreeWateringContext>` | `m_bf0` |  |
| +0xc00 | `MS2Ptr<`<br>`Unk_GameRuleC00Context>` | `m_c00` |  |
| - | `unsigned` | `m_c10` |  |
| - | `unsigned` | `m_c14` |  |
| +0xc18 | `ATL::CAtlMap<`<br>`unsigned, CStringW>` | `m_c18` | game event notices |
| - | `bool` | `m_c60` |  |
| - | `CStringW` | `m_c68` |  |
| - | `CLockCriticalSection` | `m_c70` |  |
| +0xca0 | `std::set<`<br>`Unk_ConstructionKey>` | `m_ca0` |  |
| - | `std::set<unsigned`<br>`__int64>` | `m_cb0` |  |
| - | `CLockCriticalSection` | `m_cc0` |  |
| - | `std::set<unsigned`<br>`__int64>` | `m_cf0` |  |
| +0xd00 | `std::map<std::pair<`<br>`int, int>, MS2Ptr<`<br>`QuestAdditionalRewardContext>`<br>`>` | `m_d00` |  |
| - | `bool` | `m_d10` |  |
| - | `CLockCriticalSection` | `m_d18` |  |
| +0xd48 | `std::map<unsigned,`<br>`MS2Ptr<`<br>`Unk_ItemTagRewardContext>`<br>`>` | `m_d48` |  |
| - | `CLockCriticalSection` | `m_d58` |  |
| - | `Unk_GameRuleRateMap<`<br>`unsigned long>` | `m_d88` |  |
| - | `CLockCriticalSection` | `m_da8` |  |
| - | `Unk_GameRuleRateMap<`<br>`unsigned long>` | `m_dd8` |  |
| - | `CLockCriticalSection` | `m_df8` |  |
| - | `Unk_GameRuleRateMap<`<br>`unsigned long>` | `m_e28` |  |
| - | `CLockCriticalSection` | `m_e48` |  |
| - | `Unk_GameRuleRateMap<`<br>`unsigned long>` | `m_e78` |  |
| +0xe98 | `MS2Ptr<`<br>`TimeRunEventContext>` | `m_e98` |  |
| - | `CLockCriticalSection` | `m_ea8` |  |
| - | `Unk_GameRuleRateMap<`<br>`unsigned long>` | `m_ed8` |  |
| +0xef8 | `MS2Ptr<`<br>`LongTermAttendGiftContext>` | `m_ef8` |  |
| - | `CLockCriticalSection` | `m_f08` |  |
| +0xf38 | `Unk_GameRuleRateMap<`<br>`unsigned long>` | `m_f38` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGameRule` | `0x140475640` | `virtual ~CGameRule()` |

### Vftable `0x142d4dec8` · subobject +0x0 · 1 slots

COL `0x143238ee8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14049f370` | `CGameRule::~CGameRule` | yes |

Vftable symbol(s): `??_7CGameRule@@6B@`

## CGemAutoMastery

**class** · size 0x20 (pin) · bases `CGemBase` (source) · vftable `0x142d62dd0` · source `src/ms2/commonfiles/itemgem.h:287` · status partial

RTTI `CGemAutoMastery` · TD `0x143a5e3f8` · 1 RTTI vftables, 12 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGemBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGemAutoMastery` | `0x1405a6390` | `virtual ~CGemAutoMastery(`<br>`)` |
| 4 | own | `vfunc_4` | `0x1405a63c0` | `virtual MS2Ptr<CGemBase>`<br>`vfunc_4()` |

### Vftable `0x142d62dd0` · subobject +0x0 · 12 slots

COL `0x14323d960` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405a8f60` | `CGemAutoMastery::~CGemAutoMastery` | yes |
| 1 | `0x1405a39d0` | `CGemBase::vfunc_1` | yes |
| 2 | `0x1405a3a10` | `CGemBase::vfunc_2` | yes |
| 3 | `0x1405a3a30` | `CGemBase::vfunc_3` | yes |
| 4 | `0x1405a63c0` | `CGemAutoMastery::vfunc_4` | yes |
| 5 | `0x1405a3a90` | `CGemBase::vfunc_5` | yes |
| 6 | `0x1405a3ad0` | `CGemBase::vfunc_6` | yes |
| 7 | `0x1405a3b10` | `CGemBase::vfunc_7` | yes |
| 8 | `0x1405a3b50` | `CGemBase::vfunc_8` | yes |
| 9 | `0x1405a3b60` | `CGemBase::vfunc_9` | yes |
| 10 | `0x1405a3b70` | `CGemBase::vfunc_10` | yes |
| 11 | `0x1405a3bc0` | `CGemBase::vfunc_11` | yes |

Vftable symbol(s): `??_7CGemAutoMastery@@6B@`

## CGemBase

**class** · size 0x20 (pin) · bases `CPtred` (source) · vftable `0x142d62a28` · source `src/ms2/commonfiles/itemgem.h:141` · status full

RTTI `CGemBase` · TD `0x143a5e2a0` · 1 RTTI vftables, 12 slots · 12 recovered slots · flags: rtti-vftables

> // RTTI .?AVCGemBase@@, 0x20 bytes, vftable 0x142d62a28 (12 slots).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nType` |  |
| +0x1c | `int` | `m_nGemId` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGemBase` | `0x1405a39a0` | `virtual ~CGemBase()` |
| 1 | own | `vfunc_1` | `0x1405a39d0` | `virtual int vfunc_1()` |
| 2 | own | `vfunc_2` | `0x1405a3a10` | `virtual void vfunc_2(`<br>`COutputStream& stream)` |
| 3 | own | `vfunc_3` | `0x1405a3a30` | `virtual void vfunc_3(`<br>`CInputStream& stream)` |
| 4 | own | `vfunc_4` | `0x1405a3a50` | `virtual MS2Ptr<CGemBase>`<br>`vfunc_4()` |
| 5 | own | `vfunc_5` | `0x1405a3a90` | `virtual int vfunc_5(PC* pPC,`<br>`MS2Ptr<CItem> spItem)` |
| 6 | own | `vfunc_6` | `0x1405a3ad0` | `virtual int vfunc_6(PC* pPC,`<br>`MS2Ptr<CItem> spItem)` |
| 7 | own | `vfunc_7` | `0x1405a3b10` | `virtual int vfunc_7(PC* pPC,`<br>`MS2Ptr<CItem> spItem)` |
| 8 | own | `vfunc_8` | `0x1405a3b50` | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | `0x1405a3b60` | `virtual int vfunc_9()` |
| 10 | own | `vfunc_10` | `0x1405a3b70` | `virtual CString vfunc_10()` |
| 11 | own | `vfunc_11` | `0x1405a3bc0` | `virtual CStringW vfunc_11()` |

### Vftable `0x142d62a28` · subobject +0x0 · 12 slots

COL `0x14323d4a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405a8fa0` | `CGemBase::~CGemBase` | yes |
| 1 | `0x1405a39d0` | `CGemBase::vfunc_1` | yes |
| 2 | `0x1405a3a10` | `CGemBase::vfunc_2` | yes |
| 3 | `0x1405a3a30` | `CGemBase::vfunc_3` | yes |
| 4 | `0x1405a3a50` | `CGemBase::vfunc_4` | yes |
| 5 | `0x1405a3a90` | `CGemBase::vfunc_5` | yes |
| 6 | `0x1405a3ad0` | `CGemBase::vfunc_6` | yes |
| 7 | `0x1405a3b10` | `CGemBase::vfunc_7` | yes |
| 8 | `0x1405a3b50` | `CGemBase::vfunc_8` | yes |
| 9 | `0x1405a3b60` | `CGemBase::vfunc_9` | yes |
| 10 | `0x1405a3b70` | `CGemBase::vfunc_10` | yes |
| 11 | `0x1405a3bc0` | `CGemBase::vfunc_11` | yes |

Vftable symbol(s): `??_7CGemBase@@6B@`

## CGemCharEffect

**class** · size 0x68 (pin) · bases `CGemBase` (source) · vftable `0x142d62d68` · source `src/ms2/commonfiles/itemgem.h:269` · status partial

RTTI `CGemCharEffect` · TD `0x143a5e3d0` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGemBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `int` | `m_nDataId` |  |
| +0x28 | `ATL::CAtlList<unsigned`<br>`int>` | `m_listEffects` | the effects started on the<br>actor |
| +0x58 | `MS2Ptr<`<br>`CGemCharEffectData>` | `m_spData` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGemCharEffect` | `0x1405a5d20` | `virtual ~CGemCharEffect(`<br>`)` |
| 4 | own | `vfunc_4` | `0x1405a5d70` | `virtual MS2Ptr<CGemBase>`<br>`vfunc_4()` |
| 6 | own | `vfunc_6` | `0x1405a5e20` | `virtual int vfunc_6(PC*`<br>`pPC, MS2Ptr<CItem> spItem)` |
| 7 | own | `vfunc_7` | `0x1405a6080` | `virtual int vfunc_7(PC*`<br>`pPC, MS2Ptr<CItem> spItem)` |

### Vftable `0x142d62d68` · subobject +0x0 · 12 slots

COL `0x14323d8d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405a8fe0` | `CGemCharEffect::~CGemCharEffect` | yes |
| 1 | `0x1405a9a60` | `CGemCharEffect::vfunc_1` | - |
| 2 | `0x1405a3a10` | `CGemBase::vfunc_2` | yes |
| 3 | `0x1405a3a30` | `CGemBase::vfunc_3` | yes |
| 4 | `0x1405a5d70` | `CGemCharEffect::vfunc_4` | yes |
| 5 | `0x1405a3a90` | `CGemBase::vfunc_5` | yes |
| 6 | `0x1405a5e20` | `CGemCharEffect::vfunc_6` | yes |
| 7 | `0x1405a6080` | `CGemCharEffect::vfunc_7` | yes |
| 8 | `0x1405a3b50` | `CGemBase::vfunc_8` | yes |
| 9 | `0x1405a3b60` | `CGemBase::vfunc_9` | yes |
| 10 | `0x1405a3b70` | `CGemBase::vfunc_10` | yes |
| 11 | `0x1405a3bc0` | `CGemBase::vfunc_11` | yes |

Vftable symbol(s): `??_7CGemCharEffect@@6B@`

## CGemCharEffectData

**class** · size 0x48 (pin) · bases `CGemDataBase` (source) · vftable `0x142d63588` · source `src/ms2/commonfiles/itemgem.h:92` · status partial

RTTI `CGemCharEffectData` · TD `0x143a5e248` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGemDataBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `CString` | `m_strMale` | "EffectMale" |
| +0x28 | `CString` | `m_strFemale` | "EffectFemale" |
| +0x30 | `CString` | `m_strCoupleDiff` | "EffectCouple_Diff" |
| +0x38 | `CString` | `m_strCoupleSameM` | "EffectCouple_Same_M" |
| +0x40 | `CString` | `m_strCoupleSameF` | "EffectCouple_Same_F" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x1405acb20` | `virtual bool vfunc_1(`<br>`Unk_140165cf0* pElem)` |

### Vftable `0x142d63588` · subobject +0x0 · 2 slots

COL `0x14323dfd8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405af800` | `CGemCharEffectData::~CGemCharEffectData` | - |
| 1 | `0x1405acb20` | `CGemCharEffectData::vfunc_1` | yes |

Vftable symbol(s): `??_7CGemCharEffectData@@6B@`

## CGemChatBalloon

**class** · size 0x20 (pin) · bases `CGemBase` (source) · vftable `0x142d62af8` · source `src/ms2/commonfiles/itemgem.h:185` · status partial

RTTI `CGemChatBalloon` · TD `0x143a5e2e8` · 1 RTTI vftables, 12 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGemBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGemChatBalloon` | `0x1405a4810` | `virtual ~CGemChatBalloon(`<br>`)` |
| 2 | own | `vfunc_2` | `0x1405a4840` | `virtual void vfunc_2(`<br>`COutputStream& stream)` |
| 3 | own | `vfunc_3` | `0x1405a4870` | `virtual void vfunc_3(`<br>`CInputStream& stream)` |
| 4 | own | `vfunc_4` | `0x1405a48a0` | `virtual MS2Ptr<CGemBase>`<br>`vfunc_4()` |
| 5 | own | `vfunc_5` | `0x1405a4950` | `virtual int vfunc_5(PC*`<br>`pPC, MS2Ptr<CItem>`<br>`spItem)` |
| 6 | own | `vfunc_6` | `0x1405a49d0` | `virtual int vfunc_6(PC*`<br>`pPC, MS2Ptr<CItem>`<br>`spItem)` |
| 7 | own | `vfunc_7` | `0x1405a4b60` | `virtual int vfunc_7(PC*`<br>`pPC, MS2Ptr<CItem>`<br>`spItem)` |

### Vftable `0x142d62af8` · subobject +0x0 · 12 slots

COL `0x14323d5a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405a9020` | `CGemChatBalloon::~CGemChatBalloon` | yes |
| 1 | `0x1405a9a70` | `CGemChatBalloon::vfunc_1` | - |
| 2 | `0x1405a4840` | `CGemChatBalloon::vfunc_2` | yes |
| 3 | `0x1405a4870` | `CGemChatBalloon::vfunc_3` | yes |
| 4 | `0x1405a48a0` | `CGemChatBalloon::vfunc_4` | yes |
| 5 | `0x1405a4950` | `CGemChatBalloon::vfunc_5` | yes |
| 6 | `0x1405a49d0` | `CGemChatBalloon::vfunc_6` | yes |
| 7 | `0x1405a4b60` | `CGemChatBalloon::vfunc_7` | yes |
| 8 | `0x1405a3b50` | `CGemBase::vfunc_8` | yes |
| 9 | `0x1405a3b60` | `CGemBase::vfunc_9` | yes |
| 10 | `0x1405a3b70` | `CGemBase::vfunc_10` | yes |
| 11 | `0x1405a3bc0` | `CGemBase::vfunc_11` | yes |

Vftable symbol(s): `??_7CGemChatBalloon@@6B@`

## CGemDamageFont

**class** · size 0x20 (pin) · bases `CGemBase` (source) · vftable `0x142d62c98` · source `src/ms2/commonfiles/itemgem.h:245` · status partial

RTTI `CGemDamageFont` · TD `0x143a5e380` · 1 RTTI vftables, 12 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGemBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGemDamageFont` | `0x1405a5910` | `virtual ~CGemDamageFont(`<br>`)` |
| 4 | own | `vfunc_4` | `0x1405a5940` | `virtual MS2Ptr<CGemBase>`<br>`vfunc_4()` |
| 8 | own | `vfunc_8` | `0x1405a59f0` | `virtual void vfunc_8()` |

### Vftable `0x142d62c98` · subobject +0x0 · 12 slots

COL `0x14323d7c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405a9060` | `CGemDamageFont::~CGemDamageFont` | yes |
| 1 | `0x1405a39d0` | `CGemBase::vfunc_1` | yes |
| 2 | `0x1405a3a10` | `CGemBase::vfunc_2` | yes |
| 3 | `0x1405a3a30` | `CGemBase::vfunc_3` | yes |
| 4 | `0x1405a5940` | `CGemDamageFont::vfunc_4` | yes |
| 5 | `0x1405a3a90` | `CGemBase::vfunc_5` | yes |
| 6 | `0x1405a3ad0` | `CGemBase::vfunc_6` | yes |
| 7 | `0x1405a3b10` | `CGemBase::vfunc_7` | yes |
| 8 | `0x1405a59f0` | `CGemDamageFont::vfunc_8` | yes |
| 9 | `0x1405a3b60` | `CGemBase::vfunc_9` | yes |
| 10 | `0x1405a3b70` | `CGemBase::vfunc_10` | yes |
| 11 | `0x1405a3bc0` | `CGemBase::vfunc_11` | yes |

Vftable symbol(s): `??_7CGemDamageFont@@6B@`

## CGemDataBase

**class** · size 0x20 (pin) · bases `CPtred` (source) · vftable `0x142d63530` · source `src/ms2/commonfiles/itemgem.h:30` · status partial

RTTI `CGemDataBase` · TD `0x143a5e1d0` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

> // RTTI CGemDataBase, 0x20 bytes, base CPtred: abstract, the row's gem id and an unread dword.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nGemId` |  |
| +0x1c | `int` | `m_nUnused` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGemDataBase` | `0x1405af570` | `virtual ~CGemDataBase()` |
| 1 | own | `vfunc_1` | - | `virtual bool vfunc_1(`<br>`Unk_140165cf0* pElem) = 0` |

### Vftable `0x142d63530` · subobject +0x0 · 2 slots

COL `0x14323dc00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405af840` | `CGemDataBase::~CGemDataBase` | yes |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

Vftable symbol(s): `??_7CGemDataBase@@6B@`

## CGemEffect

**class** · size 0x38 (pin) · bases `CGemBase` (source) · vftable `0x142d62e38` · source `src/ms2/commonfiles/itemgem.h:297` · status partial

RTTI `CGemEffect` · TD `0x143a5e420` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGemBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `int` | `m_nDataId` |  |
| +0x28 | `MS2Ptr<CGemEffectData>` | `m_spData` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGemEffect` | `0x1405a6560` | `virtual ~CGemEffect()` |
| 4 | own | `vfunc_4` | `0x1405a65a0` | `virtual MS2Ptr<CGemBase>`<br>`vfunc_4()` |
| 6 | own | `vfunc_6` | `0x1405a6650` | `virtual int vfunc_6(PC* pPC,`<br>`MS2Ptr<CItem> spItem)` |
| 7 | own | `vfunc_7` | `0x1405a67e0` | `virtual int vfunc_7(PC* pPC,`<br>`MS2Ptr<CItem> spItem)` |

### Vftable `0x142d62e38` · subobject +0x0 · 12 slots

COL `0x14323d9e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405a90a0` | `CGemEffect::~CGemEffect` | yes |
| 1 | `0x1405a9a80` | `CGemEffect::vfunc_1` | - |
| 2 | `0x1405a3a10` | `CGemBase::vfunc_2` | yes |
| 3 | `0x1405a3a30` | `CGemBase::vfunc_3` | yes |
| 4 | `0x1405a65a0` | `CGemEffect::vfunc_4` | yes |
| 5 | `0x1405a3a90` | `CGemBase::vfunc_5` | yes |
| 6 | `0x1405a6650` | `CGemEffect::vfunc_6` | yes |
| 7 | `0x1405a67e0` | `CGemEffect::vfunc_7` | yes |
| 8 | `0x1405a3b50` | `CGemBase::vfunc_8` | yes |
| 9 | `0x1405a3b60` | `CGemBase::vfunc_9` | yes |
| 10 | `0x1405a3b70` | `CGemBase::vfunc_10` | yes |
| 11 | `0x1405a3bc0` | `CGemBase::vfunc_11` | yes |

Vftable symbol(s): `??_7CGemEffect@@6B@`

## CGemEffectData

**class** · size 0x28 (pin) · bases `CGemDataBase` (source) · vftable `0x142d635a0` · source `src/ms2/commonfiles/itemgem.h:110` · status partial

RTTI `CGemEffectData` · TD `0x143a5e278` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGemDataBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `CString` | `m_strEffect` | the equip effect name |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x1405acd40` | `virtual bool vfunc_1(`<br>`Unk_140165cf0* pElem)` |

### Vftable `0x142d635a0` · subobject +0x0 · 2 slots

COL `0x14323e060` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405af880` | `CGemEffectData::~CGemEffectData` | - |
| 1 | `0x1405acd40` | `CGemEffectData::vfunc_1` | yes |

Vftable symbol(s): `??_7CGemEffectData@@6B@`

## CGemFishing

**class** · size 0x28 (pin) · bases `CGemBase` (source) · vftable `0x142d62d00` · source `src/ms2/commonfiles/itemgem.h:256` · status partial

RTTI `CGemFishing` · TD `0x143a5e3a8` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGemBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `int` | `m_nDataId` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGemFishing` | `0x1405a5b00` | `virtual ~CGemFishing()` |
| 4 | own | `vfunc_4` | `0x1405a5b30` | `virtual MS2Ptr<CGemBase>`<br>`vfunc_4()` |

### Vftable `0x142d62d00` · subobject +0x0 · 12 slots

COL `0x14323d850` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405a90e0` | `CGemFishing::~CGemFishing` | yes |
| 1 | `0x1405a39d0` | `CGemBase::vfunc_1` | yes |
| 2 | `0x1405a3a10` | `CGemBase::vfunc_2` | yes |
| 3 | `0x1405a3a30` | `CGemBase::vfunc_3` | yes |
| 4 | `0x1405a5b30` | `CGemFishing::vfunc_4` | yes |
| 5 | `0x1405a3a90` | `CGemBase::vfunc_5` | yes |
| 6 | `0x1405a3ad0` | `CGemBase::vfunc_6` | yes |
| 7 | `0x1405a3b10` | `CGemBase::vfunc_7` | yes |
| 8 | `0x1405a3b50` | `CGemBase::vfunc_8` | yes |
| 9 | `0x1405a3b60` | `CGemBase::vfunc_9` | yes |
| 10 | `0x1405a3b70` | `CGemBase::vfunc_10` | yes |
| 11 | `0x1405a3bc0` | `CGemBase::vfunc_11` | yes |

Vftable symbol(s): `??_7CGemFishing@@6B@`

## CGemMeta

**class** · size 0x20 (pin) · bases `CGemBase` (source) · vftable `0x142d62f08` · source `src/ms2/commonfiles/itemgem.h:332` · status partial

RTTI `CGemMeta` · TD `0x143a5e470` · 1 RTTI vftables, 12 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGemBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGemMeta` | `0x1405a6e50` | `virtual ~CGemMeta()` |
| 4 | own | `vfunc_4` | `0x1405a6e80` | `virtual MS2Ptr<CGemBase>`<br>`vfunc_4()` |
| 8 | own | `vfunc_8` | `0x1405a6f30` | `virtual void vfunc_8()` |

### Vftable `0x142d62f08` · subobject +0x0 · 12 slots

COL `0x14323daf8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405a9120` | `CGemMeta::~CGemMeta` | yes |
| 1 | `0x1405a39d0` | `CGemBase::vfunc_1` | yes |
| 2 | `0x1405a3a10` | `CGemBase::vfunc_2` | yes |
| 3 | `0x1405a3a30` | `CGemBase::vfunc_3` | yes |
| 4 | `0x1405a6e80` | `CGemMeta::vfunc_4` | yes |
| 5 | `0x1405a3a90` | `CGemBase::vfunc_5` | yes |
| 6 | `0x1405a3ad0` | `CGemBase::vfunc_6` | yes |
| 7 | `0x1405a3b10` | `CGemBase::vfunc_7` | yes |
| 8 | `0x1405a6f30` | `CGemMeta::vfunc_8` | yes |
| 9 | `0x1405a3b60` | `CGemBase::vfunc_9` | yes |
| 10 | `0x1405a3b70` | `CGemBase::vfunc_10` | yes |
| 11 | `0x1405a3bc0` | `CGemBase::vfunc_11` | yes |

Vftable symbol(s): `??_7CGemMeta@@6B@`

## CGemNametag

**class** · size 0x20 (pin) · bases `CGemBase` (source) · vftable `0x142d62b60` · source `src/ms2/commonfiles/itemgem.h:201` · status partial

RTTI `CGemNametag` · TD `0x143a5e310` · 1 RTTI vftables, 12 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGemBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGemNametag` | `0x1405a4d70` | `virtual ~CGemNametag()` |
| 4 | own | `vfunc_4` | `0x1405a4da0` | `virtual MS2Ptr<CGemBase>`<br>`vfunc_4()` |
| 5 | own | `vfunc_5` | `0x1405a4e50` | `virtual int vfunc_5(PC* pPC,`<br>`MS2Ptr<CItem> spItem)` |
| 6 | own | `vfunc_6` | `0x1405a4ed0` | `virtual int vfunc_6(PC* pPC,`<br>`MS2Ptr<CItem> spItem)` |
| 7 | own | `vfunc_7` | `0x1405a5060` | `virtual int vfunc_7(PC* pPC,`<br>`MS2Ptr<CItem> spItem)` |

### Vftable `0x142d62b60` · subobject +0x0 · 12 slots

COL `0x14323d630` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405a9160` | `CGemNametag::~CGemNametag` | yes |
| 1 | `0x1405a9a90` | `CGemNametag::vfunc_1` | - |
| 2 | `0x1405a3a10` | `CGemBase::vfunc_2` | yes |
| 3 | `0x1405a3a30` | `CGemBase::vfunc_3` | yes |
| 4 | `0x1405a4da0` | `CGemNametag::vfunc_4` | yes |
| 5 | `0x1405a4e50` | `CGemNametag::vfunc_5` | yes |
| 6 | `0x1405a4ed0` | `CGemNametag::vfunc_6` | yes |
| 7 | `0x1405a5060` | `CGemNametag::vfunc_7` | yes |
| 8 | `0x1405a3b50` | `CGemBase::vfunc_8` | yes |
| 9 | `0x1405a3b60` | `CGemBase::vfunc_9` | yes |
| 10 | `0x1405a3b70` | `CGemBase::vfunc_10` | yes |
| 11 | `0x1405a3bc0` | `CGemBase::vfunc_11` | yes |

Vftable symbol(s): `??_7CGemNametag@@6B@`

## CGemPetSkin

**class** · size 0x28 (pin) · bases `CGemBase` (source) · vftable `0x142d62ea0` · source `src/ms2/commonfiles/itemgem.h:314` · status partial

RTTI `CGemPetSkin` · TD `0x143a5e448` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGemBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `int` | `m_nDataId` |  |
| +0x24 | `int` | `m_nPetId` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGemPetSkin` | `0x1405a6ab0` | `virtual ~CGemPetSkin()` |
| 2 | own | `vfunc_2` | `0x1405a6b90` | `virtual void vfunc_2(`<br>`COutputStream& stream)` |
| 3 | own | `vfunc_3` | `0x1405a6bd0` | `virtual void vfunc_3(`<br>`CInputStream& stream)` |
| 4 | own | `vfunc_4` | `0x1405a6ae0` | `virtual MS2Ptr<CGemBase>`<br>`vfunc_4()` |
| 10 | own | `vfunc_10` | `0x1405a6c10` | `virtual CString vfunc_10()` |
| 11 | own | `vfunc_11` | `0x1405a6d50` | `virtual CStringW vfunc_11()` |

### Vftable `0x142d62ea0` · subobject +0x0 · 12 slots

COL `0x14323da70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405a91a0` | `CGemPetSkin::~CGemPetSkin` | yes |
| 1 | `0x1405a39d0` | `CGemBase::vfunc_1` | yes |
| 2 | `0x1405a6b90` | `CGemPetSkin::vfunc_2` | yes |
| 3 | `0x1405a6bd0` | `CGemPetSkin::vfunc_3` | yes |
| 4 | `0x1405a6ae0` | `CGemPetSkin::vfunc_4` | yes |
| 5 | `0x1405a3a90` | `CGemBase::vfunc_5` | yes |
| 6 | `0x1405a3ad0` | `CGemBase::vfunc_6` | yes |
| 7 | `0x1405a3b10` | `CGemBase::vfunc_7` | yes |
| 8 | `0x1405a3b50` | `CGemBase::vfunc_8` | yes |
| 9 | `0x1405a9b20` | `CGemPetSkin::vfunc_9` | - |
| 10 | `0x1405a6c10` | `CGemPetSkin::vfunc_10` | yes |
| 11 | `0x1405a6d50` | `CGemPetSkin::vfunc_11` | yes |

Vftable symbol(s): `??_7CGemPetSkin@@6B@`

## CGemSwim

**class** · size 0x38 (pin) · bases `CGemBase` (source) · vftable `0x142d62c30` · source `src/ms2/commonfiles/itemgem.h:230` · status partial

RTTI `CGemSwim` · TD `0x143a5e360` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGemBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `int` | `m_nDataId` |  |
| +0x28 | `MS2Ptr<CGemSwimData>` | `m_spData` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGemSwim` | `0x1405a5630` | `virtual ~CGemSwim()` |
| 4 | own | `vfunc_4` | `0x1405a5670` | `virtual MS2Ptr<CGemBase>`<br>`vfunc_4()` |
| 8 | own | `vfunc_8` | `0x1405a5820` | `virtual void vfunc_8()` |

### Vftable `0x142d62c30` · subobject +0x0 · 12 slots

COL `0x14323d740` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405a91e0` | `CGemSwim::~CGemSwim` | yes |
| 1 | `0x1405a39d0` | `CGemBase::vfunc_1` | yes |
| 2 | `0x1405a3a10` | `CGemBase::vfunc_2` | yes |
| 3 | `0x1405a3a30` | `CGemBase::vfunc_3` | yes |
| 4 | `0x1405a5670` | `CGemSwim::vfunc_4` | yes |
| 5 | `0x1405a3a90` | `CGemBase::vfunc_5` | yes |
| 6 | `0x1405a3ad0` | `CGemBase::vfunc_6` | yes |
| 7 | `0x1405a3b10` | `CGemBase::vfunc_7` | yes |
| 8 | `0x1405a5820` | `CGemSwim::vfunc_8` | yes |
| 9 | `0x1405a3b60` | `CGemBase::vfunc_9` | yes |
| 10 | `0x1405a3b70` | `CGemBase::vfunc_10` | yes |
| 11 | `0x1405a3bc0` | `CGemBase::vfunc_11` | yes |

Vftable symbol(s): `??_7CGemSwim@@6B@`

## CGemSwimData

**class** · size 0x40 (pin) · bases `CGemDataBase` (source) · vftable `0x142d63570` · source `src/ms2/commonfiles/itemgem.h:73` · status partial

RTTI `CGemSwimData` · TD `0x143a5e220` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGemDataBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `CString` | `m_strIdleEffect` | "idleEffect" |
| +0x28 | `CString` | `m_strRunEffect` | "runEffect" |
| +0x30 | `CString` | `m_strDashEffect` | "dashEffect" |
| +0x38 | `CString` | `m_strKf` | "kf" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x1405ac860` | `virtual bool vfunc_1(`<br>`Unk_140165cf0* pElem)` |

### Vftable `0x142d63570` · subobject +0x0 · 2 slots

COL `0x14323df50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405af8c0` | `CGemSwimData::~CGemSwimData` | - |
| 1 | `0x1405ac860` | `CGemSwimData::vfunc_1` | yes |

Vftable symbol(s): `??_7CGemSwimData@@6B@`

## CGemTombStone

**class** · size 0x38 (pin) · bases `CGemBase` (source) · vftable `0x142d62bc8` · source `src/ms2/commonfiles/itemgem.h:215` · status partial

RTTI `CGemTombStone` · TD `0x143a5e338` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGemBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `int` | `m_nDataId` |  |
| +0x28 | `MS2Ptr<CGemTombStoneData>` | `m_spData` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGemTombStone` | `0x1405a52d0` | `virtual ~CGemTombStone()` |
| 4 | own | `vfunc_4` | `0x1405a5310` | `virtual MS2Ptr<CGemBase>`<br>`vfunc_4()` |
| 8 | own | `vfunc_8` | `0x1405a54c0` | `virtual void vfunc_8()` |

### Vftable `0x142d62bc8` · subobject +0x0 · 12 slots

COL `0x14323d6b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405a9220` | `CGemTombStone::~CGemTombStone` | yes |
| 1 | `0x1405a39d0` | `CGemBase::vfunc_1` | yes |
| 2 | `0x1405a3a10` | `CGemBase::vfunc_2` | yes |
| 3 | `0x1405a3a30` | `CGemBase::vfunc_3` | yes |
| 4 | `0x1405a5310` | `CGemTombStone::vfunc_4` | yes |
| 5 | `0x1405a3a90` | `CGemBase::vfunc_5` | yes |
| 6 | `0x1405a3ad0` | `CGemBase::vfunc_6` | yes |
| 7 | `0x1405a3b10` | `CGemBase::vfunc_7` | yes |
| 8 | `0x1405a54c0` | `CGemTombStone::vfunc_8` | yes |
| 9 | `0x1405a3b60` | `CGemBase::vfunc_9` | yes |
| 10 | `0x1405a3b70` | `CGemBase::vfunc_10` | yes |
| 11 | `0x1405a3bc0` | `CGemBase::vfunc_11` | yes |

Vftable symbol(s): `??_7CGemTombStone@@6B@`

## CGemTombStoneData

**class** · size 0xb0 (pin) · bases `CGemDataBase` (source) · vftable `0x142d63558` · source `src/ms2/commonfiles/itemgem.h:42` · status partial

RTTI `CGemTombStoneData` · TD `0x143a5e1f8` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

> // RTTI CGemTombStoneData::TModelAttr, 0x40 bytes, base CPtred: the model (kfm) and the effect names.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGemDataBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `efd::Point3` | `m_ptRotation` | "rotation" |
| +0x30 | `TModelAttr` | `m_attrA` |  |
| +0x70 | `TModelAttr` | `m_attrB` | the "dark_" variant |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x1405ac760` | `virtual bool vfunc_1(`<br>`Unk_140165cf0* pElem)` |

### Vftable `0x142d63558` · subobject +0x0 · 2 slots

COL `0x14323dc80` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405af900` | `CGemTombStoneData::~CGemTombStoneData` | - |
| 1 | `0x1405ac760` | `CGemTombStoneData::vfunc_1` | yes |

Vftable symbol(s): `??_7CGemTombStoneData@@6B@`

*Nested types:* `TModelAttr`

## CGemTransparency

**class** · size 0x48 (pin) · bases `CGemBase` (source) · vftable `0x142d62a90` · source `src/ms2/commonfiles/itemgem.h:165` · status partial

RTTI `CGemTransparency` · TD `0x143a5e2c0` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGemBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `int` | `m_aHidden[10]` | per slot: 1 = the slot is hidden |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGemTransparency` | `0x1405a3ee0` | `virtual`<br>`~CGemTransparency()` |
| 2 | own | `vfunc_2` | `0x1405a3f10` | `virtual void vfunc_2(`<br>`COutputStream& stream)` |
| 3 | own | `vfunc_3` | `0x1405a3f90` | `virtual void vfunc_3(`<br>`CInputStream& stream)` |
| 4 | own | `vfunc_4` | `0x1405a4000` | `virtual MS2Ptr<`<br>`CGemBase> vfunc_4()` |
| 5 | own | `vfunc_5` | `0x1405a4170` | `virtual int vfunc_5(PC*`<br>`pPC, MS2Ptr<CItem>`<br>`spItem)` |
| 6 | own | `vfunc_6` | `0x1405a41f0` | `virtual int vfunc_6(PC*`<br>`pPC, MS2Ptr<CItem>`<br>`spItem)` |
| 7 | own | `vfunc_7` | `0x1405a4520` | `virtual int vfunc_7(PC*`<br>`pPC, MS2Ptr<CItem>`<br>`spItem)` |

### Vftable `0x142d62a90` · subobject +0x0 · 12 slots

COL `0x14323d520` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405a9260` | `CGemTransparency::~CGemTransparency` | yes |
| 1 | `0x1405a9aa0` | `CGemTransparency::vfunc_1` | - |
| 2 | `0x1405a3f10` | `CGemTransparency::vfunc_2` | yes |
| 3 | `0x1405a3f90` | `CGemTransparency::vfunc_3` | yes |
| 4 | `0x1405a4000` | `CGemTransparency::vfunc_4` | yes |
| 5 | `0x1405a4170` | `CGemTransparency::vfunc_5` | yes |
| 6 | `0x1405a41f0` | `CGemTransparency::vfunc_6` | yes |
| 7 | `0x1405a4520` | `CGemTransparency::vfunc_7` | yes |
| 8 | `0x1405a3b50` | `CGemBase::vfunc_8` | yes |
| 9 | `0x1405a3b60` | `CGemBase::vfunc_9` | yes |
| 10 | `0x1405a3b70` | `CGemBase::vfunc_10` | yes |
| 11 | `0x1405a3bc0` | `CGemBase::vfunc_11` | yes |

Vftable symbol(s): `??_7CGemTransparency@@6B@`

## CGuildCustomEvent

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142d529c8` · source `src/ms2/commonfiles/guilddef_1.h:302` · status partial

RTTI `CGuildCustomEvent` · TD `0x143a5c648` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `f18` |  |
| - | `__int64` | `f20` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGuildCustomEvent` | - | `virtual ~CGuildCustomEvent(`<br>`)` |

### Vftable `0x142d529c8` · subobject +0x0 · 1 slots

COL `0x1432398a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1404f2910` | `Unk_Sdd_2910` | - |

Vftable symbol(s): `??_7CGuildCustomEvent@@6B@`

## CGuildGrade

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142d52928` · source `src/ms2/commonfiles/guilddef_1.h:109` · status partial

RTTI `CGuildGrade` · TD `0x143a5c478` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `grade` |  |
| - | `CStringW` | `name` |  |
| - | `int` | `permissions` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGuildGrade` | - | `virtual ~CGuildGrade()` |

### Vftable `0x142d52928` · subobject +0x0 · 1 slots

COL `0x143239328` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1404f2950` | `Unk_Sdd_2950` | - |

Vftable symbol(s): `??_7CGuildGrade@@6B@`

## CGuildInfo

**class** · size 0x370 (pin) · vftable `0x142d52a08` · source `src/ms2/commonfiles/guilddef_1.h:356` · status partial

RTTI `CGuildInfo` · TD `0x143a5c580` · 1 RTTI vftables, 3 slots · flags: offsets-incomplete, rtti-vftables

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CLockCriticalSection` | `lock` |  |
| - | `__int64` | `f38` |  |
| - | `CStringW` | `f40` |  |
| - | `CString` | `f48` |  |
| - | `int` | `f50` |  |
| - | `CStringW` | `f80` |  |
| - | `CStringW` | `f98` |  |
| - | `ATL::CAtlArray<`<br>`Unk_PayloadPtr<`<br>`CGuildGrade> >` | `fa0` | MS2: fa0 holds the grades<br>(CAtlArray<Unk_PayloadPtr<CGuildGrade>><br>RemoveAll 0x1404f86e0 /<br>SetCount 0 |
| - | `CStringW` | `fd8` | MS2: fa0 holds the grades<br>(CAtlArray<Unk_PayloadPtr<CGuildGrade>><br>RemoveAll 0x1404f86e0 /<br>SetCount 0 |
| - | `Unk_GuildSeason` | `season` | MS2: fa0 holds the grades<br>(CAtlArray<Unk_PayloadPtr<CGuildGrade>><br>RemoveAll 0x1404f86e0 /<br>SetCount 0 |
| - | `ATL::CAtlMap<int,`<br>`Unk_GuildStrEntry>` | `f170` |  |
| - | `CGuildStorage` | `storage` |  |
| - | `ATL::CAtlMap<int,`<br>`Unk_PayloadPtr<`<br>`CGuildSkill> >` | `f238` | skills by id |
| - | `ATL::CAtlMap<int,`<br>`Unk_PayloadPtr<`<br>`CGuildCustomEvent> >` | `f280` | custom events by id |
| - | `ATL::CAtlMap<`<br>`Unk_GuildNpcKind,`<br>`Unk_PayloadPtr<CGuildNpc>`<br>`>` | `f2c8` | npcs by kind |
| +0x310 | `Unk_PayloadPtr<`<br>`CGuildMember>` | `f310` | the master |
| +0x320 | `ATL::CRBMap<CStringW,`<br>`Unk_PayloadPtr<`<br>`CGuildMember>,ATL::`<br>`CStringElementTraitsI<`<br>`CStringW> >` | `f320` | members by name<br>(case-insensitive) |
| - | `int` | `f350` | f360: new 0x28, ctor<br>0x1404ee230 |
| - | `unsigned char` | `f354` | f360: new 0x28, ctor<br>0x1404ee230 |
| - | `int` | `f358` | f360: new 0x28, ctor<br>0x1404ee230 |
| +0x360 | `Unk_PayloadPtr<`<br>`CGuildNpcShopMgr>` | `f360` | f360: new 0x28, ctor<br>0x1404ee230 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual int vfunc_0(Unk_PayloadPtr<`<br>`CGuildMember> member)` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1(CStringW name)` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2(__int64 value,`<br>`CStringW name,int key,const CStringW&`<br>`text)` |

### Vftable `0x142d52a08` · subobject +0x0 · 3 slots

COL `0x143239628` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1404cf7d0` | `CGuildInfo::vfunc_0` | yes |
| 1 | `0x1404cf970` | `CGuildInfo::vfunc_1` | yes |
| 2 | `0x1404d2150` | `CGuildInfo::vfunc_2` | yes |

Vftable symbol(s): `??_7CGuildInfo@@6B@`

## CGuildInviteInfo

**class** · size 0x40 (pin) · bases `CPtred` (source) · vftable `0x142d52988` · source `src/ms2/commonfiles/guilddef_1.h:191` · status partial

RTTI `CGuildInviteInfo` · TD `0x143a5c5a8` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `f18` |  |
| - | `CStringW` | `f20` |  |
| - | `CString` | `f28` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGuildInviteInfo` | - | `virtual ~CGuildInviteInfo()` |

### Vftable `0x142d52988` · subobject +0x0 · 1 slots

COL `0x1432396a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1404f2990` | `Unk_Sdd_2990` | - |

Vftable symbol(s): `??_7CGuildInviteInfo@@6B@`

## CGuildJoinRequestForChar

**class** · size 0x78 (pin) · bases `CPtred` (source) · vftable `0x142d52958` · source `src/ms2/commonfiles/guilddef_1.h:147` · status partial

RTTI `CGuildJoinRequestForChar` · TD `0x143a5c4f8` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CStringW` | `f28` |  |
| - | `int` | `f30` |  |
| - | `CString` | `f38` |  |
| - | `int` | `f40` |  |
| - | `Unk_IntTriple` | `f44` |  |
| - | `int` | `f50` |  |
| - | `CStringW` | `f58` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGuildJoinRequestForChar` | - | `virtual`<br>`~CGuildJoinRequestForChar(`<br>`)` |

### Vftable `0x142d52958` · subobject +0x0 · 1 slots

COL `0x1432394a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1404f29d0` | `Unk_Sdd_29d0` | - |

Vftable symbol(s): `??_7CGuildJoinRequestForChar@@6B@`

## CGuildJoinRequestForGuild

**class** · size 0x68 (pin) · bases `CPtred` (source) · vftable `0x142d52948` · source `src/ms2/commonfiles/guilddef_1.h:134` · status partial

RTTI `CGuildJoinRequestForGuild` · TD `0x143a5c4c8` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CStringW` | `f38` |  |
| - | `CString` | `f40` |  |
| - | `Unk_IntTriple` | `f54` |  |
| - | `__int64` | `f60` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGuildJoinRequestForGuild` | - | `virtual`<br>`~CGuildJoinRequestForGuild(`<br>`)` |

### Vftable `0x142d52948` · subobject +0x0 · 1 slots

COL `0x143239428` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1404f2a10` | `Unk_Sdd_2a10` | - |

Vftable symbol(s): `??_7CGuildJoinRequestForGuild@@6B@`

## CGuildJoinRequestSchCond

**class** · size 0x20 (pin) · bases `CPtred` (source) · vftable `0x142d52968` · source `src/ms2/commonfiles/guilddef_1.h:160` · status partial

RTTI `CGuildJoinRequestSchCond` · TD `0x143a5c528` · 1 RTTI vftables, 1 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGuildJoinRequestSchCond` | - | `virtual`<br>`~CGuildJoinRequestSchCond(`<br>`)` |

### Vftable `0x142d52968` · subobject +0x0 · 1 slots

COL `0x143239528` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1404f2a50` | `Unk_Sdd_2a50` | - |

Vftable symbol(s): `??_7CGuildJoinRequestSchCond@@6B@`

## CGuildMember

**class** · size 0x160 (pin) · bases `CPtred` (source) · vftable `0x142d529a8` · source `src/ms2/commonfiles/guilddef_1.h:243` · status partial

RTTI `CGuildMember` · TD `0x143a5c5f8` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `f18` |  |
| - | `Unk_GuildMemberData` | `data` |  |
| - | `CStringW` | `fb8` |  |
| - | `int` | `fc0` |  |
| - | `__int64` | `ff8` |  |
| - | `CGuildMemberRaid` | `raid` |  |
| - | `int` | `f158` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGuildMember` | - | `virtual ~CGuildMember()` |

### Vftable `0x142d529a8` · subobject +0x0 · 1 slots

COL `0x1432397a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1404f2a90` | `Unk_Sdd_2a90` | - |

Vftable symbol(s): `??_7CGuildMember@@6B@`

## CGuildMemberRaid

**class** · size 0x58 (pin) · bases `CPtred` (source) · vftable `0x142d52998` · source `src/ms2/commonfiles/guilddef_1.h:228` · status partial

RTTI `CGuildMemberRaid` · TD `0x143a5c5d0` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `std::map<unsigned long,int>` | `raids` |  |
| - | `CLockCriticalSection` | `lock` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGuildMemberRaid` | - | `virtual ~CGuildMemberRaid()` |

### Vftable `0x142d52998` · subobject +0x0 · 1 slots

COL `0x143239720` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1404f2ad0` | `Unk_Sdd_2ad0` | - |

Vftable symbol(s): `??_7CGuildMemberRaid@@6B@`

## CGuildNameInfo

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142d52938` · source `src/ms2/commonfiles/guilddef_1.h:121` · status partial

RTTI `CGuildNameInfo` · TD `0x143a5c4a0` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `id` |  |
| - | `CStringW` | `name` |  |
| - | `CString` | `code` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGuildNameInfo` | - | `virtual ~CGuildNameInfo()` |

### Vftable `0x142d52938` · subobject +0x0 · 1 slots

COL `0x1432393a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1404f2b10` | `Unk_Sdd_2b10` | - |

Vftable symbol(s): `??_7CGuildNameInfo@@6B@`

## CGuildNpc

**class** · size 0x20 (pin) · bases `CPtred` (source) · vftable `0x142d529f8` · source `src/ms2/commonfiles/guilddef_1.h:345` · status partial

RTTI `CGuildNpc` · TD `0x143a5c6d8` · 1 RTTI vftables, 1 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGuildNpc` | - | `virtual ~CGuildNpc()` |

### Vftable `0x142d529f8` · subobject +0x0 · 1 slots

COL `0x143239a20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1404f2b50` | `Unk_Sdd_2b50` | - |

Vftable symbol(s): `??_7CGuildNpc@@6B@`

## CGuildNpcShop

**class** · size 0x48 (pin) · bases `CPtred` (source) · vftable `0x142d52af8` · source `src/ms2/commonfiles/guilddef_2.h:18` · status full

RTTI `CGuildNpcShop` · TD `0x143a5c958` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned` | `f18` |  |
| - | `std::vector<Unk_PayloadPtr<`<br>`CNpcShopProductProxy>>` | `products` |  |

### Vftable `0x142d52af8` · subobject +0x0 · 1 slots

COL `0x14323a168` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1404f2b90` | `Unk_Sdd_2b90` | - |

Vftable symbol(s): `??_7CGuildNpcShop@@6B@`

## CGuildNpcShopMgr

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142d52b08` · source `src/ms2/commonfiles/guilddef_2.h:43` · status full

RTTI `CGuildNpcShopMgr` · TD `0x143a5c6f8` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `std::map<unsigned,Unk_PayloadPtr<CGuildNpcShop>`<br>`>` | `shops` |  |

### Vftable `0x142d52b08` · subobject +0x0 · 1 slots

COL `0x143239aa0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1404f2bd0` | `Unk_Sdd_2bd0` | - |

Vftable symbol(s): `??_7CGuildNpcShopMgr@@6B@`

## CGuildPVPHistoryData

**class** · size 0xc0 (pin) · bases `CPtred` (source) · vftable `0x142d52918` · source `src/ms2/commonfiles/guilddef_1.h:96` · status partial

RTTI `CGuildPVPHistoryData` · TD `0x143a5c448` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `f20` |  |
| - | `unsigned char` | `fa8[5]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGuildPVPHistoryData` | - | `virtual`<br>`~CGuildPVPHistoryData()` |

### Vftable `0x142d52918` · subobject +0x0 · 1 slots

COL `0x1432392a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1404f2c10` | `Unk_Sdd_2c10` | - |

Vftable symbol(s): `??_7CGuildPVPHistoryData@@6B@`

## CGuildSkill

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142d529b8` · source `src/ms2/commonfiles/guilddef_1.h:288` · status partial

RTTI `CGuildSkill` · TD `0x143a5c620` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `f20` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGuildSkill` | - | `virtual ~CGuildSkill()` |

### Vftable `0x142d529b8` · subobject +0x0 · 1 slots

COL `0x143239820` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1404f2c90` | `Unk_Sdd_2c90` | - |

Vftable symbol(s): `??_7CGuildSkill@@6B@`

## CGuildStorage

**class** · size 0x80 (pin) · bases `CPtred` (source) · vftable `0x142d529e8` · source `src/ms2/commonfiles/guilddef_1.h:323` · status partial

RTTI `CGuildStorage` · TD `0x143a5c670` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // Nested record type name (sic) comes from the RTTI: CGuildStorage::CGuildStroageHistory.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `std::map<std::pair<unsigned,int>,`<br>`ItemEntity>` | `f18` | items by (id, rank) |
| - | `std::map<std::pair<__int64,int>,`<br>`ItemEntity>` | `f28` |  |
| - | `std::deque<Unk_PayloadPtr<`<br>`CGuildStroageHistory> >` | `f38` | history, newest last |
| - | `ATL::CAtlArray<Unk_PayloadPtr<`<br>`CGuildStroageHistory> >` | `f60` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGuildStorage` | - | `virtual ~CGuildStorage()` |

### Vftable `0x142d529e8` · subobject +0x0 · 1 slots

COL `0x143239920` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1404f2cd0` | `Unk_Sdd_2cd0` | - |

Vftable symbol(s): `??_7CGuildStorage@@6B@`

*Nested types:* `CGuildStroageHistory`

## ChangeableProductInfo

**class** · size 0x60 (pin) · bases `CPtred` (source) · vftable `0x142d15bb8` · source `src/ms2/commonfiles/commonstruct_wa.h:336` · status full

RTTI `ChangeableProductInfo` · TD `0x143a557b0` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int m_18, m_1c, m_20,` | `m_24` |  |
| - | `CMsTime m_28, m_38,` | `m_48` |  |
| - | `bool` | `m_58` |  |
| - | `int` | `m_5c` |  |

### Vftable `0x142d15bb8` · subobject +0x0 · 1 slots

COL `0x143229ac8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14027ff30` | `Unk_ScalarDeletingDtor` | - |

Vftable symbol(s): `??_7ChangeableProductInfo@@6B@`

## ChangeJobData

**struct** · size 0x80 (pin) · vftable unknown · source `src/ms2/commonfiles/changejobtable.h:19` · status full

RTTI `names`

> // changejobtable.h - CChangeJobTable and ChangeJobData (RTTI names): the sub-job change table read from

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `Unk_SubJobCode` | `m_nSubJobCode` | "subJobCode" (the map<br>key) |
| +0x04 | `int` | `m_nChangeSubJobCode` | "changeSubJobCode" |
| +0x08 | `int` | `m_nStartQuestId` | "startquestid" |
| +0x0c | `int` | `m_nEndQuestId` | "endquestid" |
| +0x10 | `CString` | `m_strMovie` | "movie" |
| +0x18 | `CStringW` | `m_strDesc` | string table 0x4f,<br>"desc" |
| +0x20 | `CStringW` | `m_strJobName` | string table 6,<br>changeSubJobCode |
| +0x28 | `CStringW` | `m_strSkillDesc1` | "skilldesc1" |
| +0x30 | `CStringW` | `m_strSkillDesc2` | "skilldesc2" |
| +0x38 | `ATL::CAtlArray<`<br>`unsigned int>` | `m_skills1` | "skillID1" |
| +0x58 | `ATL::CAtlArray<`<br>`unsigned int>` | `m_skills2` | "skillID2" |
| +0x78 | `bool` | `m_bValid` |  |

## ChatEmoticonCachedData

**class** · size 0x68 (pin) · bases `CPtred` (source) · vftable `0x142cf12f8` · source `src/ms2/commonfiles/chatemoticontable.h:60` · status full

RTTI `ChatEmoticonCachedData` · TD `0x143a54c70` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // The loaded set (value-initialised by CChatEmoticonTable::Load). RTTI ChatEmoticonCachedData, 0x68 bytes, base CPtred;

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `std::list<MS2Ptr<`<br>`CCacheData> >` | `m_caches` | one per loaded xml (path,<br>write time) |
| +0x28 | `EmoticonMap` | `m_emoticons` | id -> emoticon |
| +0x38 | `CategoryMap` | `m_categories` | id -> category |
| +0x48 | `std::map<int,`<br>`EmoticonList>` | `m_byGroup` | group id -> its emoticons |
| +0x58 | `std::map<CStringW,`<br>`EmoticonList>` | `m_byCommand` | ":{0}:" command -><br>emoticons |

### Vftable `0x142cf12f8` · subobject +0x0 · 1 slots

COL `0x143227c48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401f1e30` | `ChatEmoticonCachedData::`<br>`~ChatEmoticonCachedData` | - |

Vftable symbol(s): `??_7ChatEmoticonCachedData@@6B@`

## ChatEmoticonCategoryData

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142cf12d8` · source `src/ms2/commonfiles/chatemoticontable.h:44` · status partial

RTTI `ChatEmoticonCategoryData` · TD `0x143a54c18` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // One category tab (<chatEmoticonCategory>). RTTI ChatEmoticonCategoryData, 0x28 bytes, base CPtred.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nId` | "id" |
| +0x20 | `CStringW` | `m_strIconPath` | "icon_path" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ChatEmoticonCategoryData` | `0x1401e57b0` | `virtual`<br>`~ChatEmoticonCategoryData(`<br>`)` |

### Vftable `0x142cf12d8` · subobject +0x0 · 1 slots

COL `0x143227b48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401f1e70` | `ChatEmoticonCategoryData::`<br>`~ChatEmoticonCategoryData` | yes |

Vftable symbol(s): `??_7ChatEmoticonCategoryData@@6B@`

## ChatEmoticonData

**class** · size 0x48 (pin) · bases `CPtred` (source) · vftable `0x142cf12e8` · source `src/ms2/commonfiles/chatemoticontable.h:20` · status full

RTTI `ChatEmoticonData` · TD `0x143a54c48` · 1 RTTI vftables, 1 slots · 1 recovered slots · flags: rtti-vftables

> // One emoticon (<chatEmoticon>). RTTI ChatEmoticonData, 0x48 bytes, base CPtred; vftable 0x142cf12e8 (1 slot: dtor).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned int` | `m_nId` | "id" (the id map's key; logged as<br>unsigned) |
| +0x1c | `unsigned int` | `m_nGroupId` | "group_id" (the emoticon pack, see<br>CChatEmoticonCli) |
| +0x20 | `CStringW` | `m_strImagePath` | "image_path" |
| +0x28 | `int` | `m_nCategoryId` | "category_id" |
| +0x2c | `int` | `m_nHeight` | "height" |
| +0x30 | `int` | `m_nWidth` | "width" |
| +0x34 | `int` | `m_nVSpace` | "vspace" (default -3) |
| +0x38 | `CStringW` | `m_strName` | stringChatEmoticon "name" |
| +0x40 | `CStringW` | `m_strCommand` | stringChatEmoticon "command"<br>(rewritten to ":{0}:") |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ChatEmoticonData` | `0x1401e58a0` | `virtual`<br>`~ChatEmoticonData()` |

### Vftable `0x142cf12e8` · subobject +0x0 · 1 slots

COL `0x143227bc8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401f1eb0` | `ChatEmoticonData::~ChatEmoticonData` | yes |

Vftable symbol(s): `??_7ChatEmoticonData@@6B@`

## CHyperLinkData

**class** · size 0x20 (pin) · bases `CPtred` (source) · vftable `0x142d64658` · source `src/ms2/commonfiles/itemlinkdata.h:16` · status partial

RTTI `CHyperLinkData` · TD `0x143a5e808` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // itemlinkdata.h - the hyperlink data of chat/mail text: CHyperLinkData (RTTI .?AVCHyperLinkData@@, 0x20 bytes: CPtred +

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `long` | `m_nType` |  |
| - | `int` | `m_pad_1c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CHyperLinkData` | `0x1405be190` | `virtual ~CHyperLinkData(`<br>`) = default` |

### Vftable `0x142d64658` · subobject +0x0 · 1 slots

COL `0x14323e840` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405be340` | `CHyperLinkData::~CHyperLinkData` | yes |

Vftable symbol(s): `??_7CHyperLinkData@@6B@`

## CImageHttpClient

**class** · size 0x78 (pin) · vftable `0x142d55110` · source `src/ms2/commonfiles/imagehttpclient.h:15` · status partial

RTTI `CImageHttpClient` · TD `0x143a5cb10` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // Recovered CImageHttpClient (RTTI .?AVCImageHttpClient@@, 0x78 bytes, vftable at +0 with only the destructor): uploads a

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `CRect` | `m_rect` |  |
| +0x18 | `Unk_IntervalTimer` | `m_timer` | (ctor 0x140517b00<br>defined in<br>imagehttpclient.cpp) |
| +0x20 | `int` | `m_nMode` |  |
| +0x28 | `CWinThread*` | `m_pImageThread` |  |
| +0x30 | `CWinThread*` | `m_pUploadThread` |  |
| +0x38 | `CLockCriticalSection` | `m_lock` |  |
| +0x68 | `TPtrValue<`<br>`CWinHttpClient>` | `m_request` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CImageHttpClient` | `0x1405110d0` | `virtual`<br>`~CImageHttpClient()` |

### Vftable `0x142d55110` · subobject +0x0 · 1 slots

COL `0x14323a730` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140518160` | `CImageHttpClient::~CImageHttpClient` | yes |

Vftable symbol(s): `??_7CImageHttpClient@@6B@`

## CIngredientContainer

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142d15b10` · source `src/ms2/commonfiles/commonstruct_wa.h:92` · status partial

RTTI `CIngredientContainer` · TD `0x143a55618` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_IngVec` | `m_items` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CIngredientContainer` | `0x14026b980` | `virtual`<br>`~CIngredientContainer(`<br>`)` |

### Vftable `0x142d15b10` · subobject +0x0 · 1 slots

COL `0x143229648` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14027fbb0` | `Unk_ScalarDeletingDtor` | - |

Vftable symbol(s): `??_7CIngredientContainer@@6B@`

*Other unit-local views:* `src/ms2/commonfiles/itembreakmanager.cpp:99`

## CIngredientInfo

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142d15b00` · source `src/ms2/commonfiles/commonstruct_wa.h:60` · status full

RTTI `CIngredientInfo` · TD `0x143a55328` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int m_a, m_b,` | `m_c` |  |

### Vftable `0x142d15b00` · subobject +0x0 · 1 slots

COL `0x143228dc8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14027fbf0` | `Unk_ScalarDeletingDtor` | - |

Vftable symbol(s): `??_7CIngredientInfo@@6B@`

## CInOutStreamInterface

**class** · size unknown · vftable `0x142d76e20` · source `src/ms2/commonfiles/mentor.h:8` · status partial

RTTI `CInOutStreamInterface` · TD `0x143a612c0` · 1 RTTI vftables, 2 slots · flags: size-unknown, no-fields, rtti-vftables

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0(Unk_MentorWriter&)`<br>`= 0` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1(Unk_MentorReader&)`<br>`= 0` |

### Vftable `0x142d76e20` · subobject +0x0 · 2 slots

COL `0x143243b38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

Vftable symbol(s): `??_7CInOutStreamInterface@@6B@`

## CInputStream

**class** · size unknown · vftable `0x142d53b68` · source `src/ms2/commonfiles/stream.h:25` · status partial

RTTI `CInputStream` · TD `0x143a5caa0` · 1 RTTI vftables, 17 slots · flags: size-unknown, no-fields, rtti-vftables

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `ReadBool` | - | `virtual bool ReadBool() = 0` |
| 1 | own | `ReadUInt8` | - | `virtual unsigned char`<br>`ReadUInt8() = 0` |
| 2 | own | `ReadInt16` | - | `virtual short ReadInt16() =`<br>`0` |
| 3 | own | `ReadInt32` | - | `virtual int ReadInt32() = 0` |
| 4 | own | `ReadInt64` | - | `virtual __int64 ReadInt64()`<br>`= 0` |
| 5 | own | `ReadFloat` | - | `virtual float ReadFloat() =`<br>`0` |
| 6 | own | `ReadUnicodeStringA` | - | `virtual CString`<br>`ReadUnicodeStringA() = 0` |
| 7 | own | `ReadString` | - | `virtual CString ReadString(`<br>`) = 0` |
| 8 | own | `ReadUnicodeString` | - | `virtual CStringW`<br>`ReadUnicodeString() = 0` |
| 9 | own | `ReadBytes` | - | `virtual void ReadBytes(void*`<br>`data,int count) = 0` |
| 10 | own | `ReadVector3` | - | `virtual Vector3 ReadVector3(`<br>`) = 0` |
| 11 | own | `ReadVector3Short` | - | `virtual Vector3`<br>`ReadVector3Short() = 0` |
| 12 | own | `ReadShortX10` | - | `virtual float ReadShortX10()`<br>`= 0` |
| 13 | own | `ReadShortX100` | - | `virtual float ReadShortX100(`<br>`) = 0` |
| 14 | own | `ReadShortScaled` | - | `virtual float ReadShortScaled(`<br>`int scale) = 0` |
| 15 | own | `ReadShortDiv10` | - | `virtual float ReadShortDiv10(`<br>`) = 0` |
| 16 | own | `ReadShortDivScaled` | - | `virtual float`<br>`ReadShortDivScaled(int`<br>`scale) = 0` |

### Vftable `0x142d53b68` · subobject +0x0 · 17 slots

COL `0x14323a4e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 4 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 5 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 6 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 7 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 8 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 9 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 10 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 11 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 12 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 13 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 14 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 15 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 16 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

Vftable symbol(s): `??_7CInputStream@@6B@`

## CIOBuffer

**class** · size unknown · vftable `0x142d53b50` · source `src/ms2/commonfiles/stream.h:8` · status partial

RTTI `CIOBuffer` · TD `0x143a5cac8` · 1 RTTI vftables, 2 slots · flags: size-unknown, no-fields, rtti-vftables

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetOffset` | - | `virtual unsigned GetOffset() = 0` |
| 1 | own | `GetType` | - | `virtual short GetType() = 0` |

### Vftable `0x142d53b50` · subobject +0x0 · 2 slots

COL `0x14323a600` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

Vftable symbol(s): `??_7CIOBuffer@@6B@`

## CItemBreakIngredientTable

**class** · size 0xd8 (pin) · bases `TSingleton<CItemBreakIngredientTable>` (source) · vftable `0x142d57b98` · source `src/ms2/commonfiles/item.h:176` · status partial

RTTI `CItemBreakIngredientTable` · TD `0x143a5cd70` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CItemBreakIngredientTable>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `CLockCriticalSection` | `m_lock` |  |
| +0x38 | `MS2Ptr<CCacheData>` | `m_spCache` |  |
| +0x48 | `IngredientMap` | `m_mapBreak` | itemID -> ingredients |
| +0x90 | `IngredientMap` | `m_mapGacha` | gacha box id -> coin cost |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CItemBreakIngredientTable` | `0x14052df20` | `virtual`<br>`~CItemBreakIngredientTable(`<br>`)` |

### Vftable `0x142d57b98` · subobject +0x0 · 1 slots

COL `0x14323adc8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14052f160` | `CItemBreakIngredientTable::`<br>`~CItemBreakIngredientTable` | yes |

Vftable symbol(s): `??_7CItemBreakIngredientTable@@6B@`

## CItemBreakManager

**class** · size 0x50 (pin) · bases `TSingleton<CItemBreakManager>` (source) · vftable `0x142d585a0` · source `src/ms2/commonfiles/itembreakmanager.h:40` · status partial

RTTI `CItemBreakManager` · TD `0x143a5cfd8` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CItemBreakManager>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `ItemBreakCommon::Items` | `items` |  |
| - | `ATL::CAtlArray<unsigned __int64>` | `pending` |  |
| - | `int` | `type` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CItemBreakManager` | - | `virtual ~CItemBreakManager(`<br>`)` |

### Vftable `0x142d585a0` · subobject +0x0 · 1 slots

COL `0x14323afc0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140535130` | `CItemBreakManager::~CItemBreakManager` | yes |

Vftable symbol(s): `??_7CItemBreakManager@@6B@`

## CItemChangeBeautyTable

**class** · size 0xa8 (pin) · bases `TSingleton<CItemChangeBeautyTable>`, `CValidData<CItemChangeBeautyTable>` (source) · vftable `0x142d58cb0` (base subobject) · source `src/ms2/commonfiles/itemdata.h:41` · status partial

RTTI `CItemChangeBeautyTable` · TD `0x143a5d0f8` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // RTTI CItemChangeBeautyTable, 0xa8 bytes: TSingleton at +0, CValidData at +8.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CItemChangeBeautyTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CItemChangeBeautyTable>` | 8 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` |  |
| +0x10 | `CLockCriticalSection` | `m_lock` |  |
| +0x40 | `ATL::CAtlArray<CachePtr>` | `m_caches` |  |
| +0x60 | `DataMap` | `m_data` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CItemChangeBeautyTable` | `0x140539430` | `virtual`<br>`~CItemChangeBeautyTable(`<br>`)` |

### Vftable `0x142d58cb0` · subobject +0x0 · 1 slots

COL `0x14323b478` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14053a370` | `CItemChangeBeautyTable::`<br>`~CItemChangeBeautyTable` | yes |

### Vftable `0x142d58cc0` · subobject +0x8 · 1 slots

COL `0x14323b5c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14053a2a0` | `CItemChangeBeautyTable::`<br>`~CItemChangeBeautyTable` | yes |

Vftable symbol(s): `??_7CItemChangeBeautyTable@@6B?$TSingleton@VCItemChangeBeautyTable@@@@@`, `??_7CItemChangeBeautyTable@@6B?$CValidData@VCItemChangeBeautyTable@@@@@`

## CItemCoupleInfo

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142d57828` · source `src/ms2/commonfiles/item.h:125` · status full

RTTI `CItemCoupleInfo` · TD `0x143a5cd48` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_n18` |  |
| +0x20 | `CStringW` | `m_str20` |  |
| +0x28 | `bool` | `m_b28` |  |

### Vftable `0x142d57828` · subobject +0x0 · 1 slots

COL `0x14323ad48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14052cf80` | `CItemCoupleInfo::~CItemCoupleInfo` | - |

Vftable symbol(s): `??_7CItemCoupleInfo@@6B@`

## CItemCustomMusicScore

**class** · size 0x78 (pin) · bases `CPtred` (source) · vftable `0x142d57818` · source `src/ms2/commonfiles/item.h:142` · status partial

RTTI `CItemCustomMusicScore` · TD `0x143a5cce0` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_n18` |  |
| +0x1c | `int` | `m_n1c` | a music book id |
| +0x20 | `CStringW` | `m_str20` |  |
| +0x28 | `CStringW` | `m_str28` |  |
| +0x30 | `CString` | `m_str30` |  |
| +0x38 | `int` | `m_n38` | (streamed as a byte) |
| - | `int` | `m_pad3c` |  |
| +0x40 | `__int64` | `m_n40` |  |
| +0x48 | `__int64` | `m_n48` |  |
| +0x50 | `Unk_MusicNoteBlock` | `m_note` |  |
| - | `int` | `m_pad74` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CItemCustomMusicScore` | `0x14052cfc0` | `virtual`<br>`~CItemCustomMusicScore(`<br>`)` |

### Vftable `0x142d57818` · subobject +0x0 · 1 slots

COL `0x14323ac48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14052cfc0` | `CItemCustomMusicScore::~CItemCustomMusicScore` | yes |

Vftable symbol(s): `??_7CItemCustomMusicScore@@6B@`

## CItemDataTable

**class** · size 0x4f0 (pin) · bases `CCacheData`, `TSingleton<CItemDataTable>`, `CValidData<CItemDataTable>` (source) · vftable `0x142d5f4f0` (base subobject) · source `src/ms2/commonfiles/itemdatatable.h:74` · status partial

RTTI `CItemDataTable` · TD `0x143a5d370` · 3 RTTI vftables, 3 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // itemdatatable.h - CItemDataTable (RTTI .?AVCItemDataTable@@, 0x4f0 bytes): the client item table singleton. It reads

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CCacheData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `TSingleton<class`<br>`CItemDataTable>` | 40 | -1 | 0 | 0 | 64 | yes |
| 4 | `CValidData<class`<br>`CItemDataTable>` | 48 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` |  |
| +0x38 | `CLockCriticalSection` | `m_csModel` |  |
| +0x68 | `std::map<unsigned,`<br>`ModelPtr>` | `m_mapModel` |  |
| +0x78 | `std::map<unsigned,`<br>`MS2Ptr<`<br>`ItemMusicScore> >` | `m_mapMusicScore` |  |
| +0x88 | `std::map<unsigned,`<br>`MS2Ptr<ItemHousing>`<br>`>` | `m_mapHousing` |  |
| +0x98 | `std::set<`<br>`Unk_TrophyKey>` | `m_setTrophy` | (trophyID,<br>trophyLevel) of<br>housing rows |
| +0xa8 | `std::set<unsigned>` | `m_setModelFile` | loaded model files |
| +0xb8 | `CLockCriticalSection` | `m_cs` |  |
| +0xe8 | `std::unordered_map<`<br>`int, ItemDataPtr>` | `m_mapItem` |  |
| +0x128 | `std::set<unsigned>` | `m_setItemFile` | loaded itemData files |
| +0x138 | `ATL::CAtlMap<`<br>`ItemGradeKey,`<br>`CString>` | `m_mapGradeNif` |  |
| +0x180 | `ATL::CAtlMap<`<br>`ItemGradeKey,`<br>`CString>` | `m_mapGradePetNif` |  |
| +0x1c8 | `ATL::CAtlMap<`<br>`ItemGradeKey,`<br>`CString>` | `m_mapGradeEffect` |  |
| +0x210 | `ATL::CAtlMap<`<br>`ItemGradeKey,`<br>`unsigned>` | `m_mapTextColor` |  |
| +0x258 | `ATL::CAtlMap<int,`<br>`MS2Ptr<`<br>`ItemDropEffect> >` | `m_mapDropEffect` |  |
| +0x2a0 | `ATL::CAtlMap<int,`<br>`CString>` | `m_mapEnchant` | by GetEnchantKey |
| +0x2e8 | `ATL::CAtlMap<int,`<br>`CString>` | `m_mapUnlimitedEnchant` | by weapon |
| +0x330 | `std::map<unsigned,`<br>`std::vector<MS2Ptr<`<br>`DropNifData> > >` | `m_mapDropNif` |  |
| +0x340 | `ATL::CAtlMap<`<br>`ItemTagKey, MS2Ptr<`<br>`ItemTagParam> >` | `m_mapTag` |  |
| +0x388 | `ATL::CAtlMap<`<br>`unsigned, CString>` | `m_mapUiMaterialSound` |  |
| +0x3d0 | `ATL::CAtlMap<int,`<br>`Unk_BmPtr<`<br>`CColorPaletteInfo> >` | `m_mapPalette` |  |
| +0x418 | `ATL::CRBMap<`<br>`CStringW, int, ATL::`<br>`CStringElementTraitsI<`<br>`CStringW> >` | `m_mapBlackMarketSearchable` |  |
| +0x448 | `std::vector<`<br>`unsigned>` | `m_vec448` |  |
| +0x460 | `ATL::CAtlMap<int,`<br>`int>` | `m_mapWeaponSpeed` |  |
| +0x4a8 | `ATL::CAtlMap<int,`<br>`float>` | `m_mapRevisionRatio` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CItemDataTable` | `0x140556140` | `virtual ~CItemDataTable(`<br>`)` |

### Vftable `0x142d5f4f0` · subobject +0x0 · 1 slots

COL `0x14323bd98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14056f020` | `CItemDataTable::~CItemDataTable` | yes |

### Vftable `0x142d5f500` · subobject +0x28 · 1 slots

COL `0x14323bf20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14056eba8` | `CItemDataTable::~CItemDataTable` | yes |

### Vftable `0x142d5f510` · subobject +0x30 · 1 slots

COL `0x14323bf48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14056ebb4` | `CItemDataTable::~CItemDataTable` | yes |

Vftable symbol(s): `??_7CItemDataTable@@6BCCacheData@@@`, `??_7CItemDataTable@@6B?$TSingleton@VCItemDataTable@@@@@`, `??_7CItemDataTable@@6B?$CValidData@VCItemDataTable@@@@@`

*Nested types:* `ItemTagParam`

## CItemDefaultData

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/itemdefaultdata.h:37` · status partial

RTTI `DefaultItemData` · flags: assumed-names, size-unknown, offsets-incomplete

> // row types DefaultItemData / CItemDefaultData::TDefaultItems (RTTI .?AUDefaultItemData@@,

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` |  |
| static | `ATL::CAtlMap<int, MS2Ptr<`<br>`TDefaultItems> >` | `ms_mapJobItems` |  |
| static | `ATL::CAtlMap<`<br>`Unk_ItemDefaultKind, int>` | `ms_aMaps[2]` | slot -> base item id |

*Other unit-local views:* `src/ms2/unnamed/unit_140583f00_itemdefaulttablelookups.cpp:15`

*Nested types:* `TDefaultItems`

## CItemEnchantInfo

**class** · size 0x98 (pin) · bases `CPtred` (source) · vftable `0x142d5ff30` · source `src/ms2/commonfiles/itemenchantinfo.h:80` · status full

RTTI `CItemEnchantInfo` · TD `0x143a5dab8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `Unk_EnchantHistory` | `m_history` |  |
| +0x48 | `Unk_EnchantMap` | `m_options` |  |
| +0x90 | `bool` | `m_dirty` |  |

### Vftable `0x142d5ff30` · subobject +0x0 · 1 slots

COL `0x14323c340` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14058d130` | `CItemEnchantInfo::~CItemEnchantInfo` | - |

Vftable symbol(s): `??_7CItemEnchantInfo@@6B@`

## CItemEnchantLimitTable

**class** · size 0x58 (scan) · bases `TSingleton<CItemEnchantLimitTable>`, `CValidData<CItemEnchantLimitTable>` (source) · vftable `0x142d603d0` (base subobject) · source `src/ms2/commonfiles/itemenchantlimittable.h:18` · status partial

RTTI `CItemEnchantLimitTable` · TD `0x143a5dae0` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // RTTI CItemEnchantLimitTable::EnchantLimit, 0x20 bytes, base CPtred.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CItemEnchantLimitTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CItemEnchantLimitTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` | DAT_143aafb48 |
| +0x10 | `ATL::CAtlMap<int, MS2Ptr<EnchantLimit>`<br>`, KeyTraits>` | `m_map` | slot -> limit |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CItemEnchantLimitTable` | `0x14058dbf0` | `virtual`<br>`~CItemEnchantLimitTable(`<br>`)` |

### Vftable `0x142d603d0` · subobject +0x0 · 1 slots

COL `0x14323c618` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14058f270` | `CItemEnchantLimitTable::`<br>`~CItemEnchantLimitTable` | yes |

### Vftable `0x142d603e0` · subobject +0x8 · 1 slots

COL `0x14323c768` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14058f144` | `CItemEnchantLimitTable::`<br>`~CItemEnchantLimitTable` | yes |

Vftable symbol(s): `??_7CItemEnchantLimitTable@@6B?$TSingleton@VCItemEnchantLimitTable@@@@@`, `??_7CItemEnchantLimitTable@@6B?$CValidData@VCItemEnchantLimitTable@@@@@`

*Nested types:* `EnchantLimit`, `KeyTraits`

## CItemEnchantTransformTable

**class** · size 0xe0 (pin) · bases `TSingleton<CItemEnchantTransformTable>`, `CValidData<CItemEnchantTransformTable>` (source) · vftable `0x142d609b8` (base subobject) · source `src/ms2/commonfiles/itemenchanttransformtable.h:46` · status partial

RTTI `CItemEnchantTransformTable` · TD `0x143a5dd68` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // The table. RTTI CItemEnchantTransformTable, 0xe0 bytes: TSingleton +0, CValidData +8, the lock +0x10, the cache record of

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CItemEnchantTransformTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CItemEnchantTransformTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` | DAT_143aafb58 |
| +0x10 | `CLockCriticalSection` | `m_lock` |  |
| +0x40 | `MS2Ptr<CCacheData>` | `m_spCache` |  |
| +0x50 | `ATL::CAtlMap<CString,`<br>`CEnchantTransformDataPtr,`<br>`ATL::`<br>`CStringElementTraitsI<`<br>`CString> >` | `m_map` | key -> row<br>(case-insensitive) |
| +0x98 | `ATL::CAtlMap<unsigned`<br>`int, unsigned int>` | `m_mapLimit` | item id -> lowest input<br>enchant level |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CItemEnchantTransformTable` | `0x140591510` | `virtual`<br>`~CItemEnchantTransformTable(`<br>`)` |

### Vftable `0x142d609b8` · subobject +0x0 · 1 slots

COL `0x14323c8e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140593170` | `CItemEnchantTransformTable::`<br>`~CItemEnchantTransformTable` | yes |

### Vftable `0x142d609c8` · subobject +0x8 · 1 slots

COL `0x14323ca30` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405930a0` | `CItemEnchantTransformTable::`<br>`~CItemEnchantTransformTable` | yes |

Vftable symbol(s): `??_7CItemEnchantTransformTable@@6B?$TSingleton@VCItemEnchantTransformTable@@@@@`, `??_7CItemEnchantTransformTable@@6B?$CValidData@VCItemEnchantTransformTable@@@@@`

*Other unit-local views:* `src/ms2/placeholder/citemenchanttransformtable.h:11`

## CItemExchangeScrollTable

**class** · size 0x58 (pin) · bases `TSingleton<CItemExchangeScrollTable>`, `CValidData<CItemExchangeScrollTable>` (source) · vftable `0x142d60de8` (base subobject) · source `src/ms2/commonfiles/itemexchangescrolltable.h:60` · status partial

RTTI `CItemExchangeScrollTable` · TD `0x143a5dec8` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // The table. RTTI CItemExchangeScrollTable, 0x58 bytes: TSingleton +0, CValidData +8, the id -> row map +0x10.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CItemExchangeScrollTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CItemExchangeScrollTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` | DAT_143aafba0 |
| +0x10 | `ATL::CAtlMap<unsigned int,`<br>`CExchangeItemInfoPtr>` | `m_map` | id -> row |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CItemExchangeScrollTable` | `0x140595190` | `virtual`<br>`~CItemExchangeScrollTable(`<br>`)` |

### Vftable `0x142d60de8` · subobject +0x0 · 1 slots

COL `0x14323cc20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140595e60` | `CItemExchangeScrollTable::`<br>`~CItemExchangeScrollTable` | yes |

### Vftable `0x142d60df8` · subobject +0x8 · 1 slots

COL `0x14323cd70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140595d90` | `CItemExchangeScrollTable::`<br>`~CItemExchangeScrollTable` | yes |

Vftable symbol(s): `??_7CItemExchangeScrollTable@@6B?$TSingleton@VCItemExchangeScrollTable@@@@@`, `??_7CItemExchangeScrollTable@@6B?$CValidData@VCItemExchangeScrollTable@@@@@`

## CItemExtractionTable

**class** · size 0x80 (scan) · bases `CCacheData`, `TSingleton<CItemExtractionTable>`, `CValidData<CItemExtractionTable>` (source) · vftable `0x142d61078` (base subobject) · source `src/ms2/commonfiles/itemextractiontable.h:33` · status partial

RTTI `CItemExtractionTable` · TD `0x143a5dfd0` · 3 RTTI vftables, 3 slots · flags: vtable-base-only, rtti-vftables

> // The table. RTTI CItemExtractionTable, 0x80 bytes: CCacheData +0, TSingleton +0x28, CValidData +0x30, the target item

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CCacheData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `TSingleton<class`<br>`CItemExtractionTable>` | 40 | -1 | 0 | 0 | 64 | yes |
| 4 | `CValidData<class`<br>`CItemExtractionTable>` | 48 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x38 | `ATL::CAtlMap<unsigned int,`<br>`CExtractionItemInfoPtr>` | `m_map` | target item id -> row |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CItemExtractionTable` | `0x1405970d0` | `virtual`<br>`~CItemExtractionTable(`<br>`)` |

### Vftable `0x142d61078` · subobject +0x0 · 1 slots

COL `0x14323ce68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140597ab0` | `CItemExtractionTable::~CItemExtractionTable` | yes |

### Vftable `0x142d61088` · subobject +0x28 · 1 slots

COL `0x14323cff0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405979d0` | `CItemExtractionTable::~CItemExtractionTable` | yes |

### Vftable `0x142d61098` · subobject +0x30 · 1 slots

COL `0x14323d018` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405979dc` | `CItemExtractionTable::~CItemExtractionTable` | yes |

Vftable symbol(s): `??_7CItemExtractionTable@@6BCCacheData@@@`, `??_7CItemExtractionTable@@6B?$TSingleton@VCItemExtractionTable@@@@@`, `??_7CItemExtractionTable@@6B?$CValidData@VCItemExtractionTable@@@@@`

*Other unit-local views:* `src/ms2/placeholder/citemextractiontable.h:12`

## CItemGem

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142d62f70` · source `src/ms2/commonfiles/itemgem.h:344` · status full

RTTI `CItemGem` · TD `0x143a5e490` · 1 RTTI vftables, 9 slots · 9 recovered slots · flags: rtti-vftables

> // RTTI .?AVCItemGem@@, 0x28 bytes, vftable 0x142d62f70 (9 slots): the gem an item carries.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `MS2Ptr<CGemBase>` | `m_spGem` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CItemGem` | `0x1405a6fe0` | `virtual ~CItemGem()` |
| 1 | own | `vfunc_1` | `0x1405a7680` | `virtual int vfunc_1()` |
| 2 | own | `vfunc_2` | `0x1405a76e0` | `virtual MS2Ptr<CItemGem>`<br>`vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1405a7810` | `virtual void vfunc_3(`<br>`COutputStream& stream)` |
| 4 | own | `vfunc_4` | `0x1405a7920` | `virtual void vfunc_4(`<br>`CInputStream& stream)` |
| 5 | own | `vfunc_5` | `0x1405a79d0` | `virtual int vfunc_5(PC* pPC,`<br>`MS2Ptr<CItem> spItem)` |
| 6 | own | `vfunc_6` | `0x1405a7a90` | `virtual int vfunc_6(PC* pPC,`<br>`MS2Ptr<CItem> spItem)` |
| 7 | own | `vfunc_7` | `0x1405a7b50` | `virtual int vfunc_7(PC* pPC,`<br>`MS2Ptr<CItem> spItem)` |
| 8 | own | `vfunc_8` | `0x1405a7c10` | `virtual void vfunc_8()` |

### Vftable `0x142d62f70` · subobject +0x0 · 9 slots

COL `0x14323db80` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405a92a0` | `CItemGem::~CItemGem` | yes |
| 1 | `0x1405a7680` | `CItemGem::vfunc_1` | yes |
| 2 | `0x1405a76e0` | `CItemGem::vfunc_2` | yes |
| 3 | `0x1405a7810` | `CItemGem::vfunc_3` | yes |
| 4 | `0x1405a7920` | `CItemGem::vfunc_4` | yes |
| 5 | `0x1405a79d0` | `CItemGem::vfunc_5` | yes |
| 6 | `0x1405a7a90` | `CItemGem::vfunc_6` | yes |
| 7 | `0x1405a7b50` | `CItemGem::vfunc_7` | yes |
| 8 | `0x1405a7c10` | `CItemGem::vfunc_8` | yes |

Vftable symbol(s): `??_7CItemGem@@6B@`

## CItemGemStoneData

**class** · size 0x60 (pin) · bases `CPtred` (source) · vftable `0x142d639a0` · source `src/ms2/commonfiles/itemgemstonedata.h:17` · status partial

RTTI `CItemGemStoneData` · TD `0x143a5e5c8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned short` | `m_nSlot` | "GemLevel" |
| +0x1c | `int` | `m_nLinked` | "NextItemID": the id of the<br>row this one upgrades to (0<br>= none) |
| +0x20 | `CStringW` | `m_strName` | "IconId" |
| +0x28 | `unsigned` | `m_nMask` | "EquipPart" bit mask<br>(default 7) |
| +0x30 | `CIngredientContainer` | `m_ingredients` | "IngredientItemID1..4" /<br>"IngredientCount1..4" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CItemGemStoneData` | `0x1405b0c00` | `virtual`<br>`~CItemGemStoneData()` |

### Vftable `0x142d639a0` · subobject +0x0 · 1 slots

COL `0x14323e0e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405b2700` | `CItemGemStoneData::~CItemGemStoneData` | yes |

Vftable symbol(s): `??_7CItemGemStoneData@@6B@`

## CItemGemStoneUpgradeTable

**class** · size 0xb0 (pin) · bases `TSingleton<CItemGemStoneUpgradeTable>`, `CCacheData`, `CValidData<CItemGemStoneUpgradeTable>` (source) · vftable `0x142d639d0` (base subobject) · source `src/ms2/commonfiles/itemgemstonedata.h:37` · status partial

RTTI `CItemGemStoneUpgradeTable` · TD `0x143a5e598` · 3 RTTI vftables, 3 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // Bases (RTTI): TSingleton at +0, CCacheData at +0x8, CValidData at +0x30; 0xb0 bytes.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CItemGemStoneUpgradeTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CCacheData` | 8 | -1 | 0 | 1 | 64 | yes |
| 3 | `CPtred` | 8 | -1 | 0 | 0 | 64 | - |
| 4 | `CValidData<class`<br>`CItemGemStoneUpgradeTable>` | 48 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` |  |
| +0x38 | `CLockCriticalSection` | `m_lock` |  |
| +0x68 | `DataMap` | `m_rows` | item id -> row |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CItemGemStoneUpgradeTable` | `0x1405b0d20` | `virtual`<br>`~CItemGemStoneUpgradeTable(`<br>`)` |

### Vftable `0x142d639d0` · subobject +0x0 · 1 slots

COL `0x14323e168` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405b2740` | `CItemGemStoneUpgradeTable::`<br>`~CItemGemStoneUpgradeTable` | yes |

### Vftable `0x142d639e0` · subobject +0x8 · 1 slots

COL `0x14323e2c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405b2660` | `CItemGemStoneUpgradeTable::`<br>`~CItemGemStoneUpgradeTable` | yes |

### Vftable `0x142d639f0` · subobject +0x30 · 1 slots

COL `0x14323e2f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405b266c` | `CItemGemStoneUpgradeTable::`<br>`~CItemGemStoneUpgradeTable` | yes |

Vftable symbol(s): `??_7CItemGemStoneUpgradeTable@@6B?$TSingleton@VCItemGemStoneUpgradeTable@@@@@`, `??_7CItemGemStoneUpgradeTable@@6BCCacheData@@@`, `??_7CItemGemStoneUpgradeTable@@6B?$CValidData@VCItemGemStoneUpgradeTable@@@@@`

## CItemLapenshardData

**class** · size 0x48 (pin) · bases `CPtred` (source) · vftable `0x142d64498` · source `src/ms2/commonfiles/itemlapensharddata.h:23` · status partial

RTTI `CItemLapenshardData` · TD `0x143a5e6f0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nGroup` | "LapenGroupID" |
| +0x1c | `unsigned short` | `m_nLevel` | "LapenLevel" |
| +0x20 | `int` | `m_nNext` | "NextItemID": the item<br>this one upgrades to (0<br>= none) |
| +0x24 | `unsigned` | `m_nMask` | "EquipPart" bit mask<br>(default 7) |
| +0x28 | `unsigned` | `m_nMinCount` | "GroupLapenshardMinCount" |
| +0x30 | `__int64` | `m_nMeso` | "meso" |
| +0x38 | `MS2SvrPtr<`<br>`CIngredientContainer>` | `m_spIngredients` | "IngredientItemID1..4" /<br>"IngredientCount1..4" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CItemLapenshardData` | `0x1405b4170` | `virtual`<br>`~CItemLapenshardData(`<br>`)` |

### Vftable `0x142d64498` · subobject +0x0 · 1 slots

COL `0x14323e540` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405b7210` | `CItemLapenshardData::~CItemLapenshardData` | yes |

Vftable symbol(s): `??_7CItemLapenshardData@@6B@`

## CItemLapenshardTable

**class** · size 0x1b8 (pin) · bases `TSingleton<CItemLapenshardTable>`, `CCacheData`, `CValidData<CItemLapenshardTable>` (source) · vftable `0x142d644c8` (base subobject) · source `src/ms2/commonfiles/itemlapensharddata.h:48` · status partial

RTTI `CItemLapenshardTable` · TD `0x143a5e6c0` · 3 RTTI vftables, 3 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // Bases (RTTI): TSingleton at +0, CCacheData at +0x8, CValidData at +0x30; 0x1b8 bytes.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CItemLapenshardTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CCacheData` | 8 | -1 | 0 | 1 | 64 | yes |
| 3 | `CPtred` | 8 | -1 | 0 | 0 | 64 | - |
| 4 | `CValidData<class`<br>`CItemLapenshardTable>` | 48 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` |  |
| +0x38 | `CLockCriticalSection` | `m_lock` |  |
| +0x68 | `DataMap` | `m_rows` | item id -> row |
| +0xb0 | `ATL::CAtlMap<Slot,`<br>`Kind>` | `m_slotKinds` | equip slot -> colour |
| +0xf8 | `ATL::CRBMultiMap<Kind,`<br>`Slot>` | `m_kindSlots` | colour -> equip slots |
| +0x128 | `ATL::CAtlMap<unsigned,`<br>`unsigned>` | `m_firstItems` | group -> first (level 1)<br>item |
| +0x170 | `ATL::CAtlMap<unsigned,`<br>`TPtrValue<LevelMap> >` | `m_groups` | group -> (level -> item) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CItemLapenshardTable` | `0x1405b4660` | `virtual`<br>`~CItemLapenshardTable(`<br>`)` |

### Vftable `0x142d644c8` · subobject +0x0 · 1 slots

COL `0x14323e5c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405b7250` | `CItemLapenshardTable::~CItemLapenshardTable` | yes |

### Vftable `0x142d644d8` · subobject +0x8 · 1 slots

COL `0x14323e720` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405b7130` | `CItemLapenshardTable::~CItemLapenshardTable` | yes |

### Vftable `0x142d644e8` · subobject +0x30 · 1 slots

COL `0x14323e748` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405b713c` | `CItemLapenshardTable::~CItemLapenshardTable` | yes |

Vftable symbol(s): `??_7CItemLapenshardTable@@6B?$TSingleton@VCItemLapenshardTable@@@@@`, `??_7CItemLapenshardTable@@6BCCacheData@@@`, `??_7CItemLapenshardTable@@6B?$CValidData@VCItemLapenshardTable@@@@@`

## CItemLinkData

**class** · size 0x28 (pin) · bases `CHyperLinkData` (source) · vftable `0x142d64688` · source `src/ms2/commonfiles/itemlinkdata.h:29` · status partial

RTTI `names` · TD `0x143a5e888` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // the link type at +0x18) and its subclasses, one per link type (RTTI names): CItemLinkData (+0x20 the owner id),

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CHyperLinkData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `__int64` | `m_nOwnerId` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CItemLinkData` | `0x1405be1b0` | `virtual ~CItemLinkData()`<br>`= default` |

### Vftable `0x142d64688` · subobject +0x0 · 1 slots

COL `0x14323e9d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405be380` | `CItemLinkData::~CItemLinkData` | yes |

Vftable symbol(s): `??_7CItemLinkData@@6B@`

## CItemOption

**class** · size 0x2f8 (pin) · bases `CPtred` (source) · vftable `0x142d655e0` · source `src/ms2/commonfiles/itemoption.h:23` · status full

RTTI `CItemOption` · TD `0x143a5eaf0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_nItemId` |  |
| +0x20 | `Unk_EnchantMap` | `m_aStat[5]` |  |
| +0x188 | `Unk_SocketSpecialMap` | `m_aSpecial[5]` |  |
| +0x2f0 | `int` | `m_n2f0` |  |

### Vftable `0x142d655e0` · subobject +0x0 · 1 slots

COL `0x14323f0f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405cd080` | `CItemOption::~CItemOption` | - |

Vftable symbol(s): `??_7CItemOption@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:4925`

---
[Class Atlas](Class-Atlas) · [Class Atlas - commonfiles](Class-Atlas---commonfiles)

