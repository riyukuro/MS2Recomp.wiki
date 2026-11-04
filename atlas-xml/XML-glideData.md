# XML table `glideData.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `glideData.xml` |
| Source unit | `src/ms2/commonfiles/skilloverlapcompare.cpp` |
| Loader | `LoadGlideData` (0x1407eef70) in `src/ms2/commonfiles/`<br>`skilloverlapcompare.cpp` |
| Category | common |
| Attributes | 75 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `basic`
- `basic > kinds`
- `basic > stateAttr`
- `basic > ui`
- `beginCondition`
- `condition`
- `condition > weapon`
- `push`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |
| `feature` | `CStringW` | `strFeatureA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1058 |
| `feature` | `CStringW` | `strFeatureB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1059 |
| `locale` | `CStringW` | `strLocaleA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1070 |
| `locale` | `CStringW` | `strLocaleB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1071 |
| `hasBuffCount` | `ATL::`<br>`CAtlArray<`<br>`unsigned>` | `m_arrHasBuffCount` |  |  | `Load`<br>0x1407e5cc0 | 193 |
| `targetCheckRange` | `unsigned`<br>`int` | `m_nTargetCheckRange` |  |  | `Load`<br>0x1407e6080 | 277 |
| `targetCheckMinRange` | `unsigned`<br>`int` | `m_nTargetCheckMinRange` |  |  | `Load`<br>0x1407e6080 | 278 |
| `targetInRangeCount` | `unsigned`<br>`int` | `m_nTargetInRangeCount` |  |  | `Load`<br>0x1407e6080 | 279 |
| `targetFriendly` | `unsigned`<br>`int` | `m_nTargetFriendly` |  |  | `Load`<br>0x1407e6080 | 280 |
| `hasBuffID` | `unsigned`<br>`int` | `m_nHasBuffID` |  |  | `Load`<br>0x1407e6250 | 321 |
| `hasBuffOwner` | `bool` | `m_bHasBuffOwner` |  |  | `Load`<br>0x1407e6250 | 322 |
| `hasBuffCount` | `unsigned`<br>`int` | `m_nHasBuffCount` |  |  | `Load`<br>0x1407e6250 | 323 |
| `hasNotBuffID` | `unsigned`<br>`int` | `m_nHasNotBuffID` |  |  | `Load`<br>0x1407e6250 | 324 |
| `hasNotBuffOwner` | `bool` | `m_bHasNotBuffOwner` |  |  | `Load`<br>0x1407e6250 | 325 |
| `id` | `unsigned`<br>`int` | `m_nId` |  |  | `Load`<br>0x1407e9130 | 816 |
| `originID` | `unsigned`<br>`int` | `m_nOriginId` |  |  | `Load`<br>0x1407e9130 | 817 |

## Element `basic`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `mainType` | `BuffMainType` | `m_eMainType` |  | `BuffMainType`<br>(BuffMainType_None) | `Load`<br>0x1407e9130 | 821 |
| `param1` | `int` | `m_nParam1` |  |  | `Load`<br>0x1407e9130 | 822 |
| `paramStr` | `CString` | `m_strParamStr` |  |  | `Load`<br>0x1407e9130 | 823 |

## Element `basic > kinds`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `rangeType` | `SkillRangeType` | `m_eRangeType` |  | `SkillRangeType`<br>(SkillRangeType_None) | `Load`<br>0x1407e9130 | 839 |
| `groupType` | `SkillGroupType` | `m_eGroupType` |  | `SkillGroupType`<br>(SkillGroupType_None) | `Load`<br>0x1407e9130 | 840 |
| `jump` | `unsigned`<br>`int` | `m_nJump` |  |  | `Load`<br>0x1407e9130 | 841 |
| `continue` | `bool` | `m_bContinue` |  |  | `Load`<br>0x1407e9130 | 842 |
| `element` | `ElementType` | `m_eElement` |  | `ElementType`<br>(ElementType_None) | `Load`<br>0x1407e9130 | 843 |
| `offsetNameTag` | `int` | `m_nOffsetNameTag` |  |  | `Load`<br>0x1407e9130 | 844 |
| `immediateActive` | `SkillImmediateActive` | `m_eImmediateActive` |  | `SkillImmediateActive`<br>(SkillImmediateActive_None) | `Load`<br>0x1407e9130 | 845 |
| `unrideOnUse` | `bool` | `m_bUnrideOnUse` |  |  | `Load`<br>0x1407e9130 | 846 |
| `releaseObjectWeapon` | `bool` | `m_bReleaseObjectWeapon` |  |  | `Load`<br>0x1407e9130 | 847 |
| `disableWater` | `bool` | `m_bDisableWater` |  |  | `Load`<br>0x1407e9130 | 848 |
| `holdAttack` | `bool` | `m_bHoldAttack` |  |  | `Load`<br>0x1407e9130 | 849 |
| `groupIDs` | `unsigned`<br>`int` | `m_nGroupIDs` |  |  | `Load`<br>0x1407e9130 | 850 |

