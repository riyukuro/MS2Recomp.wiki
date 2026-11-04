# XML unit additionalactionadditional

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `(path passed in)` |
| Source unit | `src/ms2/commonfiles/additionalactionadditional.cpp` |
| Loader | no single loader; readers: `Load` (0x140170160), `Load`<br>(0x140170a10), `Load` (0x140170c60), `Load` (0x140172a30),<br>`LoadCondition` (0x1401757f0) |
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
| `randomCast` | `int` | `m_nRandomCast` |  |  | `Load`<br>0x140170160 | 591 |
| `level` | `CString` |  | `(empty)` |  | `Load`<br>0x140170160 | 592 |
| `skillID` | `CString` |  | `(empty)` |  | `Load`<br>0x140170160 | 593 |
| `linkSkillID` | `CString` |  | `(empty)` |  | `Load`<br>0x140170160 | 594 |
| `skillTarget` | `int` | `m_nSkillTarget` |  |  | `Load`<br>0x140170160 | 595 |
| `skillOwner` | `int` | `m_nSkillOwner` |  |  | `Load`<br>0x140170160 | 596 |
| `activeByIntervalTick` | `bool` | `m_bActiveByIntervalTick` |  |  | `Load`<br>0x140170160 | 599 |
| `probability` | `float` | `m_fProbability` |  |  | `Load`<br>0x140170160 | 600 |
| `isAllowDead` | `bool` | `m_bIsAllowDead` |  |  | `Load`<br>0x140170160 | 601 |
| `ownerEvent` | `EventConditionType` | `m_eOwnerEvent` |  | `EventConditionType`<br>(EventConditionType_None) | `Load`<br>0x140170160 | 602 |
| `ownerEventIgnore` | `bool` | `m_bOwnerEventIgnore` |  |  | `Load`<br>0x140170160 | 603 |
| `ownerEventSkillID` | `std::`<br>`vector<`<br>`unsigned>` | `m_vOwnerEventSkillID` |  |  | `Load`<br>0x140170160 | 604 |
| `ownerEventNoSkillID` | `std::`<br>`vector<`<br>`unsigned>` | `m_vOwnerEventNoSkillID` |  |  | `Load`<br>0x140170160 | 605 |
| `ownerEventAdditionalID` | `std::`<br>`vector<`<br>`unsigned>` | `m_vOwnerEventAdditionalID` |  |  | `Load`<br>0x140170160 | 606 |
| `ownerAdditionalID` | `unsigned`<br>`int` | `m_nOwnerAdditionalID` |  |  | `Load`<br>0x140170160 | 607 |
| `ownerAdditionalLevel` | `unsigned`<br>`short` | `m_nOwnerAdditionalLevel` |  |  | `Load`<br>0x140170160 | 608 |
| `ownerAdditionalCount` | `unsigned`<br>`int` | `m_nOwnerAdditionalCount` |  |  | `Load`<br>0x140170160 | 609 |
| `ownerAdditionalMine` | `bool` | `m_bOwnerAdditionalMine` |  |  | `Load`<br>0x140170160 | 610 |
| `ownerNoAdditionalID` | `unsigned`<br>`int` | `m_nOwnerNoAdditionalID` |  |  | `Load`<br>0x140170160 | 611 |
| `ownerHpLess` | `float` | `m_fOwnerHpLess` |  |  | `Load`<br>0x140170160 | 612 |
| `ownerHpOver` | `float` | `m_fOwnerHpOver` |  |  | `Load`<br>0x140170160 | 613 |
| `ownerSpLess` | `float` | `m_fOwnerSpLess` |  |  | `Load`<br>0x140170160 | 614 |
| `ownerRange` | `int` | `m_nOwnerRange` |  |  | `Load`<br>0x140170160 | 615 |
| `ownerRangeCountLess` | `int` | `m_nOwnerRangeCountLess` |  |  | `Load`<br>0x140170160 | 616 |
| `ownerRangeCountOver` | `int` | `m_nOwnerRangeCountOver` |  |  | `Load`<br>0x140170160 | 617 |
| `casterAdditionalID` | `unsigned`<br>`int` | `m_nCasterAdditionalID` |  |  | `Load`<br>0x140170160 | 618 |
| `casterAdditionalCount` | `unsigned`<br>`int` | `m_nCasterAdditionalCount` |  |  | `Load`<br>0x140170160 | 619 |
| `casterNoAdditionalID` | `unsigned`<br>`int` | `m_nCasterNoAdditionalID` |  |  | `Load`<br>0x140170160 | 620 |
| `casterEvent` | `EventConditionType` | `m_eCasterEvent` |  | `EventConditionType`<br>(EventConditionType_None) | `Load`<br>0x140170160 | 621 |
| `targetAdditionalID` | `unsigned`<br>`int` | `m_nTargetAdditionalID` |  |  | `Load`<br>0x140170160 | 622 |
| `targetAdditionalCount` | `unsigned`<br>`int` | `m_nTargetAdditionalCount` |  |  | `Load`<br>0x140170160 | 623 |
| `targetAdditionalMine` | `bool` | `m_bTargetAdditionalMine` |  |  | `Load`<br>0x140170160 | 624 |
| `targetNoAdditionalID` | `unsigned`<br>`int` | `m_nTargetNoAdditionalID` |  |  | `Load`<br>0x140170160 | 625 |
| `targetNpcIDs` | `std::`<br>`set<`<br>`unsigned>` | `m_setTargetNpcIDs` |  |  | `Load`<br>0x140170160 | 626 |
| `targetHpLess` | `float` | `m_fTargetHpLess` |  |  | `Load`<br>0x140170160 | 627 |
| `targetNpcOnly` | `bool` | `m_bTargetNpcOnly` |  |  | `Load`<br>0x140170160 | 628 |
| `skillID` | `unsigned`<br>`int` | `m_nSkillID` |  |  | `Load`<br>0x140170a10 | 672 |
| `level` | `unsigned`<br>`short` | `m_nLevel` |  |  | `Load`<br>0x140170a10 | 673 |
| `linkSkillID` | `unsigned`<br>`int` | `m_nLinkSkillID` |  |  | `Load`<br>0x140170a10 | 674 |
| `delay` | `unsigned`<br>`long` | `m_nDelay` |  |  | `Load`<br>0x140170a10 | 675 |
| `removeDelay` | `unsigned`<br>`long` | `m_nRemoveDelay` |  |  | `Load`<br>0x140170a10 | 676 |
| `interval` | `unsigned`<br>`long` | `m_nInterval` |  |  | `Load`<br>0x140170a10 | 677 |
| `immediateActive` | `int` | `m_nImmediateActive` |  |  | `Load`<br>0x140170a10 | 678 |
| `fireCount` | `int` | `m_nFireCount` |  |  | `Load`<br>0x140170a10 | 679 |
| `useDirection` | `int` | `m_nUseDirection` |  |  | `Load`<br>0x140170a10 | 680 |
| `chainDistance` | `int` | `m_nChainDistance` |  |  | `Load`<br>0x140170a10 | 681 |
| `id` | `unsigned`<br>`int` | `m_nID` |  |  | `Load`<br>0x140170c60 | 709 |
| `mainType` | `BuffMainType` | `m_eMainType` |  | `BuffMainType`<br>(BuffMainType_None) | `Load`<br>0x140170c60 | 710 |
| `isDebuff` | `bool` | `m_bIsDebuff` |  |  | `Load`<br>0x140170c60 | 711 |
| `category` | `unsigned`<br>`int` | `m_nCategory` |  |  | `Load`<br>0x140170c60 | 712 |
| `skillGroupType` | `SkillGroupType` | `m_eSkillGroupType` |  | `SkillGroupType`<br>(SkillGroupType_None) | `Load`<br>0x140170c60 | 713 |
| `level` | `unsigned`<br>`short` | `m_nLevel` |  |  | `Load`<br>0x140172a30 | 1047 |
| `stringParam` | `CStringW` | `m_strStringParam` |  |  | `Load`<br>0x140172a30 | 1048 |
| `value` | `int` | `nValue` |  |  | `Load`<br>0x140172a30 | 1246 |
| `allowDeadState` | `bool` | `m_bAllowDeadState` |  |  | `LoadCondition`<br>0x1401757f0 | 1580 |
| `onlyShadowWorld` | `bool` | `m_bOnlyShadowWorld` |  |  | `LoadCondition`<br>0x1401757f0 | 1581 |
| `allowBattleRidingState` | `bool` | `m_bAllowBattleRidingState` |  |  | `LoadCondition`<br>0x1401757f0 | 1582 |
| `onlyBattleRidingState` | `bool` | `m_bOnlyBattleRidingState` |  |  | `LoadCondition`<br>0x1401757f0 | 1583 |
| `requireDurationWithoutMove` | `float` | `m_fRequireDurationWithoutMove` |  |  | `LoadCondition`<br>0x1401757f0 | 1584 |
| `applyPvPZoneType` | `int` | `m_nApplyPvPZoneType` |  |  | `LoadCondition`<br>0x1401757f0 | 1585 |
| `jobCode` | `unsigned`<br>`int` | `m_nJobCode` |  |  | `LoadCondition`<br>0x1401757f0 | 1586 |
| `mapCategory` | `unsigned`<br>`int` | `m_nMapCategory` |  |  | `LoadCondition`<br>0x1401757f0 | 1587 |
| `mapContinent` | `int` | `m_nMapContinent` |  |  | `LoadCondition`<br>0x1401757f0 | 1588 |
| `fieldIDs` | `std::`<br>`set<`<br>`unsigned>` | `m_setFieldIDs` |  |  | `LoadCondition`<br>0x1401757f0 | 1590 |
| `usedSkillIDs` | `std::`<br>`set<`<br>`unsigned>` | `m_setUsedSkillIDs` |  |  | `LoadCondition`<br>0x1401757f0 | 1591 |
| `equipHandL` | `int` | `m_nEquipHandL` |  |  | `LoadCondition`<br>0x1401757f0 | 1592 |
| `equipHandR` | `int` | `m_nEquipHandR` |  |  | `LoadCondition`<br>0x1401757f0 | 1593 |
| `hasBuffID` | `unsigned`<br>`int` | `m_nHasBuffID` |  |  | `LoadCondition`<br>0x1401757f0 | 1594 |
| `hasBuffLevel` | `unsigned`<br>`short` | `m_nHasBuffLevel` |  |  | `LoadCondition`<br>0x1401757f0 | 1595 |
| `hasBuffCount` | `unsigned`<br>`int` | `m_nHasBuffCount` |  |  | `LoadCondition`<br>0x1401757f0 | 1596 |
| `checkActivateBuff` | `bool` | `m_bCheckActivateBuff` |  |  | `LoadCondition`<br>0x1401757f0 | 1597 |
| `eventCondition` | `EventConditionType` | `m_eEventCondition` |  | `EventConditionType`<br>(EventConditionType_None) | `LoadCondition`<br>0x1401757f0 | 1598 |
| `ignoreOwnerEvent` | `int` | `m_nIgnoreOwnerEvent` |  |  | `LoadCondition`<br>0x1401757f0 | 1599 |
| `hasNotBuffID` | `unsigned`<br>`int` | `m_nHasNotBuffID` |  |  | `LoadCondition`<br>0x1401757f0 | 1600 |
| `requireStates` | `ATL::`<br>`CAtlArray<`<br>`CString>` | `arrStates` |  |  | `LoadCondition`<br>0x1401757f0 | 1603 |
| `requireSubStates` | `ATL::`<br>`CAtlArray<`<br>`CString>` | `arrSubStates` |  |  | `LoadCondition`<br>0x1401757f0 | 1607 |
| `requireMasteryTypes` | `ATL::`<br>`CAtlArray<`<br>`CString>` | `arrMasteryTypes` |  |  | `LoadCondition`<br>0x1401757f0 | 1611 |
| `requireMasteryValues` | `ATL::`<br>`CAtlArray<`<br>`unsigned>` | `m_arrRequireMasteryValues` |  |  | `LoadCondition`<br>0x1401757f0 | 1617 |
| `casterAdditionalID` | `unsigned`<br>`int` | `m_nCasterAdditionalID` |  |  | `LoadCondition`<br>0x1401757f0 | 1618 |
| `casterAdditionalCount` | `unsigned`<br>`int` | `m_nCasterAdditionalCount` |  |  | `LoadCondition`<br>0x1401757f0 | 1619 |
| `casterHpRate` | `float` | `m_fCasterHpRate` |  |  | `LoadCondition`<br>0x1401757f0 | 1620 |
| `targetAdditionalID` | `unsigned`<br>`int` | `m_nTargetAdditionalID` |  |  | `LoadCondition`<br>0x1401757f0 | 1622 |

