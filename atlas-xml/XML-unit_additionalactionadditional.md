# XML unit additionalactionadditional

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `(path passed in)` |
| Source unit | `src/ms2/commonfiles/additionalactionadditional.cpp` |
| Loader | no single loader; readers: `Load` (0x140170160), `Load` (0x140170a10), `Load` (0x140170c60), `Load` (0x140172a30), `LoadCondition` (0x1401757f0) |
| Category | common |
| Attributes | 238 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `Basic`
- `CancelEffect`
- `Consume`
- `Defensive`
- `DotBuff`
- `DotDamage`
- `Exp`
- `ImmuneEffect`
- `InvokeEffect`
- `ModifyEffectDuration`
- `ModifyOverlapCount`
- `ModifySkillCooldown`
- `Motion`
- `Offensive`
- `OverlapKeepEffectProperty > end > overlap`
- `Recovery`
- `Reflect`
- `RemoveRechargingCount`
- `ResetSkillCoolDownTime`
- `Ridee`
- `Shield`
- `SpecialEffect`
- `Spread`
- `Status`
- `UI`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `randomCast` | `int` | `m_nRandomCast` |  |  | `Load` 0x140170160 | 591 |
| `level` | `CString` |  | `(empty)` |  | `Load` 0x140170160 | 592 |
| `skillID` | `CString` |  | `(empty)` |  | `Load` 0x140170160 | 593 |
| `linkSkillID` | `CString` |  | `(empty)` |  | `Load` 0x140170160 | 594 |
| `skillTarget` | `int` | `m_nSkillTarget` |  |  | `Load` 0x140170160 | 595 |
| `skillOwner` | `int` | `m_nSkillOwner` |  |  | `Load` 0x140170160 | 596 |
| `activeByIntervalTick` | `bool` | `m_bActiveByIntervalTick` |  |  | `Load` 0x140170160 | 599 |
| `probability` | `float` | `m_fProbability` |  |  | `Load` 0x140170160 | 600 |
| `isAllowDead` | `bool` | `m_bIsAllowDead` |  |  | `Load` 0x140170160 | 601 |
| `ownerEvent` | `EventConditionType` | `m_eOwnerEvent` |  | `EventConditionType` (EventConditionType_None) | `Load` 0x140170160 | 602 |
| `ownerEventIgnore` | `bool` | `m_bOwnerEventIgnore` |  |  | `Load` 0x140170160 | 603 |
| `ownerEventSkillID` | `std::vector<unsigned>` | `m_vOwnerEventSkillID` |  |  | `Load` 0x140170160 | 604 |
| `ownerEventNoSkillID` | `std::vector<unsigned>` | `m_vOwnerEventNoSkillID` |  |  | `Load` 0x140170160 | 605 |
| `ownerEventAdditionalID` | `std::vector<unsigned>` | `m_vOwnerEventAdditionalID` |  |  | `Load` 0x140170160 | 606 |
| `ownerAdditionalID` | `unsigned int` | `m_nOwnerAdditionalID` |  |  | `Load` 0x140170160 | 607 |
| `ownerAdditionalLevel` | `unsigned short` | `m_nOwnerAdditionalLevel` |  |  | `Load` 0x140170160 | 608 |
| `ownerAdditionalCount` | `unsigned int` | `m_nOwnerAdditionalCount` |  |  | `Load` 0x140170160 | 609 |
| `ownerAdditionalMine` | `bool` | `m_bOwnerAdditionalMine` |  |  | `Load` 0x140170160 | 610 |
| `ownerNoAdditionalID` | `unsigned int` | `m_nOwnerNoAdditionalID` |  |  | `Load` 0x140170160 | 611 |
| `ownerHpLess` | `float` | `m_fOwnerHpLess` |  |  | `Load` 0x140170160 | 612 |
| `ownerHpOver` | `float` | `m_fOwnerHpOver` |  |  | `Load` 0x140170160 | 613 |
| `ownerSpLess` | `float` | `m_fOwnerSpLess` |  |  | `Load` 0x140170160 | 614 |
| `ownerRange` | `int` | `m_nOwnerRange` |  |  | `Load` 0x140170160 | 615 |
| `ownerRangeCountLess` | `int` | `m_nOwnerRangeCountLess` |  |  | `Load` 0x140170160 | 616 |
| `ownerRangeCountOver` | `int` | `m_nOwnerRangeCountOver` |  |  | `Load` 0x140170160 | 617 |
| `casterAdditionalID` | `unsigned int` | `m_nCasterAdditionalID` |  |  | `Load` 0x140170160 | 618 |
| `casterAdditionalCount` | `unsigned int` | `m_nCasterAdditionalCount` |  |  | `Load` 0x140170160 | 619 |
| `casterNoAdditionalID` | `unsigned int` | `m_nCasterNoAdditionalID` |  |  | `Load` 0x140170160 | 620 |
| `casterEvent` | `EventConditionType` | `m_eCasterEvent` |  | `EventConditionType` (EventConditionType_None) | `Load` 0x140170160 | 621 |
| `targetAdditionalID` | `unsigned int` | `m_nTargetAdditionalID` |  |  | `Load` 0x140170160 | 622 |
| `targetAdditionalCount` | `unsigned int` | `m_nTargetAdditionalCount` |  |  | `Load` 0x140170160 | 623 |
| `targetAdditionalMine` | `bool` | `m_bTargetAdditionalMine` |  |  | `Load` 0x140170160 | 624 |
| `targetNoAdditionalID` | `unsigned int` | `m_nTargetNoAdditionalID` |  |  | `Load` 0x140170160 | 625 |
| `targetNpcIDs` | `std::set<unsigned>` | `m_setTargetNpcIDs` |  |  | `Load` 0x140170160 | 626 |
| `targetHpLess` | `float` | `m_fTargetHpLess` |  |  | `Load` 0x140170160 | 627 |
| `targetNpcOnly` | `bool` | `m_bTargetNpcOnly` |  |  | `Load` 0x140170160 | 628 |
| `skillID` | `unsigned int` | `m_nSkillID` |  |  | `Load` 0x140170a10 | 672 |
| `level` | `unsigned short` | `m_nLevel` |  |  | `Load` 0x140170a10 | 673 |
| `linkSkillID` | `unsigned int` | `m_nLinkSkillID` |  |  | `Load` 0x140170a10 | 674 |
| `delay` | `unsigned long` | `m_nDelay` |  |  | `Load` 0x140170a10 | 675 |
| `removeDelay` | `unsigned long` | `m_nRemoveDelay` |  |  | `Load` 0x140170a10 | 676 |
| `interval` | `unsigned long` | `m_nInterval` |  |  | `Load` 0x140170a10 | 677 |
| `immediateActive` | `int` | `m_nImmediateActive` |  |  | `Load` 0x140170a10 | 678 |
| `fireCount` | `int` | `m_nFireCount` |  |  | `Load` 0x140170a10 | 679 |
| `useDirection` | `int` | `m_nUseDirection` |  |  | `Load` 0x140170a10 | 680 |
| `chainDistance` | `int` | `m_nChainDistance` |  |  | `Load` 0x140170a10 | 681 |
| `id` | `unsigned int` | `m_nID` |  |  | `Load` 0x140170c60 | 709 |
| `mainType` | `BuffMainType` | `m_eMainType` |  | `BuffMainType` (BuffMainType_None) | `Load` 0x140170c60 | 710 |
| `isDebuff` | `bool` | `m_bIsDebuff` |  |  | `Load` 0x140170c60 | 711 |
| `category` | `unsigned int` | `m_nCategory` |  |  | `Load` 0x140170c60 | 712 |
| `skillGroupType` | `SkillGroupType` | `m_eSkillGroupType` |  | `SkillGroupType` (SkillGroupType_None) | `Load` 0x140170c60 | 713 |
| `level` | `unsigned short` | `m_nLevel` |  |  | `Load` 0x140172a30 | 1047 |
| `stringParam` | `CStringW` | `m_strStringParam` |  |  | `Load` 0x140172a30 | 1048 |
| `value` | `int` | `nValue` |  |  | `Load` 0x140172a30 | 1246 |
| `allowDeadState` | `bool` | `m_bAllowDeadState` |  |  | `LoadCondition` 0x1401757f0 | 1580 |
| `onlyShadowWorld` | `bool` | `m_bOnlyShadowWorld` |  |  | `LoadCondition` 0x1401757f0 | 1581 |
| `allowBattleRidingState` | `bool` | `m_bAllowBattleRidingState` |  |  | `LoadCondition` 0x1401757f0 | 1582 |
| `onlyBattleRidingState` | `bool` | `m_bOnlyBattleRidingState` |  |  | `LoadCondition` 0x1401757f0 | 1583 |
| `requireDurationWithoutMove` | `float` | `m_fRequireDurationWithoutMove` |  |  | `LoadCondition` 0x1401757f0 | 1584 |
| `applyPvPZoneType` | `int` | `m_nApplyPvPZoneType` |  |  | `LoadCondition` 0x1401757f0 | 1585 |
| `jobCode` | `unsigned int` | `m_nJobCode` |  |  | `LoadCondition` 0x1401757f0 | 1586 |
| `mapCategory` | `unsigned int` | `m_nMapCategory` |  |  | `LoadCondition` 0x1401757f0 | 1587 |
| `mapContinent` | `int` | `m_nMapContinent` |  |  | `LoadCondition` 0x1401757f0 | 1588 |
| `fieldIDs` | `std::set<unsigned>` | `m_setFieldIDs` |  |  | `LoadCondition` 0x1401757f0 | 1590 |
| `usedSkillIDs` | `std::set<unsigned>` | `m_setUsedSkillIDs` |  |  | `LoadCondition` 0x1401757f0 | 1591 |
| `equipHandL` | `int` | `m_nEquipHandL` |  |  | `LoadCondition` 0x1401757f0 | 1592 |
| `equipHandR` | `int` | `m_nEquipHandR` |  |  | `LoadCondition` 0x1401757f0 | 1593 |
| `hasBuffID` | `unsigned int` | `m_nHasBuffID` |  |  | `LoadCondition` 0x1401757f0 | 1594 |
| `hasBuffLevel` | `unsigned short` | `m_nHasBuffLevel` |  |  | `LoadCondition` 0x1401757f0 | 1595 |
| `hasBuffCount` | `unsigned int` | `m_nHasBuffCount` |  |  | `LoadCondition` 0x1401757f0 | 1596 |
| `checkActivateBuff` | `bool` | `m_bCheckActivateBuff` |  |  | `LoadCondition` 0x1401757f0 | 1597 |
| `eventCondition` | `EventConditionType` | `m_eEventCondition` |  | `EventConditionType` (EventConditionType_None) | `LoadCondition` 0x1401757f0 | 1598 |
| `ignoreOwnerEvent` | `int` | `m_nIgnoreOwnerEvent` |  |  | `LoadCondition` 0x1401757f0 | 1599 |
| `hasNotBuffID` | `unsigned int` | `m_nHasNotBuffID` |  |  | `LoadCondition` 0x1401757f0 | 1600 |
| `requireStates` | `ATL::CAtlArray<CString>` | `arrStates` |  |  | `LoadCondition` 0x1401757f0 | 1603 |
| `requireSubStates` | `ATL::CAtlArray<CString>` | `arrSubStates` |  |  | `LoadCondition` 0x1401757f0 | 1607 |
| `requireMasteryTypes` | `ATL::CAtlArray<CString>` | `arrMasteryTypes` |  |  | `LoadCondition` 0x1401757f0 | 1611 |
| `requireMasteryValues` | `ATL::CAtlArray<unsigned>` | `m_arrRequireMasteryValues` |  |  | `LoadCondition` 0x1401757f0 | 1617 |
| `casterAdditionalID` | `unsigned int` | `m_nCasterAdditionalID` |  |  | `LoadCondition` 0x1401757f0 | 1618 |
| `casterAdditionalCount` | `unsigned int` | `m_nCasterAdditionalCount` |  |  | `LoadCondition` 0x1401757f0 | 1619 |
| `casterHpRate` | `float` | `m_fCasterHpRate` |  |  | `LoadCondition` 0x1401757f0 | 1620 |
| `targetAdditionalID` | `unsigned int` | `m_nTargetAdditionalID` |  |  | `LoadCondition` 0x1401757f0 | 1622 |

