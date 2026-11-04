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
| `code` | `unsigned` | `m_itemId` |  |  | `LoadXml`<br>0x140747fc0 | 900 |
| `count` | `int` | `m_job` |  |  | `LoadXml`<br>0x140747fc0 | 902 |
| `id` | `unsigned` | `m_id` |  |  | `Load`<br>0x1407495d0 | 1279 |

## Element `basic`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `chapterID` | `int` | `m_28` |  |  | `Load`<br>0x1407495d0 | 1283 |
| `standardLevel` | `int` | `m_level` |  |  | `Load`<br>0x1407495d0 | 1284 |
| `autoStart` | `bool` | `m_2d` |  |  | `Load`<br>0x1407495d0 | 1285 |
| `disableGiveup` | `bool` | `m_2e` |  |  | `Load`<br>0x1407495d0 | 1286 |
| `exceptChapterClear` | `bool` | `m_2f` |  |  | `Load`<br>0x1407495d0 | 1287 |
| `account` | `bool` | `m_2c` |  |  | `Load`<br>0x1407495d0 | 1290 |
| `eventTag` | `CStringW` | `m_schedule` |  |  | `Load`<br>0x1407495d0 | 1291 |
| `locking` | `bool` | `m_30` |  |  | `Load`<br>0x1407495d0 | 1292 |
| `tabIndex` | `int` | `m_48` |  |  | `Load`<br>0x1407495d0 | 1293 |
| `forceRegistGuide` | `bool` | `m_31` |  |  | `Load`<br>0x1407495d0 | 1294 |
| `useNavi` | `bool` | `m_flag` |  |  | `Load`<br>0x1407495d0 | 1295 |
| `usePostbox` | `bool` | `m_33` |  |  | `Load`<br>0x1407495d0 | 1298 |
| `useReEntryHiddenMap` | `bool` | `m_34` |  |  | `Load`<br>0x1407495d0 | 1299 |
| `property` | `ATL::`<br>`CAtlArray<`<br>`CString>` | `arrProperty` |  |  | `Load`<br>0x1407495d0 | 1301 |
| `usePeriod` | `CString` | `strPeriod` |  |  | `Load`<br>0x1407495d0 | 1309 |

## Element `complete`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `npc` | `unsigned` | `m_2ec` |  |  | `Load` 0x1407495d0 | 1407 |

## Element `completeReward`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `money` | `int` | `m_complete.m_money` |  |  | `Load`<br>0x1407495d0 | 1411 |
| `exp` | `int` | `m_complete.m_exp` |  |  | `Load`<br>0x1407495d0 | 1412 |
| `guildFund` | `int` | `m_complete.m_guildFund` |  |  | `Load`<br>0x1407495d0 | 1413 |
| `guildExp` | `int` | `m_complete.m_guildExp` |  |  | `Load`<br>0x1407495d0 | 1414 |
| `guildCoin` | `int` | `m_complete.m_guildCoin` |  |  | `Load`<br>0x1407495d0 | 1415 |
| `menteeCoin` | `int` | `m_complete.m_menteeCoin` |  |  | `Load`<br>0x1407495d0 | 1416 |
| `missionPoint` | `int` | `m_complete.m_missionPoint` |  |  | `Load`<br>0x1407495d0 | 1417 |
| `useMainFamePoint` | `int` | `m_complete.m_useMainFamePoint` |  |  | `Load`<br>0x1407495d0 | 1418 |
| `fameLog` | `unsigned` | `m_complete.m_fameLog` |  |  | `Load`<br>0x1407495d0 | 1419 |
| `rewardExpExtra` | `int` | `m_complete.m_rewardExpExtra` |  |  | `Load`<br>0x1407495d0 | 1420 |
| `weddingExp` | `__int64` | `m_complete.m_weddingExp` |  |  | `Load`<br>0x1407495d0 | 1423 |
| `karma` | `int` | `m_complete.m_karma` |  |  | `Load`<br>0x1407495d0 | 1424 |
| `lu` | `int` | `m_complete.m_lu` |  |  | `Load`<br>0x1407495d0 | 1425 |

