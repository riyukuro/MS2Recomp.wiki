# XML unit skillleveldata

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `(path passed in)` |
| Source unit | `src/ms2/commonfiles/skillleveldata.cpp` |
| Loader | no single loader; readers: `Load` (0x140801c40), `Load` (0x140802210), `Load` (0x140802830), `Load` (0x140804690), `Load` (0x140808350) |
| Category | common |
| Attributes | 107 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `$strName`
- `autoTargeting`
- `changeSkill`
- `combo`
- `magicControl`

## Element `$strName`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `sensorStartDelay` | `unsigned long` | `m_nSensorStartDelay` |  |  | `LoadElement` 0x1408013f0 | 187 |
| `sensorSplashStartDelay` | `unsigned long` | `m_nSensorSplashStartDelay` |  |  | `LoadElement` 0x1408013f0 | 188 |
| `sensorForceInvokeByInterval` | `int` | `m_nSensorForceInvokeByInterval` |  |  | `LoadElement` 0x1408013f0 | 189 |
| `targetHasBuffID` | `unsigned int` | `m_nTargetHasBuffID` |  |  | `LoadElement` 0x1408013f0 | 190 |
| `targetHasBuffOverlapCount` | `unsigned int` | `m_nTargetHasBuffOverlapCount` |  |  | `LoadElement` 0x1408013f0 | 191 |
| `targetHasNotBuffID` | `unsigned int` | `m_nTargetHasNotBuffID` |  |  | `LoadElement` 0x1408013f0 | 192 |
| `targetHasBuffOwner` | `int` | `m_nTargetHasBuffOwner` |  |  | `LoadElement` 0x1408013f0 | 193 |

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `level` | `CString` |  | `(empty)` |  | `Load` 0x140801c40 | 295 |
| `skillID` | `CString` |  | `(empty)` |  | `Load` 0x140801c40 | 296 |
| `linkSkillID` | `CString` |  | `(empty)` |  | `Load` 0x140801c40 | 297 |
| `overlapCount` | `unsigned int` | `m_nOverlapCount` |  |  | `Load` 0x140801c40 | 298 |
| `delay` | `unsigned long` | `m_nDelay` |  |  | `Load` 0x140801c40 | 299 |
| `removeDelay` | `unsigned long` | `m_nRemoveDelay` |  |  | `Load` 0x140801c40 | 300 |
| `interval` | `unsigned long` | `m_nInterval` |  |  | `Load` 0x140801c40 | 301 |
| `immediateActive` | `int` | `m_nImmediateActive` |  |  | `Load` 0x140801c40 | 302 |
| `fireCount` | `int` | `m_nFireCount` |  |  | `Load` 0x140801c40 | 303 |
| `nonTargetActive` | `int` | `m_nNonTargetActive` |  |  | `Load` 0x140801c40 | 304 |
| `useDirection` | `int` | `m_nUseDirection` |  |  | `Load` 0x140801c40 | 305 |
| `onlySensingActive` | `int` | `m_nOnlySensingActive` |  |  | `Load` 0x140801c40 | 306 |
| `dependOnCasterState` | `int` | `m_nDependOnCasterState` |  |  | `Load` 0x140801c40 | 307 |
| `activeByIntervalTick` | `int` | `m_nActiveByIntervalTick` |  |  | `Load` 0x140801c40 | 308 |
| `independent` | `int` | `m_nIndependent` |  |  | `Load` 0x140801c40 | 309 |
| `additionalID` | `unsigned int` | `m_nAdditionalID` |  |  | `Load` 0x140802210 | 344 |
| `level` | `unsigned short` | `m_nLevel` |  |  | `Load` 0x140802210 | 345 |
| `linkSkillID` | `unsigned int` | `m_nLinkSkillID` |  |  | `Load` 0x140802210 | 346 |
| `overlapCount` | `unsigned int` | `m_nOverlapCount` |  |  | `Load` 0x140802210 | 347 |
| `skillTarget` | `int` | `m_nSkillTarget` |  |  | `Load` 0x140802210 | 348 |
| `skillOwner` | `int` | `m_nSkillOwner` |  |  | `Load` 0x140802210 | 349 |
| `dependOnDamageCount` | `int` | `m_nDependOnDamageCount` |  |  | `Load` 0x140802210 | 350 |
| `id` | `unsigned int` | `m_nId` |  |  | `Load` 0x140802830 | 390 |
| `gravity` | `float` | `m_fGravity` |  |  | `Load` 0x140802830 | 391 |
| `heightLimit` | `float` | `m_fHeightLimit` |  |  | `Load` 0x140802830 | 392 |
| `horizontalAccelerate` | `float` | `m_fHorizontalAccelerate` |  |  | `Load` 0x140802830 | 393 |
| `horizontalVelocity` | `float` | `m_fHorizontalVelocity` |  |  | `Load` 0x140802830 | 394 |
| `verticalAccelerate` | `float` | `m_fVerticalAccelerate` |  |  | `Load` 0x140802830 | 395 |
| `verticalVelocity` | `float` | `m_fVerticalVelocity` |  |  | `Load` 0x140802830 | 396 |
| `verticalVibrateAmplitude` | `float` | `m_fVerticalVibrateAmplitude` |  |  | `Load` 0x140802830 | 397 |
| `verticalVibrateFrequency` | `float` | `m_fVerticalVibrateFrequency` |  |  | `Load` 0x140802830 | 398 |
| `glideVerticalAccelerateLimit` | `float` | `m_fGlideVerticalAccelerateLimit` |  |  | `Load` 0x140802830 | 399 |
| `glideHorizontalAccelerateLimit` | `float` | `m_fGlideHorizontalAccelerateLimit` |  |  | `Load` 0x140802830 | 400 |
| `effectRun` | `CString` | `m_strEffectRun` |  |  | `Load` 0x140802830 | 401 |
| `effectIdle` | `CString` | `m_strEffectIdle` |  |  | `Load` 0x140802830 | 402 |
| `aniIdle` | `CString` | `m_strAniIdle` |  |  | `Load` 0x140802830 | 403 |
| `aniRun` | `CString` | `m_strAniRun` |  |  | `Load` 0x140802830 | 404 |
| `onGroundDisable` | `bool` | `m_bOnGroundDisable` |  |  | `Load` 0x140802830 | 405 |
| `nameTagOffset` | `int` | `m_nNameTagOffset` |  |  | `Load` 0x140802830 | 406 |
| `value` | `unsigned short` | `m_nLevel` |  |  | `Load` 0x140804690 | 925 |
| `sp` | `int` | `m_nSp` |  |  | `Load` 0x140804690 | 926 |
| `ep` | `int` | `m_nEp` |  |  | `Load` 0x140804690 | 927 |
| `meso` | `int` | `m_nMeso` |  |  | `Load` 0x140804690 | 928 |
| `hpRate` | `float` | `m_fHpRate` |  |  | `Load` 0x140804690 | 929 |
| `cooldown` | `unsigned long` | `m_nCooldown` |  |  | `Load` 0x140804690 | 930 |
| `stringParam` | `CStringW` | `m_strStringParam` |  |  | `Load` 0x140804690 | 931 |
| `stanceDamageRate` | `float` | `fStanceDamageRate` |  |  | `Load` 0x140804690 | 933 |
| `sequenceName` | `CString` | `m_strSequenceName` |  |  | `Load` 0x140808350 | 1161 |
| `sequenceSpeed` | `float` | `m_fSequenceSpeed` |  |  | `Load` 0x140808350 | 1162 |
| `selfInputCombo` | `CString` | `m_strSelfInputCombo` |  |  | `Load` 0x140808350 | 1165 |
| `motionEffect` | `CString` | `m_strMotionEffect` |  |  | `Load` 0x140808350 | 1166 |
| `loopEffect` | `CString` | `m_strLoopEffect` |  |  | `Load` 0x140808350 | 1167 |
| `endEffect` | `CString` | `m_strEndEffect` |  |  | `Load` 0x140808350 | 1168 |
| `splashInvokeEffect` | `CString` | `m_strSplashInvokeEffect` |  |  | `Load` 0x140808350 | 1169 |
| `splashEndEffect` | `CString` | `m_strSplashEndEffect` |  |  | `Load` 0x140808350 | 1170 |
| `loopKeepEffect` | `CString` | `m_strLoopKeepEffect` |  |  | `Load` 0x140808350 | 1171 |
| `loopEndEffect` | `CString` | `m_strLoopEndEffect` |  |  | `Load` 0x140808350 | 1172 |
| `splashDurationCastEffect` | `CString` | `m_strSplashDurationCastEffect` |  |  | `Load` 0x140808350 | 1173 |
| `IgnoreOptimalHideCastEffect` | `bool` | `m_bA0` |  |  | `Load` 0x140808350 | 1174 |
| `splashCastEffectStartDelay` | `bool` | `m_bSplashCastEffectStartDelay` |  |  | `Load` 0x140808350 | 1175 |
| `splashLifeTick` | `unsigned long` | `m_nSplashLifeTick` |  |  | `Load` 0x140808350 | 1177 |
| `splashInvokeCoolTick` | `unsigned long` | `m_nSplashInvokeCoolTick` |  |  | `Load` 0x140808350 | 1178 |
| `weaponSequenceName` | `CString` | `m_strWeaponSequenceName` |  |  | `Load` 0x140808350 | 1179 |
| `strTagEffects` | `ATL::CAtlArray<CString>` | `arrTags` |  |  | `Load` 0x140808350 | 1181 |
| `keyMove` | `float` | `m_fAC` |  |  | `Load` 0x140808350 | 1189 |
| `movetype` | `SkillMoveType` | `m_eMoveType` |  | `SkillMoveType` (SkillMoveType_None) | `Load` 0x140808350 | 1190 |
| `moveangle` | `float` | `m_fMoveAngle` |  |  | `Load` 0x140808350 | 1191 |
| `movedistance` | `float` | `m_fB8` |  |  | `Load` 0x140808350 | 1192 |
| `moveEaseType` | `SkillPushEaseType` | `m_eMoveEaseType` |  | `SkillPushEaseType` (values not recovered) | `Load` 0x140808350 | 1193 |
| `ignoreCollisionGroups` | `unsigned int` | `m_nIgnoreCollisionGroups` |  |  | `Load` 0x140808350 | 1194 |
| `holdWeapon` | `int` | `m_nHoldWeapon` |  |  | `Load` 0x140808350 | 1195 |
| `loopCount` | `int` | `m_nLoopCount` |  |  | `Load` 0x140808350 | 1196 |
| `pushCylinderVelH` | `float` | `m_fPushCylinderVelH` |  |  | `Load` 0x140808350 | 1197 |
| `pushCylinderVelV` | `float` | `m_fPushCylinderVelV` |  |  | `Load` 0x140808350 | 1198 |
| `pushCylinderOuter` | `float` | `m_fPushCylinderOuter` |  |  | `Load` 0x140808350 | 1199 |
| `pushCylinderInner` | `float` | `m_fPushCylinderInner` |  |  | `Load` 0x140808350 | 1200 |
| `pushCylinderHeight` | `float` | `m_fPushCylinderHeight` |  |  | `Load` 0x140808350 | 1201 |
| `faceTarget` | `int` | `m_nFaceTarget` |  |  | `Load` 0x140808350 | 1202 |
| `doesPlayIdleOnSkillEnd` | `bool` | `m_bDoesPlayIdleOnSkillEnd` |  |  | `Load` 0x140808350 | 1203 |
| `startNoneBlendDelay` | `int` | `m_nStartNoneBlendDelay` |  |  | `Load` 0x140808350 | 1204 |
| `aniSkipTime` | `float` | `m_fAniSkipTime` |  |  | `Load` 0x140808350 | 1205 |