## Element `basic > stateAttr`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `battle` | `bool` | `m_bBattle` |  |  | `Load`<br>0x1407e9130 | 855 |
| `superArmor` | `int` | `m_nSuperArmor` |  |  | `Load`<br>0x1407e9130 | 856 |
| `superArmorApplyFieldType` | `ApplyFieldType` | `m_eSuperArmorApplyFieldType` |  | `ApplyFieldType`<br>(ApplyFieldType_None) | `Load`<br>0x1407e9130 | 857 |
| `autoTargeting` | `int` | `m_nAutoTargeting` |  |  | `Load`<br>0x1407e9130 | 858 |
| `autoTargetingType` | `unsigned`<br>`int` | `m_nAutoTargetingType` |  |  | `Load`<br>0x1407e9130 | 859 |
| `moveType` | `int` | `m_nMoveType` |  |  | `Load`<br>0x1407e9130 | 860 |
| `notKeepEffect` | `bool` | `m_bNotKeepEffect` |  |  | `Load`<br>0x1407e9130 | 861 |
| `keyIsDown` | `bool` | `m_bKeyIsDown` |  |  | `Load`<br>0x1407e9130 | 862 |
| `useDefaultSkill` | `bool` | `m_bUseDefaultSkill` |  |  | `Load`<br>0x1407e9130 | 863 |
| `useDefaultSkillID` | `unsigned`<br>`int` | `m_nUseDefaultSkillID` |  |  | `Load`<br>0x1407e9130 | 864 |
| `useInGameTime` | `bool` | `m_bUseInGameTime` |  |  | `Load`<br>0x1407e9130 | 865 |
| `cooldownGroupID` | `unsigned`<br>`int` | `m_nCooldownGroupID` |  |  | `Load`<br>0x1407e9130 | 866 |
| `clearCooldownFromPVPZone` | `bool` | `m_bClearCooldownFromPVPZone` |  |  | `Load`<br>0x1407e9130 | 867 |
| `ignoreReduceCooldown` | `bool` | `m_bIgnoreReduceCooldown` |  |  | `Load`<br>0x1407e9130 | 868 |
| `rechargeMaxCount` | `unsigned`<br>`int` | `m_nRechargeMaxCount` |  |  | `Load`<br>0x1407e9130 | 869 |
| `rechargeShareOrigin` | `bool` | `m_bRechargeShareOrigin` |  |  | `Load`<br>0x1407e9130 | 870 |
| `movingInMovekey` | `bool` | `m_bMovingInMovekey` |  |  | `Load`<br>0x1407e9130 | 871 |
| `splashMaxCount` | `unsigned`<br>`int` | `m_nSplashMaxCount` |  |  | `Load`<br>0x1407e9130 | 872 |

## Element `basic > ui`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `icon` | `CString` | `m_strIcon` |  |  | `Load`<br>0x1407e9130 | 827 |
| `attackType` | `SkillAttackType` | `m_eAttackType` |  | `SkillAttackType`<br>(values not<br>recovered) | `Load`<br>0x1407e9130 | 828 |
| `disableChangeSkillIconEffect` | `bool` | `m_bDisableChangeSkillIconEffect` |  |  | `Load`<br>0x1407e9130 | 829 |
| `showCastingBar` | `bool` | `m_bShowCastingBar` |  |  | `Load`<br>0x1407e9130 | 830 |
| `tooltip` | `int` | `m_nTooltip` |  |  | `Load`<br>0x1407e9130 | 831 |
| `paramCastingBar` | `CStringW` | `strParam` |  |  | `Load`<br>0x1407e9130 | 833 |

## Element `beginCondition`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `probability` | `float` | `m_fProbability` |  |  | `Load`<br>0x1407e6610 | 393 |
| `useTargetCountFactor` | `int` | `m_nUseTargetCountFactor` |  |  | `Load`<br>0x1407e6610 | 394 |
| `allowBattleRidingState` | `int` | `m_nAllowBattleRidingState` |  |  | `Load`<br>0x1407e6610 | 395 |
| `onlyBattleRidingState` | `int` | `m_nOnlyBattleRidingState` |  |  | `Load`<br>0x1407e6610 | 396 |

## Element `condition`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `invokeEffectFactor` | `float` | `m_fInvokeEffectFactor` |  |  | `Load`<br>0x1407e6f20 | 527 |
| `defaultRechargingCooldownTime` | `float` | `m_fDefaultRechargingCooldownTime` |  |  | `Load`<br>0x1407e6f20 | 528 |
| `useCoolDownShowUI` | `int` | `m_nUseCoolDownShowUI` |  |  | `Load`<br>0x1407e6f20 | 529 |
| `onlyShadowWorld` | `int` | `m_nOnlyShadowWorld` |  |  | `Load`<br>0x1407e6f20 | 530 |
| `onlyFlyableMap` | `int` | `m_nOnlyFlyableMap` |  |  | `Load`<br>0x1407e6f20 | 531 |
| `allowBattleRidingState` | `int` | `m_nAllowBattleRidingState` |  |  | `Load`<br>0x1407e6f20 | 532 |
| `onlyBattleRidingState` | `int` | `m_nOnlyBattleRidingState` |  |  | `Load`<br>0x1407e6f20 | 533 |
| `sp` | `int` | `m_nSp` |  |  | `Load`<br>0x1407e6f20 | 534 |

## Element `condition > weapon`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `code` | `unsigned int` | `nCode` |  |  | `Load`<br>0x1407e6f20 | 538 |
| `code` | `unsigned int` | `nCode` |  |  | `Load`<br>0x1407e6f20 | 544 |
| `id` | `int` | `nId` |  |  | `Load`<br>0x1407e6f20 | 551 |
| `lh` | `int` | `weapon.m_nLeftHand` |  |  | `Load`<br>0x1407e6f20 | 557 |
| `rh` | `int` | `weapon.m_nRightHand` |  |  | `Load`<br>0x1407e6f20 | 558 |

## Element `push`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `up` | `float` | `m_fUp` |  |  | `FUN_140802d50`<br>0x140802d50 | 457 |
| `back` | `float` | `m_fBack` |  |  | `FUN_140802d50`<br>0x140802d50 | 458 |