## Element `condition > navi`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `code` | `ATL::`<br>`CAtlArray<`<br>`unsigned>` | `m_ids` |  |  | `Load`<br>0x1407495d0 | 1390 |
| `map` | `ATL::`<br>`CAtlArray<`<br>`unsigned>` | `m_maps` |  |  | `Load`<br>0x1407495d0 | 1391 |

## Element `dispatch`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `field` | `unsigned` | `m_2f0.m_4` |  |  | `Load` 0x1407495d0 | 1475 |
| `portal` | `int` | `m_2f0.m_8` |  |  | `Load` 0x1407495d0 | 1476 |
| `script` | `int` | `m_2f0.m_c` |  |  | `Load` 0x1407495d0 | 1477 |

## Element `gotoDungeon`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `gotoDungeon` | `unsigned` | `m_30c.m_roomId` |  |  | `Load`<br>0x1407495d0 | 1493 |
| `gotoInstanceID` | `unsigned` | `m_30c.m_fieldId` |  |  | `Load`<br>0x1407495d0 | 1494 |

## Element `gotoNpc`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `enable` | `int` | `m_300.m_0` |  |  | `Load`<br>0x1407495d0 | 1484 |
| `gotoField` | `unsigned` | `m_300.m_4` |  |  | `Load`<br>0x1407495d0 | 1485 |
| `gotoPortal` | `int` | `m_300.m_8` |  |  | `Load`<br>0x1407495d0 | 1486 |

## Element `guide`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `guideIcon` | `int` | `m_338.m_8` |  |  | `Load`<br>0x1407495d0 | 1454 |
| `guideMinLevel` | `unsigned`<br>`short` | `nMinLevel` |  |  | `Load`<br>0x1407495d0 | 1457 |
| `guideMaxLevel` | `unsigned`<br>`short` | `nMaxLevel` |  |  | `Load`<br>0x1407495d0 | 1458 |

## Element `mentoringMission`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `mentoringIcon` | `int` | `m_358.m_8` |  |  | `Load`<br>0x1407495d0 | 1467 |
| `openingDay` | `int` | `m_358.m_0` |  |  | `Load`<br>0x1407495d0 | 1468 |
| `mentoringSeason` | `int` | `m_358.m_4` |  |  | `Load`<br>0x1407495d0 | 1469 |

## Element `ms2 > group`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `int` | `m_18` |  |  | `LoadQuestGroupTable`<br>0x140750120 | 2561 |
| `pickCount` | `int` | `m_count` |  |  | `LoadQuestGroupTable`<br>0x140750120 | 2562 |

## Element `ms2 > item`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `unsigned int` | `nId` |  |  | `LoadItemDataFile`<br>0x140558260 | 762 |

## Element `notify`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `acceptSoundKey` | `float` | `m_2d0.m_accept` |  |  | `Load`<br>0x1407495d0 | 1320 |
| `completeSoundKey` | `DungeonRewardPtr<`<br>`UIDungeonSearchUnitedReward>` | `m_2d0.m_reward` |  |  | `Load`<br>0x1407495d0 | 1321 |

## Element `progressMap`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `progressMap` | `CString` | `strProgressMap` | `(empty)` |  | `Load`<br>0x1407495d0 | 1446 |

## Element `remoteAccept`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `requireField` | `unsigned` | `m_320.m_4` |  |  | `Load`<br>0x1407495d0 | 1500 |

## Element `remoteComplete`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `requireField` | `unsigned` | `m_32c.m_4` |  |  | `Load`<br>0x1407495d0 | 1506 |
| `requireDungeonClear` | `int` | `m_32c.m_8` |  |  | `Load`<br>0x1407495d0 | 1507 |

