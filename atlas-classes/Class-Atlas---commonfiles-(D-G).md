# Shared game data (src/ms2/commonfiles) (D - G)

[Class Atlas](Class-Atlas) · [Class Atlas - commonfiles](Class-Atlas---commonfiles) · 152 classes.

The vftable tables are the exe RTTI slot tables, one per subobject offset. `In source` is yes when the target VA is an explicit source slot address or the symbol names a virtual declared by the source class. Source virtual declarations are kept on their own table; inherited slots are not repeated.

## DamageCalculatorInfo

**class** · size 0x178 (pin) · bases `CPtred` (source) · vftable `0x142d15bd8` · source `src/ms2/commonfiles/commonstruct_wb.h:26` · status partial

RTTI `DamageCalculatorInfo` · TD `0x143a55808` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_CommonDamageType` | `damageType` |  |
| - | `int` | `hand` |  |
| - | `float` | `damageRate` |  |
| - | `int` | `m_pad_24` |  |
| - | `__int64` | `damageValue` |  |
| - | `bool` | `isConstDamage` |  |
| - | `bool` | `isLapenshard` |  |
| - | `bool` | `isPvp` |  |
| - | `bool` | `isUseGrade` |  |
| - | `bool` | `isIgnoreLevelGap` |  |
| - | `char` | `m_pad_35[1]` | an array: /GS treats a<br>stack<br>DamageCalculatorInfo<br>as a GS buffer next to<br>the cookie<br>(scenestategame |
| - | `short` | `m_pad_36` |  |
| +0x38 | `int` | `m_unk38` | Unk_CommonBytes4,<br>constructed in the<br>ctor body |
| - | `float` | `damageByTargetMaxHP` |  |
| - | `float` | `saInvokeSkillDamage` |  |
| - | `float` | `m_stanceDamageRate` |  |
| - | `__int64` | `wap` |  |
| - | `unsigned` | `m_skillID` |  |
| - | `unsigned` | `m_additionalID` |  |
| - | `Unk_CommonElementType` | `m_element` |  |
| - | `Unk_CommonRangeType` | `m_rangeType` |  |
| - | `unsigned short` | `m_petLevel` |  |
| - | `short` | `m_pad_62` |  |
| +0x64 | `Unk_CommonJobCode` | `casterJobCode` |  |
| - | `int` | `casterPen` |  |
| - | `int` | `casterAtp` |  |
| - | `int` | `casterDex` |  |
| - | `int` | `casterAsp` |  |
| - | `int` | `casterCap` |  |
| - | `int` | `casterCad` |  |
| - | `int` | `casterPap` |  |
| - | `int` | `casterMap` |  |
| - | `int` | `casterLuk` |  |
| - | `float` | `casterDamageR` |  |
| - | `int` | `casterCapIgnoreLimit` |  |
| - | `int` | `casterCapIgnoreLimitExtra` |  |
| - | `int` | `casterCadIgnoreLimit` |  |
| - | `int` | `casterBap` |  |
| - | `float` | `casterTarPen` |  |
| - | `float` | `casterFieldRestrainRate` |  |
| - | `float` | `casterJobSkillWapR` |  |
| - | `float` | `casterJobSkillTapR` |  |
| - | `int` | `casterJobSkillPen` |  |
| - | `int` | `casterJobSkillAsp` |  |
| - | `float` | `casterJobSkillImproveDamage` |  |
| - | `float` | `casterJobSkillFinalOffensive` |  |
| - | `float` | `casterImproveTotalWapR` |  |
| - | `float` | `casterImproveTotalTapR` |  |
| - | `int` | `casterPvpInc` |  |
| - | `float` | `casterScaleRate` |  |
| - | `int` | `casterScaleDef` |  |
| - | `float` | `casterSARateRange` |  |
| - | `float` | `casterSARateElement` |  |
| - | `float` | `casterSARateImproveDamageFinal` |  |
| - | `float` | `casterSARateNpcRank` |  |
| - | `float` | `casterSARateDarkStream` |  |
| - | `__int64` | `casterCheatV_WAP_D` |  |
| - | `__int64` | `casterPointV_WAP_D` |  |
| - | `__int64` | `casterSaV_WAP_D` |  |
| - | `__int64` | `casterCheatV_WAP_U` |  |
| - | `__int64` | `casterPointV_WAP_U` |  |
| - | `__int64` | `casterSaV_WAP_U` |  |
| - | `float` | `casterImproveRate_WAP_D` |  |
| - | `float` | `casterImproveRate_WAP_U` |  |
| - | `int` | `targetNdd` |  |
| - | `int` | `targetEvp` |  |
| - | `int` | `targetLuk` |  |
| - | `int` | `targetAbp` |  |
| - | `int` | `targetPar` |  |
| - | `int` | `targetMar` |  |
| - | `int` | `targetCar` |  |
| - | `int` | `targetAbsoluteEvp` |  |
| - | `int` | `targetDamageV` |  |
| - | `float` | `targetDamageR` |  |
| - | `float` | `targetResWap` |  |
| - | `float` | `targetResCad` |  |
| - | `float` | `targetResAtp` |  |
| - | `float` | `targetResEvp` |  |
| - | `float` | `targetResPen` |  |
| - | `float` | `targetScaleRate` |  |
| - | `__int64` | `targetScaleTap` |  |
| - | `float` | `targetScaleSpaRate` |  |
| - | `int` | `m_pad_16c` |  |
| +0x170 | `__int64` | `DamageResult` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~DamageCalculatorInfo` | - | `virtual`<br>`~DamageCalculatorInfo()`<br>`= default` |

### Vftable `0x142d15bd8` · subobject +0x0 · 1 slots

COL `0x143229bc8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14027ff70` | `Unk_ScalarDeletingDtor` | - |

Vftable symbol(s): `??_7DamageCalculatorInfo@@6B@`

## DefaultItemData

**struct** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142d5fcf8` · source `src/ms2/commonfiles/itemdefaultdata.h:24` · status full

RTTI `DefaultItemData` · TD `0x143a5d9c8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // row types DefaultItemData / CItemDefaultData::TDefaultItems (RTTI .?AUDefaultItemData@@,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nItemId` |  |
| +0x1c | `int` | `m_nSaleTag` |  |
| +0x20 | `bool` | `m_bSelect` | "select" |

### Vftable `0x142d5fcf8` · subobject +0x0 · 1 slots

COL `0x14323c1c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405877b0` | `DefaultItemData::~DefaultItemData` | - |

Vftable symbol(s): `??_7DefaultItemData@@6B@`

## DropNifData

**class** · size 0x20 (pin) · bases `CPtred` (source) · vftable `0x142d5c018` · source `src/ms2/commonfiles/itemdata.h:264` · status partial

RTTI `DropNifData` · TD `0x143a5d258` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nTypeId` | "typeID" |
| +0x1c | `unsigned` | `m_nUnk1c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~DropNifData` | `0x140552480` | `virtual ~DropNifData() =`<br>`default` |

### Vftable `0x142d5c018` · subobject +0x0 · 1 slots

COL `0x14323b810` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140552aa0` | `DropNifData::~DropNifData` | yes |

Vftable symbol(s): `??_7DropNifData@@6B@`

## DungeonBonusRewardCtx

**class** · size 0x48 (pin) · bases `CPtred` (source) · vftable `0x142d44170` · source `src/ms2/commonfiles/gameeventcontext.h:111` · status full

RTTI `DungeonBonusRewardCtx` · TD `0x143a5b6f8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_dungeonID` | "dungeonID" |
| +0x1c | `Unk_DungeonGroupType` | `m_groupType` | "groupType" (a byte on<br>the wire) |
| +0x20 | `long` | `m_itemRolls` | "itemRolls" |
| +0x28 | `std::vector<`<br>`unsigned>` | `m_customDropBoxIds` | "customDropBoxIds" |
| +0x40 | `float` | `m_mesoRate` | "mesoRate" |
| +0x44 | `float` | `m_expRate` | "expRate" |

### Vftable `0x142d44170` · subobject +0x0 · 1 slots

COL `0x143237248` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140411c40` | `DungeonBonusRewardCtx::`<br>`~DungeonBonusRewardCtx` | - |

Vftable symbol(s): `??_7DungeonBonusRewardCtx@@6B@`

## DungeonBuffEventCtx

**class** · size 0x40 (pin) · bases `CPtred` (source) · vftable `0x142d441b0` · source `src/ms2/commonfiles/gameeventcontext.h:173` · status full

RTTI `DungeonBuffEventCtx` · TD `0x143a5b7c0` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_dungeonID` | "dungeonID" |
| - | `int` | `m_pad_1c` |  |
| +0x20 | `std::vector<unsigned`<br>`__int64>` | `m_addEffectGUIDs` | "addifectGUIDs" |
| +0x38 | `bool` | `m_isBeginner` | "isBeginner" |

### Vftable `0x142d441b0` · subobject +0x0 · 1 slots

COL `0x143237448` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140411c80` | `DungeonBuffEventCtx::~DungeonBuffEventCtx` | - |

Vftable symbol(s): `??_7DungeonBuffEventCtx@@6B@`

## DungeonExtraRewardCountCtx

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142d44160` · source `src/ms2/commonfiles/gameevent.h:48` · status full

RTTI `DungeonExtraRewardCountCtx` · TD `0x143a5b6c0` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_18` |  |
| +0x1c | `unsigned` | `m_dungeonID` | "dungeonID" |
| +0x20 | `unsigned` | `m_count` | "count" |
| +0x24 | `Unk_DungeonCooldownType` | `m_cooldownType` | "cooldownType" |
| +0x28 | `int` | `m_cooldownValue` | "cooldownValue" |

### Vftable `0x142d44160` · subobject +0x0 · 1 slots

COL `0x1432371c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140411cc0` | `DungeonExtraRewardCountCtx::`<br>`~DungeonExtraRewardCountCtx` | - |

Vftable symbol(s): `??_7DungeonExtraRewardCountCtx@@6B@`

## DungeonLobbyCtx

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142d289c8` · source `src/ms2/commonfiles/dungeonroom.h:32` · status full

RTTI `DungeonLobbyCtx` · TD `0x143a57080` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI DungeonLobbyCtx, 0x38 bytes.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_18` |  |
| +0x1c | `int` | `m_1c` |  |
| +0x20 | `__int64` | `m_20` |  |
| +0x28 | `std::set<__int64>` | `m_28` |  |

### Vftable `0x142d289c8` · subobject +0x0 · 1 slots

COL `0x14322cb18` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403362a0` | `DungeonLobbyCtx::~DungeonLobbyCtx` | - |

Vftable symbol(s): `??_7DungeonLobbyCtx@@6B@`

## DungeonMissionData

**class** · size 0x30 (pin) · bases `ClassObject` (source) · vftable `0x142d25af0` · source `src/ms2/commonfiles/dungeonmissiondata.h:17` · status full

RTTI `DungeonMissionData` · TD `0x143a56d10` · 1 RTTI vftables, 4 slots · 4 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_id` | "id" |
| +0x20 | `CStringW` | `m_type` | "type" |
| +0x28 | `short` | `m_maxScore` | "maxScore" |
| +0x2a | `short` | `m_applyCount` | "applyCount" |
| +0x2c | `bool` | `m_isPenaltyType` | "isPenaltyType" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x140314890` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `Load` | `0x140314960` | `virtual bool Load(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x140314bf0` | `virtual bool vfunc_3()` |

### Vftable `0x142d25af0` · subobject +0x0 · 4 slots

COL `0x14322c278` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140317340` | `DungeonMissionData::~DungeonMissionData` | - |
| 1 | `0x140314890` | `DungeonMissionData::GetTypeName` | yes |
| 2 | `0x140314960` | `DungeonMissionData::Load` | yes |
| 3 | `0x140314bf0` | `DungeonMissionData::vfunc_3` | yes |

Vftable symbol(s): `??_7DungeonMissionData@@6B@`

## DungeonMissionDataDamageBySkill

**class** · size 0x50 (pin) · bases `DungeonMissionData` (source) · vftable `0x142d25b90` · source `src/ms2/commonfiles/dungeonmissiondata.h:89` · status partial

RTTI `DungeonMissionDataDamageBySkill` · TD `0x143a56de0` · 1 RTTI vftables, 4 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `DungeonMissionData` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `std::set<unsigned>` | `m_value1` | skill ids |
| +0x40 | `std::set<unsigned short>` | `m_value2` | skill levels |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x140315370` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `Load` | `0x1403153c0` | `virtual bool Load(`<br>`Unk_140165cf0* pElem)` |

### Vftable `0x142d25b90` · subobject +0x0 · 4 slots

COL `0x14322c4b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140317380` | `DungeonMissionDataDamageBySkill::`<br>`~DungeonMissionDataDamageBySkill` | - |
| 1 | `0x140315370` | `DungeonMissionDataDamageBySkill::`<br>`GetTypeName` | yes |
| 2 | `0x1403153c0` | `DungeonMissionDataDamageBySkill::Load` | yes |
| 3 | `0x140314bf0` | `DungeonMissionData::vfunc_3` | yes |

Vftable symbol(s): `??_7DungeonMissionDataDamageBySkill@@6B@`

## DungeonMissionDataDamageToNpc

**class** · size 0x50 (pin) · bases `DungeonMissionData` (source) · vftable `0x142d25c58` · source `src/ms2/commonfiles/dungeonmissiondata.h:152` · status partial

RTTI `DungeonMissionDataDamageToNpc` · TD `0x143a56f00` · 1 RTTI vftables, 4 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `DungeonMissionData` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `__int64` | `m_value1` | total damage |
| +0x38 | `__int64` | `m_damagePerApply` | value1 / applyCount |
| +0x40 | `std::set<unsigned>` | `m_value2` | npc ids |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403158b0` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `Load` | `0x140315900` | `virtual bool Load(`<br>`Unk_140165cf0* pElem)` |

### Vftable `0x142d25c58` · subobject +0x0 · 4 slots

COL `0x14322c780` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403173c0` | `DungeonMissionDataDamageToNpc::`<br>`~DungeonMissionDataDamageToNpc` | - |
| 1 | `0x1403158b0` | `DungeonMissionDataDamageToNpc::GetTypeName` | yes |
| 2 | `0x140315900` | `DungeonMissionDataDamageToNpc::Load` | yes |
| 3 | `0x140314bf0` | `DungeonMissionData::vfunc_3` | yes |

Vftable symbol(s): `??_7DungeonMissionDataDamageToNpc@@6B@`

## DungeonMissionDataGainBuff

**class** · size 0x40 (pin) · bases `DungeonMissionData` (source) · vftable `0x142d25be0` · source `src/ms2/commonfiles/dungeonmissiondata.h:116` · status partial

RTTI `DungeonMissionDataGainBuff` · TD `0x143a56e50` · 1 RTTI vftables, 4 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `DungeonMissionData` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `std::set<unsigned>` | `m_value1` | buff ids |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403155a0` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `Load` | `0x1403155f0` | `virtual bool Load(`<br>`Unk_140165cf0* pElem)` |

### Vftable `0x142d25be0` · subobject +0x0 · 4 slots

COL `0x14322c5d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140317400` | `DungeonMissionDataGainBuff::`<br>`~DungeonMissionDataGainBuff` | - |
| 1 | `0x1403155a0` | `DungeonMissionDataGainBuff::GetTypeName` | yes |
| 2 | `0x1403155f0` | `DungeonMissionDataGainBuff::Load` | yes |
| 3 | `0x140314bf0` | `DungeonMissionData::vfunc_3` | yes |

Vftable symbol(s): `??_7DungeonMissionDataGainBuff@@6B@`

## DungeonMissionDataKillNpc

**class** · size 0x48 (pin) · bases `DungeonMissionData` (source) · vftable `0x142d25b68` · source `src/ms2/commonfiles/dungeonmissiondata.h:74` · status partial

RTTI `DungeonMissionDataKillNpc` · TD `0x143a56db0` · 1 RTTI vftables, 4 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `DungeonMissionData` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `std::set<unsigned>` | `m_value1` | npc ids |
| +0x40 | `unsigned` | `m_value2` | kill count |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403151d0` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `Load` | `0x140315220` | `virtual bool Load(`<br>`Unk_140165cf0* pElem)` |

### Vftable `0x142d25b68` · subobject +0x0 · 4 slots

COL `0x14322c420` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140317440` | `DungeonMissionDataKillNpc::`<br>`~DungeonMissionDataKillNpc` | - |
| 1 | `0x1403151d0` | `DungeonMissionDataKillNpc::GetTypeName` | yes |
| 2 | `0x140315220` | `DungeonMissionDataKillNpc::Load` | yes |
| 3 | `0x140314bf0` | `DungeonMissionData::vfunc_3` | yes |

Vftable symbol(s): `??_7DungeonMissionDataKillNpc@@6B@`

## DungeonMissionDataLastHitNpc

**class** · size 0x40 (pin) · bases `DungeonMissionData` (source) · vftable `0x142d25c08` · source `src/ms2/commonfiles/dungeonmissiondata.h:128` · status partial

RTTI `DungeonMissionDataLastHitNpc` · TD `0x143a56e88` · 1 RTTI vftables, 4 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `DungeonMissionData` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `std::set<unsigned>` | `m_value1` | npc ids |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403156a0` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `Load` | `0x1403156f0` | `virtual bool Load(`<br>`Unk_140165cf0* pElem)` |

### Vftable `0x142d25c08` · subobject +0x0 · 4 slots

COL `0x14322c660` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140317480` | `DungeonMissionDataLastHitNpc::`<br>`~DungeonMissionDataLastHitNpc` | - |
| 1 | `0x1403156a0` | `DungeonMissionDataLastHitNpc::GetTypeName` | yes |
| 2 | `0x1403156f0` | `DungeonMissionDataLastHitNpc::Load` | yes |
| 3 | `0x140314bf0` | `DungeonMissionData::vfunc_3` | yes |

Vftable symbol(s): `??_7DungeonMissionDataLastHitNpc@@6B@`

## DungeonMissionDataLimitUserCount

**class** · size 0x38 (pin) · bases `DungeonMissionData` (source) · vftable `0x142d25b40` · source `src/ms2/commonfiles/dungeonmissiondata.h:62` · status partial

RTTI `DungeonMissionDataLimitUserCount` · TD `0x143a56d78` · 1 RTTI vftables, 4 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `DungeonMissionData` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `unsigned` | `m_value1` | the user count |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403150c0` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `Load` | `0x140315110` | `virtual bool Load(`<br>`Unk_140165cf0* pElem)` |

### Vftable `0x142d25b40` · subobject +0x0 · 4 slots

COL `0x14322c390` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403174c0` | `DungeonMissionDataLimitUserCount::`<br>`~DungeonMissionDataLimitUserCount` | - |
| 1 | `0x1403150c0` | `DungeonMissionDataLimitUserCount::`<br>`GetTypeName` | yes |
| 2 | `0x140315110` | `DungeonMissionDataLimitUserCount::Load` | yes |
| 3 | `0x140314bf0` | `DungeonMissionData::vfunc_3` | yes |

Vftable symbol(s): `??_7DungeonMissionDataLimitUserCount@@6B@`

## DungeonMissionDataPlayTime

**class** · size 0x38 (pin) · bases `DungeonMissionData` (source) · vftable `0x142d25b18` · source `src/ms2/commonfiles/dungeonmissiondata.h:48` · status partial

RTTI `DungeonMissionDataPlayTime` · TD `0x143a56d40` · 1 RTTI vftables, 4 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `DungeonMissionData` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_value1` |  |
| +0x34 | `int` | `m_value2` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x140314f80` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `Load` | `0x140314fd0` | `virtual bool Load(`<br>`Unk_140165cf0* pElem)` |
| 3 | own | `vfunc_3` | `0x140315050` | `virtual bool vfunc_3()` |

### Vftable `0x142d25b18` · subobject +0x0 · 4 slots

COL `0x14322c300` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140317500` | `DungeonMissionDataPlayTime::`<br>`~DungeonMissionDataPlayTime` | - |
| 1 | `0x140314f80` | `DungeonMissionDataPlayTime::GetTypeName` | yes |
| 2 | `0x140314fd0` | `DungeonMissionDataPlayTime::Load` | yes |
| 3 | `0x140315050` | `DungeonMissionDataPlayTime::vfunc_3` | yes |

Vftable symbol(s): `??_7DungeonMissionDataPlayTime@@6B@`

## DungeonMissionDataTable

**class** · size 0x18 (pin) · bases `TSingleton<DungeonMissionDataTable>` (source) · vftable `0x142d25fa8` · source `src/ms2/commonfiles/dungeonmissiondatatable.h:11` · status full

RTTI `DungeonMissionDataTable` · TD `0x143a56f68` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`DungeonMissionDataTable>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `std::map<unsigned, MS2Ptr<`<br>`DungeonMissionData>>` | `m_missions` |  |

### Vftable `0x142d25fa8` · subobject +0x0 · 1 slots

COL `0x14322c8a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14031a4e0` | `DungeonMissionDataTable::`<br>`~DungeonMissionDataTable` | - |

Vftable symbol(s): `??_7DungeonMissionDataTable@@6B@`

## DungeonMissionDataTrigger

**class** · size 0x30 (pin) · bases `DungeonMissionData` (source) · vftable `0x142d25c80` · source `src/ms2/commonfiles/dungeonmissiondata.h:169` · status partial

RTTI `DungeonMissionDataTrigger` · TD `0x143a56f38` · 1 RTTI vftables, 4 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `DungeonMissionData` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x140315a70` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `Load` | `0x140315ac0` | `virtual bool Load(`<br>`Unk_140165cf0* pElem)` |

### Vftable `0x142d25c80` · subobject +0x0 · 4 slots

COL `0x14322c810` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140317540` | `DungeonMissionDataTrigger::`<br>`~DungeonMissionDataTrigger` | - |
| 1 | `0x140315a70` | `DungeonMissionDataTrigger::GetTypeName` | yes |
| 2 | `0x140315ac0` | `DungeonMissionDataTrigger::Load` | yes |
| 3 | `0x140314bf0` | `DungeonMissionData::vfunc_3` | yes |

Vftable symbol(s): `??_7DungeonMissionDataTrigger@@6B@`

## DungeonMissionDataUseInteractObject

**class** · size 0x38 (pin) · bases `DungeonMissionData` (source) · vftable `0x142d25c30` · source `src/ms2/commonfiles/dungeonmissiondata.h:140` · status partial

RTTI `DungeonMissionDataUseInteractObject` · TD `0x143a56ec0` · 1 RTTI vftables, 4 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `DungeonMissionData` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_value1` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403157a0` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `Load` | `0x1403157f0` | `virtual bool Load(`<br>`Unk_140165cf0* pElem)` |

### Vftable `0x142d25c30` · subobject +0x0 · 4 slots

COL `0x14322c6f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140317580` | `DungeonMissionDataUseInteractObject::`<br>`~DungeonMissionDataUseInteractObject` | - |
| 1 | `0x1403157a0` | `DungeonMissionDataUseInteractObject::`<br>`GetTypeName` | yes |
| 2 | `0x1403157f0` | `DungeonMissionDataUseInteractObject::Load` | yes |
| 3 | `0x140314bf0` | `DungeonMissionData::vfunc_3` | yes |

Vftable symbol(s): `??_7DungeonMissionDataUseInteractObject@@6B@`

## DungeonMissionDataUseSkill

**class** · size 0x38 (pin) · bases `DungeonMissionData` (source) · vftable `0x142d25bb8` · source `src/ms2/commonfiles/dungeonmissiondata.h:104` · status partial

RTTI `DungeonMissionDataUseSkill` · TD `0x143a56e18` · 1 RTTI vftables, 4 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `DungeonMissionData` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `unsigned` | `m_value1` | skill id |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x140315490` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `Load` | `0x1403154e0` | `virtual bool Load(`<br>`Unk_140165cf0* pElem)` |

### Vftable `0x142d25bb8` · subobject +0x0 · 4 slots

COL `0x14322c540` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403175c0` | `DungeonMissionDataUseSkill::`<br>`~DungeonMissionDataUseSkill` | - |
| 1 | `0x140315490` | `DungeonMissionDataUseSkill::GetTypeName` | yes |
| 2 | `0x1403154e0` | `DungeonMissionDataUseSkill::Load` | yes |
| 3 | `0x140314bf0` | `DungeonMissionData::vfunc_3` | yes |

Vftable symbol(s): `??_7DungeonMissionDataUseSkill@@6B@`

## DungeonRankRequire

**struct** · size 0x20 (pin) · vftable unknown · source `src/ms2/commonfiles/dungeonroom.h:219` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `short` | `m_maxScore` | +0 |
| - | `std::vector<short>` | `m_scores` | +8 ascending |

## DungeonRankReward

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142d260a8` · source `src/ms2/commonfiles/dungeonrecord.h:75` · status full