## Element `Basic`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `group` | `int` | `m_nGroup` |  |  | `Load` 0x140172a30 | 1052 |
| `eventBuffType` | `unsigned int` | `m_nEventBuffType` |  |  | `Load` 0x140172a30 | 1053 |
| `useInGameTime` | `bool` | `m_bUseInGameTime` |  |  | `Load` 0x140172a30 | 1054 |
| `durationTick` | `unsigned long` | `m_nDurationTick` |  |  | `Load` 0x140172a30 | 1055 |
| `intervalTick` | `unsigned long` | `m_nIntervalTick` |  |  | `Load` 0x140172a30 | 1056 |
| `delayTick` | `unsigned long` | `m_nDelayTick` |  |  | `Load` 0x140172a30 | 1057 |
| `keepCondition` | `int` | `m_nKeepCondition` |  |  | `Load` 0x140172a30 | 1058 |
| `resetCondition` | `int` | `m_nResetCondition` |  |  | `Load` 0x140172a30 | 1059 |
| `maxBuffCount` | `unsigned int` | `m_nMaxBuffCount` |  |  | `Load` 0x140172a30 | 1060 |
| `dotCondition` | `int` | `m_nDotCondition` |  |  | `Load` 0x140172a30 | 1061 |
| `invokeEvent` | `int` | `m_nInvokeEvent` |  |  | `Load` 0x140172a30 | 1062 |
| `deadKeepEffect` | `bool` | `m_bDeadKeepEffect` |  |  | `Load` 0x140172a30 | 1063 |
| `logoutClearEffect` | `bool` | `m_bLogoutClearEffect` |  |  | `Load` 0x140172a30 | 1064 |
| `leaveFieldClearEffect` | `bool` | `m_bLeaveFieldClearEffect` |  |  | `Load` 0x140172a30 | 1065 |
| `pvpOnOff` | `bool` | `m_bPvpOnOff` |  |  | `Load` 0x140172a30 | 1066 |
| `casterKeepEffect` | `bool` | `m_bCasterKeepEffect` |  |  | `Load` 0x140172a30 | 1067 |
| `casterIndividualEffect` | `bool` | `m_bCasterIndividualEffect` |  |  | `Load` 0x140172a30 | 1068 |
| `coolDownTime` | `float` | `m_fCoolDownTime` |  |  | `Load` 0x140172a30 | 1069 |
| `clearDistanceFromCaster` | `float` | `m_fClearDistanceFromCaster` |  |  | `Load` 0x140172a30 | 1070 |
| `clearEffectFromPVPZone` | `bool` | `m_bClearEffectFromPVPZone` |  |  | `Load` 0x140172a30 | 1071 |
| `doNotClearEffectFromEnterPVPZone` | `bool` | `m_bDoNotClearEffectFromEnterPVPZone` |  |  | `Load` 0x140172a30 | 1072 |
| `clearCooldownFromPVPZone` | `bool` | `m_bClearCooldownFromPVPZone` |  |  | `Load` 0x140172a30 | 1073 |
| `forceApplyTarget` | `int` | `m_nForceApplyTarget` |  |  | `Load` 0x140172a30 | 1074 |
| `ignoreReduceTimeCondition` | `bool` | `m_bIgnoreReduceTimeCondition` |  |  | `Load` 0x140172a30 | 1075 |
| `skillSetID` | `unsigned int` | `m_nSkillSetID` |  |  | `Load` 0x140172a30 | 1076 |
| `costumeSetID` | `unsigned int` | `m_nCostumeSetID` |  |  | `Load` 0x140172a30 | 1077 |
| `statSetID` | `unsigned int` | `m_nStatSetID` |  |  | `Load` 0x140172a30 | 1078 |
| `disableRevivalHere` | `bool` | `m_bDisableRevivalHere` |  |  | `Load` 0x140172a30 | 1079 |
| `attackPossibleEffectID` | `unsigned int` | `m_nAttackPossibleEffectID` |  |  | `Load` 0x140172a30 | 1080 |
| `attackPossibleIndividualEffectID` | `unsigned int` | `m_nAttackPossibleIndividualEffectID` |  |  | `Load` 0x140172a30 | 1081 |
| `attackPossibleSkillIDs` | `std::set<unsigned>` | `m_setAttackPossibleSkillIDs` |  |  | `Load` 0x140172a30 | 1082 |
| `attackPossibleDotEffectIDs` | `std::set<unsigned>` | `m_setAttackPossibleDotEffectIDs` |  |  | `Load` 0x140172a30 | 1083 |
| `groupIDs` | `unsigned int` | `m_nGroupIDs` |  |  | `Load` 0x140172a30 | 1084 |
| `immediateActiveRequireSkill` | `bool` | `m_bImmediateActiveRequireSkill` |  |  | `Load` 0x140172a30 | 1085 |
| `itemSlotDisable` | `unsigned int` | `m_nItemSlotDisable` |  |  | `Load` 0x140172a30 | 1086 |
| `tailEffect` | `int` | `m_nTailEffect` |  |  | `Load` 0x140172a30 | 1087 |