## Element `require`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `level` | `unsigned`<br>`short` | `m_require.m_level` |  |  | `Load`<br>0x1407495d0 | 1326 |
| `maxLevel` | `unsigned`<br>`short` | `m_require.m_maxLevel` |  |  | `Load`<br>0x1407495d0 | 1327 |
| `achievement` | `unsigned` | `m_require.m_achievement` |  |  | `Load`<br>0x1407495d0 | 1328 |
| `achievementGrade` | `int` | `m_require.m_achievementGrade` |  |  | `Load`<br>0x1407495d0 | 1329 |
| `gearScore` | `unsigned` | `m_require.m_gearScore` |  |  | `Load`<br>0x1407495d0 | 1330 |
| `guildNpcLevel` | `unsigned`<br>`short` | `m_require.m_guildNpcLevel` |  |  | `Load`<br>0x1407495d0 | 1331 |
| `dungeon` | `ATL::`<br>`CRBMap<`<br>`unsigned,`<br>`MS2Ptr<`<br>`RewardPreviewInfo>`<br>`>` | `m_require.m_dungeon` |  |  | `Load`<br>0x1407495d0 | 1332 |
| `unrequireDungeon` | `unsigned` | `m_require.m_unrequireDungeon` |  |  | `Load`<br>0x1407495d0 | 1333 |
| `enterDungeon` | `MS2Ptr<`<br>`ASButton>` | `m_require.m_enterDungeon` |  |  | `Load`<br>0x1407495d0 | 1334 |
| `fameGrade` | `int` | `m_require.m_fameGrade` |  |  | `Load`<br>0x1407495d0 | 1336 |
| `masteryType` | `Unk_InteractMasteryType` | `m_require.m_masteryType` |  | `Unk_InteractMasteryType`<br>(Unk_InteractMasteryType_None=0) | `Load`<br>0x1407495d0 | 1337 |
| `masteryGrade` | `int` | `m_require.m_masteryGrade` |  |  | `Load`<br>0x1407495d0 | 1338 |
| `dungeonBeginner` | `ATL::`<br>`CAtlArray<`<br>`unsigned>` | `m_require.m_dungeonBeginner` |  |  | `Load`<br>0x1407495d0 | 1339 |
| `mentor` | `int` | `m_require.m_mentor` |  |  | `Load`<br>0x1407495d0 | 1340 |
| `mentee` | `int` | `m_require.m_mentee` |  |  | `Load`<br>0x1407495d0 | 1341 |
| `vip` | `int` | `m_require.m_vip` |  |  | `Load`<br>0x1407495d0 | 1342 |
| `equipment` | `MS2Ptr<`<br>`CItem>` | `m_require.m_equipment` |  |  | `Load`<br>0x1407495d0 | 1343 |
| `subJob` | `ATL::`<br>`CAtlArray<`<br>`int>` | `m_require.m_subJob` |  |  | `Load`<br>0x1407495d0 | 1344 |
| `progressQuest` | `ATL::`<br>`CAtlArray<`<br>`unsigned>` | `m_require.m_progressQuest` |  |  | `Load`<br>0x1407495d0 | 1345 |
| `unreqAchievement` | `CString` | `strUnreqAchievement` | `(empty)` |  | `Load`<br>0x1407495d0 | 1346 |
| `quest` | `CString` | `strQuest` | `(empty)` |  | `Load`<br>0x1407495d0 | 1347 |
| `job` | `CString` | `strJob` | `(empty)` |  | `Load`<br>0x1407495d0 | 1348 |
| `unrequire` | `CString` | `strUnrequire` | `(empty)` |  | `Load`<br>0x1407495d0 | 1349 |
| `selectableQuest` | `CString` | `strSelectableQuest` | `(empty)` |  | `Load`<br>0x1407495d0 | 1350 |
| `unrequireGroup` | `CString` | `strUnrequireGroup` | `(empty)` |  | `Load`<br>0x1407495d0 | 1351 |
| `guildLevel` | `CString` | `strGuildLevel` | `(empty)` |  | `Load`<br>0x1407495d0 | 1352 |
| `startTime` | `CString` | `strStartTime` |  |  | `Load`<br>0x1407495d0 | 1369 |
| `endTime` | `CString` | `strEndTime` |  |  | `Load`<br>0x1407495d0 | 1370 |
| `dayOfWeek` | `CString` | `strDayOfWeek` | `(empty)` |  | `Load`<br>0x1407495d0 | 1371 |
| `groupID` | `int` | `nGroupId` |  |  | `Load`<br>0x1407495d0 | 1374 |

## Element `start`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `npc` | `unsigned` | `m_2e8` |  |  | `Load` 0x1407495d0 | 1404 |

## Element `summonPortal`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `fieldID` | `unsigned` | `m_318.m_0` |  |  | `Load` 0x1407495d0 | 1512 |
| `portalID` | `int` | `m_318.m_4` |  |  | `Load` 0x1407495d0 | 1513 |