RTTI `DungeonRankReward` · TD `0x143a57000` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI DungeonRankReward, 0x28 bytes.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_18` |  |
| +0x1c | `long` | `m_1c` |  |
| +0x20 | `__int64` | `m_20` |  |

### Vftable `0x142d260a8` · subobject +0x0 · 1 slots

COL `0x14322ca18` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14031c170` | `DungeonRankReward::~DungeonRankReward` | - |

Vftable symbol(s): `??_7DungeonRankReward@@6B@`

## DungeonRankRewardBase

**class** · size 0x40 (pin) · bases `CPtred` (source) · vftable `0x142d289d8` · source `src/ms2/commonfiles/dungeonroom.h:56` · status full

RTTI `DungeonRankRewardBase` · TD `0x143a570a8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI DungeonRankRewardBase, 0x40 bytes (DungeonRankReward.xml).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_rewardID` |  |
| +0x20 | `std::vector<`<br>`DungeonRankRewardItem>` | `m_items` | indexed by rank (1..5) |
| +0x38 | `int` | `m_maxRank` |  |

### Vftable `0x142d289d8` · subobject +0x0 · 1 slots

COL `0x14322cb98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403362e0` | `DungeonRankRewardBase::`<br>`~DungeonRankRewardBase` | - |

Vftable symbol(s): `??_7DungeonRankRewardBase@@6B@`

## DungeonRankRewardItem

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/dungeonroom.h:44` · status partial

flags: size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned` | `itemID` | +0 |
| - | `int` | `systemMailID` | +4 |

## DungeonRecord

**class** · size 0x88 (pin) · bases `CPtred` (source) · vftable `0x142d26098` · source `src/ms2/commonfiles/dungeonrecord.h:34` · status full

RTTI `DungeonRecord` · TD `0x143a56fd8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI DungeonRecord, 0x88 bytes.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_dungeonRoomID` |  |
| +0x20 | `__int64` | `m_expire` | the counts at<br>+0x28/+0x40/+0x58<br>reset then |
| +0x28 | `unsigned char` | `m_bonusRewardCount` |  |
| +0x30 | `Unk_DungeonTimedValue<`<br>`unsigned char>` | `m_clearCount` |  |
| +0x40 | `unsigned char` | `m_bonusCount` |  |
| +0x48 | `Unk_DungeonTimedValue<`<br>`unsigned char>` | `m_extraCount` |  |
| +0x58 | `unsigned char` | `m_usedBonusCount` | not serialised |
| +0x5c | `long` | `m_5c` |  |
| +0x60 | `short` | `m_60` | 1 when unset |
| +0x68 | `Unk_DungeonTimedValue<`<br>`unsigned short>` | `m_68` |  |
| +0x78 | `Unk_PartyBits` | `m_flags` |  |
| +0x80 | `DungeonRoom*` | `m_pRoom` | resolved from the room<br>table |

### Vftable `0x142d26098` · subobject +0x0 · 1 slots

COL `0x14322c998` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14031c1b0` | `DungeonRecord::~DungeonRecord` | - |

Vftable symbol(s): `??_7DungeonRecord@@6B@`

## DungeonRewardCoupon

**class** · size 0x50 (pin) · bases `CPtred` (source) · vftable `0x142d261c0` · source `src/ms2/commonfiles/dungeonrewardcoupon.h:13` · status full

RTTI `DungeonRewardCoupon` · TD `0x143a57028` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI DungeonRewardCoupon, 0x50 bytes.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_id` |  |
| +0x1c | `unsigned` | `m_ticketTag` |  |
| +0x20 | `int` | `m_baseItemID` |  |
| +0x24 | `int` | `m_maxExtraCount` |  |
| +0x28 | `ATL::CAtlArray<`<br>`unsigned>` | `m_baseRate` | ticket count per extra<br>reward |
| +0x48 | `bool` | `m_canBuyInMeratMarket` |  |

### Vftable `0x142d261c0` · subobject +0x0 · 1 slots

COL `0x14322ca98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14031c810` | `DungeonRewardCoupon::~DungeonRewardCoupon` | - |

Vftable symbol(s): `??_7DungeonRewardCoupon@@6B@`

## DungeonRewardInfo

**class** · size 0x40 (pin) · bases `CPtred` (source) · vftable `0x142d15b20` · source `src/ms2/commonfiles/commonstruct_wa.h:163` · status partial

RTTI `DungeonRewardInfo` · TD `0x143a55648` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_RewardMap` | `m_rewards` |  |
| +0x28 | `Unk_ItemVec` | `m_items` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~DungeonRewardInfo` | `0x14026c610` | `virtual`<br>`~DungeonRewardInfo()` |

### Vftable `0x142d15b20` · subobject +0x0 · 1 slots

COL `0x1432296c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14027ffb0` | `Unk_ScalarDeletingDtor` | - |

Vftable symbol(s): `??_7DungeonRewardInfo@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/uidungeonrewarddialog.h:17`

## DungeonRoom

**class** · size 0x208 (pin) · bases `CPtred` (source) · vftable `0x142d289e8` · source `src/ms2/commonfiles/dungeonroom.h:81` · status partial

RTTI `DungeonRoom` · TD `0x143a57100` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI DungeonRoom, 0x208 bytes (one DungeonRoom.xml entry).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_dungeonRoomID` |  |
| +0x1c | `DungeonGroupType` | `m_groupType` |  |
| +0x20 | `CStringW` | `m_20` |  |
| +0x28 | `unsigned short` | `m_dungeonLevel` |  |
| +0x2a | `bool` | `m_limitEnter` |  |
| +0x2c | `int` | `m_clearKillNpc` |  |
| +0x30 | `int` | `m_sortOrder` |  |
| +0x34 | `int` | `m_cooldownValue` |  |
| +0x38 | `unsigned` | `m_rewardCount` |  |
| +0x3c | `unsigned` | `m_subRewardCount` |  |
| +0x40 | `bool` | `m_isAccountReward` |  |
| +0x44 | `unsigned` | `m_unionRewardID` |  |
| +0x48 | `unsigned` | `m_roundID` |  |
| +0x50 | `__int64` | `m_rewardExp` |  |
| +0x58 | `float` | `m_rewardExpRate` |  |
| +0x60 | `__int64` | `m_rewardMeso` |  |
| +0x68 | `std::vector<`<br>`unsigned>` | `m_rewardLimitedDropBoxIds` |  |
| +0x80 | `std::vector<`<br>`unsigned>` | `m_rewardLimitedDropBoxIds2` |  |
| +0x98 | `std::vector<`<br>`unsigned>` | `m_rewardDropBoxIds` | both lists |
| +0xb0 | `unsigned` | `m_seasonRankRewardID` |  |
| +0xb4 | `int` | `m_scoreBonusId` |  |
| +0xb8 | `unsigned` | `m_extraRewardTicketTableID` |  |
| +0xbc | `unsigned` | `m_extraRewardTicketBaseCount` |  |
| +0xc0 | `unsigned` | `m_lobbyFieldID` |  |
| +0xc8 | `ATL::CAtlArray<`<br>`unsigned>` | `m_fieldIDs` |  |
| +0xe8 | `int` | `m_durationSeconds` |  |
| +0xec | `bool` | `m_isExpireTimeOut` |  |
| +0xf0 | `DungeonTimerType` | `m_timerType` |  |
| +0xf4 | `unsigned` | `m_minUserCount` |  |
| +0xf8 | `unsigned` | `m_maxUserCount` |  |
| +0xfc | `unsigned` | `m_gearScore` |  |
| +0x100 | `int` | `m_limitAchieveID` |  |
| +0x104 | `unsigned short` | `m_limitPlayerLevel` |  |
| +0x106 | `Unk_PartyBits` | `m_limitDayOfWeeks` |  |
| +0x107 | `bool` | `m_limitVIP` |  |
| +0x108 | `bool` | `m_isLimitTime` |  |
| +0x109 | `bool` | `m_limitMesoRevival` |  |
| +0x10a | `bool` | `m_limitMeratRevival` |  |
| +0x10b | `bool` | `m_limitRecommendWeapon` |  |
| +0x110 | `std::vector<`<br>`unsigned>` | `m_limitClearDungeon` |  |
| +0x128 | `std::vector<`<br>`unsigned>` | `m_limitAdditionalEffects` |  |
| +0x140 | `unsigned` | `m_defaultRevivalLimitCount` |  |
| +0x148 | `CString` | `m_dungeonBanner` |  |
| +0x150 | `CString` | `m_bossIcon` |  |
| +0x158 | `int` | `m_isTimeUp` |  |
| +0x15c | `bool` | `m_isUseBossIcon` |  |
| +0x160 | `DungeonBossRankingType` | `m_bossRankingType` |  |
| +0x164 | `unsigned` | `m_bossRanking` |  |
| +0x168 | `CStringW` | `m_openPeriodTag` |  |
| +0x170 | `CMsTime` | `m_openPeriodDate` |  |
| +0x180 | `bool` | `m_isRandomField` |  |
| +0x181 | `bool` | `m_isPartyOnly` |  |
| +0x182 | `bool` | `m_isChangeMaxUser` |  |
| +0x184 | `unsigned` | `m_playerCountFactorID` |  |
| +0x188 | `int` | `m_customMonsterLevel` |  |
| +0x18c | `bool` | `m_chaosDamageMeter` |  |
| +0x18d | `bool` | `m_isMoveOutToBackupField` |  |
| +0x190 | `int` | `m_dungeonHelperRequireClearCount` |  |
| +0x198 | `std::vector<`<br>`unsigned>` | `m_findHelperRewardDropBoxIds` |  |
| +0x1b0 | `bool` | `m_isUseRandomMatch` |  |
| +0x1b1 | `bool` | `m_isDisableRandomMatch` |  |
| +0x1b2 | `bool` | `m_isLeaveAfterCloseReward` |  |
| +0x1b8 | `std::vector<`<br>`unsigned>` | `m_partyMissions` |  |
| +0x1d0 | `std::vector<`<br>`unsigned>` | `m_userMissions` |  |
| +0x1e8 | `unsigned` | `m_rankTableID` |  |
| +0x1ec | `unsigned` | `m_representID` |  |
| +0x1f0 | `unsigned` | `m_dungeonScaleStatID` |  |
| +0x1f8 | `DungeonRoundGroup*` | `m_pRoundGroup` | linked by the table |
| +0x200 | `DungeonRewardCoupon*` | `m_pCoupon` | linked by the table |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~DungeonRoom` | `0x14031d220` | `virtual ~DungeonRoom()` |

### Vftable `0x142d289e8` · subobject +0x0 · 1 slots

COL `0x14322cc98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140336320` | `DungeonRoom::~DungeonRoom` | yes |

Vftable symbol(s): `??_7DungeonRoom@@6B@`

## DungeonRoomLess

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/dungeonroom.h:297` · status stub

flags: size-unknown

## DungeonRoomTable

**class** · size 0x108 (pin) · bases `TSingleton<DungeonRoomTable>`, `CValidData<DungeonRoomTable>` (source) · vftable `0x142d28ab0` (base subobject) · source `src/ms2/commonfiles/dungeonroom.h:325` · status partial

RTTI `DungeonRoomTable` · TD `0x143a57058` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // RTTI DungeonRoomTable, 0x108 bytes: TSingleton at +0 (vftable 0x142d28ab0), CValidData at +8 (0x142d28ac0).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`DungeonRoomTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`DungeonRoomTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` | DAT_143aad200 |
| +0x10 | `std::map<unsigned,`<br>`DungeonRoomPtr>` | `m_rooms` | by room id |
| +0x20 | `std::vector<`<br>`DungeonRoomPtr>` | `m_roomList` | load order |
| +0x38 | `std::map<`<br>`DungeonGroupType,`<br>`DungeonRoomSet>` | `m_roomsByGroup` | by group type |
| +0x48 | `std::map<unsigned,`<br>`MS2Ptr<`<br>`DungeonRewardCoupon> >` | `m_coupons` |  |
| +0x58 | `std::map<unsigned,`<br>`MS2Ptr<`<br>`DungeonRankRewardBase>`<br>`>` | `m_rankRewards` |  |
| +0x68 | `std::map<unsigned,`<br>`MS2Ptr<`<br>`DungeonRoundGroup> >` | `m_roundGroups` |  |
| +0x78 | `std::vector<MS2Ptr<`<br>`DungeonSeason> >` | `m_seasons` |  |
| +0x90 | `std::map<unsigned,`<br>`DungeonRankRequire>` | `m_rankRequires` | by rank table id |
| +0xa0 | `std::vector<MS2Ptr<`<br>`DungeonUnitedWeeklyReward>`<br>`>` | `m_unitedWeeklyRewards` |  |
| +0xb8 | `DungeonRoomSet` | `m_matchRooms` | group types 1 and 2 |
| +0xc8 | `DungeonRoomSet` | `m_allRooms` |  |
| +0xd8 | `CMsTime` | `m_startDate` | ReverseRaidConfig |
| +0xe8 | `int` | `m_periodDays` |  |
| +0xf0 | `std::vector<`<br>`unsigned>` | `m_reverseRaidRooms` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~DungeonRoomTable` | `0x14031f770` | `virtual`<br>`~DungeonRoomTable()` |

### Vftable `0x142d28ab0` · subobject +0x0 · 1 slots

COL `0x14322cfc0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140336360` | `DungeonRoomTable::~DungeonRoomTable` | yes |

### Vftable `0x142d28ac0` · subobject +0x8 · 1 slots

COL `0x14322d110` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140335f4c` | `DungeonRoomTable::~DungeonRoomTable` | yes |

Vftable symbol(s): `??_7DungeonRoomTable@@6B?$TSingleton@VDungeonRoomTable@@@@@`, `??_7DungeonRoomTable@@6B?$CValidData@VDungeonRoomTable@@@@@`

*Other unit-local views:* `src/ms2/placeholder/dungeonroomtable.h:11`

## DungeonRoundData

**class** · size 0x20 (pin) · bases `CPtred` (source) · vftable `0x142d28a70` · source `src/ms2/commonfiles/dungeonroom.h:268` · status full

RTTI `DungeonRoundData` · TD `0x143a571d0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI DungeonRoundData, 0x20 bytes.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_rewardID` |  |
| +0x1c | `unsigned` | `m_gearScore` |  |

### Vftable `0x142d28a70` · subobject +0x0 · 1 slots

COL `0x14322cf40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403363a0` | `DungeonRoundData::~DungeonRoundData` | - |

Vftable symbol(s): `??_7DungeonRoundData@@6B@`

## DungeonRoundGroup

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142d28a80` · source `src/ms2/commonfiles/dungeonroom.h:280` · status full

RTTI `DungeonRoundGroup` · TD `0x143a570d8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI DungeonRoundGroup, 0x38 bytes (DungeonRoundData.xml).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_id` |  |
| +0x20 | `std::vector<MS2Ptr<DungeonRoundData> >` | `m_rounds` |  |

### Vftable `0x142d28a80` · subobject +0x0 · 1 slots

COL `0x14322cc18` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403363e0` | `DungeonRoundGroup::~DungeonRoundGroup` | - |

Vftable symbol(s): `??_7DungeonRoundGroup@@6B@`

## DungeonSeason

**class** · size 0x68 (pin) · bases `CPtred` (source) · vftable `0x142d28a50` · source `src/ms2/commonfiles/dungeonroom.h:234` · status partial

RTTI `DungeonSeason` · TD `0x143a57178` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI DungeonSeason, 0x68 bytes (DungeonSeason.xml).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `short` | `m_seasonID` |  |
| +0x20 | `TimeRange` | `m_period` |  |
| +0x40 | `unsigned` | `m_maxSeasonScore` |  |
| +0x44 | `int` | `m_systemMailID` |  |
| +0x48 | `int` | `m_dayOfWeeks` |  |
| +0x50 | `std::vector<MS2Ptr<`<br>`DungeonSeasonItemGift>`<br>`>` | `m_rewards` | descending require<br>score |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~DungeonSeason` | `0x14031ed50` | `virtual ~DungeonSeason()` |

### Vftable `0x142d28a50` · subobject +0x0 · 1 slots

COL `0x14322ce40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140336420` | `DungeonSeason::~DungeonSeason` | yes |

Vftable symbol(s): `??_7DungeonSeason@@6B@`

## DungeonSeasonItemGift

**struct** · size 0x38 (pin) · bases `ItemGift` (source) · vftable `0x142d289f8` (base subobject) · source `src/ms2/commonfiles/dungeonroom.h:211` · status partial

RTTI `DungeonSeasonItemGift` · TD `0x143a57128` · 2 RTTI vftables, 9 slots · flags: vtable-base-only, rtti-vftables

> // RTTI DungeonSeasonItemGift, 0x38 bytes: a season reward with the score it needs.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ItemGift` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `ItemEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `ItemAble` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `unsigned` | `m_requireScore` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 4 | own | `vfunc_4` | `0x14031e9a0` | `virtual void vfunc_4(`<br>`Unk_140165cf0* pElem)` |

### Vftable `0x142d289f8` · subobject +0x0 · 5 slots

COL `0x14322cd18` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140336460` | `DungeonSeasonItemGift::`<br>`~DungeonSeasonItemGift` | - |
| 1 | `0x14026ad60` | `ItemEntity::vfunc_1` | yes |
| 2 | `0x14026ae40` | `ItemEntity::vfunc_2` | yes |
| 3 | `0x1405b3930` | `ItemGift::ValidateItem` | yes |
| 4 | `0x14031e9a0` | `DungeonSeasonItemGift::vfunc_4` | yes |

### Vftable `0x142d28a28` · subobject +0x18 · 4 slots

COL `0x14322ce18` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14026af70` | `ItemEntity::vfunc_o18_0` | yes |
| 1 | `0x1405b3ab0` | `ItemGift::vfunc_o18_1` | yes |
| 2 | `0x14026afb0` | `ItemEntity::vfunc_o18_2` | yes |
| 3 | `0x14026afd0` | `ItemEntity::vfunc_o18_3` | yes |

Vftable symbol(s): `??_7DungeonSeasonItemGift@@6BCPtred@@@`, `??_7DungeonSeasonItemGift@@6BItemAble@@@`

## DungeonUnitedWeeklyReward

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142d28a60` · source `src/ms2/commonfiles/dungeonroom.h:253` · status partial

RTTI `DungeonUnitedWeeklyReward` · TD `0x143a571a0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI DungeonUnitedWeeklyReward, 0x28 bytes (DungeonConfig.xml UnitedWeeklyReward).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_rewardCount` |  |
| +0x1c | `unsigned` | `m_rewardID` |  |
| +0x20 | `int` | `m_uiPosX` |  |
| +0x24 | `bool` | `m_uiShowBg` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~DungeonUnitedWeeklyReward` | `0x14031f1a0` | `virtual`<br>`~DungeonUnitedWeeklyReward(`<br>`)` |

### Vftable `0x142d28a60` · subobject +0x0 · 1 slots

COL `0x14322cec0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403364a0` | `DungeonUnitedWeeklyReward::`<br>`~DungeonUnitedWeeklyReward` | yes |

Vftable symbol(s): `??_7DungeonUnitedWeeklyReward@@6B@`

## EaseInCalculator

**class** · size unknown · bases `IDistanceCalculator` (source) · vftable `0x142d175b8` · source `src/ms2/commonfiles/commonutil.cpp:152` · status partial

RTTI `EaseInCalculator` · TD `0x143a55978` · 1 RTTI vftables, 1 slots · flags: unit-local-view, size-unknown, no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `IDistanceCalculator` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual float vfunc_0(float fDelta,`<br>`float fTime, float fDuration, float`<br>`fDistance)` |

### Vftable `0x142d175b8` · subobject +0x0 · 1 slots

COL `0x143229e40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140292240` | `EaseInCalculator::vfunc_0` | yes |

Vftable symbol(s): `??_7EaseInCalculator@@6B@`

## EaseOutCalculator

**class** · size unknown · bases `IDistanceCalculator` (source) · vftable `0x142d175a8` · source `src/ms2/commonfiles/commonutil.cpp:145` · status partial

RTTI `EaseOutCalculator` · TD `0x143a55950` · 1 RTTI vftables, 1 slots · flags: unit-local-view, size-unknown, no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `IDistanceCalculator` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual float vfunc_0(float fDelta,`<br>`float fTime, float fDuration, float`<br>`fDistance)` |

### Vftable `0x142d175a8` · subobject +0x0 · 1 slots

COL `0x143229dc0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140292150` | `EaseOutCalculator::vfunc_0` | yes |

Vftable symbol(s): `??_7EaseOutCalculator@@6B@`

## EnchantRateEventContext

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142d41508` · source `src/ms2/commonfiles/gameevent.h:260` · status full

RTTI `EnchantRateEventContext` · TD `0x143a59d00` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nEventId` |  |
| - | `int` | `m_1c` | m_68 |
| - | `int` | `m_20` | m_70 |

### Vftable `0x142d41508` · subobject +0x0 · 1 slots

COL `0x143232990` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403e9a50` | `EnchantRateEventContext::`<br>`~EnchantRateEventContext` | - |

Vftable symbol(s): `??_7EnchantRateEventContext@@6B@`

## EpicRestartContext

**class** · size 0x80 (pin) · bases `CPtred` (source) · vftable `0x142d4dea8` · source `src/ms2/commonfiles/gamerule.h:117` · status full

RTTI `EpicRestartContext` · TD `0x143a5c1f0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_18` | event id |
| +0x20 | `__int64` | `m_20` | end time |
| +0x28 | `std::set<unsigned>` | `m_28` |  |
| +0x38 | `ATL::CAtlArray<Unk_EpicRestartRange>` | `m_38` |  |
| +0x58 | `ATL::CAtlArray<unsigned>` | `m_58` |  |
| +0x78 | `int` | `m_78` |  |
| +0x7c | `int` | `m_7c` |  |

### Vftable `0x142d4dea8` · subobject +0x0 · 1 slots

COL `0x143238e68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14049f6b0` | `EpicRestartContext::~EpicRestartContext` | - |

Vftable symbol(s): `??_7EpicRestartContext@@6B@`

## EventQuestContext

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142d414c8` · source `src/ms2/commonfiles/gameevent.h:269` · status full

RTTI `EventQuestContext` · TD `0x143a5b338` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CStringW` | `m_strTag` | GameEventQuestTag's tag |
| +0x20 | `__int64` | `m_beginTime` |  |
| +0x28 | `__int64` | `m_endTime` |  |
| +0x30 | `__int64` | `m_newCharacterTime` | the begin time for "IsNewCharacter"<br>tags, else 0 |

### Vftable `0x142d414c8` · subobject +0x0 · 1 slots

COL `0x1432369a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403e9a90` | `EventQuestContext::~EventQuestContext` | - |

Vftable symbol(s): `??_7EventQuestContext@@6B@`

## EventShopNpcContext

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142d44240` · source `src/ms2/commonfiles/gameeventcontext.h:426` · status full

RTTI `EventShopNpcContext` · TD `0x143a5b8f8` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_18` |  |
| - | `int` | `m_1c` |  |
| - | `int` | `m_20` |  |
| - | `int` | `m_24` |  |

### Vftable `0x142d44240` · subobject +0x0 · 1 slots

COL `0x1432378d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140411d00` | `EventShopNpcContext::~EventShopNpcContext` | - |

Vftable symbol(s): `??_7EventShopNpcContext@@6B@`

## EventStruct::DTReward

**class** · size 0x48 (pin) · bases `CPtred` (source) · namespace `EventStruct` · vftable `0x142da3808` · source `src/ms2/commonfiles/usereventcontext.h:10` · status full

RTTI `DTReward` · TD `0x143a67550` · 1 RTTI vftables, 1 slots · flags: assumed-names, no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

### Vftable `0x142da3808` · subobject +0x0 · 1 slots

COL `0x143250e58` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1408d62f0` | `DTReward::EventStruct::~EventStruct` | - |

Vftable symbol(s): `??_7DTReward@EventStruct@@6B@`

## EventTimeLimitDungeonContext

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142d44150` · source `src/ms2/commonfiles/gameevent.h:1978` · status full

RTTI `EventTimeLimitDungeonContext` · TD `0x143a5b688` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_eventId` |  |
| +0x1c | `unsigned` | `m_dungeonId` | "dungeonID" |
| +0x20 | `Unk_DayTimeRange` | `m_rangeTime` | "rangeTime" |

### Vftable `0x142d44150` · subobject +0x0 · 1 slots

COL `0x143237148` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140411d40` | `EventTimeLimitDungeonContext::`<br>`~EventTimeLimitDungeonContext` | - |

