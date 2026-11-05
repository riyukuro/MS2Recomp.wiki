# XML table `QuestData.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `QuestData.xml` |
| Source unit | `src/ms2/commonfiles/questdata.cpp` |
| Loader | `LoadQuestData` (0x14074c320) in `src/ms2/commonfiles/`<br>`questdata.cpp` |
| Category | common |
| Attributes | 91 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `basic`
- `complete`
- `completeReward`
- `condition > navi`
- `dispatch`
- `gotoDungeon`
- `gotoNpc`
- `guide`
- `mentoringMission`
- `ms2 > group`
- `ms2 > item`
- `notify`
- `progressMap`
- `remoteAccept`
- `remoteComplete`
- `require`
- `start`
- `summonPortal`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |
| `code` | `unsigned` | `m_itemId` |  |  | `LoadXml`<br>0x140747fc0 | 899 |
| `count` | `int` | `m_job` |  |  | `LoadXml`<br>0x140747fc0 | 901 |
| `id` | `unsigned` | `m_id` |  |  | `Load`<br>0x1407495d0 | 1278 |

## Element `basic`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `chapterID` | `int` | `m_28` |  |  | `Load`<br>0x1407495d0 | 1282 |
| `standardLevel` | `int` | `m_level` |  |  | `Load`<br>0x1407495d0 | 1283 |
| `autoStart` | `bool` | `m_2d` |  |  | `Load`<br>0x1407495d0 | 1284 |
| `disableGiveup` | `bool` | `m_2e` |  |  | `Load`<br>0x1407495d0 | 1285 |
| `exceptChapterClear` | `bool` | `m_2f` |  |  | `Load`<br>0x1407495d0 | 1286 |
| `account` | `bool` | `m_2c` |  |  | `Load`<br>0x1407495d0 | 1289 |
| `eventTag` | `CStringW` | `m_schedule` |  |  | `Load`<br>0x1407495d0 | 1290 |
| `locking` | `bool` | `m_30` |  |  | `Load`<br>0x1407495d0 | 1291 |
| `tabIndex` | `int` | `m_48` |  |  | `Load`<br>0x1407495d0 | 1292 |
| `forceRegistGuide` | `bool` | `m_31` |  |  | `Load`<br>0x1407495d0 | 1293 |
| `useNavi` | `bool` | `m_flag` |  |  | `Load`<br>0x1407495d0 | 1294 |
| `usePostbox` | `bool` | `m_33` |  |  | `Load`<br>0x1407495d0 | 1297 |
| `useReEntryHiddenMap` | `bool` | `m_34` |  |  | `Load`<br>0x1407495d0 | 1298 |
| `property` | `ATL::`<br>`CAtlArray<`<br>`CString>` | `arrProperty` |  |  | `Load`<br>0x1407495d0 | 1300 |
| `usePeriod` | `CString` | `strPeriod` |  |  | `Load`<br>0x1407495d0 | 1308 |

## Element `complete`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `npc` | `unsigned` | `m_2ec` |  |  | `Load` 0x1407495d0 | 1406 |

## Element `completeReward`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `money` | `int` | `m_complete.m_money` |  |  | `Load`<br>0x1407495d0 | 1410 |
| `exp` | `int` | `m_complete.m_exp` |  |  | `Load`<br>0x1407495d0 | 1411 |
| `guildFund` | `int` | `m_complete.m_guildFund` |  |  | `Load`<br>0x1407495d0 | 1412 |
| `guildExp` | `int` | `m_complete.m_guildExp` |  |  | `Load`<br>0x1407495d0 | 1413 |
| `guildCoin` | `int` | `m_complete.m_guildCoin` |  |  | `Load`<br>0x1407495d0 | 1414 |
| `menteeCoin` | `int` | `m_complete.m_menteeCoin` |  |  | `Load`<br>0x1407495d0 | 1415 |
| `missionPoint` | `int` | `m_complete.m_missionPoint` |  |  | `Load`<br>0x1407495d0 | 1416 |
| `useMainFamePoint` | `int` | `m_complete.m_useMainFamePoint` |  |  | `Load`<br>0x1407495d0 | 1417 |
| `fameLog` | `unsigned` | `m_complete.m_fameLog` |  |  | `Load`<br>0x1407495d0 | 1418 |
| `rewardExpExtra` | `int` | `m_complete.m_rewardExpExtra` |  |  | `Load`<br>0x1407495d0 | 1419 |
| `weddingExp` | `__int64` | `m_complete.m_weddingExp` |  |  | `Load`<br>0x1407495d0 | 1422 |
| `karma` | `int` | `m_complete.m_karma` |  |  | `Load`<br>0x1407495d0 | 1423 |
| `lu` | `int` | `m_complete.m_lu` |  |  | `Load`<br>0x1407495d0 | 1424 |