## Element `CancelEffect`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `cancelCheckSameCaster` | `bool` | `m_bCancelCheckSameCaster` |  |  | `Load` 0x140172a30 | 1122 |
| `cancelPassiveEffect` | `bool` | `m_bCancelPassiveEffect` |  |  | `Load` 0x140172a30 | 1123 |
| `cancelEffectCodes` | `ATL::CAtlArray<unsigned>` | `m_arrCancelEffectCodes` |  |  | `Load` 0x140172a30 | 1124 |
| `cancelBuffCategories` | `ATL::CAtlArray<unsigned>` | `m_arrCancelBuffCategories` |  |  | `Load` 0x140172a30 | 1125 |

## Element `Consume`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `hpRate` | `float` | `m_consume.m_fHpRate` |  |  | `Load` 0x140172a30 | 1299 |
| `spRate` | `float` | `m_consume.m_fSpRate` |  |  | `Load` 0x140172a30 | 1300 |
| `spConsumeChangeHpRate` | `float` | `m_consume.m_fSpConsumeChangeHpRate` |  |  | `Load` 0x140172a30 | 1301 |

## Element `Defensive`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `invincible` | `int` | `m_nInvincible` |  |  | `Load` 0x140172a30 | 1256 |

## Element `DotBuff`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `target` | `int` | `m_dotBuff.m_nTarget` |  |  | `Load` 0x140172a30 | 1292 |
| `buffID` | `unsigned int` | `m_dotBuff.m_nBuffID` |  |  | `Load` 0x140172a30 | 1293 |
| `buffLevel` | `unsigned short` | `m_dotBuff.m_nBuffLevel` |  |  | `Load` 0x140172a30 | 1294 |