Vftable symbol(s): `??_7EventTimeLimitDungeonContext@@6B@`

## Exception

**class** · size 0x10 (pin) · vftable `0x142d30650` · source `src/ms2/commonfiles/mentor.cpp:25` · status full

RTTI `name` · flags: unit-local-view, vtable-slots-unknown, offsets-incomplete

> // Exception RTTI name comes from the executable's throw metadata.

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `code` |  |
| - | `CString` | `message` |  |

Vftable symbol(s): `??_7Exception@CryptoPP@@6B@`

*Other unit-local views:* `src/ms2/placeholder/exception.h:6`

## ExtendAreaInfo

**struct** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142d707e8` · source `src/ms2/commonfiles/masteryinteriortable.h:34` · status full

RTTI `ExtendAreaInfo` · TD `0x143a60760` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_nArea` | "area" |
| - | `__int64` | `m_nPrice` | "price" |
| - | `int` | `m_nWidth` | "value" "w,l" |
| - | `int` | `m_nLength` |  |

### Vftable `0x142d707e8` · subobject +0x0 · 1 slots

COL `0x143241db8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140664f50` | `ExtendAreaInfo::~ExtendAreaInfo` | - |

Vftable symbol(s): `??_7ExtendAreaInfo@@6B@`

## ExtendHeightInfo

**struct** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142d707d8` · source `src/ms2/commonfiles/masteryinteriortable.h:25` · status full

RTTI `ExtendHeightInfo` · TD `0x143a60738` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_nHeight` | "height" |
| - | `__int64` | `m_nPrice` | "price" |

### Vftable `0x142d707d8` · subobject +0x0 · 1 slots

COL `0x143241d38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140664f90` | `ExtendHeightInfo::~ExtendHeightInfo` | - |

Vftable symbol(s): `??_7ExtendHeightInfo@@6B@`

## FestivalContext

**class** · size 0x40 (pin) · bases `CPtred` (source) · vftable `0x142d441e0` · source `src/ms2/commonfiles/gameeventcontext.h:272` · status full

RTTI `FestivalContext` · TD `0x143a5b7f0` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_18` | the event's m_68 number (a byte on the wire) |
| - | `int` | `m_1c` | the event's m_70 number (a byte on the wire) |
| +0x20 | `CMsTime` | `m_beginTime` |  |
| +0x30 | `CMsTime` | `m_endTime` |  |

### Vftable `0x142d441e0` · subobject +0x0 · 1 slots

COL `0x1432375d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140411d80` | `FestivalContext::~FestivalContext` | - |

Vftable symbol(s): `??_7FestivalContext@@6B@`

## FieldEffectContext

**class** · size 0x40 (pin) · bases `CPtred` (source) · vftable `0x142d441f0` · source `src/ms2/commonfiles/gameeventcontext.h:282` · status full

RTTI `FieldEffectContext` · TD `0x143a5b818` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `ATL::CAtlArray<unsigned>` | `m_fieldIds` |  |
| +0x38 | `CStringW` | `m_effect` |  |

### Vftable `0x142d441f0` · subobject +0x0 · 1 slots

COL `0x143237650` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140411dc0` | `FieldEffectContext::~FieldEffectContext` | - |

Vftable symbol(s): `??_7FieldEffectContext@@6B@`

## FieldProperty

**class** · size 0x18 (pin) · bases `CPtred` (source) · vftable `0x142d2f3f8` · source `src/ms2/commonfiles/fieldproperty.h:20` · status partial

RTTI `FieldProperty` · TD `0x143a57a30` · 1 RTTI vftables, 6 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x140380880` | `virtual void vfunc_1(Unk_PktOut*`<br>`out)` |
| 2 | own | `vfunc_2` | `0x1403808a0` | `virtual void vfunc_2(Unk_PktIn*`<br>`in)` |
| 3 | own | `vfunc_3` | - | `virtual int vfunc_3() = 0` |
| 4 | own | `vfunc_4` | `0x1403808c0` | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | `0x1403808d0` | `virtual void vfunc_5()` |

### Vftable `0x142d2f3f8` · subobject +0x0 · 6 slots

COL `0x14322e618` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140381de0` | `FieldProperty::~FieldProperty` | - |
| 1 | `0x140380880` | `FieldProperty::vfunc_1` | yes |
| 2 | `0x1403808a0` | `FieldProperty::vfunc_2` | yes |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 4 | `0x1403808c0` | `FieldProperty::vfunc_4` | yes |
| 5 | `0x1403808d0` | `FieldProperty::vfunc_5` | yes |

Vftable symbol(s): `??_7FieldProperty@@6B@`

## FieldPropertyAmbientLight

**class** · size 0x20 (pin) · bases `FieldProperty` (source) · vftable `0x142d2f5b8` · source `src/ms2/commonfiles/fieldproperty.h:116` · status partial

RTTI `FieldPropertyAmbientLight` · TD `0x143a57bb0` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FieldProperty` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `Unk_Rgb3b` | `m_color` |  |
| +0x1b | `bool` | `m_bFlag` |  |
| +0x1c | `float` | `m_fValue` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1(Unk_PktOut* out)` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2(Unk_PktIn* in)` |
| 8 | own | `vfunc_3` | - | `virtual int vfunc_3()` |

### Vftable `0x142d2f5b8` · subobject +0x0 · 6 slots

COL `0x14322ea50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140381e20` | `FieldPropertyAmbientLight::`<br>`~FieldPropertyAmbientLight` | - |
| 1 | `0x140381600` | `FieldPropertyAmbientLight::vfunc_1` | yes |
| 2 | `0x140381670` | `FieldPropertyAmbientLight::vfunc_2` | yes |
| 3 | `0x1403816f0` | `FieldPropertyAmbientLight::vfunc_3` | yes |
| 4 | `0x1403808c0` | `FieldProperty::vfunc_4` | yes |
| 5 | `0x1403808d0` | `FieldProperty::vfunc_5` | yes |

Vftable symbol(s): `??_7FieldPropertyAmbientLight@@6B@`

## FieldPropertyDirectionalLight

**class** · size 0x28 (pin) · bases `FieldProperty` (source) · vftable `0x142d2f5f0` · source `src/ms2/commonfiles/fieldproperty.h:130` · status partial

RTTI `FieldPropertyDirectionalLight` · TD `0x143a57be0` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FieldProperty` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `Unk_Rgb3b` | `m_color1` |  |
| +0x1b | `Unk_Rgb3b` | `m_color2` |  |
| +0x1e | `bool` | `m_bFlag` |  |
| +0x20 | `float` | `m_fValue` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1(Unk_PktOut* out)` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2(Unk_PktIn* in)` |
| 9 | own | `vfunc_3` | - | `virtual int vfunc_3()` |

### Vftable `0x142d2f5f0` · subobject +0x0 · 6 slots

COL `0x14322ead8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140381e60` | `FieldPropertyDirectionalLight::`<br>`~FieldPropertyDirectionalLight` | - |
| 1 | `0x140381860` | `FieldPropertyDirectionalLight::vfunc_1` | yes |
| 2 | `0x1403818e0` | `FieldPropertyDirectionalLight::vfunc_2` | yes |
| 3 | `0x140381970` | `FieldPropertyDirectionalLight::vfunc_3` | yes |
| 4 | `0x1403808c0` | `FieldProperty::vfunc_4` | yes |
| 5 | `0x1403808d0` | `FieldProperty::vfunc_5` | yes |

Vftable symbol(s): `??_7FieldPropertyDirectionalLight@@6B@`

## FieldPropertyEnableLocalCamera

**class** · size 0x20 (pin) · bases `FieldProperty` (source) · vftable `0x142d2f628` · source `src/ms2/commonfiles/fieldproperty.h:145` · status partial

RTTI `FieldPropertyEnableLocalCamera` · TD `0x143a57c18` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FieldProperty` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `bool` | `m_b` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1(Unk_PktOut* out)` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2(Unk_PktIn* in)` |
| 10 | own | `vfunc_3` | - | `virtual int vfunc_3()` |

### Vftable `0x142d2f628` · subobject +0x0 · 6 slots

COL `0x14322eb60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140381ea0` | `FieldPropertyEnableLocalCamera::`<br>`~FieldPropertyEnableLocalCamera` | - |
| 1 | `0x140381a60` | `FieldPropertyEnableLocalCamera::vfunc_1` | yes |
| 2 | `0x140381aa0` | `FieldPropertyEnableLocalCamera::vfunc_2` | yes |
| 3 | `0x140381af0` | `FieldPropertyEnableLocalCamera::vfunc_3` | yes |
| 4 | `0x1403808c0` | `FieldProperty::vfunc_4` | yes |
| 5 | `0x1403808d0` | `FieldProperty::vfunc_5` | yes |

Vftable symbol(s): `??_7FieldPropertyEnableLocalCamera@@6B@`

## FieldPropertyGravity

**class** · size 0x20 (pin) · bases `FieldProperty` (source) · vftable `0x142d2f430` · source `src/ms2/commonfiles/fieldproperty.h:32` · status partial

RTTI `FieldPropertyGravity` · TD `0x143a57a58` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FieldProperty` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `float` | `m_fGravity` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1(Unk_PktOut* out)` |
| 1 | own | `vfunc_3` | - | `virtual int vfunc_3()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2(Unk_PktIn* in)` |

### Vftable `0x142d2f430` · subobject +0x0 · 6 slots

COL `0x14322e698` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140381ee0` | `FieldPropertyGravity::~FieldPropertyGravity` | - |
| 1 | `0x140380970` | `FieldPropertyGravity::vfunc_1` | yes |
| 2 | `0x1403809b0` | `FieldPropertyGravity::vfunc_2` | yes |
| 3 | `0x140380a00` | `FieldPropertyGravity::vfunc_3` | yes |
| 4 | `0x1403808c0` | `FieldProperty::vfunc_4` | yes |
| 5 | `0x1403808d0` | `FieldProperty::vfunc_5` | yes |

Vftable symbol(s): `??_7FieldPropertyGravity@@6B@`

## FieldPropertyHideMyPC

**class** · size 0x18 (pin) · bases `FieldProperty` (source) · vftable `0x142d2f4a0` · source `src/ms2/commonfiles/fieldproperty.h:57` · status partial

RTTI `FieldPropertyHideMyPC` · TD `0x143a57ab8` · 1 RTTI vftables, 6 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FieldProperty` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1(Unk_PktOut* out)` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2(Unk_PktIn* in)` |
| 3 | own | `vfunc_3` | - | `virtual int vfunc_3()` |

### Vftable `0x142d2f4a0` · subobject +0x0 · 6 slots

COL `0x14322e7a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140381f20` | `FieldPropertyHideMyPC::`<br>`~FieldPropertyHideMyPC` | - |
| 1 | `0x140380be0` | `FieldPropertyHideMyPC::vfunc_1` | yes |
| 2 | `0x140380c10` | `FieldPropertyHideMyPC::vfunc_2` | yes |
| 3 | `0x140380c40` | `FieldPropertyHideMyPC::vfunc_3` | yes |
| 4 | `0x1403808c0` | `FieldProperty::vfunc_4` | yes |
| 5 | `0x1403808d0` | `FieldProperty::vfunc_5` | yes |

Vftable symbol(s): `??_7FieldPropertyHideMyPC@@6B@`

## FieldPropertyLockMyPC

**class** · size 0x18 (pin) · bases `FieldProperty` (source) · vftable `0x142d2f4d8` · source `src/ms2/commonfiles/fieldproperty.h:67` · status partial

RTTI `FieldPropertyLockMyPC` · TD `0x143a57ae8` · 1 RTTI vftables, 6 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FieldProperty` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1(Unk_PktOut* out)` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2(Unk_PktIn* in)` |
| 4 | own | `vfunc_3` | - | `virtual int vfunc_3()` |

### Vftable `0x142d2f4d8` · subobject +0x0 · 6 slots

COL `0x14322e830` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140381f60` | `FieldPropertyLockMyPC::`<br>`~FieldPropertyLockMyPC` | - |
| 1 | `0x140380ca0` | `FieldPropertyLockMyPC::vfunc_1` | yes |
| 2 | `0x140380cd0` | `FieldPropertyLockMyPC::vfunc_2` | yes |
| 3 | `0x140380d00` | `FieldPropertyLockMyPC::vfunc_3` | yes |
| 4 | `0x1403808c0` | `FieldProperty::vfunc_4` | yes |
| 5 | `0x1403808d0` | `FieldProperty::vfunc_5` | yes |

Vftable symbol(s): `??_7FieldPropertyLockMyPC@@6B@`

## FieldPropertyMusicConcert

**class** · size 0x28 (pin) · bases `FieldProperty` (source) · vftable `0x142d2f468` · source `src/ms2/commonfiles/fieldproperty.h:44` · status partial

RTTI `FieldPropertyMusicConcert` · TD `0x143a57a88` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FieldProperty` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_i64` |  |
| +0x20 | `int` | `m_n` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1(Unk_PktOut* out)` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2(Unk_PktIn* in)` |
| 2 | own | `vfunc_3` | - | `virtual int vfunc_3()` |

### Vftable `0x142d2f468` · subobject +0x0 · 6 slots

COL `0x14322e720` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140381fa0` | `FieldPropertyMusicConcert::`<br>`~FieldPropertyMusicConcert` | - |
| 1 | `0x140380ad0` | `FieldPropertyMusicConcert::vfunc_1` | yes |
| 2 | `0x140380b20` | `FieldPropertyMusicConcert::vfunc_2` | yes |
| 3 | `0x140380b80` | `FieldPropertyMusicConcert::vfunc_3` | yes |
| 4 | `0x1403808c0` | `FieldProperty::vfunc_4` | yes |
| 5 | `0x1403808d0` | `FieldProperty::vfunc_5` | yes |

Vftable symbol(s): `??_7FieldPropertyMusicConcert@@6B@`

## FieldPropertyPhotoStudio

**class** · size 0x20 (pin) · bases `FieldProperty` (source) · vftable `0x142d2f660` · source `src/ms2/commonfiles/fieldproperty.h:157` · status partial

RTTI `FieldPropertyPhotoStudio` · TD `0x143a57c50` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FieldProperty` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `bool` | `m_b` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1(Unk_PktOut* out)` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2(Unk_PktIn* in)` |
| 11 | own | `vfunc_3` | - | `virtual int vfunc_3()` |

### Vftable `0x142d2f660` · subobject +0x0 · 6 slots

COL `0x14322ebe8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140381fe0` | `FieldPropertyPhotoStudio::`<br>`~FieldPropertyPhotoStudio` | - |
| 1 | `0x140381ba0` | `FieldPropertyPhotoStudio::vfunc_1` | yes |
| 2 | `0x140381be0` | `FieldPropertyPhotoStudio::vfunc_2` | yes |
| 3 | `0x140381c30` | `FieldPropertyPhotoStudio::vfunc_3` | yes |
| 4 | `0x1403808c0` | `FieldProperty::vfunc_4` | yes |
| 5 | `0x1403808d0` | `FieldProperty::vfunc_5` | yes |

Vftable symbol(s): `??_7FieldPropertyPhotoStudio@@6B@`

## FieldPropertySightRange

**class** · size 0x30 (pin) · bases `FieldProperty` (source) · vftable `0x142d2f548` · source `src/ms2/commonfiles/fieldproperty.h:90` · status partial

RTTI `FieldPropertySightRange` · TD `0x143a57b50` · 1 RTTI vftables, 6 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FieldProperty` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float m_f18, m_f1c, m_f20,` | `m_f24` |  |
| - | `unsigned char m_b28, m_b29,` | `m_b2a` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1(Unk_PktOut* out)` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2(Unk_PktIn* in)` |
| 6 | own | `vfunc_3` | - | `virtual int vfunc_3()` |

### Vftable `0x142d2f548` · subobject +0x0 · 6 slots

COL `0x14322e940` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140382020` | `FieldPropertySightRange::`<br>`~FieldPropertySightRange` | - |
| 1 | `0x1403810e0` | `FieldPropertySightRange::vfunc_1` | yes |
| 2 | `0x1403811a0` | `FieldPropertySightRange::vfunc_2` | yes |
| 3 | `0x140381280` | `FieldPropertySightRange::vfunc_3` | yes |
| 4 | `0x1403808c0` | `FieldProperty::vfunc_4` | yes |
| 5 | `0x1403808d0` | `FieldProperty::vfunc_5` | yes |

Vftable symbol(s): `??_7FieldPropertySightRange@@6B@`

## FieldPropertyUserTagSymbol

**class** · size 0x28 (pin) · bases `FieldProperty` (source) · vftable `0x142d2f510` · source `src/ms2/commonfiles/fieldproperty.h:77` · status partial

RTTI `FieldPropertyUserTagSymbol` · TD `0x143a57b18` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FieldProperty` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CStringW` | `m_strA` |  |
| +0x20 | `CStringW` | `m_strB` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1(Unk_PktOut* out)` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2(Unk_PktIn* in)` |
| 5 | own | `vfunc_3` | - | `virtual int vfunc_3()` |

### Vftable `0x142d2f510` · subobject +0x0 · 6 slots

COL `0x14322e8b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140382060` | `FieldPropertyUserTagSymbol::`<br>`~FieldPropertyUserTagSymbol` | - |
| 1 | `0x140380e10` | `FieldPropertyUserTagSymbol::vfunc_1` | yes |
| 2 | `0x140380e70` | `FieldPropertyUserTagSymbol::vfunc_2` | yes |
| 3 | `0x140380ed0` | `FieldPropertyUserTagSymbol::vfunc_3` | yes |
| 4 | `0x1403808c0` | `FieldProperty::vfunc_4` | yes |
| 5 | `0x1403808d0` | `FieldProperty::vfunc_5` | yes |

Vftable symbol(s): `??_7FieldPropertyUserTagSymbol@@6B@`

## FieldPropertyWeather

**class** · size 0x20 (pin) · bases `FieldProperty` (source) · vftable `0x142d2f580` · source `src/ms2/commonfiles/fieldproperty.h:104` · status partial

RTTI `FieldPropertyWeather` · TD `0x143a57b80` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FieldProperty` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nWeather` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1(Unk_PktOut* out)` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2(Unk_PktIn* in)` |
| 7 | own | `vfunc_3` | - | `virtual int vfunc_3()` |

### Vftable `0x142d2f580` · subobject +0x0 · 6 slots

COL `0x14322e9c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403820a0` | `FieldPropertyWeather::~FieldPropertyWeather` | - |
| 1 | `0x140381420` | `FieldPropertyWeather::vfunc_1` | yes |
| 2 | `0x140381470` | `FieldPropertyWeather::vfunc_2` | yes |
| 3 | `0x1403814d0` | `FieldPropertyWeather::vfunc_3` | yes |
| 4 | `0x1403808c0` | `FieldProperty::vfunc_4` | yes |
| 5 | `0x1403808d0` | `FieldProperty::vfunc_5` | yes |

Vftable symbol(s): `??_7FieldPropertyWeather@@6B@`

## FieldWarData

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142d2fd80` · source `src/ms2/commonfiles/fieldwardata.h:19` · status partial

RTTI `FieldWarData` · TD `0x143a57c80` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI FieldWarData, 0x38 bytes (one <fieldWar> element).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_fieldWarID` |  |
| +0x1c | `unsigned` | `m_fieldWarGroupID` |  |
| +0x20 | `unsigned` | `m_pickWeight` |  |
| +0x24 | `unsigned` | `m_fieldID` |  |
| +0x28 | `unsigned` | `m_rewardID` |  |
| +0x2c | `unsigned` | `m_uiFieldID` |  |
| +0x30 | `bool` | `m_isChangeMaxUser` |  |
| +0x34 | `unsigned` | `m_playerCountFactorID` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~FieldWarData` | `0x140382170` | `virtual ~FieldWarData()` |

### Vftable `0x142d2fd80` · subobject +0x0 · 1 slots

COL `0x14322ec70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403885c0` | `FieldWarData::~FieldWarData` | yes |

Vftable symbol(s): `??_7FieldWarData@@6B@`

## FieldWarDataTable

**class** · size 0x40 (pin) · bases `TSingleton<FieldWarDataTable>`, `CValidData<FieldWarDataTable>` (source) · vftable `0x142d2fdc0` (base subobject) · source `src/ms2/commonfiles/fieldwardata.h:63` · status partial

RTTI `FieldWarDataTable` · TD `0x143a57cd0` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // RTTI FieldWarDataTable, 0x40 bytes: TSingleton at +0, CValidData at +8.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`FieldWarDataTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`FieldWarDataTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` | DAT_143aaec58 |
| +0x10 | `std::map<unsigned, MS2Ptr<`<br>`FieldWarData> >` | `m_byID` | by fieldWarID |
| +0x20 | `std::map<unsigned, MS2Ptr<`<br>`FieldWarGroup> >` | `m_groups` | by fieldWarGroupID |
| +0x30 | `std::map<unsigned, MS2Ptr<`<br>`FieldWarData> >` | `m_byFieldID` | by fieldID |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~FieldWarDataTable` | `0x140382650` | `virtual`<br>`~FieldWarDataTable()` |

### Vftable `0x142d2fdc0` · subobject +0x0 · 1 slots

COL `0x14322ed70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140388600` | `FieldWarDataTable::~FieldWarDataTable` | yes |

### Vftable `0x142d2fdd0` · subobject +0x8 · 1 slots

COL `0x14322eec0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140388468` | `FieldWarDataTable::~FieldWarDataTable` | yes |

Vftable symbol(s): `??_7FieldWarDataTable@@6B?$TSingleton@VFieldWarDataTable@@@@@`, `??_7FieldWarDataTable@@6B?$CValidData@VFieldWarDataTable@@@@@`

## FieldWarGroup

**class** · size 0x50 (pin) · bases `CPtred` (source) · vftable `0x142d2fd90` · source `src/ms2/commonfiles/fieldwardata.h:45` · status full

RTTI `FieldWarGroup` · TD `0x143a57ca8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI FieldWarGroup, 0x50 bytes: the entries of one group with the running sum of their pick weights.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_groupID` |  |
| +0x20 | `std::vector<unsigned>` | `m_weights` | running sums |
| +0x38 | `std::vector<MS2Ptr<FieldWarData> >` | `m_datas` |  |

### Vftable `0x142d2fd90` · subobject +0x0 · 1 slots

COL `0x14322ecf0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140388640` | `FieldWarGroup::~FieldWarGroup` | - |

Vftable symbol(s): `??_7FieldWarGroup@@6B@`

## GachaBoxData

**class** · size 0x60 (pin) · bases `CPtred` (source) · vftable `0x142d61df0` · source `src/ms2/commonfiles/itemgachaboxtable.h:17` · status full

RTTI `GachaBoxData` · TD `0x143a5e148` · 1 RTTI vftables, 1 slots · 1 recovered slots · flags: rtti-vftables

> // One box (<randomBox>). RTTI GachaBoxData, 0x60 bytes, base CPtred; vftable 0x142d61df0 (1 slot: dtor).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nRandomBoxID` | "randomBoxID" |
| +0x1c | `int` | `m_nRandomBoxGroup` | "randomBoxGroup" |
| +0x20 | `int` | `m_nSeason[4]` | "randomBoxSeasonKR", "...JP",<br>"...NA", "...CN" |
| +0x30 | `bool` | `m_bSeasonNumberOnIcon` | "seasonNumberOnIcon" (ctor:<br>byte 0) |
| +0x38 | `CMsTime` | `m_saleEndDate` | "saleEndDate" (ctor 0x1406c47a0<br>with 0) |
| +0x48 | `int` | `m_nUi` | attribute "ui" |
| +0x4c | `int` | `m_nIndividualDropBoxID` | "individualDropBoxID" |
| +0x50 | `int` | `m_nShopID` | "shopID" |
| +0x54 | `int` | `m_nCoinItemID` | "coinItemID" |
| +0x58 | `int` | `m_nCoinItemAmount` | "coinItemAmount" (ctor 1) |
| +0x5c | `int` | `m_nPaymentIconTag` | "paymentIconTag" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~GachaBoxData` | `0x14059ddc0` | `virtual ~GachaBoxData()` |

### Vftable `0x142d61df0` · subobject +0x0 · 1 slots

COL `0x14323d328` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405a1f50` | `GachaBoxData::~GachaBoxData` | yes |

Vftable symbol(s): `??_7GachaBoxData@@6B@`

## GalleryContext