## Element `condition > navi`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `code` | `ATL::CAtlArray<`<br>`unsigned>` | `m_ids` |  |  | `Load`<br>0x1407495d0 | 1389 |
| `map` | `ATL::CAtlArray<`<br>`unsigned>` | `m_maps` |  |  | `Load`<br>0x1407495d0 | 1390 |

## Element `dispatch`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `field` | `unsigned` | `m_2f0.m_4` |  |  | `Load` 0x1407495d0 | 1474 |
| `portal` | `int` | `m_2f0.m_8` |  |  | `Load` 0x1407495d0 | 1475 |
| `script` | `int` | `m_2f0.m_c` |  |  | `Load` 0x1407495d0 | 1476 |

## Element `gotoDungeon`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `gotoDungeon` | `unsigned` | `m_30c.m_roomId` |  |  | `Load`<br>0x1407495d0 | 1492 |
| `gotoInstanceID` | `unsigned` | `m_30c.m_fieldId` |  |  | `Load`<br>0x1407495d0 | 1493 |

## Element `gotoNpc`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `enable` | `int` | `m_300.m_0` |  |  | `Load`<br>0x1407495d0 | 1483 |
| `gotoField` | `unsigned` | `m_300.m_4` |  |  | `Load`<br>0x1407495d0 | 1484 |
| `gotoPortal` | `int` | `m_300.m_8` |  |  | `Load`<br>0x1407495d0 | 1485 |

## Element `guide`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `guideIcon` | `int` | `m_338.m_8` |  |  | `Load`<br>0x1407495d0 | 1453 |
| `guideMinLevel` | `unsigned`<br>`short` | `nMinLevel` |  |  | `Load`<br>0x1407495d0 | 1456 |
| `guideMaxLevel` | `unsigned`<br>`short` | `nMaxLevel` |  |  | `Load`<br>0x1407495d0 | 1457 |

## Element `mentoringMission`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `mentoringIcon` | `int` | `m_358.m_8` |  |  | `Load`<br>0x1407495d0 | 1466 |
| `openingDay` | `int` | `m_358.m_0` |  |  | `Load`<br>0x1407495d0 | 1467 |
| `mentoringSeason` | `int` | `m_358.m_4` |  |  | `Load`<br>0x1407495d0 | 1468 |

## Element `ms2 > group`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `int` | `m_18` |  |  | `LoadQuestGroupTable`<br>0x140750120 | 2560 |
| `pickCount` | `int` | `m_count` |  |  | `LoadQuestGroupTable`<br>0x140750120 | 2561 |

## Element `ms2 > item`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `unsigned int` | `nId` |  |  | `LoadItemDataFile`<br>0x140558260 | 762 |

## Element `notify`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `acceptSoundKey` | `float` | `m_2d0.m_accept` |  |  | `Load`<br>0x1407495d0 | 1319 |
| `completeSoundKey` | `DungeonRewardPtr<`<br>`UIDungeonSearchUnitedReward>` | `m_2d0.m_reward` |  |  | `Load`<br>0x1407495d0 | 1320 |

## Element `progressMap`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `progressMap` | `CString` | `strProgressMap` | `(empty)` |  | `Load`<br>0x1407495d0 | 1445 |

## Element `remoteAccept`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `requireField` | `unsigned` | `m_320.m_4` |  |  | `Load`<br>0x1407495d0 | 1499 |

## Element `remoteComplete`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `requireField` | `unsigned` | `m_32c.m_4` |  |  | `Load`<br>0x1407495d0 | 1505 |
| `requireDungeonClear` | `int` | `m_32c.m_8` |  |  | `Load`<br>0x1407495d0 | 1506 |

