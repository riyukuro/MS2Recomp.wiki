# XML table `./data/xmldebug/ignorepackfile_cn.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `./data/xmldebug/ignorepackfile_cn.xml` |
| Source unit | `src/ms2/client/ms2/ms2.cpp` |
| Loader | `InitInstance` (0x14148f360) in `src/ms2/client/ms2/ms2.cpp` |
| Category | client |
| Attributes | 160 (11 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `DebugLevel`
- `IndoorInstancing`
- `MS2KFM`
- `MeshMergeItem`
- `MeshMergeSkin`
- `Piece`
- `ProgressiveLoading`
- `RemoveShadowEntity`
- `camera`
- `cashCall`
- `drop`
- `element`
- `environment`
- `exceptItemRender`
- `indoor`
- `ms2 > adaptive`
- `ms2 > default`
- `ms2 > e`
- `ms2 > effects > unit`
- `ms2 > fieldData`
- `ms2 > key`
- `ms2 > mail`
- `ms2 > round`
- `ms2 > shop`
- `ms2 > shop > item`
- `ms2 > skillTier`
- `ms2 > type`
- `ms2 > type > move`
- `ms2 > v`
- `multiSceneUpdate`
- `option`
- `property`
- `removeExtraData`
- `shader`
- `split`
- `xblock`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `giftID` | `unsigned` | `m_nGiftId` |  |  | `Load`<br>0x1401ae040 | 66 |
| `id` | `int` | `m_id` |  |  | `FUN_140211280`<br>0x140211280 | 1391 |
| `additionalEffectId` | `RZEFFECTID` | `m_effectId` |  |  | `FUN_140211280`<br>0x140211280 | 1392 |
| `additionalEffectLevel` | `int` | `m_effectLevel` |  |  | `FUN_140211280`<br>0x140211280 | 1393 |
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |
| `feature` | `CStringW` | `strFeatureA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1058 |
| `feature` | `CStringW` | `strFeatureB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1059 |
| `locale` | `CStringW` | `strLocaleA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1070 |
| `locale` | `CStringW` | `strLocaleB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1071 |
| `locale` | `CString` | `m_strLocale` | `(empty)` |  | `vfunc_1`<br>0x140374530 | 654 |
| `probVer` | `unsigned`<br>`int` | `m_nProbVer` |  |  | `Load`<br>0x1405bf470 | 294 |
| `part` | `int` | `m_nId` |  |  | `Load`<br>0x1405bf470 | 295 |
| `partLimit` | `ATL::`<br>`CAtlArray<`<br>`unsigned>` | `m_aPartLimit` |  |  | `Load`<br>0x1405bf470 | 296 |
| `id` | `int` | `nItemType` |  |  | `LoadItemMergeOptionBase`<br>0x1405bfc70 | 416 |
| `id` | `unsigned`<br>`short` | `m_nId` |  |  | `Load`<br>0x1406c54d0 | 151 |
| `icon` | `CString` | `m_strIcon` |  |  | `Load`<br>0x1406c54d0 | 152 |
| `code` | `unsigned`<br>`int` | `m_nCode` |  |  | `Load`<br>0x1406c54d0 | 154 |
| `hideSymbol` | `int` | `m_nHideSymbol` |  |  | `Load`<br>0x1406c54d0 | 155 |
| `buffID` | `unsigned`<br>`int` | `m_nBuffId` |  |  | `Load`<br>0x1406c54d0 | 156 |
| `buffLv` | `unsigned`<br>`short` | `m_nBuffLv` |  |  | `Load`<br>0x1406c54d0 | 157 |
| `pushSymbol` | `int` | `m_nPushSymbol` |  |  | `Load`<br>0x1406c54d0 | 158 |
| `id` | `int` | `nId` |  |  | `LoadStatNames`<br>0x14082e5b0 | 165 |
| `name` | `CStringW` | `strName` |  |  | `LoadStatNames`<br>0x14082e5b0 | 166 |
| `id` | `int` | `nId` |  |  | `LoadStatDefinitions`<br>0x14082e7b0 | 193 |
| `option` | `CStringA` | `strOption` |  |  | `LoadStatDefinitions`<br>0x14082e7b0 | 194 |
| `valueType` | `int` | `nValueType` |  |  | `LoadStatDefinitions`<br>0x14082e7b0 | 195 |
| `commonStringID` | `int` | `nCommonId` |  |  | `LoadStatDefinitions`<br>0x14082e7b0 | 196 |
| `valueStringID` | `int` | `nValueId` |  |  | `LoadStatDefinitions`<br>0x14082e7b0 | 197 |
| `id` | `int` | `m_nId` |  |  | `Load`<br>0x1401b6f20 | 137 |
| `field` | `int` | `m_nField` |  |  | `Load`<br>0x1401b6f20 | 138 |
| `ad` | `int` | `m_nAd` |  |  | `Load`<br>0x1401b6f20 | 139 |
| `size` | `unsigned` | `m_nSize` |  |  | `Load`<br>0x1401b6f20 | 140 |
| `default` | `CStringW` | `m_strDefault` |  |  | `Load`<br>0x1401b6f20 | 141 |
| `webOpenURL` | `CStringA` | `m_strWebOpenURL` |  |  | `Load`<br>0x1401b6f20 | 142 |
| `admin` | `bool` | `m_bAdmin` |  |  | `Load`<br>0x1401b6f20 | 143 |
| `isManage` | `bool` | `m_bManage` |  |  | `Load`<br>0x1401b6f20 | 144 |
| `isVisible` | `bool` | `m_bVisible` |  |  | `Load`<br>0x1401b6f20 | 145 |
| `price` | `CString` | `strPrice` |  |  | `Load`<br>0x1401b6f20 | 147 |

## Element `DebugLevel`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `value` | `?` | `DAT_143ae2b58` |  |  | `LoadOptimization`<br>0x14161c490 | 408 |

## Element `IndoorInstancing`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `value` | `?` | `DAT_143ae2b3c` |  |  | `LoadOptimization`<br>0x14161c490 | 394 |

## Element `MS2KFM`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `value` | `?` | `DAT_143ae2b48` |  |  | `LoadOptimization`<br>0x14161c490 | 400 |

## Element `MeshMergeItem`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `value` | `?` | `DAT_143ae2b54` |  |  | `LoadOptimization`<br>0x14161c490 | 406 |

## Element `MeshMergeSkin`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `value` | `?` | `DAT_143ae2b50` |  |  | `LoadOptimization`<br>0x14161c490 | 404 |

## Element `Piece`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `value` | `?` | `DAT_143ae2b4c` |  |  | `LoadOptimization`<br>0x14161c490 | 402 |

## Element `ProgressiveLoading`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `value` | `?` | `DAT_143ae2b40` |  |  | `LoadOptimization`<br>0x14161c490 | 396 |

## Element `RemoveShadowEntity`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `value` | `?` | `DAT_143ae2b44` |  |  | `LoadOptimization`<br>0x14161c490 | 398 |

## Element `camera`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `hangle` | `float` | `m_fCameraHAngle` |  |  | `vfunc_1`<br>0x140374530 | 733 |

## Element `cashCall`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `cashTaxiNotDeparture` | `int` | `m_nCashTaxiNotDeparture` |  |  | `vfunc_1`<br>0x140374530 | 736 |
| `cashTaxiNotDestination` | `int` | `m_nCashTaxiNotDestination` |  |  | `vfunc_1`<br>0x140374530 | 737 |
| `cashCallMedicProhibit` | `int` | `m_nCashCallMedicProhibit` |  |  | `vfunc_1`<br>0x140374530 | 738 |
| `cashCallMarketProhibit` | `int` | `m_nCashCallMarketProhibit` |  |  | `vfunc_1`<br>0x140374530 | 739 |
| `RecallOtherUserProhibit` | `int` | `m_nRecallOtherUserProhibit` |  |  | `vfunc_1`<br>0x140374530 | 740 |

## Element `drop`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `maplevel` | `unsigned` | `m_nMapLevel` |  |  | `vfunc_1`<br>0x140374530 | 725 |
| `dropRank` | `unsigned` | `m_nDropRank` |  |  | `vfunc_1`<br>0x140374530 | 726 |
| `globalDropBoxID` | `std::`<br>`vector<`<br>`unsigned>` | `m_globalDropBoxIds` |  |  | `vfunc_1`<br>0x140374530 | 727 |

## Element `element`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `viewDistance` | `float` | `fView` |  |  | `LoadElements`<br>0x1411b92f0 | 297 |

## Element `environment`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `feature` | `CStringW` | `strFeature` |  |  | `FUN_14028f8d0`<br>0x14028f8d0 | 1070 |
| `locale` | `CString` | `strLocale` |  |  | `FUN_14028f8d0`<br>0x14028f8d0 | 1071 |

## Element `exceptItemRender`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `value` | `?` | `DAT_143ae2b38` |  |  | `LoadOptimization`<br>0x14161c490 | 392 |

## Element `indoor`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `type` | `int` | `type` |  |  | `vfunc_1` 0x140374530 | 746 |

## Element `ms2 > adaptive`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `baseframe` | `int` | `m_nBaseFrame` |  |  | `LoadLimitCount`<br>0x1411b8d20 | 232 |

## Element `ms2 > default`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `maxcount` | `int` | `m_nMaxCount` |  |  | `LoadLimitCount`<br>0x1411b8d20 | 228 |

## Element `ms2 > e`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `p` | `CString` | `strName` |  |  | `LoadBenchmark`<br>0x1411b9900 | 379 |
| `t` | `int` | `nTime` |  |  | `LoadBenchmark`<br>0x1411b9900 | 380 |

## Element `ms2 > effects > unit`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `CString` | `strName` |  |  | `LoadLimitCount`<br>0x1411b8d20 | 243 |
| `count` | `int` | `nCount` |  |  | `LoadLimitCount`<br>0x1411b8d20 | 244 |

## Element `ms2 > fieldData`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `unsigned` | `id` |  |  | `LoadFieldData`<br>0x140373d50 | 582 |

## Element `ms2 > key`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `CString` | `strId` |  |  | `FUN_141813f10`<br>0x141813f10 | 1069 |
| `name` | `CStringW` | `strText` |  |  | `FUN_141813f10`<br>0x141813f10 | 1070 |
| `id` | `int` | `nId` |  |  | `FUN_141814310`<br>0x141814310 | 1105 |
| `id` | `int` | `nId` |  |  | `LoadSpecialAbilityStringTable`<br>0x14081ccd0 | 190 |
| `option` | `CStringA` | `strOption` |  |  | `LoadSpecialAbilityStringTable`<br>0x14081ccd0 | 191 |
| `valueType` | `int` | `nValueType` |  |  | `LoadSpecialAbilityStringTable`<br>0x14081ccd0 | 192 |
| `commonStringID` | `int` | `nCommonId` |  |  | `LoadSpecialAbilityStringTable`<br>0x14081ccd0 | 193 |
| `valueStringID` | `int` | `nValueId` |  |  | `LoadSpecialAbilityStringTable`<br>0x14081ccd0 | 194 |
| `id` | `int` | `nId` |  |  | `LoadStringSpecialAbilityName`<br>0x14081d060 | 216 |
| `name` | `CStringW` | `strName` |  |  | `LoadStringSpecialAbilityName`<br>0x14081d060 | 217 |

## Element `ms2 > mail`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `int` | `m_nId` |  |  | `LoadSystemMailContent`<br>0x140851750 | 99 |
| `sender` | `CStringW` | `m_strSender` |  |  | `LoadSystemMailContent`<br>0x140851750 | 100 |
| `subject` | `CStringW` | `m_strSubject` |  |  | `LoadSystemMailContent`<br>0x140851750 | 101 |
| `content` | `CStringW` | `m_strContent` |  |  | `LoadSystemMailContent`<br>0x140851750 | 102 |

## Element `ms2 > round`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `mission` | `int` | `nRound` |  |  | `Load`<br>0x14037c010 | 111 |
| `value` | `CStringW` | `strValue` |  |  | `Load`<br>0x14037c010 | 116 |
| `value` | `int` | `m_nValue` |  |  | `Load`<br>0x14037c010 | 121 |
| `subJobLevel` | `int` | `nSubJob` |  |  | `Load`<br>0x14037c010 | 123 |

## Element `ms2 > shop`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `shopID` | `unsigned` | `nShopId` |  |  | `FUN_1406e56d0`<br>0x1406e56d0 | 2187 |

## Element `ms2 > shop > item`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `unsigned` | `nItemId` |  |  | `FUN_1406e56d0`<br>0x1406e56d0 | 2197 |

## Element `ms2 > skillTier`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `unsigned` | `nId` |  |  | `LoadItemOptionSkillTier`<br>0x14080bc00 | 187 |
| `skillIDs` | `CString` | `strSkills` |  |  | `LoadItemOptionSkillTier`<br>0x14080bc00 | 188 |

## Element `ms2 > type`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `int` | `nId` |  |  | `LoadMagicPath`<br>0x14145c4d0 | 319 |

## Element `ms2 > type > move`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `fireNode` | `CString` | `m_strFireNode` | `(empty)` |  | `LoadMagicPath`<br>0x14145c4d0 | 325 |
| `direction` | `CString` | `strDirection` |  |  | `LoadMagicPath`<br>0x14145c4d0 | 327 |
| `dirRotZDegree` | `float` | `m_fDirRotZ` |  |  | `LoadMagicPath`<br>0x14145c4d0 | 331 |
| `lifeTime` | `float` | `m_fLifeTime` |  |  | `LoadMagicPath`<br>0x14145c4d0 | 335 |
| `delayTime` | `float` | `m_fDelayTime` |  |  | `LoadMagicPath`<br>0x14145c4d0 | 336 |
| `spawnTime` | `float` | `m_fSpawnTime` |  |  | `LoadMagicPath`<br>0x14145c4d0 | 337 |
| `ignoreCancelAtSpawnTime` | `int` | `m_nIgnoreCancelAtSpawnTime` |  |  | `LoadMagicPath`<br>0x14145c4d0 | 338 |
| `vel` | `float` | `m_fVelocity` |  |  | `LoadMagicPath`<br>0x14145c4d0 | 339 |
| `distance` | `float` | `m_fDistance` |  |  | `LoadMagicPath`<br>0x14145c4d0 | 340 |
| `nonTargetMoveDistance` | `float` | `m_fNonTargetMoveDistance` |  |  | `LoadMagicPath`<br>0x14145c4d0 | 341 |
| `destroyTime` | `float` | `m_fDestroyTime` |  |  | `LoadMagicPath`<br>0x14145c4d0 | 342 |
| `controlRate` | `float` | `m_fControlRate` |  |  | `LoadMagicPath`<br>0x14145c4d0 | 343 |
| `lookAtType` | `int` | `m_nLookAtType` |  |  | `LoadMagicPath`<br>0x14145c4d0 | 344 |
| `catmullrom` | `int` | `m_nCatmullRom` |  |  | `LoadMagicPath`<br>0x14145c4d0 | 345 |
| `rotation` | `int` | `m_nRotation` |  |  | `LoadMagicPath`<br>0x14145c4d0 | 346 |
| `traceTargetDuration` | `float` | `m_fTraceTargetDuration` |  |  | `LoadMagicPath`<br>0x14145c4d0 | 347 |
| `explosionByDestroy` | `int` | `m_nExplosionByDestroy` |  |  | `LoadMagicPath`<br>0x14145c4d0 | 348 |
| `traceTargetOffsetPos` | `int` | `m_nTraceTargetOffsetPos` |  |  | `LoadMagicPath`<br>0x14145c4d0 | 349 |
| `ignorePhysxTestInitPosition` | `int` | `m_nIgnorePhysxTestInitPosition` |  |  | `LoadMagicPath`<br>0x14145c4d0 | 350 |
| `piercingAttackInterval` | `unsigned` | `m_nPiercingAttackInterval` |  |  | `LoadMagicPath`<br>0x14145c4d0 | 351 |
| `piercingAttackMaxTargetCount` | `unsigned`<br>`char` | `m_nPiercingAttackMaxTargetCount` |  |  | `LoadMagicPath`<br>0x14145c4d0 | 352 |
| `moveEndHoldDuration` | `unsigned` | `m_nMoveEndHoldDuration` |  |  | `LoadMagicPath`<br>0x14145c4d0 | 353 |

## Element `ms2 > v`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `unsigned int` | `nId` |  |  | `LoadBlackMarketSearchable`<br>0x140557050 | 514 |

## Element `multiSceneUpdate`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `value` | `?` | `DAT_143ae2b30` |  |  | `LoadOptimization`<br>0x14161c490 | 388 |

## Element `option`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `optionName` | `CString` | `strName` |  |  | `Load`<br>0x1405bf470 | 303 |
| `min` | `unsigned int` | `nPrev` |  |  | `Load`<br>0x1405bf470 | 304 |
| `idx{0}_max` | `unsigned int` | `nMax` |  |  | `Load`<br>0x1405bf470 | 325 |

## Element `property`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `mapCategoryCode` | `unsigned` | `m_nMapCategoryCode` |  |  | `vfunc_1`<br>0x140374530 | 664 |
| `revivalreturnid` | `unsigned` | `m_nRevivalReturnId` |  |  | `vfunc_1`<br>0x140374530 | 665 |
| `enterreturnid` | `unsigned` | `m_nEnterReturnId` |  |  | `vfunc_1`<br>0x140374530 | 666 |
| `capacity` | `int` | `m_nCapacity` |  |  | `vfunc_1`<br>0x140374530 | 667 |
| `channelGroupID` | `int` | `m_nChannelGroupId` |  |  | `vfunc_1`<br>0x140374530 | 668 |
| `enterAdminLevel` | `int` | `m_nEnterAdminLevel` |  |  | `vfunc_1`<br>0x140374530 | 669 |
| `enterMinLevel` | `short` | `m_nEnterMinLevel` |  |  | `vfunc_1`<br>0x140374530 | 674 |
| `enterMaxLevel` | `short` | `m_nEnterMaxLevel` |  |  | `vfunc_1`<br>0x140374530 | 675 |
| `massiveEventField` | `int` | `m_nMassiveEventField` |  |  | `vfunc_1`<br>0x140374530 | 676 |
| `recoveryFullHP` | `int` | `m_nRecoveryFullHP` |  |  | `vfunc_1`<br>0x140374530 | 677 |
| `continentCode` | `int` | `m_nContinentCode` |  |  | `vfunc_1`<br>0x140374530 | 678 |
| `regionCode` | `int` | `m_nRegionCode` |  |  | `vfunc_1`<br>0x140374530 | 679 |
| `homeReturnable` | `int` | `m_nHomeReturnable` |  |  | `vfunc_1`<br>0x140374530 | 680 |
| `deathPenalty` | `int` | `m_nDeathPenalty` |  |  | `vfunc_1`<br>0x140374530 | 681 |
| `minimapInvisible` | `int` | `m_nMinimapInvisible` |  |  | `vfunc_1`<br>0x140374530 | 682 |
| `autoRevivalType` | `int` | `autoType` |  |  | `vfunc_1`<br>0x140374530 | 684 |
| `autoRevivalTime` | `int` | `m_nAutoRevivalTime` |  |  | `vfunc_1`<br>0x140374530 | 686 |
| `onlyDarkTomb` | `int` | `m_nOnlyDarkTomb` |  |  | `vfunc_1`<br>0x140374530 | 687 |
| `pkMode` | `int` | `m_nPkMode` |  |  | `vfunc_1`<br>0x140374530 | 688 |
| `webFinder` | `int` | `m_nWebFinder` |  |  | `vfunc_1`<br>0x140374530 | 689 |
| `checkFly` | `int` | `m_nCheckFly` |  |  | `vfunc_1`<br>0x140374530 | 690 |
| `checkClimb` | `int` | `m_nCheckClimb` |  |  | `vfunc_1`<br>0x140374530 | 691 |
| `limitMove` | `unsigned` | `m_nLimitMove` |  |  | `vfunc_1`<br>0x140374530 | 692 |
| `checkPartyObserve` | `int` | `m_nCheckPartyObserve` |  |  | `vfunc_1`<br>0x140374530 | 693 |
| `doNotRevivalHere` | `int` | `m_nDoNotRevivalHere` |  |  | `vfunc_1`<br>0x140374530 | 694 |
| `cubeSkillIntervalTime` | `float` | `m_fCubeSkillIntervalTime` |  |  | `vfunc_1`<br>0x140374530 | 695 |
| `limitContent` | `unsigned` | `m_nLimitContent` |  |  | `vfunc_1`<br>0x140374530 | 696 |
| `mapSearch` | `bool` | `m_bMapSearch` |  |  | `vfunc_1`<br>0x140374530 | 697 |
| `mapType` | `int` | `m_nMapType` |  |  | `vfunc_1`<br>0x140374530 | 698 |
| `infinityMeratRevival` | `int` | `m_nInfinityMeratRevival` |  |  | `vfunc_1`<br>0x140374530 | 699 |
| `bigCity` | `int` | `m_nBigCity` |  |  | `vfunc_1`<br>0x140374530 | 700 |
| `requireQuest` | `unsigned` | `m_nRequireQuest` |  |  | `vfunc_1`<br>0x140374530 | 703 |
| `minimapPing` | `bool` | `m_bMinimapPing` |  |  | `vfunc_1`<br>0x140374530 | 704 |
| `popupMenu` | `bool` | `m_bPopupMenu` |  |  | `vfunc_1`<br>0x140374530 | 705 |
| `gemSystem` | `bool` | `m_bGemSystem` |  |  | `vfunc_1`<br>0x140374530 | 706 |
| `skillUseDisable` | `ATL::`<br>`CAtlArray<`<br>`unsigned>` | `disabled` |  |  | `vfunc_1`<br>0x140374530 | 708 |
| `enteranceBuffIDs` | `std::`<br>`vector<`<br>`unsigned>` | `m_enteranceBuffIds` |  |  | `vfunc_1`<br>0x140374530 | 712 |
| `setItemRestrainID` | `unsigned` | `m_nSetItemRestrainId` |  |  | `vfunc_1`<br>0x140374530 | 718 |
| `bigDataCharacterSkillUseLog` | `bool` | `m_bBigDataCharacterSkillUseLog` |  |  | `vfunc_1`<br>0x140374530 | 721 |

## Element `removeExtraData`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `value` | `?` | `DAT_143ae2b34` |  |  | `LoadOptimization`<br>0x14161c490 | 390 |

## Element `shader`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `ver` | `int` | `nVersion` |  |  | `PrepareShaderCache`<br>0x14148a9a0 | 802 |

## Element `split`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `globalSplit` | `int` | `m_nGlobalSplit` |  |  | `vfunc_1`<br>0x140374530 | 731 |

## Element `xblock`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `name` | `CString` | `m_strXBlock` |  |  | `vfunc_1`<br>0x140374530 | 657 |

> 11 attribute(s) on this page have an unresolved C++ type (`?`). They are still listed with their XML name and output field.