**class** · size 0x78 (pin) · bases `CPtred` (source) · vftable `0x142d41538` · source `src/ms2/commonfiles/gameevent.h:280` · status full

RTTI `GalleryContext` · TD `0x143a59d30` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_eventId` |  |
| - | `int` | `m_pad_1c` |  |
| +0x20 | `ATL::CAtlArray<MS2Ptr<Card> >` | `m_cards` |  |
| +0x40 | `ATL::CAtlArray<ItemEntity>` | `m_items` |  |
| - | `int` | `m_60` |  |
| +0x68 | `__int64` | `m_endTime` |  |
| +0x70 | `CStringW` | `m_strTitle` |  |

### Vftable `0x142d41538` · subobject +0x0 · 1 slots

COL `0x143232a10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403e9ad0` | `GalleryContext::~GalleryContext` | - |

Vftable symbol(s): `??_7GalleryContext@@6B@`

*Nested types:* `Card`

## GameEvent

**class** · size 0xd0 (pin) · bases `ClassObject` (source) · vftable `0x142d22178` · source `src/ms2/commonfiles/gameevent.h:104` · status partial

RTTI `GameEvent` · TD `0x143a56678` · 1 RTTI vftables, 10 slots · flags: assumed-names, offsets-incomplete, rtti-vftables

> // Minimal GameEvent base (RTTI .?AVGameEvent@@; name assumed), recovered from the subclasses in gameeventlobbymap.cpp.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_id` |  |
| - | `char` | `m_pad_1c[4]` |  |
| +0x20 | `CStringW` | `m_20` |  |
| +0x28 | `CMsTime` | `m_28` | (written/read as a date by<br>the subclasses) |
| +0x38 | `CMsTime` | `m_38` |  |
| +0x48 | `CMsTime` | `m_48` |  |
| +0x58 | `CMsTime` | `m_58` |  |
| +0x68 | `CStringW` | `m_68` |  |
| +0x70 | `CStringW` | `m_70` |  |
| +0x78 | `CStringW` | `m_78` |  |
| +0x80 | `CStringW` | `m_80` |  |
| +0x88 | `int` | `m_88` |  |
| +0x8c | `Unk_PartyBits` | `m_flags` |  |
| +0x8d | `bool` | `m_bValid` |  |
| +0x90 | `CStringW` | `m_90` | "partTime" |
| +0x98 | `ATL::CAtlArray<`<br>`Unk_DayTimeRange>` | `m_98` | the parsed partTime ranges |
| +0xb8 | `CStringW` | `m_b8` | "dayOfWeek" |
| +0xc0 | `std::set<int>` | `m_c0` | the parsed days of the week<br>(1..7) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1401f8450` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | - | `virtual void OnStart() = 0` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2() = 0` |
| 3 | own | `vfunc_3` | `0x1402e2190` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1402e21d0` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6() = 0` |
| 7 | own | `vfunc_7` | `0x1402e2220` | `virtual void vfunc_7(MS2Ptr<`<br>`GameEvent> spPrev)` |
| 8 | own | `vfunc_8` | `0x1402e5510` | `virtual int vfunc_8()` |
| 9 | own | `vfunc_9` | `0x1402e2580` | `virtual bool vfunc_9(void*`<br>`other)` |

### Vftable `0x142d22178` · subobject +0x0 · 10 slots

COL `0x14322b7f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402e5180` | `GameEvent::~GameEvent` | - |
| 1 | `0x1401f8450` | `ClassObject::GetTypeName` | yes |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x1402e2190` | `GameEvent::vfunc_3` | yes |
| 4 | `0x1402e21d0` | `GameEvent::vfunc_4` | yes |
| 5 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 6 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEvent@@6B@`

## GameEventAdventureLevelBonusExpRate

**class** · size 0xd8 (pin) · bases `GameEvent` (source) · vftable `0x142d40ef8` · source `src/ms2/commonfiles/gameevent.h:302` · status partial

RTTI `GameEventAdventureLevelBonusExpRate` · TD `0x143a5af78` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_d0` | m_68: the bonus exp rate |
| - | `int` | `m_pad_d4` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403d1750` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403d18f0` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403d1810` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403d1840` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403d1890` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403d1930` | `virtual void vfunc_6()` |

### Vftable `0x142d40ef8` · subobject +0x0 · 10 slots

COL `0x143235f20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403e9b10` | `GameEventAdventureLevelBonusExpRate::`<br>`~GameEventAdventureLevelBonusExpRate` | - |
| 1 | `0x1403d1750` | `GameEventAdventureLevelBonusExpRate::`<br>`GetTypeName` | yes |
| 2 | `0x1403d1810` | `GameEventAdventureLevelBonusExpRate::`<br>`vfunc_2` | yes |
| 3 | `0x1403d1840` | `GameEventAdventureLevelBonusExpRate::`<br>`vfunc_3` | yes |
| 4 | `0x1403d1890` | `GameEventAdventureLevelBonusExpRate::`<br>`vfunc_4` | yes |
| 5 | `0x1403d18f0` | `GameEventAdventureLevelBonusExpRate::`<br>`OnStart` | yes |
| 6 | `0x1403d1930` | `GameEventAdventureLevelBonusExpRate::`<br>`vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventAdventureLevelBonusExpRate@@6B@`

## GameEventArcadeOpen

**class** · size 0xe8 (pin) · bases `GameEvent` (source) · vftable `0x142d41268` · source `src/ms2/commonfiles/gameevent.h:315` · status partial

RTTI `GameEventArcadeOpen` · TD `0x143a5b170` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `MS2Ptr<ArcadeOpenContext>` | `m_d0` |  |
| - | `bool` | `m_e0` | registered by OnStart |
| - | `char` | `m_pad_e1[7]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403d53b0` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403d57f0` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403d5490` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403d56e0` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403d5740` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403d5870` | `virtual void vfunc_6()` |

### Vftable `0x142d41268` · subobject +0x0 · 10 slots

COL `0x1432364c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403e9b50` | `GameEventArcadeOpen::~GameEventArcadeOpen` | - |
| 1 | `0x1403d53b0` | `GameEventArcadeOpen::GetTypeName` | yes |
| 2 | `0x1403d5490` | `GameEventArcadeOpen::vfunc_2` | yes |
| 3 | `0x1403d56e0` | `GameEventArcadeOpen::vfunc_3` | yes |
| 4 | `0x1403d5740` | `GameEventArcadeOpen::vfunc_4` | yes |
| 5 | `0x1403d57f0` | `GameEventArcadeOpen::OnStart` | yes |
| 6 | `0x1403d5870` | `GameEventArcadeOpen::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventArcadeOpen@@6B@`

## GameEventAttendGift

**class** · size 0x128 (pin) · bases `GameEvent` (source) · vftable `0x142d41810` · source `src/ms2/commonfiles/gameeventcontext.h:33` · status partial

RTTI `GameEventAttendGift` · TD `0x143a5b558` · 1 RTTI vftables, 11 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xd0 | `ATL::CAtlArray<MS2Ptr<ItemGift> >` | `m_gifts` |  |
| +0xf0 | `CStringW` | `m_strName` |  |
| +0xf8 | `CStringA` | `m_strDesc` |  |
| - | `int` | `m_i100` |  |
| - | `int` | `m_i104` |  |
| +0x108 | `__int64` | `m_i108` |  |
| - | `int` | `m_i110` |  |
| - | `int` | `m_i114` |  |
| - | `int` | `m_i118` |  |
| - | `int` | `m_i11c` |  |
| +0x120 | `int` | `m_i120` |  |
| - | `bool` | `m_b124` |  |
| +0x125 | `bool` | `m_b125` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | - | `virtual CStringW GetTypeName()` |
| 1 | own | `OnStart` | - | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3(Unk_GEOut*`<br>`out)` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4(Unk_GEIn* in)` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |

### Vftable `0x142d41810` · subobject +0x0 · 11 slots

COL `0x143236f28` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403fc190` | `GameEventAttendGift::~GameEventAttendGift` | - |
| 1 | `0x1403fb460` | `GameEventAttendGift::GetTypeName` | yes |
| 2 | `0x1403fb5e0` | `GameEventAttendGift::vfunc_2` | yes |
| 3 | `0x1403fb5f0` | `GameEventAttendGift::vfunc_3` | yes |
| 4 | `0x1403fb770` | `GameEventAttendGift::vfunc_4` | yes |
| 5 | `0x1403fb970` | `GameEventAttendGift::OnStart` | yes |
| 6 | `0x1403fb980` | `GameEventAttendGift::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |
| 10 | `0x1403fb990` | `GameEventAttendGift::vfunc_10` | yes |

Vftable symbol(s): `??_7GameEventAttendGift@@6B@`

## GameEventBattlePetSpawn

**class** · size 0xe0 (pin) · bases `GameEvent` (source) · vftable `0x142d409d0` · source `src/ms2/commonfiles/gameevent.h:329` · status partial

RTTI `GameEventBattlePetSpawn` · TD `0x143a5aca0` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_d0` | the spawn type (0 / 1) |
| - | `int` | `m_pad_d4` |  |
| - | `CStringW` | `m_d8` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403cc720` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403cc840` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403cc7f0` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403cc9c0` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403cca30` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403cc900` | `virtual void vfunc_6()` |

### Vftable `0x142d409d0` · subobject +0x0 · 10 slots

COL `0x1432356b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403e9b90` | `GameEventBattlePetSpawn::`<br>`~GameEventBattlePetSpawn` | - |
| 1 | `0x1403cc720` | `GameEventBattlePetSpawn::GetTypeName` | yes |
| 2 | `0x1403cc7f0` | `GameEventBattlePetSpawn::vfunc_2` | yes |
| 3 | `0x1403cc9c0` | `GameEventBattlePetSpawn::vfunc_3` | yes |
| 4 | `0x1403cca30` | `GameEventBattlePetSpawn::vfunc_4` | yes |
| 5 | `0x1403cc840` | `GameEventBattlePetSpawn::OnStart` | yes |
| 6 | `0x1403cc900` | `GameEventBattlePetSpawn::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventBattlePetSpawn@@6B@`

## GameEventBingoEvent

**class** · size 0xe0 (pin) · bases `GameEvent` (source) · vftable `0x142d412c0` · source `src/ms2/commonfiles/gameevent.h:343` · status partial

RTTI `GameEventBingoEvent` · TD `0x143a5b1a0` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `MS2Ptr<BingoContext>` | `m_d0` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403d5960` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403d5e30` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403d5a20` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403d5d10` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403d5d80` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403d5ea0` | `virtual void vfunc_6()` |

### Vftable `0x142d412c0` · subobject +0x0 · 10 slots

COL `0x143236550` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403e9bd0` | `GameEventBingoEvent::~GameEventBingoEvent` | - |
| 1 | `0x1403d5960` | `GameEventBingoEvent::GetTypeName` | yes |
| 2 | `0x1403d5a20` | `GameEventBingoEvent::vfunc_2` | yes |
| 3 | `0x1403d5d10` | `GameEventBingoEvent::vfunc_3` | yes |
| 4 | `0x1403d5d80` | `GameEventBingoEvent::vfunc_4` | yes |
| 5 | `0x1403d5e30` | `GameEventBingoEvent::OnStart` | yes |
| 6 | `0x1403d5ea0` | `GameEventBingoEvent::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventBingoEvent@@6B@`

## GameEventBlackMarketFeeDiscount

**class** · size 0xd8 (pin) · bases `GameEvent` (source) · vftable `0x142d3f530` · source `src/ms2/commonfiles/gameevent.h:355` · status partial

RTTI `GameEventBlackMarketFeeDiscount` · TD `0x143a5a0b8` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_d0` | the fee rate |
| - | `int` | `m_pad_d4` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403be690` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403be880` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403be750` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403be780` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403be7f0` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403be990` | `virtual void vfunc_6()` |

### Vftable `0x142d3f530` · subobject +0x0 · 10 slots

COL `0x1432334d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403e9c10` | `GameEventBlackMarketFeeDiscount::`<br>`~GameEventBlackMarketFeeDiscount` | - |
| 1 | `0x1403be690` | `GameEventBlackMarketFeeDiscount::`<br>`GetTypeName` | yes |
| 2 | `0x1403be750` | `GameEventBlackMarketFeeDiscount::vfunc_2` | yes |
| 3 | `0x1403be780` | `GameEventBlackMarketFeeDiscount::vfunc_3` | yes |
| 4 | `0x1403be7f0` | `GameEventBlackMarketFeeDiscount::vfunc_4` | yes |
| 5 | `0x1403be880` | `GameEventBlackMarketFeeDiscount::OnStart` | yes |
| 6 | `0x1403be990` | `GameEventBlackMarketFeeDiscount::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventBlackMarketFeeDiscount@@6B@`

## GameEventBlueMarble

**class** · size 0xe0 (pin) · bases `GameEvent` (source) · vftable `0x142d3fb08` · source `src/ms2/commonfiles/gameevent.h:368` · status partial

RTTI `GameEventBlueMarble` · TD `0x143a5a418` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `MS2Ptr<BlueMarbleEventContext>` | `m_d0` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403c22c0` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403c2ab0` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403c23a0` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403c25b0` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403c27c0` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403c2b20` | `virtual void vfunc_6()` |

### Vftable `0x142d3fb08` · subobject +0x0 · 10 slots

COL `0x143233e70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403e9c50` | `GameEventBlueMarble::~GameEventBlueMarble` | - |
| 1 | `0x1403c22c0` | `GameEventBlueMarble::GetTypeName` | yes |
| 2 | `0x1403c23a0` | `GameEventBlueMarble::vfunc_2` | yes |
| 3 | `0x1403c25b0` | `GameEventBlueMarble::vfunc_3` | yes |
| 4 | `0x1403c27c0` | `GameEventBlueMarble::vfunc_4` | yes |
| 5 | `0x1403c2ab0` | `GameEventBlueMarble::OnStart` | yes |
| 6 | `0x1403c2b20` | `GameEventBlueMarble::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventBlueMarble@@6B@`

## GameEventBurningLevelup

**class** · size 0xe0 (pin) · bases `GameEvent` (source) · vftable `0x142d40f50` · source `src/ms2/commonfiles/gameevent.h:380` · status partial

RTTI `GameEventBurningLevelup` · TD `0x143a5afb8` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `MS2Ptr<BurningLevelupContext>` | `m_d0` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403d19c0` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403d2850` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403d1ad0` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403d27b0` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403d2800` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403d28c0` | `virtual void vfunc_6()` |

### Vftable `0x142d40f50` · subobject +0x0 · 10 slots

COL `0x143235fb0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403e9c90` | `GameEventBurningLevelup::`<br>`~GameEventBurningLevelup` | - |
| 1 | `0x1403d19c0` | `GameEventBurningLevelup::GetTypeName` | yes |
| 2 | `0x1403d1ad0` | `GameEventBurningLevelup::vfunc_2` | yes |
| 3 | `0x1403d27b0` | `GameEventBurningLevelup::vfunc_3` | yes |
| 4 | `0x1403d2800` | `GameEventBurningLevelup::vfunc_4` | yes |
| 5 | `0x1403d2850` | `GameEventBurningLevelup::OnStart` | yes |
| 6 | `0x1403d28c0` | `GameEventBurningLevelup::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventBurningLevelup@@6B@`

## GameEventCashAttend

**class** · size 0xf0 (pin) · bases `GameEvent` (source) · vftable `0x142d41870` · source `src/ms2/commonfiles/gameeventcontext.h:66` · status partial

RTTI `GameEventCashAttend` · TD `0x143a5b588` · 1 RTTI vftables, 11 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xd0 | `int` | `m_i0` | table id |
| +0xd4 | `int` | `m_i4` |  |
| +0xd8 | `CStringW` | `m_strDesc` |  |
| +0xe0 | `MS2Ptr<Unk_CashAttendEntry>` | `m_entry` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | - | `virtual CStringW GetTypeName()` |
| 1 | own | `OnStart` | - | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3(Unk_GEOut*`<br>`out)` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4(Unk_GEIn* in)` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |

### Vftable `0x142d41870` · subobject +0x0 · 11 slots

COL `0x143236fb8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403fc1d0` | `GameEventCashAttend::~GameEventCashAttend` | - |
| 1 | `0x1403fba00` | `GameEventCashAttend::GetTypeName` | yes |
| 2 | `0x1403fbb00` | `GameEventCashAttend::vfunc_2` | yes |
| 3 | `0x1403fbbd0` | `GameEventCashAttend::vfunc_3` | yes |
| 4 | `0x1403fbc70` | `GameEventCashAttend::vfunc_4` | yes |
| 5 | `0x1403fbd90` | `GameEventCashAttend::OnStart` | yes |
| 6 | `0x1403fbda0` | `GameEventCashAttend::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |
| 10 | `0x1403fbdb0` | `GameEventCashAttend::vfunc_10` | yes |

Vftable symbol(s): `??_7GameEventCashAttend@@6B@`

## GameEventCharacterCountRestricted

**class** · size 0xd8 (pin) · bases `GameEvent` (source) · vftable `0x142d44850` · source `src/ms2/commonfiles/gameeventlobbymap.h:31` · status partial

RTTI `GameEventCharacterCountRestricted` · TD `0x143a5baf0` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xd0 | `int` | `m_limit` |  |
| - | `int` | `m_pad_d4` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | - | `virtual CStringW GetTypeName()` |
| 1 | own | `OnStart` | - | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3(Unk_GEOut*`<br>`out)` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4(Unk_GEIn* in)` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |

### Vftable `0x142d44850` · subobject +0x0 · 10 slots

COL `0x143237d00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14041ca30` | `GameEventCharacterCountRestricted::`<br>`~GameEventCharacterCountRestricted` | - |
| 1 | `0x14041c600` | `GameEventCharacterCountRestricted::`<br>`GetTypeName` | yes |
| 2 | `0x14041c6c0` | `GameEventCharacterCountRestricted::vfunc_2` | yes |
| 3 | `0x14041c710` | `GameEventCharacterCountRestricted::vfunc_3` | yes |
| 4 | `0x14041c750` | `GameEventCharacterCountRestricted::vfunc_4` | yes |
| 5 | `0x14041c7a0` | `GameEventCharacterCountRestricted::OnStart` | yes |
| 6 | `0x14041c7f0` | `GameEventCharacterCountRestricted::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventCharacterCountRestricted@@6B@`

## GameEventChatFiltering

**class** · size 0xf0 (pin) · bases `GameEvent` (source) · vftable `0x142d40978` · source `src/ms2/commonfiles/gameevent.h:392` · status partial

RTTI `GameEventChatFiltering` · TD `0x143a5ac70` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `ATL::CAtlArray<CStringW>` | `m_d0` | the comma separated banned<br>words of m_68 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403cc310` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403cc5b0` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403cc3f0` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403cc430` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403cc4e0` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403cc640` | `virtual void vfunc_6()` |

### Vftable `0x142d40978` · subobject +0x0 · 10 slots

COL `0x143235620` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403e9cd0` | `GameEventChatFiltering::`<br>`~GameEventChatFiltering` | - |
| 1 | `0x1403cc310` | `GameEventChatFiltering::GetTypeName` | yes |
| 2 | `0x1403cc3f0` | `GameEventChatFiltering::vfunc_2` | yes |
| 3 | `0x1403cc430` | `GameEventChatFiltering::vfunc_3` | yes |
| 4 | `0x1403cc4e0` | `GameEventChatFiltering::vfunc_4` | yes |
| 5 | `0x1403cc5b0` | `GameEventChatFiltering::OnStart` | yes |
| 6 | `0x1403cc640` | `GameEventChatFiltering::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventChatFiltering@@6B@`

## GameEventCollectItemGroup

**class** · size 0xe0 (pin) · bases `GameEvent` (source) · vftable `0x142d41160` · source `src/ms2/commonfiles/gameevent.h:405` · status partial

RTTI `GameEventCollectItemGroup` · TD `0x143a5b0e0` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `MS2Ptr<CollectItemGroupContext>` | `m_d0` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403d4850` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403d4d50` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403d4930` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403d4c40` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403d4ca0` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403d4dc0` | `virtual void vfunc_6()` |

### Vftable `0x142d41160` · subobject +0x0 · 10 slots

COL `0x143236310` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403e9d10` | `GameEventCollectItemGroup::`<br>`~GameEventCollectItemGroup` | - |
| 1 | `0x1403d4850` | `GameEventCollectItemGroup::GetTypeName` | yes |
| 2 | `0x1403d4930` | `GameEventCollectItemGroup::vfunc_2` | yes |
| 3 | `0x1403d4c40` | `GameEventCollectItemGroup::vfunc_3` | yes |
| 4 | `0x1403d4ca0` | `GameEventCollectItemGroup::vfunc_4` | yes |
| 5 | `0x1403d4d50` | `GameEventCollectItemGroup::OnStart` | yes |
| 6 | `0x1403d4dc0` | `GameEventCollectItemGroup::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventCollectItemGroup@@6B@`

## GameEventConstructShowItem

**class** · size 0x110 (pin) · bases `GameEvent` (source) · vftable `0x142d40450` · source `src/ms2/commonfiles/gameevent.h:417` · status partial

RTTI `GameEventConstructShowItem` · TD `0x143a5a960` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned` | `m_d0` | m_68 |
| - | `int` | `m_pad_d4` |  |
| - | `CStringW` | `m_d8` | m_70: the box name (else<br>m_d0 names it) |
| - | `unsigned` | `m_e0` | m_78 (a short on the wire) |
| - | `int` | `m_pad_e4` |  |
| - | `ATL::CAtlArray<`<br>`unsigned>` | `m_e8` | item ids (m_80) |
| - | `unsigned` | `m_108` | the box (OnStart) |
| - | `int` | `m_pad_10c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403c8ba0` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403c9050` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403c8cb0` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403c8d80` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403c8ea0` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403c9160` | `virtual void vfunc_6()` |

### Vftable `0x142d40450` · subobject +0x0 · 10 slots

COL `0x143234db0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403e9d50` | `GameEventConstructShowItem::`<br>`~GameEventConstructShowItem` | - |
| 1 | `0x1403c8ba0` | `GameEventConstructShowItem::GetTypeName` | yes |
| 2 | `0x1403c8cb0` | `GameEventConstructShowItem::vfunc_2` | yes |
| 3 | `0x1403c8d80` | `GameEventConstructShowItem::vfunc_3` | yes |
| 4 | `0x1403c8ea0` | `GameEventConstructShowItem::vfunc_4` | yes |
| 5 | `0x1403c9050` | `GameEventConstructShowItem::OnStart` | yes |
| 6 | `0x1403c9160` | `GameEventConstructShowItem::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventConstructShowItem@@6B@`

## GameEventCoupleDance

**class** · size 0xe0 (pin) · bases `GameEvent` (source) · vftable `0x142d41000` · source `src/ms2/commonfiles/gameevent.h:437` · status partial

RTTI `GameEventCoupleDance` · TD `0x143a5b010` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `MS2Ptr<CoupleDanceContext>` | `m_d0` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403d3070` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403d3400` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403d3170` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403d34d0` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403d3520` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403d3470` | `virtual void vfunc_6()` |

### Vftable `0x142d41000` · subobject +0x0 · 10 slots

COL `0x1432360d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403e9d90` | `GameEventCoupleDance::~GameEventCoupleDance` | - |
| 1 | `0x1403d3070` | `GameEventCoupleDance::GetTypeName` | yes |
| 2 | `0x1403d3170` | `GameEventCoupleDance::vfunc_2` | yes |
| 3 | `0x1403d34d0` | `GameEventCoupleDance::vfunc_3` | yes |
| 4 | `0x1403d3520` | `GameEventCoupleDance::vfunc_4` | yes |
| 5 | `0x1403d3400` | `GameEventCoupleDance::OnStart` | yes |
| 6 | `0x1403d3470` | `GameEventCoupleDance::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventCoupleDance@@6B@`

## GameEventCustomTriggerString

**class** · size 0x100 (pin) · bases `GameEvent` (source) · vftable `0x142d40d40` · source `src/ms2/commonfiles/gameevent.h:449` · status partial

RTTI `GameEventCustomTriggerString` · TD `0x143a5ae70` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `ATL::CRBMap<CStringW,`<br>`CStringW>` | `m_d0` | trigger string id -> name (the<br>m_68 xml) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403d00f0` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403d0340` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403d01c0` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403d0360` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403d03a0` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403d0350` | `virtual void vfunc_6()` |

### Vftable `0x142d40d40` · subobject +0x0 · 10 slots

