# XML table `DungeonConfig.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `DungeonConfig.xml` |
| Source unit | `src/ms2/commonfiles/dungeonroom.cpp` |
| Loader | `LoadConfig` (0x14031fe80) in `src/ms2/commonfiles/`<br>`dungeonroom.cpp` |
| Category | common |
| Attributes | 86 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `MissionRank > group`
- `rank`
- `v`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `rewardID` | `unsigned`<br>`int` | `m_rewardID` |  |  | `Load`<br>0x14031cb30 | 292 |
| `dungeonRoomID` | `unsigned`<br>`int` | `m_dungeonRoomID` |  |  | `Load`<br>0x14031d350 | 372 |
| `dungeonLevel` | `unsigned`<br>`short` | `m_dungeonLevel` |  |  | `Load`<br>0x14031d350 | 373 |
| `limitEnter` | `bool` | `m_limitEnter` |  |  | `Load`<br>0x14031d350 | 374 |
| `groupType` | `DungeonGroupType` | `m_groupType` |  | `DungeonGroupType`<br>(values not<br>recovered) | `Load`<br>0x14031d350 | 375 |
| `clearKillNpc` | `int` | `m_clearKillNpc` |  |  | `Load`<br>0x14031d350 | 376 |
| `cooldownValue` | `int` | `m_cooldownValue` |  |  | `Load`<br>0x14031d350 | 377 |
| `sortOrder` | `int` | `m_sortOrder` |  |  | `Load`<br>0x14031d350 | 378 |
| `rewardCount` | `unsigned`<br>`int` | `m_rewardCount` |  |  | `Load`<br>0x14031d350 | 379 |
| `subRewardCount` | `unsigned`<br>`int` | `m_subRewardCount` |  |  | `Load`<br>0x14031d350 | 380 |
| `isAccountReward` | `bool` | `m_isAccountReward` |  |  | `Load`<br>0x14031d350 | 381 |
| `unionRewardID` | `unsigned`<br>`int` | `m_unionRewardID` |  |  | `Load`<br>0x14031d350 | 382 |
| `roundID` | `unsigned`<br>`int` | `m_roundID` |  |  | `Load`<br>0x14031d350 | 383 |
| `rewardExp` | `__int64` | `m_rewardExp` |  |  | `Load`<br>0x14031d350 | 384 |
| `rewardExpRate` | `float` | `m_rewardExpRate` |  |  | `Load`<br>0x14031d350 | 385 |
| `rewardMeso` | `__int64` | `m_rewardMeso` |  |  | `Load`<br>0x14031d350 | 386 |
| `scoreBonusId` | `int` | `m_scoreBonusId` |  |  | `Load`<br>0x14031d350 | 387 |
| `rewardLimitedDropBoxIds` | `std::`<br>`vector<`<br>`unsigned>` | `m_rewardLimitedDropBoxIds` |  |  | `Load`<br>0x14031d350 | 388 |
| `rewardLimitedDropBoxIds2` | `std::`<br>`vector<`<br>`unsigned>` | `m_rewardLimitedDropBoxIds2` |  |  | `Load`<br>0x14031d350 | 389 |
| `seasonRankRewardID` | `unsigned`<br>`int` | `m_seasonRankRewardID` |  |  | `Load`<br>0x14031d350 | 390 |
| `extraRewardTicketTableID` | `unsigned`<br>`int` | `m_extraRewardTicketTableID` |  |  | `Load`<br>0x14031d350 | 393 |
| `extraRewardTicketBaseCount` | `unsigned`<br>`int` | `m_extraRewardTicketBaseCount` |  |  | `Load`<br>0x14031d350 | 394 |
| `lobbyFieldID` | `unsigned`<br>`int` | `m_lobbyFieldID` |  |  | `Load`<br>0x14031d350 | 395 |
| `fieldIDs` | `ATL::`<br>`CAtlArray<`<br>`unsigned>` | `m_fieldIDs` |  |  | `Load`<br>0x14031d350 | 396 |
| `durationSeconds` | `int` | `m_durationSeconds` |  |  | `Load`<br>0x14031d350 | 397 |
| `isExpireTimeOut` | `bool` | `m_isExpireTimeOut` |  |  | `Load`<br>0x14031d350 | 398 |
| `minUserCount` | `unsigned`<br>`int` | `m_minUserCount` |  |  | `Load`<br>0x14031d350 | 400 |
| `maxUserCount` | `unsigned`<br>`int` | `m_maxUserCount` |  |  | `Load`<br>0x14031d350 | 401 |
| `gearScore` | `unsigned`<br>`int` | `m_gearScore` |  |  | `Load`<br>0x14031d350 | 402 |
| `limitAchieveID` | `int` | `m_limitAchieveID` |  |  | `Load`<br>0x14031d350 | 403 |
| `limitPlayerLevel` | `unsigned`<br>`short` | `m_limitPlayerLevel` |  |  | `Load`<br>0x14031d350 | 404 |
| `limitVIP` | `bool` | `m_limitVIP` |  |  | `Load`<br>0x14031d350 | 406 |
| `isLimitTime` | `bool` | `m_isLimitTime` |  |  | `Load`<br>0x14031d350 | 407 |
| `limitMesoRevival` | `bool` | `m_limitMesoRevival` |  |  | `Load`<br>0x14031d350 | 408 |
| `limitMeratRevival` | `bool` | `m_limitMeratRevival` |  |  | `Load`<br>0x14031d350 | 409 |
| `limitClearDungeon` | `std::`<br>`vector<`<br>`unsigned>` | `m_limitClearDungeon` |  |  | `Load`<br>0x14031d350 | 410 |
| `limitAdditionalEffects` | `std::`<br>`vector<`<br>`unsigned>` | `m_limitAdditionalEffects` |  |  | `Load`<br>0x14031d350 | 411 |
| `limitRecommendWeapon` | `bool` | `m_limitRecommendWeapon` |  |  | `Load`<br>0x14031d350 | 412 |
| `dungeonBanner` | `MS2Ptr<`<br>`ASMovieClip>` | `m_dungeonBanner` |  |  | `Load`<br>0x14031d350 | 413 |
| `bossIcon` | `CString` | `m_bossIcon` |  |  | `Load`<br>0x14031d350 | 414 |
| `isTimeUp` | `int` | `m_isTimeUp` |  |  | `Load`<br>0x14031d350 | 415 |
| `isUseBossIcon` | `bool` | `m_isUseBossIcon` |  |  | `Load`<br>0x14031d350 | 416 |
| `BossRanking` | `unsigned`<br>`int` | `m_bossRanking` |  |  | `Load`<br>0x14031d350 | 418 |
| `openPeriodTag` | `CStringW` | `m_openPeriodTag` |  |  | `Load`<br>0x14031d350 | 419 |
| `openPeriodDate` | `CMsTime` | `m_openPeriodDate` |  |  | `Load`<br>0x14031d350 | 420 |
| `isRandomField` | `bool` | `m_isRandomField` |  |  | `Load`<br>0x14031d350 | 421 |
| `isPartyOnly` | `bool` | `m_isPartyOnly` |  |  | `Load`<br>0x14031d350 | 422 |
| `isChangeMaxUser` | `bool` | `m_isChangeMaxUser` |  |  | `Load`<br>0x14031d350 | 423 |
| `playerCountFactorID` | `unsigned`<br>`int` | `m_playerCountFactorID` |  |  | `Load`<br>0x14031d350 | 424 |
| `customMonsterLevel` | `int` | `m_customMonsterLevel` |  |  | `Load`<br>0x14031d350 | 425 |
| `chaosDamageMeter` | `bool` | `m_chaosDamageMeter` |  |  | `Load`<br>0x14031d350 | 426 |
| `isMoveOutToBackupField` | `bool` | `m_isMoveOutToBackupField` |  |  | `Load`<br>0x14031d350 | 427 |
| `defaultRevivalLimitCount` | `unsigned`<br>`int` | `m_defaultRevivalLimitCount` |  |  | `Load`<br>0x14031d350 | 428 |
| `dungeonHelperRequireClearCount` | `int` | `m_dungeonHelperRequireClearCount` |  |  | `Load`<br>0x14031d350 | 429 |
| `findHelperRewardDropBoxIds` | `std::`<br>`vector<`<br>`unsigned>` | `m_findHelperRewardDropBoxIds` |  |  | `Load`<br>0x14031d350 | 430 |
| `isUseRandomMatch` | `bool` | `m_isUseRandomMatch` |  |  | `Load`<br>0x14031d350 | 431 |
| `isDisableRandomMatch` | `bool` | `m_isDisableRandomMatch` |  |  | `Load`<br>0x14031d350 | 432 |
| `isLeaveAfterCloseReward` | `bool` | `m_isLeaveAfterCloseReward` |  |  | `Load`<br>0x14031d350 | 433 |
| `partyMissions` | `std::`<br>`vector<`<br>`unsigned>` | `m_partyMissions` |  |  | `Load`<br>0x14031d350 | 434 |
| `userMissions` | `std::`<br>`vector<`<br>`unsigned>` | `m_userMissions` |  |  | `Load`<br>0x14031d350 | 435 |
| `rankTableID` | `unsigned`<br>`int` | `m_rankTableID` |  |  | `Load`<br>0x14031d350 | 436 |
| `representID` | `unsigned`<br>`int` | `m_representID` |  |  | `Load`<br>0x14031d350 | 437 |
| `dungeonScaleStatID` | `unsigned`<br>`int` | `m_dungeonScaleStatID` |  |  | `Load`<br>0x14031d350 | 438 |
| `requireScore` | `unsigned`<br>`int` | `m_requireScore` |  |  | `vfunc_4`<br>0x14031e9a0 | 822 |
| `maxScore` | `short` | `m_maxScore` |  |  | `Load`<br>0x14031ea30 | 835 |
| `seasonID` | `short` | `m_seasonID` |  |  | `Load`<br>0x14031ed90 | 905 |
| `maxSeasonScore` | `unsigned`<br>`int` | `m_maxSeasonScore` |  |  | `Load`<br>0x14031ed90 | 906 |
| `systemMailID` | `int` | `m_systemMailID` |  |  | `Load`<br>0x14031ed90 | 907 |
| `dayOfWeeks` | `int` | `m_dayOfWeeks` |  |  | `Load`<br>0x14031ed90 | 908 |
| `rewardCount` | `unsigned`<br>`int` | `m_rewardCount` |  |  | `Load`<br>0x14031f1d0 | 964 |
| `rewardID` | `unsigned`<br>`int` | `m_rewardID` |  |  | `Load`<br>0x14031f1d0 | 965 |
| `uiPosX` | `int` | `m_uiPosX` |  |  | `Load`<br>0x14031f1d0 | 966 |
| `uiShowBg` | `bool` | `m_uiShowBg` |  |  | `Load`<br>0x14031f1d0 | 967 |
| `rewardID` | `unsigned`<br>`int` | `m_rewardID` |  |  | `Load`<br>0x14031f2b0 | 981 |
| `gearScore` | `unsigned`<br>`int` | `m_gearScore` |  |  | `Load`<br>0x14031f2b0 | 982 |
| `id` | `unsigned`<br>`int` | `m_id` |  |  | `Load`<br>0x14031f360 | 996 |
| `startDate` | `CMsTime` | `m_startDate` |  |  | `LoadReverseRaidConfig`<br>0x140322440 | 1618 |
| `periodDays` | `int` | `m_periodDays` |  |  | `LoadReverseRaidConfig`<br>0x140322440 | 1619 |
| `startTime` | `CMsTime` | `m_start` |  |  | `FUN_140868d60`<br>0x140868d60 | 194 |
| `endTime` | `CMsTime` | `m_end` |  |  | `FUN_140868d60`<br>0x140868d60 | 195 |

## Element `MissionRank > group`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `unsigned int` | `nId` |  |  | `LoadDungeonConfig`<br>0x140322370 | 1602 |

## Element `rank`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `score` | `int` | `nScore` |  |  | `Load` 0x14031ea30 | 840 |

## Element `v`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `rank` | `int` | `nRank` |  |  | `Load`<br>0x14031cb30 | 297 |
| `itemID` | `unsigned`<br>`int` | `item.itemID` |  |  | `Load`<br>0x14031cb30 | 306 |
| `systemMailID` | `int` | `item.systemMailID` |  |  | `Load`<br>0x14031cb30 | 307 |
| `dungeonID` | `unsigned`<br>`int` | `nId` |  |  | `LoadReverseRaidConfig`<br>0x140322440 | 1623 |