## Element `autoTargeting`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `autoTargetingMaxDegree` | `float` | `m_fMaxDegree` |  |  | `Load` 0x140803140 | 556 |
| `autoTargetingMaxDistance` | `float` | `m_fMaxDistance` |  |  | `Load` 0x140803140 | 557 |
| `autoTargetingMaxHeight` | `float` | `m_fMaxHeight` |  |  | `Load` 0x140803140 | 558 |
| `autoTargetUseMove` | `int` | `m_nUseMove` |  |  | `Load` 0x140803140 | 559 |

## Element `changeSkill`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `changeSkillCheckEffectID` | `ATL::CAtlArray<unsigned>` | `m_arrCheckEffectID` |  |  | `Load` 0x1408034a0 | 605 |
| `changeSkillCheckEffectLevel` | `ATL::CAtlArray<unsigned short>` | `m_arrCheckEffectLevel` |  |  | `Load` 0x1408034a0 | 606 |
| `changeSkillCheckEffectOverlapCount` | `ATL::CAtlArray<unsigned>` | `m_arrCheckEffectOverlapCount` |  |  | `Load` 0x1408034a0 | 607 |
| `changeSkillID` | `ATL::CAtlArray<unsigned>` | `m_arrChangeSkillID` |  |  | `Load` 0x1408034a0 | 608 |
| `autoChange` | `SkillAutoChange` | `m_eAutoChange` |  | `SkillAutoChange` (SkillAutoChange_None) | `Load` 0x1408034a0 | 609 |
| `changeSkillCheckEffectCompareFunc` | `std::vector<int>` | `vCompare` |  |  | `Load` 0x1408034a0 | 611 |

## Element `combo`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `inputSkill` | `unsigned int` | `m_nInputSkill` |  |  | `Load` 0x140802ef0 | 498 |
| `outputSkill` | `unsigned int` | `m_nOutputSkill` |  |  | `Load` 0x140802ef0 | 499 |
| `comboSkill` | `bool` | `m_bComboSkill` |  |  | `Load` 0x140802ef0 | 500 |
| `chargingSkill` | `bool` | `m_bChargingSkill` |  |  | `Load` 0x140802ef0 | 501 |
| `disableChargingAttackSkipFrame` | `bool` | `m_bDisableChargingAttackSkipFrame` |  |  | `Load` 0x140802ef0 | 502 |

## Element `magicControl`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `enable` | `SkillMagicControl` | `m_eEnable` |  | `SkillMagicControl` (SkillMagicControl_None) | `Load` 0x140803860 | 658 |
| `moveSpeed` | `float` | `m_fMoveSpeed` |  |  | `Load` 0x140803860 | 659 |
| `duration` | `float` | `m_fDuration` |  |  | `Load` 0x140803860 | 661 |
| `maxDistance` | `float` | `m_fMaxDistance` |  |  | `Load` 0x140803860 | 662 |