## Element `DotDamage`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `type` | `DotDamageType` | `m_dotDamage.m_eType` |  | `DotDamageType` (DotDamageType_None) | `Load` 0x140172a30 | 1276 |
| `useGrade` | `bool` | `m_dotDamage.m_bUseGrade` |  |  | `Load` 0x140172a30 | 1277 |
| `value` | `int` | `m_dotDamage.m_nValue` |  |  | `Load` 0x140172a30 | 1278 |
| `rate` | `float` | `m_dotDamage.m_fRate` |  |  | `Load` 0x140172a30 | 1279 |
| `spValue` | `int` | `m_dotDamage.m_nSpValue` |  |  | `Load` 0x140172a30 | 1280 |
| `epValue` | `int` | `m_dotDamage.m_nEpValue` |  |  | `Load` 0x140172a30 | 1281 |
| `element` | `ElementType` | `m_dotDamage.m_eElement` |  | `ElementType` (ElementType_None) | `Load` 0x140172a30 | 1282 |
| `damageByTargetMaxHP` | `float` | `m_dotDamage.m_fDamageByTargetMaxHP` |  |  | `Load` 0x140172a30 | 1283 |
| `casterRecoveryHpByDamage` | `float` | `m_dotDamage.m_fCasterRecoveryHpByDamage` |  |  | `Load` 0x140172a30 | 1284 |
| `soundMaterial` | `int` | `m_dotDamage.m_nSoundMaterial` |  |  | `Load` 0x140172a30 | 1285 |
| `isConstDotDamageValue` | `bool` | `m_dotDamage.m_bIsConstDotDamageValue` |  |  | `Load` 0x140172a30 | 1286 |
| `notKill` | `bool` | `m_dotDamage.m_bNotKill` |  |  | `Load` 0x140172a30 | 1287 |