## Element `Basic`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `group` | `int` | `m_nGroup` |  |  | `Load`<br>0x140172a30 | 1052 |
| `eventBuffType` | `unsigned`<br>`int` | `m_nEventBuffType` |  |  | `Load`<br>0x140172a30 | 1053 |
| `useInGameTime` | `bool` | `m_bUseInGameTime` |  |  | `Load`<br>0x140172a30 | 1054 |
| `durationTick` | `unsigned`<br>`long` | `m_nDurationTick` |  |  | `Load`<br>0x140172a30 | 1055 |
| `intervalTick` | `unsigned`<br>`long` | `m_nIntervalTick` |  |  | `Load`<br>0x140172a30 | 1056 |
| `delayTick` | `unsigned`<br>`long` | `m_nDelayTick` |  |  | `Load`<br>0x140172a30 | 1057 |
| `keepCondition` | `int` | `m_nKeepCondition` |  |  | `Load`<br>0x140172a30 | 1058 |
| `resetCondition` | `int` | `m_nResetCondition` |  |  | `Load`<br>0x140172a30 | 1059 |
| `maxBuffCount` | `unsigned`<br>`int` | `m_nMaxBuffCount` |  |  | `Load`<br>0x140172a30 | 1060 |
| `dotCondition` | `int` | `m_nDotCondition` |  |  | `Load`<br>0x140172a30 | 1061 |
| `invokeEvent` | `int` | `m_nInvokeEvent` |  |  | `Load`<br>0x140172a30 | 1062 |
| `deadKeepEffect` | `bool` | `m_bDeadKeepEffect` |  |  | `Load`<br>0x140172a30 | 1063 |
| `logoutClearEffect` | `bool` | `m_bLogoutClearEffect` |  |  | `Load`<br>0x140172a30 | 1064 |
| `leaveFieldClearEffect` | `bool` | `m_bLeaveFieldClearEffect` |  |  | `Load`<br>0x140172a30 | 1065 |
| `pvpOnOff` | `bool` | `m_bPvpOnOff` |  |  | `Load`<br>0x140172a30 | 1066 |
| `casterKeepEffect` | `bool` | `m_bCasterKeepEffect` |  |  | `Load`<br>0x140172a30 | 1067 |
| `casterIndividualEffect` | `bool` | `m_bCasterIndividualEffect` |  |  | `Load`<br>0x140172a30 | 1068 |
| `coolDownTime` | `float` | `m_fCoolDownTime` |  |  | `Load`<br>0x140172a30 | 1069 |
| `clearDistanceFromCaster` | `float` | `m_fClearDistanceFromCaster` |  |  | `Load`<br>0x140172a30 | 1070 |
| `clearEffectFromPVPZone` | `bool` | `m_bClearEffectFromPVPZone` |  |  | `Load`<br>0x140172a30 | 1071 |
| `doNotClearEffectFromEnterPVPZone` | `bool` | `m_bDoNotClea`<br>`rEffectFromE`<br>`nterPVPZone` |  |  | `Load`<br>0x140172a30 | 1072 |
| `clearCooldownFromPVPZone` | `bool` | `m_bClearCooldownFromPVPZone` |  |  | `Load`<br>0x140172a30 | 1073 |
| `forceApplyTarget` | `int` | `m_nForceApplyTarget` |  |  | `Load`<br>0x140172a30 | 1074 |
| `ignoreReduceTimeCondition` | `bool` | `m_bIgnoreReduceTimeCondition` |  |  | `Load`<br>0x140172a30 | 1075 |
| `skillSetID` | `unsigned`<br>`int` | `m_nSkillSetID` |  |  | `Load`<br>0x140172a30 | 1076 |
| `costumeSetID` | `unsigned`<br>`int` | `m_nCostumeSetID` |  |  | `Load`<br>0x140172a30 | 1077 |
| `statSetID` | `unsigned`<br>`int` | `m_nStatSetID` |  |  | `Load`<br>0x140172a30 | 1078 |
| `disableRevivalHere` | `bool` | `m_bDisableRevivalHere` |  |  | `Load`<br>0x140172a30 | 1079 |
| `attackPossibleEffectID` | `unsigned`<br>`int` | `m_nAttackPossibleEffectID` |  |  | `Load`<br>0x140172a30 | 1080 |
| `attackPossibleIndividualEffectID` | `unsigned`<br>`int` | `m_nAttackPos`<br>`sibleIndivid`<br>`ualEffectID` |  |  | `Load`<br>0x140172a30 | 1081 |
| `attackPossibleSkillIDs` | `std::set<`<br>`unsigned>` | `m_setAttackPossibleSkillIDs` |  |  | `Load`<br>0x140172a30 | 1082 |
| `attackPossibleDotEffectIDs` | `std::set<`<br>`unsigned>` | `m_setAttackPossibleDotEffectIDs` |  |  | `Load`<br>0x140172a30 | 1083 |
| `groupIDs` | `unsigned`<br>`int` | `m_nGroupIDs` |  |  | `Load`<br>0x140172a30 | 1084 |
| `immediateActiveRequireSkill` | `bool` | `m_bImmediateActiveRequireSkill` |  |  | `Load`<br>0x140172a30 | 1085 |
| `itemSlotDisable` | `unsigned`<br>`int` | `m_nItemSlotDisable` |  |  | `Load`<br>0x140172a30 | 1086 |
| `tailEffect` | `int` | `m_nTailEffect` |  |  | `Load`<br>0x140172a30 | 1087 |