COL `0x143235c50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403e9dd0` | `GameEventCustomTriggerString::`<br>`~GameEventCustomTriggerString` | - |
| 1 | `0x1403d00f0` | `GameEventCustomTriggerString::GetTypeName` | yes |
| 2 | `0x1403d01c0` | `GameEventCustomTriggerString::vfunc_2` | yes |
| 3 | `0x1403d0360` | `GameEventCustomTriggerString::vfunc_3` | yes |
| 4 | `0x1403d03a0` | `GameEventCustomTriggerString::vfunc_4` | yes |
| 5 | `0x1403d0340` | `GameEventCustomTriggerString::OnStart` | yes |
| 6 | `0x1403d0350` | `GameEventCustomTriggerString::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventCustomTriggerString@@6B@`

## GameEventDeleteUrlCache

**class** · size 0xd8 (pin) · bases `GameEvent` (source) · vftable `0x142d405b0` · source `src/ms2/commonfiles/gameevent.h:462` · status partial

RTTI `GameEventDeleteUrlCache` · TD `0x143a5aa40` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_d0` | m_68 (a byte on the wire) |
| - | `int` | `m_pad_d4` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403c9b80` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403c9d30` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403c9c50` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403c9c80` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403c9cd0` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403c9d60` | `virtual void vfunc_6()` |

### Vftable `0x142d405b0` · subobject +0x0 · 10 slots

COL `0x143234ff0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403e9e10` | `GameEventDeleteUrlCache::`<br>`~GameEventDeleteUrlCache` | - |
| 1 | `0x1403c9b80` | `GameEventDeleteUrlCache::GetTypeName` | yes |
| 2 | `0x1403c9c50` | `GameEventDeleteUrlCache::vfunc_2` | yes |
| 3 | `0x1403c9c80` | `GameEventDeleteUrlCache::vfunc_3` | yes |
| 4 | `0x1403c9cd0` | `GameEventDeleteUrlCache::vfunc_4` | yes |
| 5 | `0x1403c9d30` | `GameEventDeleteUrlCache::OnStart` | yes |
| 6 | `0x1403c9d60` | `GameEventDeleteUrlCache::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventDeleteUrlCache@@6B@`

## GameEventDTReward

**class** · size 0xf0 (pin) · bases `GameEvent` (source) · vftable `0x142d44450` · source `src/ms2/commonfiles/gameeventdtreward.h:106` · status partial

RTTI `GameEventDTReward` · TD `0x143a5ba70` · 1 RTTI vftables, 10 slots · flags: rtti-vftables

> // gameeventdtreward.h - GameEventDTReward (RTTI .?AVGameEventDTReward@@, 0xf0 bytes, ctor 0x14041b1f0, vftable 0x142d44450):

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xd0 | `Unk_DTCtxPtr<`<br>`CommonUserEvent::`<br>`DTRewardEventContext>` | `m_spContext` |  |
| +0xe0 | `CStringW` | `m_e0` |  |
| +0xe8 | `bool` | `m_bShown` | (first flag of the level<br>string; 0 = also flag 3) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~GameEventDTReward` | - | `virtual`<br>`~GameEventDTReward() =`<br>`default` |
| 1 | own | `GetTypeName` | `0x14041b1a0` | `virtual CStringW`<br>`GetTypeName()` |
| 2 | own | `vfunc_2` | `0x14041b280` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x14041b3c0` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x14041b490` | `virtual void vfunc_4(`<br>`Unk_GEIn* in)` |
| 5 | own | `OnStart` | `0x14041b300` | `virtual void OnStart()` |
| 6 | own | `vfunc_6` | `0x14041b380` | `virtual void vfunc_6()` |

### Vftable `0x142d44450` · subobject +0x0 · 10 slots

COL `0x143237b50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14041be10` | `GameEventDTReward::~GameEventDTReward` | yes |
| 1 | `0x14041b1a0` | `GameEventDTReward::GetTypeName` | yes |
| 2 | `0x14041b280` | `GameEventDTReward::vfunc_2` | yes |
| 3 | `0x14041b3c0` | `GameEventDTReward::vfunc_3` | yes |
| 4 | `0x14041b490` | `GameEventDTReward::vfunc_4` | yes |
| 5 | `0x14041b300` | `GameEventDTReward::OnStart` | yes |
| 6 | `0x14041b380` | `GameEventDTReward::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventDTReward@@6B@`

## GameEventDungeonBonusReward

**class** · size 0xe0 (pin) · bases `GameEvent` (source) · vftable `0x142d3f378` · source `src/ms2/commonfiles/gameevent.h:475` · status partial

RTTI `GameEventDungeonBonusReward` · TD `0x143a59fd0` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `MS2Ptr<DungeonBonusRewardCtx>` | `m_d0` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403bd000` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403bd2c0` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403bd120` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403bd230` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403bd270` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403bd330` | `virtual void vfunc_6()` |

### Vftable `0x142d3f378` · subobject +0x0 · 10 slots

COL `0x143233208` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403e9e50` | `GameEventDungeonBonusReward::`<br>`~GameEventDungeonBonusReward` | - |
| 1 | `0x1403bd000` | `GameEventDungeonBonusReward::GetTypeName` | yes |
| 2 | `0x1403bd120` | `GameEventDungeonBonusReward::vfunc_2` | yes |
| 3 | `0x1403bd230` | `GameEventDungeonBonusReward::vfunc_3` | yes |
| 4 | `0x1403bd270` | `GameEventDungeonBonusReward::vfunc_4` | yes |
| 5 | `0x1403bd2c0` | `GameEventDungeonBonusReward::OnStart` | yes |
| 6 | `0x1403bd330` | `GameEventDungeonBonusReward::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventDungeonBonusReward@@6B@`

## GameEventDungeonEnterTimeLimit

**class** · size 0xe8 (pin) · bases `GameEvent` (source) · vftable `0x142d3fc10` · source `src/ms2/commonfiles/gameevent.h:487` · status partial

RTTI `GameEventDungeonEnterTimeLimit` · TD `0x143a5a4b0` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `std::vector<MS2Ptr<EventTimeLimitDungeonContext>`<br>`>` | `m_d0` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403c2fc0` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403c30b0` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403c3080` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403c3130` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403c3170` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403c30f0` | `virtual void vfunc_6()` |

### Vftable `0x142d3fc10` · subobject +0x0 · 10 slots

COL `0x143234028` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403e9e90` | `GameEventDungeonEnterTimeLimit::`<br>`~GameEventDungeonEnterTimeLimit` | - |
| 1 | `0x1403c2fc0` | `GameEventDungeonEnterTimeLimit::GetTypeName` | yes |
| 2 | `0x1403c3080` | `GameEventDungeonEnterTimeLimit::vfunc_2` | yes |
| 3 | `0x1403c3130` | `GameEventDungeonEnterTimeLimit::vfunc_3` | yes |
| 4 | `0x1403c3170` | `GameEventDungeonEnterTimeLimit::vfunc_4` | yes |
| 5 | `0x1403c30b0` | `GameEventDungeonEnterTimeLimit::OnStart` | yes |
| 6 | `0x1403c30f0` | `GameEventDungeonEnterTimeLimit::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventDungeonEnterTimeLimit@@6B@`

## GameEventDungeonExtraReward

**class** · size 0x118 (pin) · bases `GameEvent` (source) · vftable `0x142d3f8f8` · source `src/ms2/commonfiles/gameevent.h:500` · status partial

RTTI `GameEventDungeonExtraReward` · TD `0x143a5a2f0` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `ATL::CAtlMap<unsigned, MS2Ptr<`<br>`DungeonExtraRewardCountCtx> >` | `m_d0` | by dungeon id |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403c09f0` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403c0d30` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403c0ae0` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403c0ca0` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403c0ce0` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403c0ea0` | `virtual void vfunc_6()` |

### Vftable `0x142d3f8f8` · subobject +0x0 · 10 slots

COL `0x143233b08` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403e9ed0` | `GameEventDungeonExtraReward::`<br>`~GameEventDungeonExtraReward` | - |
| 1 | `0x1403c09f0` | `GameEventDungeonExtraReward::GetTypeName` | yes |
| 2 | `0x1403c0ae0` | `GameEventDungeonExtraReward::vfunc_2` | yes |
| 3 | `0x1403c0ca0` | `GameEventDungeonExtraReward::vfunc_3` | yes |
| 4 | `0x1403c0ce0` | `GameEventDungeonExtraReward::vfunc_4` | yes |
| 5 | `0x1403c0d30` | `GameEventDungeonExtraReward::OnStart` | yes |
| 6 | `0x1403c0ea0` | `GameEventDungeonExtraReward::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventDungeonExtraReward@@6B@`

## GameEventDungeonOpenPeriod

**class** · size 0xd8 (pin) · bases `GameEvent` (source) · vftable `0x142d3f848` · source `src/ms2/commonfiles/gameevent.h:514` · status partial

RTTI `GameEventDungeonOpenPeriod` · TD `0x143a5a288` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CStringW` | `m_d0` | the dungeon tag id; emptied if already registered |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403c02f0` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403c04e0` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403c03b0` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403c03f0` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403c0460` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403c0600` | `virtual void vfunc_6()` |

### Vftable `0x142d3f848` · subobject +0x0 · 10 slots

COL `0x1432339e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403e9f10` | `GameEventDungeonOpenPeriod::`<br>`~GameEventDungeonOpenPeriod` | - |
| 1 | `0x1403c02f0` | `GameEventDungeonOpenPeriod::GetTypeName` | yes |
| 2 | `0x1403c03b0` | `GameEventDungeonOpenPeriod::vfunc_2` | yes |
| 3 | `0x1403c03f0` | `GameEventDungeonOpenPeriod::vfunc_3` | yes |
| 4 | `0x1403c0460` | `GameEventDungeonOpenPeriod::vfunc_4` | yes |
| 5 | `0x1403c04e0` | `GameEventDungeonOpenPeriod::OnStart` | yes |
| 6 | `0x1403c0600` | `GameEventDungeonOpenPeriod::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventDungeonOpenPeriod@@6B@`

## GameEventDungeonRoomShutdown

**class** · size 0xe0 (pin) · bases `GameEvent` (source) · vftable `0x142d3f7f0` · source `src/ms2/commonfiles/gameevent.h:526` · status partial

RTTI `GameEventDungeonRoomShutdown` · TD `0x143a5a250` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `MS2Ptr<`<br>`DungeonRoomShutdownContext>` | `m_d0` | NULL if the XML values name no<br>room / group |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403bffd0` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403c01a0` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403c0090` | `virtual void vfunc_2()` |
| 6 | own | `vfunc_6` | `0x1403c0210` | `virtual void vfunc_6()` |
| 9 | own | `vfunc_9` | `0x1403c0270` | `virtual bool vfunc_9(void*`<br>`other)` |

### Vftable `0x142d3f7f0` · subobject +0x0 · 10 slots

COL `0x143233958` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403e9f50` | `GameEventDungeonRoomShutdown::`<br>`~GameEventDungeonRoomShutdown` | - |
| 1 | `0x1403bffd0` | `GameEventDungeonRoomShutdown::GetTypeName` | yes |
| 2 | `0x1403c0090` | `GameEventDungeonRoomShutdown::vfunc_2` | yes |
| 3 | `0x1402e2190` | `GameEvent::vfunc_3` | yes |
| 4 | `0x1402e21d0` | `GameEvent::vfunc_4` | yes |
| 5 | `0x1403c01a0` | `GameEventDungeonRoomShutdown::OnStart` | yes |
| 6 | `0x1403c0210` | `GameEventDungeonRoomShutdown::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1403c0270` | `GameEventDungeonRoomShutdown::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventDungeonRoomShutdown@@6B@`

## GameEventEnchantRate

**class** · size 0xe0 (pin) · bases `GameEvent` (source) · vftable `0x142d3ff28` · source `src/ms2/commonfiles/gameevent.h:537` · status partial

RTTI `GameEventEnchantRate` · TD `0x143a5a670` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `MS2Ptr<EnchantRateEventContext>` | `m_pContext` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403c6170` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403c6320` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403c6230` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403c6410` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403c64a0` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403c6390` | `virtual void vfunc_6()` |

### Vftable `0x142d3ff28` · subobject +0x0 · 10 slots

COL `0x143234540` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403e9f90` | `GameEventEnchantRate::~GameEventEnchantRate` | - |
| 1 | `0x1403c6170` | `GameEventEnchantRate::GetTypeName` | yes |
| 2 | `0x1403c6230` | `GameEventEnchantRate::vfunc_2` | yes |
| 3 | `0x1403c6410` | `GameEventEnchantRate::vfunc_3` | yes |
| 4 | `0x1403c64a0` | `GameEventEnchantRate::vfunc_4` | yes |
| 5 | `0x1403c6320` | `GameEventEnchantRate::OnStart` | yes |
| 6 | `0x1403c6390` | `GameEventEnchantRate::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventEnchantRate@@6B@`

## GameEventEpicRestart

**class** · size 0xe8 (pin) · bases `GameEvent` (source) · vftable `0x142d3fcc0` · source `src/ms2/commonfiles/gameevent.h:549` · status partial

RTTI `GameEventEpicRestart` · TD `0x143a5a518` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CStringA` | `m_d0` |  |
| - | `CStringA` | `m_d8` |  |
| - | `CStringA` | `m_e0` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403c3c00` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403c3d80` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403c3cf0` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403c3e60` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403c3f30` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403c3e30` | `virtual void vfunc_6()` |

### Vftable `0x142d3fcc0` · subobject +0x0 · 10 slots

COL `0x143234148` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403e9fd0` | `GameEventEpicRestart::~GameEventEpicRestart` | - |
| 1 | `0x1403c3c00` | `GameEventEpicRestart::GetTypeName` | yes |
| 2 | `0x1403c3cf0` | `GameEventEpicRestart::vfunc_2` | yes |
| 3 | `0x1403c3e60` | `GameEventEpicRestart::vfunc_3` | yes |
| 4 | `0x1403c3f30` | `GameEventEpicRestart::vfunc_4` | yes |
| 5 | `0x1403c3d80` | `GameEventEpicRestart::OnStart` | yes |
| 6 | `0x1403c3e30` | `GameEventEpicRestart::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventEpicRestart@@6B@`

## GameEventEventFieldPopup

**class** · size 0xd8 (pin) · bases `GameEvent` (source) · vftable `0x142d3f690` · source `src/ms2/commonfiles/gameevent.h:563` · status partial

RTTI `GameEventEventFieldPopup` · TD `0x143a5a188` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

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
| 0 | own | `GetTypeName` | `0x1403bf500` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403bf690` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403bf5b0` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403bf5e0` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403bf630` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403bf6c0` | `virtual void vfunc_6()` |

### Vftable `0x142d3f690` · subobject +0x0 · 10 slots

COL `0x143233718` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403ea010` | `GameEventEventFieldPopup::`<br>`~GameEventEventFieldPopup` | - |
| 1 | `0x1403bf500` | `GameEventEventFieldPopup::GetTypeName` | yes |
| 2 | `0x1403bf5b0` | `GameEventEventFieldPopup::vfunc_2` | yes |
| 3 | `0x1403bf5e0` | `GameEventEventFieldPopup::vfunc_3` | yes |
| 4 | `0x1403bf630` | `GameEventEventFieldPopup::vfunc_4` | yes |
| 5 | `0x1403bf690` | `GameEventEventFieldPopup::OnStart` | yes |
| 6 | `0x1403bf6c0` | `GameEventEventFieldPopup::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventEventFieldPopup@@6B@`

## GameEventExchangeScrollSale

**class** · size 0xf8 (pin) · bases `GameEvent` (source) · vftable `0x142d410b0` · source `src/ms2/commonfiles/gameevent.h:576` · status partial

RTTI `GameEventExchangeScrollSale` · TD `0x143a5b070` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `ATL::CAtlArray<int>` | `m_d0` | item ids ("," separated m_68) |
| - | `int` | `m_f0` | m_70 |
| - | `int` | `m_pad_f4` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403d3b40` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403d3c60` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403d3c00` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403d3d80` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403d3e60` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403d3cf0` | `virtual void vfunc_6()` |

### Vftable `0x142d410b0` · subobject +0x0 · 10 slots

COL `0x1432361f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403ea050` | `GameEventExchangeScrollSale::`<br>`~GameEventExchangeScrollSale` | - |
| 1 | `0x1403d3b40` | `GameEventExchangeScrollSale::GetTypeName` | yes |
| 2 | `0x1403d3c00` | `GameEventExchangeScrollSale::vfunc_2` | yes |
| 3 | `0x1403d3d80` | `GameEventExchangeScrollSale::vfunc_3` | yes |
| 4 | `0x1403d3e60` | `GameEventExchangeScrollSale::vfunc_4` | yes |
| 5 | `0x1403d3c60` | `GameEventExchangeScrollSale::OnStart` | yes |
| 6 | `0x1403d3cf0` | `GameEventExchangeScrollSale::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventExchangeScrollSale@@6B@`

## GameEventFestival

**class** · size 0xe0 (pin) · bases `GameEvent` (source) · vftable `0x142d40fa8` · source `src/ms2/commonfiles/gameevent.h:595` · status partial

RTTI `GameEventFestival` · TD `0x143a5afe8` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `MS2Ptr<FestivalContext>` | `m_d0` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403d2990` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403d2e00` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403d2a90` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403d2cd0` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403d2d40` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403d2e80` | `virtual void vfunc_6()` |

### Vftable `0x142d40fa8` · subobject +0x0 · 10 slots

COL `0x143236040` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403ea090` | `GameEventFestival::~GameEventFestival` | - |
| 1 | `0x1403d2990` | `GameEventFestival::GetTypeName` | yes |
| 2 | `0x1403d2a90` | `GameEventFestival::vfunc_2` | yes |
| 3 | `0x1403d2cd0` | `GameEventFestival::vfunc_3` | yes |
| 4 | `0x1403d2d40` | `GameEventFestival::vfunc_4` | yes |
| 5 | `0x1403d2e00` | `GameEventFestival::OnStart` | yes |
| 6 | `0x1403d2e80` | `GameEventFestival::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventFestival@@6B@`

## GameEventFieldEffect

**class** · size 0xe0 (pin) · bases `GameEvent` (source) · vftable `0x142d41058` · source `src/ms2/commonfiles/gameevent.h:610` · status partial

RTTI `GameEventFieldEffect` · TD `0x143a5b040` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `MS2Ptr<FieldEffectContext>` | `m_d0` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403d35d0` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403d37f0` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403d36d0` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403d39b0` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403d3a20` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403d3920` | `virtual void vfunc_6()` |

### Vftable `0x142d41058` · subobject +0x0 · 10 slots

COL `0x143236160` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403ea0d0` | `GameEventFieldEffect::~GameEventFieldEffect` | - |
| 1 | `0x1403d35d0` | `GameEventFieldEffect::GetTypeName` | yes |
| 2 | `0x1403d36d0` | `GameEventFieldEffect::vfunc_2` | yes |
| 3 | `0x1403d39b0` | `GameEventFieldEffect::vfunc_3` | yes |
| 4 | `0x1403d3a20` | `GameEventFieldEffect::vfunc_4` | yes |
| 5 | `0x1403d37f0` | `GameEventFieldEffect::OnStart` | yes |
| 6 | `0x1403d3920` | `GameEventFieldEffect::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventFieldEffect@@6B@`

## GameEventFieldShutdown

**class** · size 0xe0 (pin) · bases `GameEvent` (source) · vftable `0x142d3f8a0` · source `src/ms2/commonfiles/gameevent.h:622` · status partial

RTTI `GameEventFieldShutdown` · TD `0x143a5a2c0` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `std::set<unsigned>` | `m_d0` | the <field id=..> ids of m_68 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403c06f0` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403c08d0` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403c07b0` | `virtual void vfunc_2()` |
| 6 | own | `vfunc_6` | `0x1403c0940` | `virtual void vfunc_6()` |
| 9 | own | `vfunc_9` | `0x1403c0970` | `virtual bool vfunc_9(void*`<br>`other)` |

### Vftable `0x142d3f8a0` · subobject +0x0 · 10 slots

COL `0x143233a78` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403ea110` | `GameEventFieldShutdown::`<br>`~GameEventFieldShutdown` | - |
| 1 | `0x1403c06f0` | `GameEventFieldShutdown::GetTypeName` | yes |
| 2 | `0x1403c07b0` | `GameEventFieldShutdown::vfunc_2` | yes |
| 3 | `0x1402e2190` | `GameEvent::vfunc_3` | yes |
| 4 | `0x1402e21d0` | `GameEvent::vfunc_4` | yes |
| 5 | `0x1403c08d0` | `GameEventFieldShutdown::OnStart` | yes |
| 6 | `0x1403c0940` | `GameEventFieldShutdown::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1403c0970` | `GameEventFieldShutdown::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventFieldShutdown@@6B@`

## GameEventFindDungeonHelperBonus

**class** · size 0xd8 (pin) · bases `GameEvent` (source) · vftable `0x142d408c8` · source `src/ms2/commonfiles/gameevent.h:633` · status partial

RTTI `GameEventFindDungeonHelperBonus` · TD `0x143a5ac08` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned` | `m_d0` | the bonus rate of m_68 |
| - | `char` | `m_pad_d4[4]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403cbf30` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403cc020` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403cbff0` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403cc0a0` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403cc0e0` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403cc060` | `virtual void vfunc_6()` |

### Vftable `0x142d408c8` · subobject +0x0 · 10 slots

COL `0x143235500` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403ea150` | `GameEventFindDungeonHelperBonus::`<br>`~GameEventFindDungeonHelperBonus` | - |
| 1 | `0x1403cbf30` | `GameEventFindDungeonHelperBonus::`<br>`GetTypeName` | yes |
| 2 | `0x1403cbff0` | `GameEventFindDungeonHelperBonus::vfunc_2` | yes |
| 3 | `0x1403cc0a0` | `GameEventFindDungeonHelperBonus::vfunc_3` | yes |
| 4 | `0x1403cc0e0` | `GameEventFindDungeonHelperBonus::vfunc_4` | yes |
| 5 | `0x1403cc020` | `GameEventFindDungeonHelperBonus::OnStart` | yes |
| 6 | `0x1403cc060` | `GameEventFindDungeonHelperBonus::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventFindDungeonHelperBonus@@6B@`

## GameEventFinishPayback

**class** · size 0xd0 (pin) · bases `GameEvent` (source) · vftable `0x142d41318` · source `src/ms2/commonfiles/gameevent.h:646` · status partial

RTTI `GameEventFinishPayback` · TD `0x143a5b1d0` · 1 RTTI vftables, 10 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403d5f70` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403d6030` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403d6020` | `virtual void vfunc_2()` |
| 6 | own | `vfunc_6` | `0x1403d6040` | `virtual void vfunc_6()` |

### Vftable `0x142d41318` · subobject +0x0 · 10 slots

COL `0x1432365e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403ea190` | `GameEventFinishPayback::`<br>`~GameEventFinishPayback` | - |
| 1 | `0x1403d5f70` | `GameEventFinishPayback::GetTypeName` | yes |
| 2 | `0x1403d6020` | `GameEventFinishPayback::vfunc_2` | yes |
| 3 | `0x1402e2190` | `GameEvent::vfunc_3` | yes |
| 4 | `0x1402e21d0` | `GameEvent::vfunc_4` | yes |
| 5 | `0x1403d6030` | `GameEventFinishPayback::OnStart` | yes |
| 6 | `0x1403d6040` | `GameEventFinishPayback::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventFinishPayback@@6B@`

## GameEventFreeAirTaxi

**class** · size 0xd0 (pin) · bases `GameEvent` (source) · vftable `0x142d3f3d0` · source `src/ms2/commonfiles/gameevent.h:655` · status partial

RTTI `GameEventFreeAirTaxi` · TD `0x143a5a008` · 1 RTTI vftables, 10 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403bd400` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403bd520` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403bd4b0` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403bd4c0` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403bd4f0` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403bd560` | `virtual void vfunc_6()` |

### Vftable `0x142d3f3d0` · subobject +0x0 · 10 slots

COL `0x143233298` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403ea1d0` | `GameEventFreeAirTaxi::~GameEventFreeAirTaxi` | - |
| 1 | `0x1403bd400` | `GameEventFreeAirTaxi::GetTypeName` | yes |
| 2 | `0x1403bd4b0` | `GameEventFreeAirTaxi::vfunc_2` | yes |
| 3 | `0x1403bd4c0` | `GameEventFreeAirTaxi::vfunc_3` | yes |
| 4 | `0x1403bd4f0` | `GameEventFreeAirTaxi::vfunc_4` | yes |
| 5 | `0x1403bd520` | `GameEventFreeAirTaxi::OnStart` | yes |
| 6 | `0x1403bd560` | `GameEventFreeAirTaxi::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventFreeAirTaxi@@6B@`