## Element `Exp`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `value` | `int` | `m_nExpValue` |  |  | `Load` 0x140172a30 | 1272 |

## Element `ImmuneEffect`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `immuneEffectCodes` | `ATL::CAtlArray<unsigned>` | `m_arrImmuneEffectCodes` |  |  | `Load` 0x140172a30 | 1130 |
| `immuneBuffCategories` | `ATL::CAtlArray<unsigned>` | `m_arrImmuneBuffCategories` |  |  | `Load` 0x140172a30 | 1131 |

## Element `InvokeEffect`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `skillID` | `unsigned int` | `m_invokeEffect.m_nSkillID` |  |  | `Load` 0x140172a30 | 1338 |
| `skillGroupID` | `unsigned int` | `m_invokeEffect.m_nSkillGroupID` |  |  | `Load` 0x140172a30 | 1339 |
| `effectID` | `unsigned int` | `m_invokeEffect.m_nEffectID` |  |  | `Load` 0x140172a30 | 1340 |
| `effectGroupID` | `unsigned int` | `m_invokeEffect.m_nEffectGroupID` |  |  | `Load` 0x140172a30 | 1341 |
| `types` | `std::vector<unsigned>` | `m_invokeEffect.m_vTypes` |  |  | `Load` 0x140172a30 | 1342 |
| `values` | `std::vector<int>` | `m_invokeEffect.m_vValues` |  |  | `Load` 0x140172a30 | 1343 |
| `rates` | `std::vector<float>` | `m_invokeEffect.m_vRates` |  |  | `Load` 0x140172a30 | 1344 |