## Element `require`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `level` | `unsigned`<br>`short` | `m_require.m_level` |  |  | `Load`<br>0x1407495d0 | 1325 |
| `maxLevel` | `unsigned`<br>`short` | `m_require.m_maxLevel` |  |  | `Load`<br>0x1407495d0 | 1326 |
| `achievement` | `unsigned` | `m_require.m_achievement` |  |  | `Load`<br>0x1407495d0 | 1327 |
| `achievementGrade` | `int` | `m_require.m_achievementGrade` |  |  | `Load`<br>0x1407495d0 | 1328 |
| `gearScore` | `unsigned` | `m_require.m_gearScore` |  |  | `Load`<br>0x1407495d0 | 1329 |
| `guildNpcLevel` | `unsigned`<br>`short` | `m_require.m_guildNpcLevel` |  |  | `Load`<br>0x1407495d0 | 1330 |
| `dungeon` | `ATL::`<br>`CRBMap<`<br>`unsigned,`<br>`MS2Ptr<`<br>`RewardPreviewInfo>`<br>`>` | `m_require.m_dungeon` |  |  | `Load`<br>0x1407495d0 | 1331 |
| `unrequireDungeon` | `unsigned` | `m_require.m_unrequireDungeon` |  |  | `Load`<br>0x1407495d0 | 1332 |
| `enterDungeon` | `MS2Ptr<`<br>`ASButton>` | `m_require.m_enterDungeon` |  |  | `Load`<br>0x1407495d0 | 1333 |
| `fameGrade` | `int` | `m_require.m_fameGrade` |  |  | `Load`<br>0x1407495d0 | 1335 |
| `masteryType` | `Unk_InteractMasteryType` | `m_require.m_masteryType` |  | `Unk_InteractMasteryType`<br>(Unk_InteractMasteryType_None=0) | `Load`<br>0x1407495d0 | 1336 |
| `masteryGrade` | `int` | `m_require.m_masteryGrade` |  |  | `Load`<br>0x1407495d0 | 1337 |
| `dungeonBeginner` | `ATL::`<br>`CAtlArray<`<br>`unsigned>` | `m_require.m_dungeonBeginner` |  |  | `Load`<br>0x1407495d0 | 1338 |
| `mentor` | `int` | `m_require.m_mentor` |  |  | `Load`<br>0x1407495d0 | 1339 |
| `mentee` | `int` | `m_require.m_mentee` |  |  | `Load`<br>0x1407495d0 | 1340 |
| `vip` | `int` | `m_require.m_vip` |  |  | `Load`<br>0x1407495d0 | 1341 |
| `equipment` | `MS2Ptr<`<br>`CItem>` | `m_require.m_equipment` |  |  | `Load`<br>0x1407495d0 | 1342 |
| `subJob` | `ATL::`<br>`CAtlArray<`<br>`int>` | `m_require.m_subJob` |  |  | `Load`<br>0x1407495d0 | 1343 |
| `progressQuest` | `ATL::`<br>`CAtlArray<`<br>`unsigned>` | `m_require.m_progressQuest` |  |  | `Load`<br>0x1407495d0 | 1344 |
| `unreqAchievement` | `CString` | `strUnreqAchievement` | `(empty)` |  | `Load`<br>0x1407495d0 | 1345 |
| `quest` | `CString` | `strQuest` | `(empty)` |  | `Load`<br>0x1407495d0 | 1346 |
| `job` | `CString` | `strJob` | `(empty)` |  | `Load`<br>0x1407495d0 | 1347 |
| `unrequire` | `CString` | `strUnrequire` | `(empty)` |  | `Load`<br>0x1407495d0 | 1348 |
| `selectableQuest` | `CString` | `strSelectableQuest` | `(empty)` |  | `Load`<br>0x1407495d0 | 1349 |
| `unrequireGroup` | `CString` | `strUnrequireGroup` | `(empty)` |  | `Load`<br>0x1407495d0 | 1350 |
| `guildLevel` | `CString` | `strGuildLevel` | `(empty)` |  | `Load`<br>0x1407495d0 | 1351 |
| `startTime` | `CString` | `strStartTime` |  |  | `Load`<br>0x1407495d0 | 1368 |
| `endTime` | `CString` | `strEndTime` |  |  | `Load`<br>0x1407495d0 | 1369 |
| `dayOfWeek` | `CString` | `strDayOfWeek` | `(empty)` |  | `Load`<br>0x1407495d0 | 1370 |
| `groupID` | `int` | `nGroupId` |  |  | `Load`<br>0x1407495d0 | 1373 |

## Element `start`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `npc` | `unsigned` | `m_2e8` |  |  | `Load` 0x1407495d0 | 1403 |

## Element `summonPortal`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `fieldID` | `unsigned` | `m_318.m_0` |  |  | `Load` 0x1407495d0 | 1511 |
| `portalID` | `int` | `m_318.m_4` |  |  | `Load` 0x1407495d0 | 1512 |
