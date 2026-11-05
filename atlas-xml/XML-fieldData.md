# XML table `./Data/Xml/Table/fieldData.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `./Data/Xml/Table/fieldData.xml` |
| Source unit | `src/ms2/client/ms2/tableexporter.cpp, src/ms2/commonfiles/`<br>`fielddata.cpp` |
| Loader | `FUN_1418226b0` (0x1418226b0) in `src/ms2/client/ms2/`<br>`tableexporter.cpp`; `LoadFieldData` (0x140373d50) in `src/ms2/`<br>`commonfiles/fielddata.cpp` |
| Category | client |
| Attributes | 81 (5 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `camera`
- `cashCall`
- `drop`
- `environment`
- `indoor`
- `ms2 > fieldData`
- `property`
- `split`
- `xblock`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `unsigned`<br>`int` | `nFieldId` |  |  | `FUN_1418226b0`<br>0x1418226b0 | 718 |
| `id` | `int` | `nEventId` |  |  | `FUN_1418226b0`<br>0x1418226b0 | 860 |
| `type` | `int` | `nType` |  |  | `FUN_1418226b0`<br>0x1418226b0 | 861 |
| `targetFields` | `CString` | `strFields` |  |  | `FUN_1418226b0`<br>0x1418226b0 | 865 |
| `npcIDs` | `CString` | `strNpcs` |  |  | `FUN_1418226b0`<br>0x1418226b0 | 866 |
| `targetFields` | `CString` | `strFields` |  |  | `FUN_1418226b0`<br>0x1418226b0 | 881 |
| `interactID` | `int` | `nInteract` |  |  | `FUN_1418226b0`<br>0x1418226b0 | 882 |
| `value1` | `CStringW` | `strNpcFile` |  |  | `FUN_1418226b0`<br>0x1418226b0 | 908 |
| `npcID` | `unsigned`<br>`int` | `nNpcId` |  |  | `FUN_1418226b0`<br>0x1418226b0 | 917 |
| `fieldID` | `int` | `npc.m_nFieldId` |  |  | `FUN_1418226b0`<br>0x1418226b0 | 918 |
| `eventStart` | `CString` | `npc.m_strStart` |  |  | `FUN_1418226b0`<br>0x1418226b0 | 919 |
| `eventEnd` | `CStringW` | `npc.m_strEnd` |  |  | `FUN_1418226b0`<br>0x1418226b0 | 920 |
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |
| `feature` | `CStringW` | `strFeatureA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1058 |
| `feature` | `CStringW` | `strFeatureB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1059 |
| `locale` | `CStringW` | `strLocaleA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1070 |
| `locale` | `CStringW` | `strLocaleB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1071 |
| `mapCode` | `unsigned` | `mapCode` |  |  | `LoadMapSpawnTag`<br>0x140373340 | 504 |
| `spawnPointID` | `int` | `spawnPointId` |  |  | `LoadMapSpawnTag`<br>0x140373340 | 505 |
| `difficulty` | `?` | `difficulty` |  |  | `LoadMapSpawnTag`<br>0x140373340 | 506 |
| `difficultyMin` | `?` | `difficultyMin` |  |  | `LoadMapSpawnTag`<br>0x140373340 | 507 |
| `population` | `?` | `population` |  |  | `LoadMapSpawnTag`<br>0x140373340 | 508 |
| `coolTime` | `?` | `coolTime` |  |  | `LoadMapSpawnTag`<br>0x140373340 | 509 |
| `tag` | `TPtr<`<br>`CFieldSpawnTag>` | `tag` |  |  | `LoadMapSpawnTag`<br>0x140373340 | 510 |
| `petPopulation` | `?` | `petPopulation` |  |  | `LoadMapSpawnTag`<br>0x140373340 | 511 |
| `petSpawnProbability` | `unsigned` | `petSpawnProbability` |  |  | `LoadMapSpawnTag`<br>0x140373340 | 512 |
| `locale` | `CString` | `m_strLocale` | `(empty)` |  | `vfunc_1`<br>0x140374530 | 654 |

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

## Element `environment`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `feature` | `CStringW` | `strFeature` |  |  | `FUN_14028f8d0`<br>0x14028f8d0 | 1070 |
| `locale` | `CString` | `strLocale` |  |  | `FUN_14028f8d0`<br>0x14028f8d0 | 1071 |

## Element `indoor`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `type` | `int` | `type` |  |  | `vfunc_1` 0x140374530 | 746 |

## Element `ms2 > fieldData`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `unsigned` | `id` |  |  | `LoadFieldData`<br>0x140373d50 | 582 |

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

## Element `split`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `globalSplit` | `int` | `m_nGlobalSplit` |  |  | `vfunc_1`<br>0x140374530 | 731 |

## Element `xblock`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `name` | `CString` | `m_strXBlock` |  |  | `vfunc_1`<br>0x140374530 | 657 |

> 5 attribute(s) on this page have an unresolved C++ type (`?`). They are still listed with their XML name and output field.