## GameEventGallery

**class** · size 0xe0 (pin) · bases `GameEvent` (source) · vftable `0x142d40a28` · source `src/ms2/commonfiles/gameevent.h:666` · status partial

RTTI `GameEventGallery` · TD `0x143a5acd0` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `MS2Ptr<GalleryContext>` | `m_d0` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403ccb50` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403cced0` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403ccc30` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403ccfa0` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403cd010` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403ccf40` | `virtual void vfunc_6()` |

### Vftable `0x142d40a28` · subobject +0x0 · 10 slots

COL `0x143235740` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403ea210` | `GameEventGallery::~GameEventGallery` | - |
| 1 | `0x1403ccb50` | `GameEventGallery::GetTypeName` | yes |
| 2 | `0x1403ccc30` | `GameEventGallery::vfunc_2` | yes |
| 3 | `0x1403ccfa0` | `GameEventGallery::vfunc_3` | yes |
| 4 | `0x1403cd010` | `GameEventGallery::vfunc_4` | yes |
| 5 | `0x1403cced0` | `GameEventGallery::OnStart` | yes |
| 6 | `0x1403ccf40` | `GameEventGallery::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventGallery@@6B@`

## GameEventGameMenuPopup

**class** · size 0xe0 (pin) · bases `GameEvent` (source) · vftable `0x142d3f638` · source `src/ms2/commonfiles/gameevent.h:680` · status partial

RTTI `GameEventGameMenuPopup` · TD `0x143a5a158` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_d0` | streamed as a 16-bit value |
| - | `int` | `m_pad_d4` |  |
| - | `CStringW` | `m_d8` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403bf240` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403bf480` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403bf300` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403bf350` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403bf3c0` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403bf490` | `virtual void vfunc_6()` |

### Vftable `0x142d3f638` · subobject +0x0 · 10 slots

COL `0x143233688` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403ea250` | `GameEventGameMenuPopup::`<br>`~GameEventGameMenuPopup` | - |
| 1 | `0x1403bf240` | `GameEventGameMenuPopup::GetTypeName` | yes |
| 2 | `0x1403bf300` | `GameEventGameMenuPopup::vfunc_2` | yes |
| 3 | `0x1403bf350` | `GameEventGameMenuPopup::vfunc_3` | yes |
| 4 | `0x1403bf3c0` | `GameEventGameMenuPopup::vfunc_4` | yes |
| 5 | `0x1403bf480` | `GameEventGameMenuPopup::OnStart` | yes |
| 6 | `0x1403bf490` | `GameEventGameMenuPopup::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventGameMenuPopup@@6B@`

## GameEventGuildChampionship

**class** · size 0xd8 (pin) · bases `GameEvent` (source) · vftable `0x142d3ffd8` · source `src/ms2/commonfiles/gameevent.h:694` · status partial

RTTI `GameEventGuildChampionship` · TD `0x143a5a6c8` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_d0` | m_80 (when set) |
| - | `int` | `m_pad_d4` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403c6900` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403c6a10` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403c69c0` | `virtual void vfunc_2()` |
| 6 | own | `vfunc_6` | `0x1403c6a50` | `virtual void vfunc_6()` |

### Vftable `0x142d3ffd8` · subobject +0x0 · 10 slots

COL `0x143234660` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403ea290` | `GameEventGuildChampionship::`<br>`~GameEventGuildChampionship` | - |
| 1 | `0x1403c6900` | `GameEventGuildChampionship::GetTypeName` | yes |
| 2 | `0x1403c69c0` | `GameEventGuildChampionship::vfunc_2` | yes |
| 3 | `0x1402e2190` | `GameEvent::vfunc_3` | yes |
| 4 | `0x1402e21d0` | `GameEvent::vfunc_4` | yes |
| 5 | `0x1403c6a10` | `GameEventGuildChampionship::OnStart` | yes |
| 6 | `0x1403c6a50` | `GameEventGuildChampionship::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventGuildChampionship@@6B@`

## GameEventGuildCoin

**class** · size 0xd8 (pin) · bases `GameEvent` (source) · vftable `0x142d401e8` · source `src/ms2/commonfiles/gameevent.h:705` · status partial

RTTI `GameEventGuildCoin` · TD `0x143a5a7f8` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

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
| 0 | own | `GetTypeName` | `0x1403c7910` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403c7a00` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403c79d0` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403c7a70` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403c7ac0` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403c7a40` | `virtual void vfunc_6()` |

### Vftable `0x142d401e8` · subobject +0x0 · 10 slots

COL `0x1432349c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403ea2d0` | `GameEventGuildCoin::~GameEventGuildCoin` | - |
| 1 | `0x1403c7910` | `GameEventGuildCoin::GetTypeName` | yes |
| 2 | `0x1403c79d0` | `GameEventGuildCoin::vfunc_2` | yes |
| 3 | `0x1403c7a70` | `GameEventGuildCoin::vfunc_3` | yes |
| 4 | `0x1403c7ac0` | `GameEventGuildCoin::vfunc_4` | yes |
| 5 | `0x1403c7a00` | `GameEventGuildCoin::OnStart` | yes |
| 6 | `0x1403c7a40` | `GameEventGuildCoin::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventGuildCoin@@6B@`

## GameEventGuildEventFund

**class** · size 0xd0 (pin) · bases `GameEvent` (source) · vftable `0x142d41420` · source `src/ms2/commonfiles/gameevent.h:718` · status partial

RTTI `GameEventGuildEventFund` · TD `0x143a5b270` · 1 RTTI vftables, 10 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403d6b40` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403d6c10` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403d6c00` | `virtual void vfunc_2()` |
| 6 | own | `vfunc_6` | `0x1403d6c20` | `virtual void vfunc_6()` |

### Vftable `0x142d41420` · subobject +0x0 · 10 slots

COL `0x143236798` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403ea310` | `GameEventGuildEventFund::`<br>`~GameEventGuildEventFund` | - |
| 1 | `0x1403d6b40` | `GameEventGuildEventFund::GetTypeName` | yes |
| 2 | `0x1403d6c00` | `GameEventGuildEventFund::vfunc_2` | yes |
| 3 | `0x1402e2190` | `GameEvent::vfunc_3` | yes |
| 4 | `0x1402e21d0` | `GameEvent::vfunc_4` | yes |
| 5 | `0x1403d6c10` | `GameEventGuildEventFund::OnStart` | yes |
| 6 | `0x1403d6c20` | `GameEventGuildEventFund::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventGuildEventFund@@6B@`

## GameEventGuildExp

**class** · size 0xd8 (pin) · bases `GameEvent` (source) · vftable `0x142d40138` · source `src/ms2/commonfiles/gameevent.h:727` · status partial

RTTI `GameEventGuildExp` · TD `0x143a5a7a0` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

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
| 0 | own | `GetTypeName` | `0x1403c73c0` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403c74b0` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403c7480` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403c7590` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403c75e0` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403c7520` | `virtual void vfunc_6()` |

### Vftable `0x142d40138` · subobject +0x0 · 10 slots

COL `0x1432348a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403ea350` | `GameEventGuildExp::~GameEventGuildExp` | - |
| 1 | `0x1403c73c0` | `GameEventGuildExp::GetTypeName` | yes |
| 2 | `0x1403c7480` | `GameEventGuildExp::vfunc_2` | yes |
| 3 | `0x1403c7590` | `GameEventGuildExp::vfunc_3` | yes |
| 4 | `0x1403c75e0` | `GameEventGuildExp::vfunc_4` | yes |
| 5 | `0x1403c74b0` | `GameEventGuildExp::OnStart` | yes |
| 6 | `0x1403c7520` | `GameEventGuildExp::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventGuildExp@@6B@`

## GameEventGuildFund

**class** · size 0xd8 (pin) · bases `GameEvent` (source) · vftable `0x142d40190` · source `src/ms2/commonfiles/gameevent.h:740` · status partial

RTTI `GameEventGuildFund` · TD `0x143a5a7c8` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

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
| 0 | own | `GetTypeName` | `0x1403c76a0` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403c7790` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403c7760` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403c7800` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403c7850` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403c77d0` | `virtual void vfunc_6()` |

### Vftable `0x142d40190` · subobject +0x0 · 10 slots

COL `0x143234930` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403ea390` | `GameEventGuildFund::~GameEventGuildFund` | - |
| 1 | `0x1403c76a0` | `GameEventGuildFund::GetTypeName` | yes |
| 2 | `0x1403c7760` | `GameEventGuildFund::vfunc_2` | yes |
| 3 | `0x1403c7800` | `GameEventGuildFund::vfunc_3` | yes |
| 4 | `0x1403c7850` | `GameEventGuildFund::vfunc_4` | yes |
| 5 | `0x1403c7790` | `GameEventGuildFund::OnStart` | yes |
| 6 | `0x1403c77d0` | `GameEventGuildFund::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventGuildFund@@6B@`

## GameEventGuildPersonalSkillSale

**class** · size 0xd8 (pin) · bases `GameEvent` (source) · vftable `0x142d400e0` · source `src/ms2/commonfiles/gameevent.h:753` · status partial

RTTI `GameEventGuildPersonalSkillSale` · TD `0x143a5a768` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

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
| 0 | own | `GetTypeName` | `0x1403c7150` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403c7240` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403c7210` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403c72b0` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403c7300` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403c7280` | `virtual void vfunc_6()` |

### Vftable `0x142d400e0` · subobject +0x0 · 10 slots

COL `0x143234810` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403ea3d0` | `GameEventGuildPersonalSkillSale::`<br>`~GameEventGuildPersonalSkillSale` | - |
| 1 | `0x1403c7150` | `GameEventGuildPersonalSkillSale::`<br>`GetTypeName` | yes |
| 2 | `0x1403c7210` | `GameEventGuildPersonalSkillSale::vfunc_2` | yes |
| 3 | `0x1403c72b0` | `GameEventGuildPersonalSkillSale::vfunc_3` | yes |
| 4 | `0x1403c7300` | `GameEventGuildPersonalSkillSale::vfunc_4` | yes |
| 5 | `0x1403c7240` | `GameEventGuildPersonalSkillSale::OnStart` | yes |
| 6 | `0x1403c7280` | `GameEventGuildPersonalSkillSale::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventGuildPersonalSkillSale@@6B@`

## GameEventGuildSkillSale

**class** · size 0xd8 (pin) · bases `GameEvent` (source) · vftable `0x142d40088` · source `src/ms2/commonfiles/gameevent.h:766` · status partial

RTTI `GameEventGuildSkillSale` · TD `0x143a5a738` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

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
| 0 | own | `GetTypeName` | `0x1403c6ee0` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403c6fd0` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403c6fa0` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403c7040` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403c7090` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403c7010` | `virtual void vfunc_6()` |

### Vftable `0x142d40088` · subobject +0x0 · 10 slots

COL `0x143234780` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403ea410` | `GameEventGuildSkillSale::`<br>`~GameEventGuildSkillSale` | - |
| 1 | `0x1403c6ee0` | `GameEventGuildSkillSale::GetTypeName` | yes |
| 2 | `0x1403c6fa0` | `GameEventGuildSkillSale::vfunc_2` | yes |
| 3 | `0x1403c7040` | `GameEventGuildSkillSale::vfunc_3` | yes |
| 4 | `0x1403c7090` | `GameEventGuildSkillSale::vfunc_4` | yes |
| 5 | `0x1403c6fd0` | `GameEventGuildSkillSale::OnStart` | yes |
| 6 | `0x1403c7010` | `GameEventGuildSkillSale::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventGuildSkillSale@@6B@`

## GameEventGuildVsGameOpen

**class** · size 0xd0 (pin) · bases `GameEvent` (source) · vftable `0x142d40920` · source `src/ms2/commonfiles/gameevent.h:779` · status partial

RTTI `GameEventGuildVsGameOpen` · TD `0x143a5ac40` · 1 RTTI vftables, 10 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403cc190` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403cc250` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403cc240` | `virtual void vfunc_2()` |
| 6 | own | `vfunc_6` | `0x1403cc280` | `virtual void vfunc_6()` |

### Vftable `0x142d40920` · subobject +0x0 · 10 slots

COL `0x143235590` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403ea450` | `GameEventGuildVsGameOpen::`<br>`~GameEventGuildVsGameOpen` | - |
| 1 | `0x1403cc190` | `GameEventGuildVsGameOpen::GetTypeName` | yes |
| 2 | `0x1403cc240` | `GameEventGuildVsGameOpen::vfunc_2` | yes |
| 3 | `0x1402e2190` | `GameEvent::vfunc_3` | yes |
| 4 | `0x1402e21d0` | `GameEvent::vfunc_4` | yes |
| 5 | `0x1403cc250` | `GameEventGuildVsGameOpen::OnStart` | yes |
| 6 | `0x1403cc280` | `GameEventGuildVsGameOpen::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventGuildVsGameOpen@@6B@`

## GameEventIgnoreConstructionLockEvent

**class** · size 0xf0 (pin) · bases `GameEvent` (source) · vftable `0x142d40a80` · source `src/ms2/commonfiles/gameevent.h:788` · status partial

RTTI `GameEventIgnoreConstructionLockEvent` · TD `0x143a5acf8` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `ATL::CAtlArray<unsigned`<br>`__int64>` | `m_d0` | the comma separated ids of<br>m_68 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403cd640` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403cd8c0` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403cd720` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403cd760` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403cd810` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403cd940` | `virtual void vfunc_6()` |

### Vftable `0x142d40a80` · subobject +0x0 · 10 slots

COL `0x1432357d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403ea490` | `GameEventIgnoreConstructionLockEvent::`<br>`~GameEventIgnoreConstructionLockEvent` | - |
| 1 | `0x1403cd640` | `GameEventIgnoreConstructionLockEvent::`<br>`GetTypeName` | yes |
| 2 | `0x1403cd720` | `GameEventIgnoreConstructionLockEvent::`<br>`vfunc_2` | yes |
| 3 | `0x1403cd760` | `GameEventIgnoreConstructionLockEvent::`<br>`vfunc_3` | yes |
| 4 | `0x1403cd810` | `GameEventIgnoreConstructionLockEvent::`<br>`vfunc_4` | yes |
| 5 | `0x1403cd8c0` | `GameEventIgnoreConstructionLockEvent::`<br>`OnStart` | yes |
| 6 | `0x1403cd940` | `GameEventIgnoreConstructionLockEvent::`<br>`vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventIgnoreConstructionLockEvent@@6B@`

## GameEventItemBox

**class** · size 0xe8 (pin) · bases `GameEvent` (source) · vftable `0x142d40710` · source `src/ms2/commonfiles/gameevent.h:801` · status partial

RTTI `GameEventItemBox` · TD `0x143a5ab00` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `MS2Ptr<`<br>`ItemBoxEventContext>` | `m_d0` | the box of m_68 |
| - | `bool` | `m_e0` | the box was registered by<br>OnStart |
| - | `char` | `m_pad_e1[7]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403ca740` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403caad0` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403ca810` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403ca960` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403caa20` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403cab70` | `virtual void vfunc_6()` |

### Vftable `0x142d40710` · subobject +0x0 · 10 slots

COL `0x143235230` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403ea4d0` | `GameEventItemBox::~GameEventItemBox` | - |
| 1 | `0x1403ca740` | `GameEventItemBox::GetTypeName` | yes |
| 2 | `0x1403ca810` | `GameEventItemBox::vfunc_2` | yes |
| 3 | `0x1403ca960` | `GameEventItemBox::vfunc_3` | yes |
| 4 | `0x1403caa20` | `GameEventItemBox::vfunc_4` | yes |
| 5 | `0x1403caad0` | `GameEventItemBox::OnStart` | yes |
| 6 | `0x1403cab70` | `GameEventItemBox::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventItemBox@@6B@`

## GameEventItemBuff

**class** · size 0xd8 (pin) · bases `GameEvent` (source) · vftable `0x142d3f320` · source `src/ms2/commonfiles/gameevent.h:815` · status partial

RTTI `GameEventItemBuff` · TD `0x143a59fa8` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_d0` | the GameEventUserValueNameTable id of the xml "type" |
| - | `int` | `m_pad_d4` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403bccb0` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403bcf40` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403bcd70` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403bce90` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403bcee0` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403bcf70` | `virtual void vfunc_6()` |

### Vftable `0x142d3f320` · subobject +0x0 · 10 slots

COL `0x143233178` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403ea510` | `GameEventItemBuff::~GameEventItemBuff` | - |
| 1 | `0x1403bccb0` | `GameEventItemBuff::GetTypeName` | yes |
| 2 | `0x1403bcd70` | `GameEventItemBuff::vfunc_2` | yes |
| 3 | `0x1403bce90` | `GameEventItemBuff::vfunc_3` | yes |
| 4 | `0x1403bcee0` | `GameEventItemBuff::vfunc_4` | yes |
| 5 | `0x1403bcf40` | `GameEventItemBuff::OnStart` | yes |
| 6 | `0x1403bcf70` | `GameEventItemBuff::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventItemBuff@@6B@`

## GameEventItemTradeRestriction

**class** · size 0x118 (pin) · bases `GameEvent` (source) · vftable `0x142d41108` · source `src/ms2/commonfiles/gameevent.h:837` · status partial

RTTI `GameEventItemTradeRestriction` · TD `0x143a5b0a8` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `ATL::CAtlArray<`<br>`CStringW>` | `m_d0` | the restriction kinds (","<br>separated m_68) |
| - | `ATL::CAtlArray<int>` | `m_f0` | item ids (m_70) |
| - | `unsigned short` | `m_110` | the limit (m_78) |
| - | `char` | `m_pad_112[6]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403d3fb0` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403d4120` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403d40a0` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403d44c0` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403d4620` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403d4480` | `virtual void vfunc_6()` |

### Vftable `0x142d41108` · subobject +0x0 · 10 slots

COL `0x143236280` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403ea550` | `GameEventItemTradeRestriction::`<br>`~GameEventItemTradeRestriction` | - |
| 1 | `0x1403d3fb0` | `GameEventItemTradeRestriction::GetTypeName` | yes |
| 2 | `0x1403d40a0` | `GameEventItemTradeRestriction::vfunc_2` | yes |
| 3 | `0x1403d44c0` | `GameEventItemTradeRestriction::vfunc_3` | yes |
| 4 | `0x1403d4620` | `GameEventItemTradeRestriction::vfunc_4` | yes |
| 5 | `0x1403d4120` | `GameEventItemTradeRestriction::OnStart` | yes |
| 6 | `0x1403d4480` | `GameEventItemTradeRestriction::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventItemTradeRestriction@@6B@`

## GameEventLevelUpPackage

**class** · size 0xe0 (pin) · bases `GameEvent` (source) · vftable `0x142d3fd18` · source `src/ms2/commonfiles/gameevent.h:857` · status partial

RTTI `GameEventLevelUpPackage` · TD `0x143a5a548` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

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
| 0 | own | `GetTypeName` | `0x1403c4150` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403c4260` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403c4210` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403c42e0` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403c4350` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403c42b0` | `virtual void vfunc_6()` |

### Vftable `0x142d3fd18` · subobject +0x0 · 10 slots

COL `0x1432341d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403ea590` | `GameEventLevelUpPackage::`<br>`~GameEventLevelUpPackage` | - |
| 1 | `0x1403c4150` | `GameEventLevelUpPackage::GetTypeName` | yes |
| 2 | `0x1403c4210` | `GameEventLevelUpPackage::vfunc_2` | yes |
| 3 | `0x1403c42e0` | `GameEventLevelUpPackage::vfunc_3` | yes |
| 4 | `0x1403c4350` | `GameEventLevelUpPackage::vfunc_4` | yes |
| 5 | `0x1403c4260` | `GameEventLevelUpPackage::OnStart` | yes |
| 6 | `0x1403c42b0` | `GameEventLevelUpPackage::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventLevelUpPackage@@6B@`

## GameEventLobbyMap

**class** · size 0xd8 (pin) · bases `GameEvent` (source) · vftable `0x142d447a0` · source `src/ms2/commonfiles/gameeventlobbymap.h:5` · status partial

RTTI `GameEventLobbyMap` · TD `0x143a5ba98` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xd0 | `int` | `m_mapId` |  |
| - | `int` | `m_pad_d4` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | - | `virtual CStringW GetTypeName()` |
| 1 | own | `OnStart` | - | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3(Unk_GEOut*`<br>`out)` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4(Unk_GEIn* in)` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |

### Vftable `0x142d447a0` · subobject +0x0 · 10 slots

COL `0x143237be0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14041ca70` | `GameEventLobbyMap::~GameEventLobbyMap` | - |
| 1 | `0x14041c200` | `GameEventLobbyMap::GetTypeName` | yes |
| 2 | `0x14041c2c0` | `GameEventLobbyMap::vfunc_2` | yes |
| 3 | `0x14041c2f0` | `GameEventLobbyMap::vfunc_3` | yes |
| 4 | `0x14041c340` | `GameEventLobbyMap::vfunc_4` | yes |
| 5 | `0x14041c3a0` | `GameEventLobbyMap::OnStart` | yes |
| 6 | `0x14041c3d0` | `GameEventLobbyMap::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventLobbyMap@@6B@`

## GameEventLoginNotice

**class** · size 0xd0 (pin) · bases `GameEvent` (source) · vftable `0x142d447f8` · source `src/ms2/commonfiles/gameeventlobbymap.h:21` · status partial

RTTI `GameEventLoginNotice` · TD `0x143a5bac0` · 1 RTTI vftables, 10 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | - | `virtual CStringW GetTypeName()` |
| 1 | own | `OnStart` | - | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |

### Vftable `0x142d447f8` · subobject +0x0 · 10 slots

COL `0x143237c70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14041cab0` | `GameEventLoginNotice::~GameEventLoginNotice` | - |
| 1 | `0x14041c460` | `GameEventLoginNotice::GetTypeName` | yes |
| 2 | `0x14041c510` | `GameEventLoginNotice::vfunc_2` | yes |
| 3 | `0x1402e2190` | `GameEvent::vfunc_3` | yes |
| 4 | `0x1402e21d0` | `GameEvent::vfunc_4` | yes |
| 5 | `0x14041c520` | `GameEventLoginNotice::OnStart` | yes |
| 6 | `0x14041c560` | `GameEventLoginNotice::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventLoginNotice@@6B@`

## GameEventLongTermAttendGift

**class** · size 0xe8 (pin) · bases `GameEvent` (source) · vftable `0x142d41370` · source `src/ms2/commonfiles/gameevent.h:871` · status partial

RTTI `GameEventLongTermAttendGift` · TD `0x143a5b200` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `bool` | `m_d0` | copied to the context's<br>m_4c |
| - | `char` | `m_pad_d1[7]` |  |
| - | `MS2Ptr<`<br>`LongTermAttendGiftContext>` | `m_d8` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403d60b0` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403d6780` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403d6190` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403d6860` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403d68d0` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403d67f0` | `virtual void vfunc_6()` |

### Vftable `0x142d41370` · subobject +0x0 · 10 slots

COL `0x143236670` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403ea5d0` | `GameEventLongTermAttendGift::`<br>`~GameEventLongTermAttendGift` | - |
| 1 | `0x1403d60b0` | `GameEventLongTermAttendGift::GetTypeName` | yes |
| 2 | `0x1403d6190` | `GameEventLongTermAttendGift::vfunc_2` | yes |
| 3 | `0x1403d6860` | `GameEventLongTermAttendGift::vfunc_3` | yes |
| 4 | `0x1403d68d0` | `GameEventLongTermAttendGift::vfunc_4` | yes |
| 5 | `0x1403d6780` | `GameEventLongTermAttendGift::OnStart` | yes |
| 6 | `0x1403d67f0` | `GameEventLongTermAttendGift::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventLongTermAttendGift@@6B@`

## GameEventMassiveConstructionEvent

**class** · size 0x118 (pin) · bases `GameEvent` (source) · vftable `0x142d3fed0` · source `src/ms2/commonfiles/gameevent.h:885` · status partial

RTTI `GameEventMassiveConstructionEvent` · TD `0x143a5a638` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `ATL::CAtlArray<unsigned>` | `m_d0` | construction ids (m_68) |
| - | `int` | `m_f0` | m_70 |
| - | `ATL::CAtlArray<unsigned __int64>` | `m_f8` | m_78 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403c5ba0` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403c5fe0` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403c5cb0` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403c5d30` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403c5e80` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403c60e0` | `virtual void vfunc_6()` |