## Element `CancelEffect`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `cancelCheckSameCaster` | `bool` | `m_bCancelCheckSameCaster` |  |  | `Load`<br>0x140172a30 | 1122 |
| `cancelPassiveEffect` | `bool` | `m_bCancelPassiveEffect` |  |  | `Load`<br>0x140172a30 | 1123 |
| `cancelEffectCodes` | `ATL::`<br>`CAtlArray<`<br>`unsigned>` | `m_arrCancelEffectCodes` |  |  | `Load`<br>0x140172a30 | 1124 |
| `cancelBuffCategories` | `ATL::`<br>`CAtlArray<`<br>`unsigned>` | `m_arrCancelBuffCategories` |  |  | `Load`<br>0x140172a30 | 1125 |

## Element `Consume`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `hpRate` | `float` | `m_consume.m_fHpRate` |  |  | `Load`<br>0x140172a30 | 1299 |
| `spRate` | `float` | `m_consume.m_fSpRate` |  |  | `Load`<br>0x140172a30 | 1300 |
| `spConsumeChangeHpRate` | `float` | `m_consume.m_fSpConsumeChangeHpRate` |  |  | `Load`<br>0x140172a30 | 1301 |

## Element `Defensive`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `invincible` | `int` | `m_nInvincible` |  |  | `Load`<br>0x140172a30 | 1256 |

