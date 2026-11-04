# XML unit skillleveldata

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `(path passed in)` |
| Source unit | `src/ms2/commonfiles/skillleveldata.cpp` |
| Loader | no single loader; readers: `Load` (0x140801c40), `Load`<br>(0x140802210), `Load` (0x140802830), `Load` (0x140804690), `Load`<br>(0x140808350) |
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
| `sensorStartDelay` | `unsigned`<br>`long` | `m_nSensorStartDelay` |  |  | `LoadElement`<br>0x1408013f0 | 187 |
| `sensorSplashStartDelay` | `unsigned`<br>`long` | `m_nSensorSplashStartDelay` |  |  | `LoadElement`<br>0x1408013f0 | 188 |
| `sensorForceInvokeByInterval` | `int` | `m_nSensorForceInvokeByInterval` |  |  | `LoadElement`<br>0x1408013f0 | 189 |
| `targetHasBuffID` | `unsigned`<br>`int` | `m_nTargetHasBuffID` |  |  | `LoadElement`<br>0x1408013f0 | 190 |
| `targetHasBuffOverlapCount` | `unsigned`<br>`int` | `m_nTargetHasBuffOverlapCount` |  |  | `LoadElement`<br>0x1408013f0 | 191 |
| `targetHasNotBuffID` | `unsigned`<br>`int` | `m_nTargetHasNotBuffID` |  |  | `LoadElement`<br>0x1408013f0 | 192 |
| `targetHasBuffOwner` | `int` | `m_nTargetHasBuffOwner` |  |  | `LoadElement`<br>0x1408013f0 | 193 |

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `level` | `CString` |  | `(empty)` |  | `Load`<br>0x140801c40 | 295 |
| `skillID` | `CString` |  | `(empty)` |  | `Load`<br>0x140801c40 | 296 |
| `linkSkillID` | `CString` |  | `(empty)` |  | `Load`<br>0x140801c40 | 297 |
| `overlapCount` | `unsigned`<br>`int` | `m_nOverlapCount` |  |  | `Load`<br>0x140801c40 | 298 |
| `delay` | `unsigned`<br>`long` | `m_nDelay` |  |  | `Load`<br>0x140801c40 | 299 |
| `removeDelay` | `unsigned`<br>`long` | `m_nRemoveDelay` |  |  | `Load`<br>0x140801c40 | 300 |
| `interval` | `unsigned`<br>`long` | `m_nInterval` |  |  | `Load`<br>0x140801c40 | 301 |
| `immediateActive` | `int` | `m_nImmediateActive` |  |  | `Load`<br>0x140801c40 | 302 |
| `fireCount` | `int` | `m_nFireCount` |  |  | `Load`<br>0x140801c40 | 303 |
| `nonTargetActive` | `int` | `m_nNonTargetActive` |  |  | `Load`<br>0x140801c40 | 304 |
| `useDirection` | `int` | `m_nUseDirection` |  |  | `Load`<br>0x140801c40 | 305 |
| `onlySensingActive` | `int` | `m_nOnlySensingActive` |  |  | `Load`<br>0x140801c40 | 306 |
| `dependOnCasterState` | `int` | `m_nDependOnCasterState` |  |  | `Load`<br>0x140801c40 | 307 |
| `activeByIntervalTick` | `int` | `m_nActiveByIntervalTick` |  |  | `Load`<br>0x140801c40 | 308 |
| `independent` | `int` | `m_nIndependent` |  |  | `Load`<br>0x140801c40 | 309 |
| `additionalID` | `unsigned`<br>`int` | `m_nAdditionalID` |  |  | `Load`<br>0x140802210 | 344 |
| `level` | `unsigned`<br>`short` | `m_nLevel` |  |  | `Load`<br>0x140802210 | 345 |
| `linkSkillID` | `unsigned`<br>`int` | `m_nLinkSkillID` |  |  | `Load`<br>0x140802210 | 346 |
| `overlapCount` | `unsigned`<br>`int` | `m_nOverlapCount` |  |  | `Load`<br>0x140802210 | 347 |
| `skillTarget` | `int` | `m_nSkillTarget` |  |  | `Load`<br>0x140802210 | 348 |
| `skillOwner` | `int` | `m_nSkillOwner` |  |  | `Load`<br>0x140802210 | 349 |
| `dependOnDamageCount` | `int` | `m_nDependOnDamageCount` |  |  | `Load`<br>0x140802210 | 350 |
| `id` | `unsigned`<br>`int` | `m_nId` |  |  | `Load`<br>0x140802830 | 390 |
| `gravity` | `float` | `m_fGravity` |  |  | `Load`<br>0x140802830 | 391 |
| `heightLimit` | `float` | `m_fHeightLimit` |  |  | `Load`<br>0x140802830 | 392 |
| `horizontalAccelerate` | `float` | `m_fHorizontalAccelerate` |  |  | `Load`<br>0x140802830 | 393 |
| `horizontalVelocity` | `float` | `m_fHorizontalVelocity` |  |  | `Load`<br>0x140802830 | 394 |
| `verticalAccelerate` | `float` | `m_fVerticalAccelerate` |  |  | `Load`<br>0x140802830 | 395 |
| `verticalVelocity` | `float` | `m_fVerticalVelocity` |  |  | `Load`<br>0x140802830 | 396 |
| `verticalVibrateAmplitude` | `float` | `m_fVerticalVibrateAmplitude` |  |  | `Load`<br>0x140802830 | 397 |
| `verticalVibrateFrequency` | `float` | `m_fVerticalVibrateFrequency` |  |  | `Load`<br>0x140802830 | 398 |
| `glideVerticalAccelerateLimit` | `float` | `m_fGlideVerticalAccelerateLimit` |  |  | `Load`<br>0x140802830 | 399 |
| `glideHorizontalAccelerateLimit` | `float` | `m_fGlideHorizontalAccelerateLimit` |  |  | `Load`<br>0x140802830 | 400 |
| `effectRun` | `CString` | `m_strEffectRun` |  |  | `Load`<br>0x140802830 | 401 |
| `effectIdle` | `CString` | `m_strEffectIdle` |  |  | `Load`<br>0x140802830 | 402 |
| `aniIdle` | `CString` | `m_strAniIdle` |  |  | `Load`<br>0x140802830 | 403 |
| `aniRun` | `CString` | `m_strAniRun` |  |  | `Load`<br>0x140802830 | 404 |
| `onGroundDisable` | `bool` | `m_bOnGroundDisable` |  |  | `Load`<br>0x140802830 | 405 |
| `nameTagOffset` | `int` | `m_nNameTagOffset` |  |  | `Load`<br>0x140802830 | 406 |
| `value` | `unsigned`<br>`short` | `m_nLevel` |  |  | `Load`<br>0x140804690 | 925 |
| `sp` | `int` | `m_nSp` |  |  | `Load`<br>0x140804690 | 926 |
| `ep` | `int` | `m_nEp` |  |  | `Load`<br>0x140804690 | 927 |
| `meso` | `int` | `m_nMeso` |  |  | `Load`<br>0x140804690 | 928 |
| `hpRate` | `float` | `m_fHpRate` |  |  | `Load`<br>0x140804690 | 929 |
| `cooldown` | `unsigned`<br>`long` | `m_nCooldown` |  |  | `Load`<br>0x140804690 | 930 |
| `stringParam` | `CStringW` | `m_strStringParam` |  |  | `Load`<br>0x140804690 | 931 |
| `stanceDamageRate` | `float` | `fStanceDamageRate` |  |  | `Load`<br>0x140804690 | 933 |
| `sequenceName` | `CString` | `m_strSequenceName` |  |  | `Load`<br>0x140808350 | 1161 |
| `sequenceSpeed` | `float` | `m_fSequenceSpeed` |  |  | `Load`<br>0x140808350 | 1162 |
| `selfInputCombo` | `CString` | `m_strSelfInputCombo` |  |  | `Load`<br>0x140808350 | 1165 |
| `motionEffect` | `CString` | `m_strMotionEffect` |  |  | `Load`<br>0x140808350 | 1166 |
| `loopEffect` | `CString` | `m_strLoopEffect` |  |  | `Load`<br>0x140808350 | 1167 |
| `endEffect` | `CString` | `m_strEndEffect` |  |  | `Load`<br>0x140808350 | 1168 |
| `splashInvokeEffect` | `CString` | `m_strSplashInvokeEffect` |  |  | `Load`<br>0x140808350 | 1169 |
| `splashEndEffect` | `CString` | `m_strSplashEndEffect` |  |  | `Load`<br>0x140808350 | 1170 |
| `loopKeepEffect` | `CString` | `m_strLoopKeepEffect` |  |  | `Load`<br>0x140808350 | 1171 |
| `loopEndEffect` | `CString` | `m_strLoopEndEffect` |  |  | `Load`<br>0x140808350 | 1172 |
| `splashDurationCastEffect` | `CString` | `m_strSplashDurationCastEffect` |  |  | `Load`<br>0x140808350 | 1173 |
| `IgnoreOptimalHideCastEffect` | `bool` | `m_bA0` |  |  | `Load`<br>0x140808350 | 1174 |
| `splashCastEffectStartDelay` | `bool` | `m_bSplashCastEffectStartDelay` |  |  | `Load`<br>0x140808350 | 1175 |
| `splashLifeTick` | `unsigned`<br>`long` | `m_nSplashLifeTick` |  |  | `Load`<br>0x140808350 | 1177 |
| `splashInvokeCoolTick` | `unsigned`<br>`long` | `m_nSplashInvokeCoolTick` |  |  | `Load`<br>0x140808350 | 1178 |
| `weaponSequenceName` | `CString` | `m_strWeaponSequenceName` |  |  | `Load`<br>0x140808350 | 1179 |
| `strTagEffects` | `ATL::`<br>`CAtlArray<`<br>`CString>` | `arrTags` |  |  | `Load`<br>0x140808350 | 1181 |
| `keyMove` | `float` | `m_fAC` |  |  | `Load`<br>0x140808350 | 1189 |
| `movetype` | `SkillMoveType` | `m_eMoveType` |  | `SkillMoveType`<br>(SkillMoveType_None) | `Load`<br>0x140808350 | 1190 |
| `moveangle` | `float` | `m_fMoveAngle` |  |  | `Load`<br>0x140808350 | 1191 |
| `movedistance` | `float` | `m_fB8` |  |  | `Load`<br>0x140808350 | 1192 |
| `moveEaseType` | `SkillPushEaseType` | `m_eMoveEaseType` |  | `SkillPushEaseType`<br>(values<br>not<br>recovered) | `Load`<br>0x140808350 | 1193 |
| `ignoreCollisionGroups` | `unsigned`<br>`int` | `m_nIgnoreCollisionGroups` |  |  | `Load`<br>0x140808350 | 1194 |
| `holdWeapon` | `int` | `m_nHoldWeapon` |  |  | `Load`<br>0x140808350 | 1195 |
| `loopCount` | `int` | `m_nLoopCount` |  |  | `Load`<br>0x140808350 | 1196 |
| `pushCylinderVelH` | `float` | `m_fPushCylinderVelH` |  |  | `Load`<br>0x140808350 | 1197 |
| `pushCylinderVelV` | `float` | `m_fPushCylinderVelV` |  |  | `Load`<br>0x140808350 | 1198 |
| `pushCylinderOuter` | `float` | `m_fPushCylinderOuter` |  |  | `Load`<br>0x140808350 | 1199 |
| `pushCylinderInner` | `float` | `m_fPushCylinderInner` |  |  | `Load`<br>0x140808350 | 1200 |
| `pushCylinderHeight` | `float` | `m_fPushCylinderHeight` |  |  | `Load`<br>0x140808350 | 1201 |
| `faceTarget` | `int` | `m_nFaceTarget` |  |  | `Load`<br>0x140808350 | 1202 |
| `doesPlayIdleOnSkillEnd` | `bool` | `m_bDoesPlayIdleOnSkillEnd` |  |  | `Load`<br>0x140808350 | 1203 |
| `startNoneBlendDelay` | `int` | `m_nStartNoneBlendDelay` |  |  | `Load`<br>0x140808350 | 1204 |
| `aniSkipTime` | `float` | `m_fAniSkipTime` |  |  | `Load`<br>0x140808350 | 1205 |