### Vftable `0x142d3fed0` · subobject +0x0 · 10 slots

COL `0x1432344b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403ea610` | `GameEventMassiveConstructionEvent::`<br>`~GameEventMassiveConstructionEvent` | - |
| 1 | `0x1403c5ba0` | `GameEventMassiveConstructionEvent::`<br>`GetTypeName` | yes |
| 2 | `0x1403c5cb0` | `GameEventMassiveConstructionEvent::vfunc_2` | yes |
| 3 | `0x1403c5d30` | `GameEventMassiveConstructionEvent::vfunc_3` | yes |
| 4 | `0x1403c5e80` | `GameEventMassiveConstructionEvent::vfunc_4` | yes |
| 5 | `0x1403c5fe0` | `GameEventMassiveConstructionEvent::OnStart` | yes |
| 6 | `0x1403c60e0` | `GameEventMassiveConstructionEvent::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventMassiveConstructionEvent@@6B@`

## GameEventMasteryReduce

**class** · size 0xd8 (pin) · bases `GameEvent` (source) · vftable `0x142d40348` · source `src/ms2/commonfiles/gameevent.h:900` · status partial

RTTI `GameEventMasteryReduce` · TD `0x143a5a8c0` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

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
| 0 | own | `GetTypeName` | `0x1403c8460` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403c8540` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403c8510` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403c85b0` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403c8600` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403c8580` | `virtual void vfunc_6()` |

### Vftable `0x142d40348` · subobject +0x0 · 10 slots

COL `0x143234c00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403ea650` | `GameEventMasteryReduce::`<br>`~GameEventMasteryReduce` | - |
| 1 | `0x1403c8460` | `GameEventMasteryReduce::GetTypeName` | yes |
| 2 | `0x1403c8510` | `GameEventMasteryReduce::vfunc_2` | yes |
| 3 | `0x1403c85b0` | `GameEventMasteryReduce::vfunc_3` | yes |
| 4 | `0x1403c8600` | `GameEventMasteryReduce::vfunc_4` | yes |
| 5 | `0x1403c8540` | `GameEventMasteryReduce::OnStart` | yes |
| 6 | `0x1403c8580` | `GameEventMasteryReduce::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventMasteryReduce@@6B@`

## GameEventMasteryReward

**class** · size 0xe0 (pin) · bases `GameEvent` (source) · vftable `0x142d40240` · source `src/ms2/commonfiles/gameevent.h:913` · status partial

RTTI `GameEventMasteryReward` · TD `0x143a5a828` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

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
| - | `CStringW` | `m_d8` | m_70 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403c7b80` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403c7ca0` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403c7c50` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403c7d50` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403c7dc0` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403c7d10` | `virtual void vfunc_6()` |

### Vftable `0x142d40240` · subobject +0x0 · 10 slots

COL `0x143234a50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403ea690` | `GameEventMasteryReward::`<br>`~GameEventMasteryReward` | - |
| 1 | `0x1403c7b80` | `GameEventMasteryReward::GetTypeName` | yes |
| 2 | `0x1403c7c50` | `GameEventMasteryReward::vfunc_2` | yes |
| 3 | `0x1403c7d50` | `GameEventMasteryReward::vfunc_3` | yes |
| 4 | `0x1403c7dc0` | `GameEventMasteryReward::vfunc_4` | yes |
| 5 | `0x1403c7ca0` | `GameEventMasteryReward::OnStart` | yes |
| 6 | `0x1403c7d10` | `GameEventMasteryReward::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventMasteryReward@@6B@`

## GameEventMeratMarketNotice

**class** · size 0xd8 (pin) · bases `GameEvent` (source) · vftable `0x142d3fbb8` · source `src/ms2/commonfiles/gameevent.h:927` · status partial

RTTI `GameEventMeratMarketNotice` · TD `0x143a5a478` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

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
| 0 | own | `GetTypeName` | `0x1403c2d60` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403c2f40` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403c2e30` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403c2e70` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403c2ec0` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403c2f50` | `virtual void vfunc_6()` |

### Vftable `0x142d3fbb8` · subobject +0x0 · 10 slots

COL `0x143233f98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403ea6d0` | `GameEventMeratMarketNotice::`<br>`~GameEventMeratMarketNotice` | - |
| 1 | `0x1403c2d60` | `GameEventMeratMarketNotice::GetTypeName` | yes |
| 2 | `0x1403c2e30` | `GameEventMeratMarketNotice::vfunc_2` | yes |
| 3 | `0x1403c2e70` | `GameEventMeratMarketNotice::vfunc_3` | yes |
| 4 | `0x1403c2ec0` | `GameEventMeratMarketNotice::vfunc_4` | yes |
| 5 | `0x1403c2f40` | `GameEventMeratMarketNotice::OnStart` | yes |
| 6 | `0x1403c2f50` | `GameEventMeratMarketNotice::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventMeratMarketNotice@@6B@`

## GameEventMeratMarketOpenTab

**class** · size 0xd8 (pin) · bases `GameEvent` (source) · vftable `0x142d40298` · source `src/ms2/commonfiles/gameevent.h:939` · status partial

RTTI `GameEventMeratMarketOpenTab` · TD `0x143a5a858` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CStringW` | `m_d0` | the tab (m_68) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403c7ee0` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403c80f0` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403c7fa0` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403c8010` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403c8060` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403c8140` | `virtual void vfunc_6()` |

### Vftable `0x142d40298` · subobject +0x0 · 10 slots

COL `0x143234ae0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403ea710` | `GameEventMeratMarketOpenTab::`<br>`~GameEventMeratMarketOpenTab` | - |
| 1 | `0x1403c7ee0` | `GameEventMeratMarketOpenTab::GetTypeName` | yes |
| 2 | `0x1403c7fa0` | `GameEventMeratMarketOpenTab::vfunc_2` | yes |
| 3 | `0x1403c8010` | `GameEventMeratMarketOpenTab::vfunc_3` | yes |
| 4 | `0x1403c8060` | `GameEventMeratMarketOpenTab::vfunc_4` | yes |
| 5 | `0x1403c80f0` | `GameEventMeratMarketOpenTab::OnStart` | yes |
| 6 | `0x1403c8140` | `GameEventMeratMarketOpenTab::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventMeratMarketOpenTab@@6B@`

## GameEventMesoRevival

**class** · size 0xd8 (pin) · bases `GameEvent` (source) · vftable `0x142d3f2c8` · source `src/ms2/commonfiles/gameevent.h:951` · status partial

RTTI `GameEventMesoRevival` · TD `0x143a59f78` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `bool` | `m_d0` |  |
| - | `char` | `m_pad_d1[7]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403bc980` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403bcb20` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403bca40` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403bca70` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403bcac0` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403bcc10` | `virtual void vfunc_6()` |

### Vftable `0x142d3f2c8` · subobject +0x0 · 10 slots

COL `0x1432330e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403ea750` | `GameEventMesoRevival::~GameEventMesoRevival` | - |
| 1 | `0x1403bc980` | `GameEventMesoRevival::GetTypeName` | yes |
| 2 | `0x1403bca40` | `GameEventMesoRevival::vfunc_2` | yes |
| 3 | `0x1403bca70` | `GameEventMesoRevival::vfunc_3` | yes |
| 4 | `0x1403bcac0` | `GameEventMesoRevival::vfunc_4` | yes |
| 5 | `0x1403bcb20` | `GameEventMesoRevival::OnStart` | yes |
| 6 | `0x1403bcc10` | `GameEventMesoRevival::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventMesoRevival@@6B@`

## GameEventNpcEventDrop

**class** · size 0xe0 (pin) · bases `GameEvent` (source) · vftable `0x142d3fab0` · source `src/ms2/commonfiles/gameevent.h:964` · status partial

RTTI `GameEventNpcEventDrop` · TD `0x143a5a3e8` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `MS2Ptr<`<br>`NpcEventDropEventContext>` | `m_d0` | NULL until vfunc_2 reads the<br>xml |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403c1e60` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403c2190` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403c1f30` | `virtual void vfunc_2()` |
| 6 | own | `vfunc_6` | `0x1403c2220` | `virtual void vfunc_6()` |

### Vftable `0x142d3fab0` · subobject +0x0 · 10 slots

COL `0x143233de0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403ea790` | `GameEventNpcEventDrop::`<br>`~GameEventNpcEventDrop` | - |
| 1 | `0x1403c1e60` | `GameEventNpcEventDrop::GetTypeName` | yes |
| 2 | `0x1403c1f30` | `GameEventNpcEventDrop::vfunc_2` | yes |
| 3 | `0x1402e2190` | `GameEvent::vfunc_3` | yes |
| 4 | `0x1402e21d0` | `GameEvent::vfunc_4` | yes |
| 5 | `0x1403c2190` | `GameEventNpcEventDrop::OnStart` | yes |
| 6 | `0x1403c2220` | `GameEventNpcEventDrop::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventNpcEventDrop@@6B@`

## GameEventNpcShopGivePoint

**class** · size 0xe0 (pin) · bases `GameEvent` (source) · vftable `0x142d40c38` · source `src/ms2/commonfiles/gameevent.h:974` · status partial

RTTI `GameEventNpcShopGivePoint` · TD `0x143a5ade0` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_d0` |  |
| - | `int` | `m_d4` | the context type<br>(CNpcShopGivePointContextBase::Create) |
| - | `CStringW` | `m_d8` | the context xml (m_78) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403cf460` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403cf5b0` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403cf540` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403cf6a0` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403cf730` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403cf660` | `virtual void vfunc_6()` |

### Vftable `0x142d40c38` · subobject +0x0 · 10 slots

COL `0x143235aa0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403ea7d0` | `GameEventNpcShopGivePoint::`<br>`~GameEventNpcShopGivePoint` | - |
| 1 | `0x1403cf460` | `GameEventNpcShopGivePoint::GetTypeName` | yes |
| 2 | `0x1403cf540` | `GameEventNpcShopGivePoint::vfunc_2` | yes |
| 3 | `0x1403cf6a0` | `GameEventNpcShopGivePoint::vfunc_3` | yes |
| 4 | `0x1403cf730` | `GameEventNpcShopGivePoint::vfunc_4` | yes |
| 5 | `0x1403cf5b0` | `GameEventNpcShopGivePoint::OnStart` | yes |
| 6 | `0x1403cf660` | `GameEventNpcShopGivePoint::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventNpcShopGivePoint@@6B@`

## GameEventNpcShopResetPriceSale

**class** · size 0xd8 (pin) · bases `GameEvent` (source) · vftable `0x142d40c90` · source `src/ms2/commonfiles/gameevent.h:988` · status partial

RTTI `GameEventNpcShopResetPriceSale` · TD `0x143a5ae10` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_d0` |  |
| - | `int` | `m_d4` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403cf880` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403cfa90` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403cf950` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403cf9a0` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403cfa00` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403cfad0` | `virtual void vfunc_6()` |

### Vftable `0x142d40c90` · subobject +0x0 · 10 slots

COL `0x143235b30` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403ea810` | `GameEventNpcShopResetPriceSale::`<br>`~GameEventNpcShopResetPriceSale` | - |
| 1 | `0x1403cf880` | `GameEventNpcShopResetPriceSale::GetTypeName` | yes |
| 2 | `0x1403cf950` | `GameEventNpcShopResetPriceSale::vfunc_2` | yes |
| 3 | `0x1403cf9a0` | `GameEventNpcShopResetPriceSale::vfunc_3` | yes |
| 4 | `0x1403cfa00` | `GameEventNpcShopResetPriceSale::vfunc_4` | yes |
| 5 | `0x1403cfa90` | `GameEventNpcShopResetPriceSale::OnStart` | yes |
| 6 | `0x1403cfad0` | `GameEventNpcShopResetPriceSale::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventNpcShopResetPriceSale@@6B@`

## GameEventNpcShopTalk

**class** · size 0xd8 (pin) · bases `GameEvent` (source) · vftable `0x142d40be0` · source `src/ms2/commonfiles/gameevent.h:1001` · status partial

RTTI `GameEventNpcShopTalk` · TD `0x143a5adb0` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_d0` |  |
| - | `int` | `m_d4` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403cf190` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403cf290` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403cf240` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403cf310` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403cf370` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403cf2d0` | `virtual void vfunc_6()` |

### Vftable `0x142d40be0` · subobject +0x0 · 10 slots

COL `0x143235a10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403ea850` | `GameEventNpcShopTalk::~GameEventNpcShopTalk` | - |
| 1 | `0x1403cf190` | `GameEventNpcShopTalk::GetTypeName` | yes |
| 2 | `0x1403cf240` | `GameEventNpcShopTalk::vfunc_2` | yes |
| 3 | `0x1403cf310` | `GameEventNpcShopTalk::vfunc_3` | yes |
| 4 | `0x1403cf370` | `GameEventNpcShopTalk::vfunc_4` | yes |
| 5 | `0x1403cf290` | `GameEventNpcShopTalk::OnStart` | yes |
| 6 | `0x1403cf2d0` | `GameEventNpcShopTalk::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventNpcShopTalk@@6B@`

## GameEventOnlinePatch

**class** · size 0xd0 (pin) · bases `GameEvent` (source) · vftable `0x142d448a8` · source `src/ms2/commonfiles/gameeventlobbymap.h:46` · status partial

RTTI `GameEventOnlinePatch` · TD `0x143a5bb28` · 1 RTTI vftables, 10 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | - | `virtual CStringW GetTypeName()` |
| 1 | own | `OnStart` | - | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3(Unk_GEOut*`<br>`out)` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4(Unk_GEIn* in)` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |

### Vftable `0x142d448a8` · subobject +0x0 · 10 slots

COL `0x143237d90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14041caf0` | `GameEventOnlinePatch::~GameEventOnlinePatch` | - |
| 1 | `0x14041c880` | `GameEventOnlinePatch::GetTypeName` | yes |
| 2 | `0x14041c920` | `GameEventOnlinePatch::vfunc_2` | yes |
| 3 | `0x14041c930` | `GameEventOnlinePatch::vfunc_3` | yes |
| 4 | `0x14041c960` | `GameEventOnlinePatch::vfunc_4` | yes |
| 5 | `0x14041c990` | `GameEventOnlinePatch::OnStart` | yes |
| 6 | `0x14041c9a0` | `GameEventOnlinePatch::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventOnlinePatch@@6B@`

## GameEventOntime

**class** · size 0xe0 (pin) · bases `GameEvent` (source) · vftable `0x142d3f428` · source `src/ms2/commonfiles/gameevent.h:1014` · status partial

RTTI `GameEventOntime` · TD `0x143a5a038` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `MS2Ptr<OntimeEventContext>` | `m_d0` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403bd600` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403bdc50` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403bd6c0` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403bdb80` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403bdbe0` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403bdd00` | `virtual void vfunc_6()` |

### Vftable `0x142d3f428` · subobject +0x0 · 10 slots

COL `0x143233328` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403ea890` | `GameEventOntime::~GameEventOntime` | - |
| 1 | `0x1403bd600` | `GameEventOntime::GetTypeName` | yes |
| 2 | `0x1403bd6c0` | `GameEventOntime::vfunc_2` | yes |
| 3 | `0x1403bdb80` | `GameEventOntime::vfunc_3` | yes |
| 4 | `0x1403bdbe0` | `GameEventOntime::vfunc_4` | yes |
| 5 | `0x1403bdc50` | `GameEventOntime::OnStart` | yes |
| 6 | `0x1403bdd00` | `GameEventOntime::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventOntime@@6B@`

## GameEventPCBangSAHotTime

**class** · size 0xf0 (pin) · bases `GameEventSAHotTime` (source) · vftable `0x142d3f1c0` · source `src/ms2/commonfiles/gameevent.h:1041` · status partial

RTTI `GameEventPCBangSAHotTime` · TD `0x143a59ee8` · 1 RTTI vftables, 10 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEventSAHotTime` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403bc180` | `virtual CStringW GetTypeName(`<br>`)` |

### Vftable `0x142d3f1c0` · subobject +0x0 · 10 slots

COL `0x143232f30` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403ea8d0` | `GameEventPCBangSAHotTime::`<br>`~GameEventPCBangSAHotTime` | - |
| 1 | `0x1403bc180` | `GameEventPCBangSAHotTime::GetTypeName` | yes |
| 2 | `0x1403bba50` | `GameEventSAHotTime::vfunc_2` | yes |
| 3 | `0x1403bbc60` | `GameEventSAHotTime::vfunc_3` | yes |
| 4 | `0x1403bbd30` | `GameEventSAHotTime::vfunc_4` | yes |
| 5 | `0x1403bbf30` | `GameEventSAHotTime::OnStart` | yes |
| 6 | `0x1403bc0c0` | `GameEventSAHotTime::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventPCBangSAHotTime@@6B@`

## GameEventPetBattleExp

**class** · size 0xd8 (pin) · bases `GameEvent` (source) · vftable `0x142d40660` · source `src/ms2/commonfiles/gameevent.h:1047` · status partial

RTTI `GameEventPetBattleExp` · TD `0x143a5aaa0` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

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
| 0 | own | `GetTypeName` | `0x1403ca260` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403ca400` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403ca320` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403ca350` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403ca3a0` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403ca440` | `virtual void vfunc_6()` |

### Vftable `0x142d40660` · subobject +0x0 · 10 slots

COL `0x143235110` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403ea910` | `GameEventPetBattleExp::`<br>`~GameEventPetBattleExp` | - |
| 1 | `0x1403ca260` | `GameEventPetBattleExp::GetTypeName` | yes |
| 2 | `0x1403ca320` | `GameEventPetBattleExp::vfunc_2` | yes |
| 3 | `0x1403ca350` | `GameEventPetBattleExp::vfunc_3` | yes |
| 4 | `0x1403ca3a0` | `GameEventPetBattleExp::vfunc_4` | yes |
| 5 | `0x1403ca400` | `GameEventPetBattleExp::OnStart` | yes |
| 6 | `0x1403ca440` | `GameEventPetBattleExp::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventPetBattleExp@@6B@`

## GameEventPetComposeSale

**class** · size 0xd8 (pin) · bases `GameEvent` (source) · vftable `0x142d406b8` · source `src/ms2/commonfiles/gameevent.h:1060` · status partial

RTTI `GameEventPetComposeSale` · TD `0x143a5aad0` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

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
| 0 | own | `GetTypeName` | `0x1403ca4d0` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403ca670` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403ca590` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403ca5c0` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403ca610` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403ca6b0` | `virtual void vfunc_6()` |

### Vftable `0x142d406b8` · subobject +0x0 · 10 slots

COL `0x1432351a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403ea950` | `GameEventPetComposeSale::`<br>`~GameEventPetComposeSale` | - |
| 1 | `0x1403ca4d0` | `GameEventPetComposeSale::GetTypeName` | yes |
| 2 | `0x1403ca590` | `GameEventPetComposeSale::vfunc_2` | yes |
| 3 | `0x1403ca5c0` | `GameEventPetComposeSale::vfunc_3` | yes |
| 4 | `0x1403ca610` | `GameEventPetComposeSale::vfunc_4` | yes |
| 5 | `0x1403ca670` | `GameEventPetComposeSale::OnStart` | yes |
| 6 | `0x1403ca6b0` | `GameEventPetComposeSale::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventPetComposeSale@@6B@`

## GameEventPetMastery

**class** · size 0xd8 (pin) · bases `GameEvent` (source) · vftable `0x142d40608` · source `src/ms2/commonfiles/gameevent.h:1073` · status partial

RTTI `GameEventPetMastery` · TD `0x143a5aa70` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned` | `m_d0` | type 1 value |
| - | `unsigned` | `m_d4` | type 2 value |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403c9df0` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403ca160` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403c9ec0` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403ca070` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403ca0d0` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403ca1c0` | `virtual void vfunc_6()` |

### Vftable `0x142d40608` · subobject +0x0 · 10 slots

COL `0x143235080` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403ea990` | `GameEventPetMastery::~GameEventPetMastery` | - |
| 1 | `0x1403c9df0` | `GameEventPetMastery::GetTypeName` | yes |
| 2 | `0x1403c9ec0` | `GameEventPetMastery::vfunc_2` | yes |
| 3 | `0x1403ca070` | `GameEventPetMastery::vfunc_3` | yes |
| 4 | `0x1403ca0d0` | `GameEventPetMastery::vfunc_4` | yes |
| 5 | `0x1403ca160` | `GameEventPetMastery::OnStart` | yes |
| 6 | `0x1403ca1c0` | `GameEventPetMastery::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventPetMastery@@6B@`

## GameEventPremiumMarketSale

**class** · size 0xf0 (pin) · bases `GameEvent` (source) · vftable `0x142d3f5e0` · source `src/ms2/commonfiles/gameevent.h:1086` · status partial

RTTI `GameEventPremiumMarketSale` · TD `0x143a5a120` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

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
| - | `std::set<int>` | `m_d8` | from the comma separated m_70 |
| - | `int` | `m_e8` |  |
| - | `int` | `m_pad_ec` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403bec80` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403bf000` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403bed60` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403bedd0` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403beee0` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403bf1a0` | `virtual void vfunc_6()` |

### Vftable `0x142d3f5e0` · subobject +0x0 · 10 slots

COL `0x1432335f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403ea9d0` | `GameEventPremiumMarketSale::`<br>`~GameEventPremiumMarketSale` | - |
| 1 | `0x1403bec80` | `GameEventPremiumMarketSale::GetTypeName` | yes |
| 2 | `0x1403bed60` | `GameEventPremiumMarketSale::vfunc_2` | yes |
| 3 | `0x1403bedd0` | `GameEventPremiumMarketSale::vfunc_3` | yes |
| 4 | `0x1403beee0` | `GameEventPremiumMarketSale::vfunc_4` | yes |
| 5 | `0x1403bf000` | `GameEventPremiumMarketSale::OnStart` | yes |
| 6 | `0x1403bf1a0` | `GameEventPremiumMarketSale::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventPremiumMarketSale@@6B@`

## GameEventPublicTest

**class** · size 0xd0 (pin) · bases `GameEvent` (source) · vftable `0x142d40ea0` · source `src/ms2/commonfiles/gameevent.h:1102` · status partial

RTTI `GameEventPublicTest` · TD `0x143a5af48` · 1 RTTI vftables, 10 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403d15e0` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403d16b0` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403d16a0` | `virtual void vfunc_2()` |
| 6 | own | `vfunc_6` | `0x1403d16e0` | `virtual void vfunc_6()` |

### Vftable `0x142d40ea0` · subobject +0x0 · 10 slots

COL `0x143235e90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eaa10` | `GameEventPublicTest::~GameEventPublicTest` | - |
| 1 | `0x1403d15e0` | `GameEventPublicTest::GetTypeName` | yes |
| 2 | `0x1403d16a0` | `GameEventPublicTest::vfunc_2` | yes |
| 3 | `0x1402e2190` | `GameEvent::vfunc_3` | yes |
| 4 | `0x1402e21d0` | `GameEvent::vfunc_4` | yes |
| 5 | `0x1403d16b0` | `GameEventPublicTest::OnStart` | yes |
| 6 | `0x1403d16e0` | `GameEventPublicTest::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventPublicTest@@6B@`

## GameEventQuestAdditionalReward

**class** · size 0xe8 (pin) · bases `GameEvent` (source) · vftable `0x142d40030` · source `src/ms2/commonfiles/gameevent.h:1111` · status partial

RTTI `GameEventQuestAdditionalReward` · TD `0x143a5a700` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned` | `m_d0` | m_68 (a short on the wire) |
| - | `unsigned` | `m_d4` | m_70 (a short on the wire) |
| - | `MS2Ptr<`<br>`QuestAdditionalRewardContext>` | `m_d8` | m_78 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403c6ae0` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403c6c90` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403c6c10` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403c6d50` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403c6dd0` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403c6d10` | `virtual void vfunc_6()` |

### Vftable `0x142d40030` · subobject +0x0 · 10 slots

COL `0x1432346f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eaa50` | `GameEventQuestAdditionalReward::`<br>`~GameEventQuestAdditionalReward` | - |
| 1 | `0x1403c6ae0` | `GameEventQuestAdditionalReward::GetTypeName` | yes |
| 2 | `0x1403c6c10` | `GameEventQuestAdditionalReward::vfunc_2` | yes |
| 3 | `0x1403c6d50` | `GameEventQuestAdditionalReward::vfunc_3` | yes |
| 4 | `0x1403c6dd0` | `GameEventQuestAdditionalReward::vfunc_4` | yes |
| 5 | `0x1403c6c90` | `GameEventQuestAdditionalReward::OnStart` | yes |
| 6 | `0x1403c6d10` | `GameEventQuestAdditionalReward::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventQuestAdditionalReward@@6B@`