## Element `DotBuff`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `target` | `int` | `m_dotBuff.m_nTarget` |  |  | `Load`<br>0x140172a30 | 1292 |
| `buffID` | `unsigned`<br>`int` | `m_dotBuff.m_nBuffID` |  |  | `Load`<br>0x140172a30 | 1293 |
| `buffLevel` | `unsigned`<br>`short` | `m_dotBuff.m_nBuffLevel` |  |  | `Load`<br>0x140172a30 | 1294 |

## Element `DotDamage`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `type` | `DotDamageType` | `m_dotDamage.m_eType` |  | `DotDamageType`<br>(DotDamageType_None) | `Load`<br>0x140172a30 | 1276 |
| `useGrade` | `bool` | `m_dotDamage.m_bUseGrade` |  |  | `Load`<br>0x140172a30 | 1277 |
| `value` | `int` | `m_dotDamage.m_nValue` |  |  | `Load`<br>0x140172a30 | 1278 |
| `rate` | `float` | `m_dotDamage.m_fRate` |  |  | `Load`<br>0x140172a30 | 1279 |
| `spValue` | `int` | `m_dotDamage.m_nSpValue` |  |  | `Load`<br>0x140172a30 | 1280 |
| `epValue` | `int` | `m_dotDamage.m_nEpValue` |  |  | `Load`<br>0x140172a30 | 1281 |
| `element` | `ElementType` | `m_dotDamage.m_eElement` |  | `ElementType`<br>(ElementType_None) | `Load`<br>0x140172a30 | 1282 |
| `damageByTargetMaxHP` | `float` | `m_dotDamage.m_fDamageByTargetMaxHP` |  |  | `Load`<br>0x140172a30 | 1283 |
| `casterRecoveryHpByDamage` | `float` | `m_dotDamage`<br>`.m_fCasterR`<br>`ecoveryHpBy`<br>`Damage` |  |  | `Load`<br>0x140172a30 | 1284 |
| `soundMaterial` | `int` | `m_dotDamage.m_nSoundMaterial` |  |  | `Load`<br>0x140172a30 | 1285 |
| `isConstDotDamageValue` | `bool` | `m_dotDamage`<br>`.m_bIsConst`<br>`DotDamageVa`<br>`lue` |  |  | `Load`<br>0x140172a30 | 1286 |
| `notKill` | `bool` | `m_dotDamage.m_bNotKill` |  |  | `Load`<br>0x140172a30 | 1287 |