## Element `autoTargeting`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `autoTargetingMaxDegree` | `float` | `m_fMaxDegree` |  |  | `Load`<br>0x140803140 | 556 |
| `autoTargetingMaxDistance` | `float` | `m_fMaxDistance` |  |  | `Load`<br>0x140803140 | 557 |
| `autoTargetingMaxHeight` | `float` | `m_fMaxHeight` |  |  | `Load`<br>0x140803140 | 558 |
| `autoTargetUseMove` | `int` | `m_nUseMove` |  |  | `Load`<br>0x140803140 | 559 |

## Element `changeSkill`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `changeSkillCheckEffectID` | `ATL::`<br>`CAtlArray<`<br>`unsigned>` | `m_arrCheckEffectID` |  |  | `Load`<br>0x1408034a0 | 605 |
| `changeSkillCheckEffectLevel` | `ATL::`<br>`CAtlArray<`<br>`unsigned`<br>`short>` | `m_arrCheckEffectLevel` |  |  | `Load`<br>0x1408034a0 | 606 |
| `changeSkillCheckEffectOverlapCount` | `ATL::`<br>`CAtlArray<`<br>`unsigned>` | `m_arrCheckEffectOverlapCount` |  |  | `Load`<br>0x1408034a0 | 607 |
| `changeSkillID` | `ATL::`<br>`CAtlArray<`<br>`unsigned>` | `m_arrChangeSkillID` |  |  | `Load`<br>0x1408034a0 | 608 |
| `autoChange` | `SkillAutoChange` | `m_eAutoChange` |  | `SkillAutoChange`<br>(SkillAutoChange_None) | `Load`<br>0x1408034a0 | 609 |
| `changeSkillCheckEffectCompareFunc` | `std::`<br>`vector<`<br>`int>` | `vCompare` |  |  | `Load`<br>0x1408034a0 | 611 |