## Element `ModifyEffectDuration`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `effectCodes` | `ATL::CAtlArray<unsigned>` | `arrCodes` |  |  | `Load` 0x140172a30 | 1142 |
| `durationFactors` | `ATL::CAtlArray<float>` | `arrFactors` |  |  | `Load` 0x140172a30 | 1143 |
| `durationValues` | `ATL::CAtlArray<float>` | `arrValues` |  |  | `Load` 0x140172a30 | 1144 |

## Element `ModifyOverlapCount`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `effectCodes` | `ATL::CAtlArray<unsigned>` | `arrCodes` |  |  | `Load` 0x140172a30 | 1201 |
| `offsetCounts` | `ATL::CAtlArray<int>` | `arrOffsets` |  |  | `Load` 0x140172a30 | 1202 |

## Element `ModifySkillCooldown`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `skillIDs` | `ATL::CAtlArray<unsigned>` | `arrSkillIDs` |  |  | `Load` 0x140172a30 | 1186 |
| `values` | `ATL::CAtlArray<float>` | `arrValues` |  |  | `Load` 0x140172a30 | 1187 |

## Element `Motion`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `startEffect` | `CString` | `m_motion.m_strStartEffect` |  |  | `Load` 0x140172a30 | 1095 |
| `keepEffect` | `CStringA` | `m_motion.m_strKeepEffect` |  |  | `Load` 0x140172a30 | 1096 |
| `stopEffect` | `CString` | `m_motion.m_strStopEffect` |  |  | `Load` 0x140172a30 | 1097 |
| `invokeEffect` | `CString` | `m_motion.m_strInvokeEffect` |  |  | `Load` 0x140172a30 | 1098 |
| `IgnoreOptimalHideStartEffect` | `bool` | `m_motion.m_bIgnoreOptimalHideStartEffect` |  |  | `Load` 0x140172a30 | 1099 |
| `hide` | `int` | `m_motion.m_nHide` |  |  | `Load` 0x140172a30 | 1100 |
| `clearCondition` | `std::vector<unsigned>` | `m_motion.m_vClearCondition` |  |  | `Load` 0x140172a30 | 1101 |
| `alphaBlending` | `float` | `m_motion.m_fAlphaBlending` |  |  | `Load` 0x140172a30 | 1102 |
| `stun` | `unsigned int` | `m_motion.m_nStun` |  |  | `Load` 0x140172a30 | 1103 |
| `stunAnimation` | `CString` | `m_motion.m_strStunAnimation` |  |  | `Load` 0x140172a30 | 1104 |
| `confusionMove` | `int` | `m_motion.m_nConfusionMove` |  |  | `Load` 0x140172a30 | 1105 |
| `soundPitch` | `int` | `m_motion.m_nSoundPitch` |  |  | `Load` 0x140172a30 | 1106 |
| `abnormalImmuneBreak` | `int` | `m_motion.m_nAbnormalImmuneBreak` |  |  | `Load` 0x140172a30 | 1107 |
| `revival` | `int` | `m_motion.m_nRevival` |  |  | `Load` 0x140172a30 | 1108 |
| `scale` | `float` | `m_motion.m_fScale` |  |  | `Load` 0x140172a30 | 1109 |
| `ignoreCollisionGroups` | `unsigned int` | `m_motion.m_nIgnoreCollisionGroups` |  |  | `Load` 0x140172a30 | 1110 |
| `noFly` | `int` | `m_motion.m_nNoFly` |  |  | `Load` 0x140172a30 | 1111 |
| `superArmor` | `unsigned int` | `m_motion.m_nSuperArmor` |  |  | `Load` 0x140172a30 | 1112 |
| `superArmorApplyFieldType` | `ApplyFieldType` | `m_motion.m_eSuperArmorApplyFieldType` |  | `ApplyFieldType` (ApplyFieldType_None) | `Load` 0x140172a30 | 1113 |
| `skillUseDisable` | `unsigned int` | `m_motion.m_nSkillUseDisable` |  |  | `Load` 0x140172a30 | 1114 |
| `fixedZRotation` | `float` | `m_motion.m_fFixedZRotation` |  |  | `Load` 0x140172a30 | 1115 |
| `skillUseDisableIDs` | `std::set<unsigned>` | `m_motion.m_setSkillUseDisableIDs` |  |  | `Load` 0x140172a30 | 1116 |