## Element `Exp`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `value` | `int` | `m_nExpValue` |  |  | `Load` 0x140172a30 | 1272 |

## Element `ImmuneEffect`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `immuneEffectCodes` | `ATL::`<br>`CAtlArray<`<br>`unsigned>` | `m_arrImmuneEffectCodes` |  |  | `Load`<br>0x140172a30 | 1130 |
| `immuneBuffCategories` | `ATL::`<br>`CAtlArray<`<br>`unsigned>` | `m_arrImmuneBuffCategories` |  |  | `Load`<br>0x140172a30 | 1131 |

## Element `InvokeEffect`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `skillID` | `unsigned`<br>`int` | `m_invokeEffect.m_nSkillID` |  |  | `Load`<br>0x140172a30 | 1338 |
| `skillGroupID` | `unsigned`<br>`int` | `m_invokeEffect.m_nSkillGroupID` |  |  | `Load`<br>0x140172a30 | 1339 |
| `effectID` | `unsigned`<br>`int` | `m_invokeEffect.m_nEffectID` |  |  | `Load`<br>0x140172a30 | 1340 |
| `effectGroupID` | `unsigned`<br>`int` | `m_invokeEffect.m_nEffectGroupID` |  |  | `Load`<br>0x140172a30 | 1341 |
| `types` | `std::`<br>`vector<`<br>`unsigned>` | `m_invokeEffect.m_vTypes` |  |  | `Load`<br>0x140172a30 | 1342 |
| `values` | `std::`<br>`vector<`<br>`int>` | `m_invokeEffect.m_vValues` |  |  | `Load`<br>0x140172a30 | 1343 |
| `rates` | `std::`<br>`vector<`<br>`float>` | `m_invokeEffect.m_vRates` |  |  | `Load`<br>0x140172a30 | 1344 |