## GameEventQuestTag

**class** · size 0xe0 (pin) · bases `GameEvent` (source) · vftable `0x142d3f4d8` · source `src/ms2/commonfiles/gameevent.h:1125` · status partial

RTTI `GameEventQuestTag` · TD `0x143a5a090` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CStringW` | `m_d0` | the quest tag |
| - | `int` | `m_d8` | 1: "IsNewCharacter" type |
| - | `int` | `m_pad_dc` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403be010` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403be3f0` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403be0e0` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403be200` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403be2b0` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403be5c0` | `virtual void vfunc_6()` |

### Vftable `0x142d3f4d8` · subobject +0x0 · 10 slots

COL `0x143233448` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eaa90` | `GameEventQuestTag::~GameEventQuestTag` | - |
| 1 | `0x1403be010` | `GameEventQuestTag::GetTypeName` | yes |
| 2 | `0x1403be0e0` | `GameEventQuestTag::vfunc_2` | yes |
| 3 | `0x1403be200` | `GameEventQuestTag::vfunc_3` | yes |
| 4 | `0x1403be2b0` | `GameEventQuestTag::vfunc_4` | yes |
| 5 | `0x1403be3f0` | `GameEventQuestTag::OnStart` | yes |
| 6 | `0x1403be5c0` | `GameEventQuestTag::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventQuestTag@@6B@`

## GameEventRankDuel

**class** · size 0xe0 (pin) · bases `GameEvent` (source) · vftable `0x142d3ff80` · source `src/ms2/commonfiles/gameevent.h:1139` · status partial

RTTI `GameEventRankDuel` · TD `0x143a5a6a0` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CStringW` | `m_d0` | m_68 |
| - | `int` | `m_d8` | m_80 (when set) |
| - | `int` | `m_pad_dc` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403c6620` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403c6760` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403c66f0` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403c67c0` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403c6810` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403c6790` | `virtual void vfunc_6()` |

### Vftable `0x142d3ff80` · subobject +0x0 · 10 slots

COL `0x1432345d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eaad0` | `GameEventRankDuel::~GameEventRankDuel` | - |
| 1 | `0x1403c6620` | `GameEventRankDuel::GetTypeName` | yes |
| 2 | `0x1403c66f0` | `GameEventRankDuel::vfunc_2` | yes |
| 3 | `0x1403c67c0` | `GameEventRankDuel::vfunc_3` | yes |
| 4 | `0x1403c6810` | `GameEventRankDuel::vfunc_4` | yes |
| 5 | `0x1403c6760` | `GameEventRankDuel::OnStart` | yes |
| 6 | `0x1403c6790` | `GameEventRankDuel::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventRankDuel@@6B@`

## GameEventReactor

**class** · size 0xe0 (pin) · bases `GameEvent` (source) · vftable `0x142d40ce8` · source `src/ms2/commonfiles/gameevent.h:1153` · status partial

RTTI `GameEventReactor` · TD `0x143a5ae48` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `MS2Ptr<ReactorContext>` | `m_d0` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403cfb70` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403cfdd0` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403cfc50` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403cfea0` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403cff10` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403cfe40` | `virtual void vfunc_6()` |

### Vftable `0x142d40ce8` · subobject +0x0 · 10 slots

COL `0x143235bc0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eab10` | `GameEventReactor::~GameEventReactor` | - |
| 1 | `0x1403cfb70` | `GameEventReactor::GetTypeName` | yes |
| 2 | `0x1403cfc50` | `GameEventReactor::vfunc_2` | yes |
| 3 | `0x1403cfea0` | `GameEventReactor::vfunc_3` | yes |
| 4 | `0x1403cff10` | `GameEventReactor::vfunc_4` | yes |
| 5 | `0x1403cfdd0` | `GameEventReactor::OnStart` | yes |
| 6 | `0x1403cfe40` | `GameEventReactor::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventReactor@@6B@`

## GameEventReturnUser

**class** · size 0xf0 (pin) · bases `GameEvent` (source) · vftable `0x142d44a18` · source `src/ms2/commonfiles/gameeventreturnuser.h:10` · status partial

RTTI `GameEventReturnUser` · TD `0x143a5bb80` · 1 RTTI vftables, 10 slots · flags: rtti-vftables

> // GameEventReturnUser (RTTI .?AVGameEventReturnUser@@, registered by name "GameEventReturnUser"; 0xf0 bytes), the

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xd0 | `MS2Ptr<Unk_RuAux>` | `m_d0` | (never filled in this unit) |
| +0xe0 | `MS2Ptr<MentoringContext>` | `m_e0` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x14041cbb0` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x14041cda0` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x14041ccf0` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x14041cd00` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x14041cd50` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x14041ce30` | `virtual void vfunc_6()` |

### Vftable `0x142d44a18` · subobject +0x0 · 10 slots

COL `0x143237ea0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14041d0e0` | `GameEventReturnUser::~GameEventReturnUser` | - |
| 1 | `0x14041cbb0` | `GameEventReturnUser::GetTypeName` | yes |
| 2 | `0x14041ccf0` | `GameEventReturnUser::vfunc_2` | yes |
| 3 | `0x14041cd00` | `GameEventReturnUser::vfunc_3` | yes |
| 4 | `0x14041cd50` | `GameEventReturnUser::vfunc_4` | yes |
| 5 | `0x14041cda0` | `GameEventReturnUser::OnStart` | yes |
| 6 | `0x14041ce30` | `GameEventReturnUser::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventReturnUser@@6B@`

## GameEventRps

**class** · size 0xe0 (pin) · bases `GameEvent` (source) · vftable `0x142d40b88` · source `src/ms2/commonfiles/gameevent.h:1166` · status partial

RTTI `GameEventRps` · TD `0x143a5ad88` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `MS2Ptr<RpsContext>` | `m_d0` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403ce820` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403ceaa0` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403ce900` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403ceb70` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403cebe0` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403ceb10` | `virtual void vfunc_6()` |

### Vftable `0x142d40b88` · subobject +0x0 · 10 slots

COL `0x143235980` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eab50` | `GameEventRps::~GameEventRps` | - |
| 1 | `0x1403ce820` | `GameEventRps::GetTypeName` | yes |
| 2 | `0x1403ce900` | `GameEventRps::vfunc_2` | yes |
| 3 | `0x1403ceb70` | `GameEventRps::vfunc_3` | yes |
| 4 | `0x1403cebe0` | `GameEventRps::vfunc_4` | yes |
| 5 | `0x1403ceaa0` | `GameEventRps::OnStart` | yes |
| 6 | `0x1403ceb10` | `GameEventRps::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventRps@@6B@`

## GameEventSAHotTime

**class** · size 0xf0 (pin) · bases `GameEvent` (source) · vftable `0x142d3f168` · source `src/ms2/commonfiles/gameevent.h:1026` · status partial

RTTI `GameEventSAHotTime` · TD `0x143a59eb8` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `std::map<int, int>` | `m_d0` | SA stat id -> value |
| - | `CStringW` | `m_e0` | the m_80 notice with "\n"<br>unescaped |
| - | `int` | `m_e8` | 1 for the PC bang variant |
| - | `int` | `m_pad_ec` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403bb960` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403bbf30` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403bba50` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403bbc60` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403bbd30` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403bc0c0` | `virtual void vfunc_6()` |

### Vftable `0x142d3f168` · subobject +0x0 · 10 slots

COL `0x143232ea0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eab90` | `GameEventSAHotTime::~GameEventSAHotTime` | - |
| 1 | `0x1403bb960` | `GameEventSAHotTime::GetTypeName` | yes |
| 2 | `0x1403bba50` | `GameEventSAHotTime::vfunc_2` | yes |
| 3 | `0x1403bbc60` | `GameEventSAHotTime::vfunc_3` | yes |
| 4 | `0x1403bbd30` | `GameEventSAHotTime::vfunc_4` | yes |
| 5 | `0x1403bbf30` | `GameEventSAHotTime::OnStart` | yes |
| 6 | `0x1403bc0c0` | `GameEventSAHotTime::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventSAHotTime@@6B@`

## GameEventSale

**class** · size 0xd8 (pin) · bases `GameEvent` (source) · vftable `0x142d3f950` · source `src/ms2/commonfiles/gameevent.h:1179` · status partial

RTTI `GameEventSale` · TD `0x143a5a328` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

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
| 2 | own | `vfunc_2` | `0x1403c1000` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403c1030` | `virtual void vfunc_3(Unk_GEOut*`<br>`out)` |
| 4 | own | `vfunc_4` | `0x1403c1080` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |

### Vftable `0x142d3f950` · subobject +0x0 · 10 slots

COL `0x143233b98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eabd0` | `GameEventSale::~GameEventSale` | - |
| 1 | `0x1401f8450` | `ClassObject::GetTypeName` | yes |
| 2 | `0x1403c1000` | `GameEventSale::vfunc_2` | yes |
| 3 | `0x1403c1030` | `GameEventSale::vfunc_3` | yes |
| 4 | `0x1403c1080` | `GameEventSale::vfunc_4` | yes |
| 5 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 6 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventSale@@6B@`

## GameEventSaleAutoFishing

**class** · size 0xe0 (pin) · bases `GameEvent` (source) · vftable `0x142d3f6e8` · source `src/ms2/commonfiles/gameevent.h:1189` · status partial

RTTI `GameEventSaleAutoFishing` · TD `0x143a5a1b8` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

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
| 0 | own | `GetTypeName` | `0x1403bf750` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403bf990` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403bf810` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403bf860` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403bf8d0` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403bfa10` | `virtual void vfunc_6()` |

### Vftable `0x142d3f6e8` · subobject +0x0 · 10 slots

COL `0x1432337a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eac10` | `GameEventSaleAutoFishing::`<br>`~GameEventSaleAutoFishing` | - |
| 1 | `0x1403bf750` | `GameEventSaleAutoFishing::GetTypeName` | yes |
| 2 | `0x1403bf810` | `GameEventSaleAutoFishing::vfunc_2` | yes |
| 3 | `0x1403bf860` | `GameEventSaleAutoFishing::vfunc_3` | yes |
| 4 | `0x1403bf8d0` | `GameEventSaleAutoFishing::vfunc_4` | yes |
| 5 | `0x1403bf990` | `GameEventSaleAutoFishing::OnStart` | yes |
| 6 | `0x1403bfa10` | `GameEventSaleAutoFishing::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventSaleAutoFishing@@6B@`

## GameEventSaleAutoPlayInstrument

**class** · size 0xe0 (pin) · bases `GameEvent` (source) · vftable `0x142d3f740` · source `src/ms2/commonfiles/gameevent.h:1203` · status partial

RTTI `GameEventSaleAutoPlayInstrument` · TD `0x143a5a1e8` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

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
| 0 | own | `GetTypeName` | `0x1403bfae0` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403bfd20` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403bfba0` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403bfbf0` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403bfc60` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403bfda0` | `virtual void vfunc_6()` |

### Vftable `0x142d3f740` · subobject +0x0 · 10 slots

COL `0x143233838` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eac50` | `GameEventSaleAutoPlayInstrument::`<br>`~GameEventSaleAutoPlayInstrument` | - |
| 1 | `0x1403bfae0` | `GameEventSaleAutoPlayInstrument::`<br>`GetTypeName` | yes |
| 2 | `0x1403bfba0` | `GameEventSaleAutoPlayInstrument::vfunc_2` | yes |
| 3 | `0x1403bfbf0` | `GameEventSaleAutoPlayInstrument::vfunc_3` | yes |
| 4 | `0x1403bfc60` | `GameEventSaleAutoPlayInstrument::vfunc_4` | yes |
| 5 | `0x1403bfd20` | `GameEventSaleAutoPlayInstrument::OnStart` | yes |
| 6 | `0x1403bfda0` | `GameEventSaleAutoPlayInstrument::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventSaleAutoPlayInstrument@@6B@`

## GameEventSaleBeautyShop

**class** · size 0xe0 (pin) · bases `GameEvent` (source) · vftable `0x142d3f218` · source `src/ms2/commonfiles/gameevent.h:1217` · status partial

RTTI `GameEventSaleBeautyShop` · TD `0x143a59f18` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_d0` |  |
| - | `int` | `m_d4` |  |
| - | `int` | `m_d8` |  |
| - | `int` | `m_pad_dc` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403bc280` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403bc4f0` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403bc340` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403bc3b0` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403bc430` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403bc560` | `virtual void vfunc_6()` |

### Vftable `0x142d3f218` · subobject +0x0 · 10 slots

COL `0x143232fc8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eac90` | `GameEventSaleBeautyShop::`<br>`~GameEventSaleBeautyShop` | - |
| 1 | `0x1403bc280` | `GameEventSaleBeautyShop::GetTypeName` | yes |
| 2 | `0x1403bc340` | `GameEventSaleBeautyShop::vfunc_2` | yes |
| 3 | `0x1403bc3b0` | `GameEventSaleBeautyShop::vfunc_3` | yes |
| 4 | `0x1403bc430` | `GameEventSaleBeautyShop::vfunc_4` | yes |
| 5 | `0x1403bc4f0` | `GameEventSaleBeautyShop::OnStart` | yes |
| 6 | `0x1403bc560` | `GameEventSaleBeautyShop::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventSaleBeautyShop@@6B@`

## GameEventSaleChat

**class** · size 0xe0 (pin) · bases `GameEvent` (source) · vftable `0x142d3f110` · source `src/ms2/commonfiles/gameevent.h:1232` · status partial

RTTI `GameEventSaleChat` · TD `0x143a59e90` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_d0` |  |
| - | `int` | `m_d4` |  |
| - | `int` | `m_d8` |  |
| - | `int` | `m_pad_dc` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403bb570` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403bb790` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403bb650` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403bb6a0` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403bb700` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403bb7e0` | `virtual void vfunc_6()` |

### Vftable `0x142d3f110` · subobject +0x0 · 10 slots

COL `0x143232e10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eacd0` | `GameEventSaleChat::~GameEventSaleChat` | - |
| 1 | `0x1403bb570` | `GameEventSaleChat::GetTypeName` | yes |
| 2 | `0x1403bb650` | `GameEventSaleChat::vfunc_2` | yes |
| 3 | `0x1403bb6a0` | `GameEventSaleChat::vfunc_3` | yes |
| 4 | `0x1403bb700` | `GameEventSaleChat::vfunc_4` | yes |
| 5 | `0x1403bb790` | `GameEventSaleChat::OnStart` | yes |
| 6 | `0x1403bb7e0` | `GameEventSaleChat::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventSaleChat@@6B@`

## GameEventSaleEnchant

**class** · size 0xd8 (pin) · bases `GameEvent` (source) · vftable `0x142d3f480` · source `src/ms2/commonfiles/gameevent.h:1247` · status partial

RTTI `GameEventSaleEnchant` · TD `0x143a5a060` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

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
| 0 | own | `GetTypeName` | `0x1403bdda0` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403bdf40` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403bde60` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403bde90` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403bdee0` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403bdf80` | `virtual void vfunc_6()` |

### Vftable `0x142d3f480` · subobject +0x0 · 10 slots

COL `0x1432333b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403ead10` | `GameEventSaleEnchant::~GameEventSaleEnchant` | - |
| 1 | `0x1403bdda0` | `GameEventSaleEnchant::GetTypeName` | yes |
| 2 | `0x1403bde60` | `GameEventSaleEnchant::vfunc_2` | yes |
| 3 | `0x1403bde90` | `GameEventSaleEnchant::vfunc_3` | yes |
| 4 | `0x1403bdee0` | `GameEventSaleEnchant::vfunc_4` | yes |
| 5 | `0x1403bdf40` | `GameEventSaleEnchant::OnStart` | yes |
| 6 | `0x1403bdf80` | `GameEventSaleEnchant::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventSaleEnchant@@6B@`

## GameEventSaleGemStoneUpgrade

**class** · size 0xd8 (pin) · bases `GameEventSale` (source) · vftable `0x142d3fa00` · source `src/ms2/commonfiles/gameevent.h:1260` · status partial

RTTI `GameEventSaleGemStoneUpgrade` · TD `0x143a5a380` · 1 RTTI vftables, 10 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEventSale` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403c1440` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403c14f0` | `virtual void OnStart()` |
| 6 | own | `vfunc_6` | `0x1403c1530` | `virtual void vfunc_6()` |

### Vftable `0x142d3fa00` · subobject +0x0 · 10 slots

COL `0x143233cb8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403ead50` | `GameEventSaleGemStoneUpgrade::`<br>`~GameEventSaleGemStoneUpgrade` | - |
| 1 | `0x1403c1440` | `GameEventSaleGemStoneUpgrade::GetTypeName` | yes |
| 2 | `0x1403c1000` | `GameEventSale::vfunc_2` | yes |
| 3 | `0x1403c1030` | `GameEventSale::vfunc_3` | yes |
| 4 | `0x1403c1080` | `GameEventSale::vfunc_4` | yes |
| 5 | `0x1403c14f0` | `GameEventSaleGemStoneUpgrade::OnStart` | yes |
| 6 | `0x1403c1530` | `GameEventSaleGemStoneUpgrade::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventSaleGemStoneUpgrade@@6B@`

## GameEventSaleHousing

**class** · size 0x100 (pin) · bases `GameEvent` (source) · vftable `0x142d3fc68` · source `src/ms2/commonfiles/gameevent.h:1268` · status partial

RTTI `GameEventSaleHousing` · TD `0x143a5a4e8` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `ATL::CRBMultiMap<Unk_SaleHousingKey,`<br>`MS2Ptr<SaleCube> >` | `m_d0` | by SaleCube::m_18 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403c3450` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403c3800` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403c3520` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403c3880` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403c39d0` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403c3850` | `virtual void vfunc_6()` |

### Vftable `0x142d3fc68` · subobject +0x0 · 10 slots

COL `0x1432340b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403ead90` | `GameEventSaleHousing::~GameEventSaleHousing` | - |
| 1 | `0x1403c3450` | `GameEventSaleHousing::GetTypeName` | yes |
| 2 | `0x1403c3520` | `GameEventSaleHousing::vfunc_2` | yes |
| 3 | `0x1403c3880` | `GameEventSaleHousing::vfunc_3` | yes |
| 4 | `0x1403c39d0` | `GameEventSaleHousing::vfunc_4` | yes |
| 5 | `0x1403c3800` | `GameEventSaleHousing::OnStart` | yes |
| 6 | `0x1403c3850` | `GameEventSaleHousing::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventSaleHousing@@6B@`

## GameEventSaleItemsRestricted

**class** · size 0xf0 (pin) · bases `GameEvent` (source) · vftable `0x142d40500` · source `src/ms2/commonfiles/gameevent.h:1282` · status partial

RTTI `GameEventSaleItemsRestricted` · TD `0x143a5a9d0` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `ATL::CAtlArray<unsigned>` | `m_d0` | item ids (m_68) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403c9490` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403c9690` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403c9550` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403c95f0` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403c9630` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403c96f0` | `virtual void vfunc_6()` |

### Vftable `0x142d40500` · subobject +0x0 · 10 slots

COL `0x143234ed0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eadd0` | `GameEventSaleItemsRestricted::`<br>`~GameEventSaleItemsRestricted` | - |
| 1 | `0x1403c9490` | `GameEventSaleItemsRestricted::GetTypeName` | yes |
| 2 | `0x1403c9550` | `GameEventSaleItemsRestricted::vfunc_2` | yes |
| 3 | `0x1403c95f0` | `GameEventSaleItemsRestricted::vfunc_3` | yes |
| 4 | `0x1403c9630` | `GameEventSaleItemsRestricted::vfunc_4` | yes |
| 5 | `0x1403c9690` | `GameEventSaleItemsRestricted::OnStart` | yes |
| 6 | `0x1403c96f0` | `GameEventSaleItemsRestricted::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventSaleItemsRestricted@@6B@`

## GameEventSaleLapenshardUpgradeRGB

**class** · size 0xd8 (pin) · bases `GameEventSale` (source) · vftable `0x142d413c8` · source `src/ms2/commonfiles/gameevent.h:1295` · status partial

RTTI `GameEventSaleLapenshardUpgradeRGB` · TD `0x143a5b238` · 1 RTTI vftables, 10 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEventSale` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403d69e0` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403d6a70` | `virtual void OnStart()` |
| 6 | own | `vfunc_6` | `0x1403d6ab0` | `virtual void vfunc_6()` |

### Vftable `0x142d413c8` · subobject +0x0 · 10 slots

COL `0x143236700` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eae10` | `GameEventSaleLapenshardUpgradeRGB::`<br>`~GameEventSaleLapenshardUpgradeRGB` | - |
| 1 | `0x1403d69e0` | `GameEventSaleLapenshardUpgradeRGB::`<br>`GetTypeName` | yes |
| 2 | `0x1403c1000` | `GameEventSale::vfunc_2` | yes |
| 3 | `0x1403c1030` | `GameEventSale::vfunc_3` | yes |
| 4 | `0x1403c1080` | `GameEventSale::vfunc_4` | yes |
| 5 | `0x1403d6a70` | `GameEventSaleLapenshardUpgradeRGB::OnStart` | yes |
| 6 | `0x1403d6ab0` | `GameEventSaleLapenshardUpgradeRGB::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventSaleLapenshardUpgradeRGB@@6B@`

## GameEventSalePetCrystal

**class** · size 0xd8 (pin) · bases `GameEvent` (source) · vftable `0x142d41210` · source `src/ms2/commonfiles/gameevent.h:1303` · status partial

RTTI `GameEventSalePetCrystal` · TD `0x143a5b140` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_d0` | the sale rate (m_68) |
| - | `int` | `m_pad_d4` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403d5140` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403d52e0` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403d5200` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403d5230` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403d5280` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403d5320` | `virtual void vfunc_6()` |

### Vftable `0x142d41210` · subobject +0x0 · 10 slots

COL `0x143236430` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eae50` | `GameEventSalePetCrystal::`<br>`~GameEventSalePetCrystal` | - |
| 1 | `0x1403d5140` | `GameEventSalePetCrystal::GetTypeName` | yes |
| 2 | `0x1403d5200` | `GameEventSalePetCrystal::vfunc_2` | yes |
| 3 | `0x1403d5230` | `GameEventSalePetCrystal::vfunc_3` | yes |
| 4 | `0x1403d5280` | `GameEventSalePetCrystal::vfunc_4` | yes |
| 5 | `0x1403d52e0` | `GameEventSalePetCrystal::OnStart` | yes |
| 6 | `0x1403d5320` | `GameEventSalePetCrystal::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventSalePetCrystal@@6B@`

## GameEventSaleRemake

**class** · size 0xd8 (pin) · bases `GameEvent` (source) · vftable `0x142d3f9a8` · source `src/ms2/commonfiles/gameevent.h:1316` · status partial

RTTI `GameEventSaleRemake` · TD `0x143a5a350` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_d0` |  |
| - | `int` | `m_d4` | streamed as a byte |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x1403c1140` | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | `0x1403c1350` | `virtual void OnStart()` |
| 2 | own | `vfunc_2` | `0x1403c1210` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1403c1260` | `virtual void vfunc_3(`<br>`Unk_GEOut* out)` |
| 4 | own | `vfunc_4` | `0x1403c12c0` | `virtual void vfunc_4(Unk_GEIn*`<br>`in)` |
| 6 | own | `vfunc_6` | `0x1403c13a0` | `virtual void vfunc_6()` |

### Vftable `0x142d3f9a8` · subobject +0x0 · 10 slots

COL `0x143233c28` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eae90` | `GameEventSaleRemake::~GameEventSaleRemake` | - |
| 1 | `0x1403c1140` | `GameEventSaleRemake::GetTypeName` | yes |
| 2 | `0x1403c1210` | `GameEventSaleRemake::vfunc_2` | yes |
| 3 | `0x1403c1260` | `GameEventSaleRemake::vfunc_3` | yes |
| 4 | `0x1403c12c0` | `GameEventSaleRemake::vfunc_4` | yes |
| 5 | `0x1403c1350` | `GameEventSaleRemake::OnStart` | yes |
| 6 | `0x1403c13a0` | `GameEventSaleRemake::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventSaleRemake@@6B@`

---
[Class Atlas](Class-Atlas) · [Class Atlas - commonfiles](Class-Atlas---commonfiles)