## Element `Offensive`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `hitImmuneBreak` | `int` | `m_nHitImmuneBreak` |  |  | `Load` 0x140172a30 | 1253 |

## Element `OverlapKeepEffectProperty > end > overlap`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `count` | `unsigned int` | `nCount` |  |  | `LoadOverlapKeepEffect` 0x140175320 | 1511 |
| `effect` | `CString` | `strEffect` |  |  | `LoadOverlapKeepEffect` 0x140175320 | 1512 |
| `count` | `unsigned int` | `nCount` |  |  | `LoadOverlapKeepEffect` 0x140175320 | 1523 |
| `effect` | `CString` | `strEffect` |  |  | `LoadOverlapKeepEffect` 0x140175320 | 1524 |
| `count` | `unsigned int` | `nCount` |  |  | `LoadOverlapKeepEffect` 0x140175320 | 1535 |
| `effect` | `CString` | `strEffect` |  |  | `LoadOverlapKeepEffect` 0x140175320 | 1536 |

## Element `Recovery`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `showUIText` | `bool` | `m_recovery.m_bShowUIText` |  |  | `Load` 0x140172a30 | 1260 |
| `RecoveryRate` | `float` | `m_recovery.m_fRecoveryRate` |  |  | `Load` 0x140172a30 | 1261 |
| `hpValue` | `__int64` | `m_recovery.m_nHpValue` |  |  | `Load` 0x140172a30 | 1262 |
| `hpRate` | `float` | `m_recovery.m_fHpRate` |  |  | `Load` 0x140172a30 | 1263 |
| `spValue` | `__int64` | `m_recovery.m_nSpValue` |  |  | `Load` 0x140172a30 | 1264 |
| `spRate` | `float` | `m_recovery.m_fSpRate` |  |  | `Load` 0x140172a30 | 1265 |
| `epValue` | `__int64` | `m_recovery.m_nEpValue` |  |  | `Load` 0x140172a30 | 1266 |
| `epRate` | `float` | `m_recovery.m_fEpRate` |  |  | `Load` 0x140172a30 | 1267 |
| `disableCriticalRecovery` | `bool` | `m_recovery.m_bDisableCriticalRecovery` |  |  | `Load` 0x140172a30 | 1268 |

## Element `Reflect`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `reflectionRate` | `float` | `m_reflect.m_fReflectionRate` |  |  | `Load` 0x140172a30 | 1306 |
| `reflectionAdditionalEffectId` | `unsigned int` | `m_reflect.m_nReflectionAdditionalEffectId` |  |  | `Load` 0x140172a30 | 1307 |
| `reflectionAdditionalEffectLevel` | `unsigned short` | `m_reflect.m_nReflectionAdditionalEffectLevel` |  |  | `Load` 0x140172a30 | 1308 |
| `reflectionCount` | `int` | `m_reflect.m_nReflectionCount` |  |  | `Load` 0x140172a30 | 1309 |
| `physicalReflectionRate` | `float` | `m_reflect.m_fReflectionRates` |  |  | `Load` 0x140172a30 | 1310 |
| `physicalReflectionRateLimit` | `int` | `m_reflect.m_nReflectionRateLimits` |  |  | `Load` 0x140172a30 | 1311 |
| `magicalReflectionRate` | `float` | `m_reflect.m_fReflectionRates` |  |  | `Load` 0x140172a30 | 1312 |
| `magicalReflectionRateLimit` | `int` | `m_reflect.m_nReflectionRateLimits` |  |  | `Load` 0x140172a30 | 1313 |
| `reflectionDamageReduceRate` | `float` | `m_reflect.m_fReflectionDamageReduceRate` |  |  | `Load` 0x140172a30 | 1314 |

## Element `RemoveRechargingCount`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `skillID` | `unsigned int` | `m_nRemoveRechargingSkillID` |  |  | `Load` 0x140172a30 | 1384 |
| `count` | `unsigned int` | `m_nRemoveRechargingCount` |  |  | `Load` 0x140172a30 | 1385 |

## Element `ResetSkillCoolDownTime`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `skillCodes` | `ATL::CAtlArray<unsigned>` | `m_arrResetSkillCodes` |  |  | `Load` 0x140172a30 | 1135 |

## Element `Ridee`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `rideeID` | `unsigned int` | `m_nRideeID` |  |  | `Load` 0x140172a30 | 1357 |