## Element `ModifyEffectDuration`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `effectCodes` | `ATL::`<br>`CAtlArray<`<br>`unsigned>` | `arrCodes` |  |  | `Load`<br>0x140172a30 | 1142 |
| `durationFactors` | `ATL::`<br>`CAtlArray<`<br>`float>` | `arrFactors` |  |  | `Load`<br>0x140172a30 | 1143 |
| `durationValues` | `ATL::`<br>`CAtlArray<`<br>`float>` | `arrValues` |  |  | `Load`<br>0x140172a30 | 1144 |

## Element `ModifyOverlapCount`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `effectCodes` | `ATL::`<br>`CAtlArray<`<br>`unsigned>` | `arrCodes` |  |  | `Load`<br>0x140172a30 | 1201 |
| `offsetCounts` | `ATL::`<br>`CAtlArray<`<br>`int>` | `arrOffsets` |  |  | `Load`<br>0x140172a30 | 1202 |

## Element `ModifySkillCooldown`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `skillIDs` | `ATL::`<br>`CAtlArray<`<br>`unsigned>` | `arrSkillIDs` |  |  | `Load`<br>0x140172a30 | 1186 |
| `values` | `ATL::`<br>`CAtlArray<`<br>`float>` | `arrValues` |  |  | `Load`<br>0x140172a30 | 1187 |

## Element `Motion`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `startEffect` | `CString` | `m_motion.m_strStartEffect` |  |  | `Load`<br>0x140172a30 | 1095 |
| `keepEffect` | `CStringA` | `m_motion.m_strKeepEffect` |  |  | `Load`<br>0x140172a30 | 1096 |
| `stopEffect` | `CString` | `m_motion.m_strStopEffect` |  |  | `Load`<br>0x140172a30 | 1097 |
| `invokeEffect` | `CString` | `m_motion.m_strInvokeEffect` |  |  | `Load`<br>0x140172a30 | 1098 |
| `IgnoreOptimalHideStartEffect` | `bool` | `m_motion.m_`<br>`bIgnoreOpti`<br>`malHideStar`<br>`tEffect` |  |  | `Load`<br>0x140172a30 | 1099 |
| `hide` | `int` | `m_motion.m_nHide` |  |  | `Load`<br>0x140172a30 | 1100 |
| `clearCondition` | `std::`<br>`vector<`<br>`unsigned>` | `m_motion.m_vClearCondition` |  |  | `Load`<br>0x140172a30 | 1101 |
| `alphaBlending` | `float` | `m_motion.m_fAlphaBlending` |  |  | `Load`<br>0x140172a30 | 1102 |
| `stun` | `unsigned`<br>`int` | `m_motion.m_nStun` |  |  | `Load`<br>0x140172a30 | 1103 |
| `stunAnimation` | `CString` | `m_motion.m_strStunAnimation` |  |  | `Load`<br>0x140172a30 | 1104 |
| `confusionMove` | `int` | `m_motion.m_nConfusionMove` |  |  | `Load`<br>0x140172a30 | 1105 |
| `soundPitch` | `int` | `m_motion.m_nSoundPitch` |  |  | `Load`<br>0x140172a30 | 1106 |
| `abnormalImmuneBreak` | `int` | `m_motion.m_nAbnormalImmuneBreak` |  |  | `Load`<br>0x140172a30 | 1107 |
| `revival` | `int` | `m_motion.m_nRevival` |  |  | `Load`<br>0x140172a30 | 1108 |
| `scale` | `float` | `m_motion.m_fScale` |  |  | `Load`<br>0x140172a30 | 1109 |
| `ignoreCollisionGroups` | `unsigned`<br>`int` | `m_motion.m_nIgnoreCollisionGroups` |  |  | `Load`<br>0x140172a30 | 1110 |
| `noFly` | `int` | `m_motion.m_nNoFly` |  |  | `Load`<br>0x140172a30 | 1111 |
| `superArmor` | `unsigned`<br>`int` | `m_motion.m_nSuperArmor` |  |  | `Load`<br>0x140172a30 | 1112 |
| `superArmorApplyFieldType` | `ApplyFieldType` | `m_motion.m_`<br>`eSuperArmor`<br>`ApplyFieldT`<br>`ype` |  | `ApplyFieldType`<br>(ApplyFieldType_None) | `Load`<br>0x140172a30 | 1113 |
| `skillUseDisable` | `unsigned`<br>`int` | `m_motion.m_nSkillUseDisable` |  |  | `Load`<br>0x140172a30 | 1114 |
| `fixedZRotation` | `float` | `m_motion.m_fFixedZRotation` |  |  | `Load`<br>0x140172a30 | 1115 |
| `skillUseDisableIDs` | `std::`<br>`set<`<br>`unsigned>` | `m_motion.m_setSkillUseDisableIDs` |  |  | `Load`<br>0x140172a30 | 1116 |