## Element `combo`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `inputSkill` | `unsigned`<br>`int` | `m_nInputSkill` |  |  | `Load`<br>0x140802ef0 | 498 |
| `outputSkill` | `unsigned`<br>`int` | `m_nOutputSkill` |  |  | `Load`<br>0x140802ef0 | 499 |
| `comboSkill` | `bool` | `m_bComboSkill` |  |  | `Load`<br>0x140802ef0 | 500 |
| `chargingSkill` | `bool` | `m_bChargingSkill` |  |  | `Load`<br>0x140802ef0 | 501 |
| `disableChargingAttackSkipFrame` | `bool` | `m_bDisableChargingAttackSkipFrame` |  |  | `Load`<br>0x140802ef0 | 502 |

## Element `magicControl`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `enable` | `SkillMagicControl` | `m_eEnable` |  | `SkillMagicControl`<br>(SkillMagicControl_None) | `Load`<br>0x140803860 | 658 |
| `moveSpeed` | `float` | `m_fMoveSpeed` |  |  | `Load`<br>0x140803860 | 659 |
| `duration` | `float` | `m_fDuration` |  |  | `Load`<br>0x140803860 | 661 |
| `maxDistance` | `float` | `m_fMaxDistance` |  |  | `Load`<br>0x140803860 | 662 |