## Element `Shield`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `hpValue` | `__int64` | `m_shield.m_nHpValue` |  |  | `Load` 0x140172a30 | 1330 |
| `hpByTargetMaxHP` | `float` | `m_shield.m_fHpByTargetMaxHP` |  |  | `Load` 0x140172a30 | 1331 |
| `uiType` | `UIShieldType` | `m_shield.m_eUIType` |  | `UIShieldType` (UIShieldType_None) | `Load` 0x140172a30 | 1332 |
| `uiTypeValue` | `unsigned int` | `m_shield.m_nUITypeValue` |  |  | `Load` 0x140172a30 | 1333 |

## Element `SpecialEffect`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `type` | `DotDamageType` | `m_specialEffect.m_eType` |  | `DotDamageType` (DotDamageType_None) | `Load` 0x140172a30 | 1349 |
| `probability` | `float` | `m_specialEffect.m_fProbability` |  |  | `Load` 0x140172a30 | 1350 |
| `values` | `CStringW` | `m_specialEffect.m_strValues` |  |  | `Load` 0x140172a30 | 1351 |
| `activateMsg` | `CStringW` | `m_specialEffect.m_strActivateMsg` |  |  | `Load` 0x140172a30 | 1352 |

## Element `Spread`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `type` | `DotDamageType` | `m_spread.m_eType` |  | `DotDamageType` (DotDamageType_None) | `Load` 0x140172a30 | 1361 |
| `count` | `unsigned int` | `m_spread.m_nCount` |  |  | `Load` 0x140172a30 | 1362 |

## Element `Status`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `itemRecoveryHPRate` | `float` | `m_status.m_fItemRecoveryHPRate` |  |  | `Load` 0x140172a30 | 1214 |
| `healRecoveryHPRate` | `float` | `m_status.m_fHealRecoveryHPRate` |  |  | `Load` 0x140172a30 | 1215 |
| `resWapR` | `float` | `m_status.m_fResWapR` |  |  | `Load` 0x140172a30 | 1216 |
| `resBapR` | `float` | `m_status.m_fResBapR` |  |  | `Load` 0x140172a30 | 1217 |
| `resCadR` | `float` | `m_status.m_fResCadR` |  |  | `Load` 0x140172a30 | 1218 |
| `resAtpR` | `float` | `m_status.m_fResAtpR` |  |  | `Load` 0x140172a30 | 1219 |
| `resEvpR` | `float` | `m_status.m_fResEvpR` |  |  | `Load` 0x140172a30 | 1220 |
| `resPenR` | `float` | `m_status.m_fResPenR` |  |  | `Load` 0x140172a30 | 1221 |
| `deathResistanceHP` | `__int64` | `m_status.m_nDeathResistanceHP` |  |  | `Load` 0x140172a30 | 1222 |
| `compulsionEventTypes` | `CompulsionEventType` | `m_status.m_eCompulsionEventTypes` |  | `CompulsionEventType` (CompulsionEventType_None) | `Load` 0x140172a30 | 1223 |
| `compulsionEventRate` | `float` | `m_status.m_fCompulsionEventRate` |  |  | `Load` 0x140172a30 | 1224 |
| `compulsionEventSkillCodes` | `ATL::CAtlArray<unsigned>` | `m_status.m_arrCompulsionEventSkillCodes` |  |  | `Load` 0x140172a30 | 1225 |

## Element `UI`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `iconOnOff` | `AdditionalUIIconOnOff` | `m_ui.m_eIconOnOff` |  | `AdditionalUIIconOnOff` (AdditionalUIIconOnOff_Off, AdditionalUIIconOnOff_On, AdditionalUIIconOnOff_Unk2) | `Load` 0x140172a30 | 1319 |
| `iconBalloonOnOff` | `bool` | `m_ui.m_bIconBalloonOnOff` |  |  | `Load` 0x140172a30 | 1320 |
| `isHideCooltime` | `bool` | `m_ui.m_bIsHideCooltime` |  |  | `Load` 0x140172a30 | 1321 |
| `priority` | `int` | `m_ui.m_nPriority` |  |  | `Load` 0x140172a30 | 1322 |
| `infinitySP` | `bool` | `m_ui.m_bInfinitySP` |  |  | `Load` 0x140172a30 | 1323 |
| `visibleItemOption` | `bool` | `m_ui.m_bVisibleItemOption` |  |  | `Load` 0x140172a30 | 1324 |
| `icon` | `CString` | `m_strIcon` | `(empty)` |  | `Load` 0x140172a30 | 1325 |