## Element `Offensive`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `hitImmuneBreak` | `int` | `m_nHitImmuneBreak` |  |  | `Load`<br>0x140172a30 | 1253 |

## Element `OverlapKeepEffectProperty > end > overlap`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `count` | `unsigned int` | `nCount` |  |  | `LoadOverlapKeepEffect`<br>0x140175320 | 1511 |
| `effect` | `CString` | `strEffect` |  |  | `LoadOverlapKeepEffect`<br>0x140175320 | 1512 |
| `count` | `unsigned int` | `nCount` |  |  | `LoadOverlapKeepEffect`<br>0x140175320 | 1523 |
| `effect` | `CString` | `strEffect` |  |  | `LoadOverlapKeepEffect`<br>0x140175320 | 1524 |
| `count` | `unsigned int` | `nCount` |  |  | `LoadOverlapKeepEffect`<br>0x140175320 | 1535 |
| `effect` | `CString` | `strEffect` |  |  | `LoadOverlapKeepEffect`<br>0x140175320 | 1536 |

## Element `Recovery`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `showUIText` | `bool` | `m_recovery.m_bShowUIText` |  |  | `Load`<br>0x140172a30 | 1260 |
| `RecoveryRate` | `float` | `m_recovery.m_fRecoveryRate` |  |  | `Load`<br>0x140172a30 | 1261 |
| `hpValue` | `__int64` | `m_recovery.m_nHpValue` |  |  | `Load`<br>0x140172a30 | 1262 |
| `hpRate` | `float` | `m_recovery.m_fHpRate` |  |  | `Load`<br>0x140172a30 | 1263 |
| `spValue` | `__int64` | `m_recovery.m_nSpValue` |  |  | `Load`<br>0x140172a30 | 1264 |
| `spRate` | `float` | `m_recovery.m_fSpRate` |  |  | `Load`<br>0x140172a30 | 1265 |
| `epValue` | `__int64` | `m_recovery.m_nEpValue` |  |  | `Load`<br>0x140172a30 | 1266 |
| `epRate` | `float` | `m_recovery.m_fEpRate` |  |  | `Load`<br>0x140172a30 | 1267 |
| `disableCriticalRecovery` | `bool` | `m_recovery.m_`<br>`bDisableCriti`<br>`calRecovery` |  |  | `Load`<br>0x140172a30 | 1268 |

## Element `Reflect`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `reflectionRate` | `float` | `m_reflect.m_fReflectionRate` |  |  | `Load`<br>0x140172a30 | 1306 |
| `reflectionAdditionalEffectId` | `unsigned`<br>`int` | `m_reflect.m_`<br>`nReflectionA`<br>`dditionalEff`<br>`ectId` |  |  | `Load`<br>0x140172a30 | 1307 |
| `reflectionAdditionalEffectLevel` | `unsigned`<br>`short` | `m_reflect.m_`<br>`nReflectionA`<br>`dditionalEff`<br>`ectLevel` |  |  | `Load`<br>0x140172a30 | 1308 |
| `reflectionCount` | `int` | `m_reflect.m_nReflectionCount` |  |  | `Load`<br>0x140172a30 | 1309 |
| `physicalReflectionRate` | `float` | `m_reflect.m_fReflectionRates` |  |  | `Load`<br>0x140172a30 | 1310 |
| `physicalReflectionRateLimit` | `int` | `m_reflect.m_nReflectionRateLimits` |  |  | `Load`<br>0x140172a30 | 1311 |
| `magicalReflectionRate` | `float` | `m_reflect.m_fReflectionRates` |  |  | `Load`<br>0x140172a30 | 1312 |
| `magicalReflectionRateLimit` | `int` | `m_reflect.m_nReflectionRateLimits` |  |  | `Load`<br>0x140172a30 | 1313 |
| `reflectionDamageReduceRate` | `float` | `m_reflect.m_`<br>`fReflectionD`<br>`amageReduceR`<br>`ate` |  |  | `Load`<br>0x140172a30 | 1314 |

## Element `RemoveRechargingCount`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `skillID` | `unsigned int` | `m_nRemoveRechargingSkillID` |  |  | `Load`<br>0x140172a30 | 1384 |
| `count` | `unsigned int` | `m_nRemoveRechargingCount` |  |  | `Load`<br>0x140172a30 | 1385 |

## Element `ResetSkillCoolDownTime`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `skillCodes` | `ATL::`<br>`CAtlArray<`<br>`unsigned>` | `m_arrResetSkillCodes` |  |  | `Load`<br>0x140172a30 | 1135 |

## Element `Ridee`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `rideeID` | `unsigned int` | `m_nRideeID` |  |  | `Load`<br>0x140172a30 | 1357 |

## Element `Shield`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `hpValue` | `__int64` | `m_shield.m_nHpValue` |  |  | `Load`<br>0x140172a30 | 1330 |
| `hpByTargetMaxHP` | `float` | `m_shield.m_fHpByTargetMaxHP` |  |  | `Load`<br>0x140172a30 | 1331 |
| `uiType` | `UIShieldType` | `m_shield.m_eUIType` |  | `UIShieldType`<br>(UIShieldType_None) | `Load`<br>0x140172a30 | 1332 |
| `uiTypeValue` | `unsigned`<br>`int` | `m_shield.m_nUITypeValue` |  |  | `Load`<br>0x140172a30 | 1333 |

## Element `SpecialEffect`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `type` | `DotDamageType` | `m_specialEffect.m_eType` |  | `DotDamageType`<br>(DotDamageType_None) | `Load`<br>0x140172a30 | 1349 |
| `probability` | `float` | `m_specialEffect.m_fProbability` |  |  | `Load`<br>0x140172a30 | 1350 |
| `values` | `CStringW` | `m_specialEffect.m_strValues` |  |  | `Load`<br>0x140172a30 | 1351 |
| `activateMsg` | `CStringW` | `m_specialEffect.m_strActivateMsg` |  |  | `Load`<br>0x140172a30 | 1352 |

## Element `Spread`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `type` | `DotDamageType` | `m_spread.m_eType` |  | `DotDamageType`<br>(DotDamageType_None) | `Load`<br>0x140172a30 | 1361 |
| `count` | `unsigned`<br>`int` | `m_spread.m_nCount` |  |  | `Load`<br>0x140172a30 | 1362 |

## Element `Status`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `itemRecoveryHPRate` | `float` | `m_status.m_fItemRecoveryHPRate` |  |  | `Load`<br>0x140172a30 | 1214 |
| `healRecoveryHPRate` | `float` | `m_status.m_fHealRecoveryHPRate` |  |  | `Load`<br>0x140172a30 | 1215 |
| `resWapR` | `float` | `m_status.m_fResWapR` |  |  | `Load`<br>0x140172a30 | 1216 |
| `resBapR` | `float` | `m_status.m_fResBapR` |  |  | `Load`<br>0x140172a30 | 1217 |
| `resCadR` | `float` | `m_status.m_fResCadR` |  |  | `Load`<br>0x140172a30 | 1218 |
| `resAtpR` | `float` | `m_status.m_fResAtpR` |  |  | `Load`<br>0x140172a30 | 1219 |
| `resEvpR` | `float` | `m_status.m_fResEvpR` |  |  | `Load`<br>0x140172a30 | 1220 |
| `resPenR` | `float` | `m_status.m_fResPenR` |  |  | `Load`<br>0x140172a30 | 1221 |
| `deathResistanceHP` | `__int64` | `m_status.m_nDeathResistanceHP` |  |  | `Load`<br>0x140172a30 | 1222 |
| `compulsionEventTypes` | `CompulsionEventType` | `m_status.m_eCompulsionEventTypes` |  | `CompulsionEventType`<br>(CompulsionEventType_None) | `Load`<br>0x140172a30 | 1223 |
| `compulsionEventRate` | `float` | `m_status.m_fCompulsionEventRate` |  |  | `Load`<br>0x140172a30 | 1224 |
| `compulsionEventSkillCodes` | `ATL::`<br>`CAtlArray<`<br>`unsigned>` | `m_status.m_`<br>`arrCompulsi`<br>`onEventSkil`<br>`lCodes` |  |  | `Load`<br>0x140172a30 | 1225 |

## Element `UI`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `iconOnOff` | `AdditionalUIIconOnOff` | `m_ui.m_eIconOnOff` |  | `AdditionalUIIconOnOff`<br>(AdditionalUIIconOnOff_Off,<br>AdditionalUIIconOnOff_On,<br>AdditionalUIIconOnOff_Unk2) | `Load`<br>0x140172a30 | 1319 |
| `iconBalloonOnOff` | `bool` | `m_ui.m_bIconBalloonOnOff` |  |  | `Load`<br>0x140172a30 | 1320 |
| `isHideCooltime` | `bool` | `m_ui.m_bIsHideCooltime` |  |  | `Load`<br>0x140172a30 | 1321 |
| `priority` | `int` | `m_ui.m_nPriority` |  |  | `Load`<br>0x140172a30 | 1322 |
| `infinitySP` | `bool` | `m_ui.m_bInfinitySP` |  |  | `Load`<br>0x140172a30 | 1323 |
| `visibleItemOption` | `bool` | `m_ui.m_bVisibleItemOption` |  |  | `Load`<br>0x140172a30 | 1324 |
| `icon` | `CString` | `m_strIcon` | `(empty)` |  | `Load`<br>0x140172a30 | 1325 |
