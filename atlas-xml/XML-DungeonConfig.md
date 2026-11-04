# XML table `DungeonConfig.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `DungeonConfig.xml` |
| Source unit | `src/ms2/commonfiles/dungeonroom.cpp` |
| Loader | `LoadConfig` (0x14031fe80) in `src/ms2/commonfiles/dungeonroom.cpp` |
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
| `rewardID` | `unsigned int` | `m_rewardID` |  |  | `Load` 0x14031cb30 | 292 |
| `dungeonRoomID` | `unsigned int` | `m_dungeonRoomID` |  |  | `Load` 0x14031d350 | 372 |
| `dungeonLevel` | `unsigned short` | `m_dungeonLevel` |  |  | `Load` 0x14031d350 | 373 |
| `limitEnter` | `bool` | `m_limitEnter` |  |  | `Load` 0x14031d350 | 374 |
| `groupType` | `DungeonGroupType` | `m_groupType` |  | `DungeonGroupType` (values not recovered) | `Load` 0x14031d350 | 375 |
| `clearKillNpc` | `int` | `m_clearKillNpc` |  |  | `Load` 0x14031d350 | 376 |
| `cooldownValue` | `int` | `m_cooldownValue` |  |  | `Load` 0x14031d350 | 377 |
| `sortOrder` | `int` | `m_sortOrder` |  |  | `Load` 0x14031d350 | 378 |
| `rewardCount` | `unsigned int` | `m_rewardCount` |  |  | `Load` 0x14031d350 | 379 |
| `subRewardCount` | `unsigned int` | `m_subRewardCount` |  |  | `Load` 0x14031d350 | 380 |
| `isAccountReward` | `bool` | `m_isAccountReward` |  |  | `Load` 0x14031d350 | 381 |
| `unionRewardID` | `unsigned int` | `m_unionRewardID` |  |  | `Load` 0x14031d350 | 382 |
| `roundID` | `unsigned int` | `m_roundID` |  |  | `Load` 0x14031d350 | 383 |
| `rewardExp` | `__int64` | `m_rewardExp` |  |  | `Load` 0x14031d350 | 384 |
| `rewardExpRate` | `float` | `m_rewardExpRate` |  |  | `Load` 0x14031d350 | 385 |
| `rewardMeso` | `__int64` | `m_rewardMeso` |  |  | `Load` 0x14031d350 | 386 |
| `scoreBonusId` | `int` | `m_scoreBonusId` |  |  | `Load` 0x14031d350 | 387 |
| `rewardLimitedDropBoxIds` | `std::vector<unsigned>` | `m_rewardLimitedDropBoxIds` |  |  | `Load` 0x14031d350 | 388 |
| `rewardLimitedDropBoxIds2` | `std::vector<unsigned>` | `m_rewardLimitedDropBoxIds2` |  |  | `Load` 0x14031d350 | 389 |
| `seasonRankRewardID` | `unsigned int` | `m_seasonRankRewardID` |  |  | `Load` 0x14031d350 | 390 |
| `extraRewardTicketTableID` | `unsigned int` | `m_extraRewardTicketTableID` |  |  | `Load` 0x14031d350 | 393 |
| `extraRewardTicketBaseCount` | `unsigned int` | `m_extraRewardTicketBaseCount` |  |  | `Load` 0x14031d350 | 394 |
| `lobbyFieldID` | `unsigned int` | `m_lobbyFieldID` |  |  | `Load` 0x14031d350 | 395 |
| `fieldIDs` | `ATL::CAtlArray<unsigned>` | `m_fieldIDs` |  |  | `Load` 0x14031d350 | 396 |
| `durationSeconds` | `int` | `m_durationSeconds` |  |  | `Load` 0x14031d350 | 397 |
| `isExpireTimeOut` | `bool` | `m_isExpireTimeOut` |  |  | `Load` 0x14031d350 | 398 |
| `minUserCount` | `unsigned int` | `m_minUserCount` |  |  | `Load` 0x14031d350 | 400 |
| `maxUserCount` | `unsigned int` | `m_maxUserCount` |  |  | `Load` 0x14031d350 | 401 |
| `gearScore` | `unsigned int` | `m_gearScore` |  |  | `Load` 0x14031d350 | 402 |
| `limitAchieveID` | `int` | `m_limitAchieveID` |  |  | `Load` 0x14031d350 | 403 |
| `limitPlayerLevel` | `unsigned short` | `m_limitPlayerLevel` |  |  | `Load` 0x14031d350 | 404 |
| `limitVIP` | `bool` | `m_limitVIP` |  |  | `Load` 0x14031d350 | 406 |
| `isLimitTime` | `bool` | `m_isLimitTime` |  |  | `Load` 0x14031d350 | 407 |
| `limitMesoRevival` | `bool` | `m_limitMesoRevival` |  |  | `Load` 0x14031d350 | 408 |
| `limitMeratRevival` | `bool` | `m_limitMeratRevival` |  |  | `Load` 0x14031d350 | 409 |
| `limitClearDungeon` | `std::vector<unsigned>` | `m_limitClearDungeon` |  |  | `Load` 0x14031d350 | 410 |
| `limitAdditionalEffects` | `std::vector<unsigned>` | `m_limitAdditionalEffects` |  |  | `Load` 0x14031d350 | 411 |
| `limitRecommendWeapon` | `bool` | `m_limitRecommendWeapon` |  |  | `Load` 0x14031d350 | 412 |
| `dungeonBanner` | `MS2Ptr<ASMovieClip>` | `m_dungeonBanner` |  |  | `Load` 0x14031d350 | 413 |
| `bossIcon` | `CString` | `m_bossIcon` |  |  | `Load` 0x14031d350 | 414 |
| `isTimeUp` | `int` | `m_isTimeUp` |  |  | `Load` 0x14031d350 | 415 |
| `isUseBossIcon` | `bool` | `m_isUseBossIcon` |  |  | `Load` 0x14031d350 | 416 |
| `BossRanking` | `unsigned int` | `m_bossRanking` |  |  | `Load` 0x14031d350 | 418 |
| `openPeriodTag` | `CStringW` | `m_openPeriodTag` |  |  | `Load` 0x14031d350 | 419 |
| `openPeriodDate` | `CMsTime` | `m_openPeriodDate` |  |  | `Load` 0x14031d350 | 420 |
| `isRandomField` | `bool` | `m_isRandomField` |  |  | `Load` 0x14031d350 | 421 |
| `isPartyOnly` | `bool` | `m_isPartyOnly` |  |  | `Load` 0x14031d350 | 422 |
| `isChangeMaxUser` | `bool` | `m_isChangeMaxUser` |  |  | `Load` 0x14031d350 | 423 |
| `playerCountFactorID` | `unsigned int` | `m_playerCountFactorID` |  |  | `Load` 0x14031d350 | 424 |
| `customMonsterLevel` | `int` | `m_customMonsterLevel` |  |  | `Load` 0x14031d350 | 425 |
| `chaosDamageMeter` | `bool` | `m_chaosDamageMeter` |  |  | `Load` 0x14031d350 | 426 |
| `isMoveOutToBackupField` | `bool` | `m_isMoveOutToBackupField` |  |  | `Load` 0x14031d350 | 427 |
| `defaultRevivalLimitCount` | `unsigned int` | `m_defaultRevivalLimitCount` |  |  | `Load` 0x14031d350 | 428 |
| `dungeonHelperRequireClearCount` | `int` | `m_dungeonHelperRequireClearCount` |  |  | `Load` 0x14031d350 | 429 |
| `findHelperRewardDropBoxIds` | `std::vector<unsigned>` | `m_findHelperRewardDropBoxIds` |  |  | `Load` 0x14031d350 | 430 |
| `isUseRandomMatch` | `bool` | `m_isUseRandomMatch` |  |  | `Load` 0x14031d350 | 431 |
| `isDisableRandomMatch` | `bool` | `m_isDisableRandomMatch` |  |  | `Load` 0x14031d350 | 432 |
| `isLeaveAfterCloseReward` | `bool` | `m_isLeaveAfterCloseReward` |  |  | `Load` 0x14031d350 | 433 |
| `partyMissions` | `std::vector<unsigned>` | `m_partyMissions` |  |  | `Load` 0x14031d350 | 434 |
| `userMissions` | `std::vector<unsigned>` | `m_userMissions` |  |  | `Load` 0x14031d350 | 435 |
| `rankTableID` | `unsigned int` | `m_rankTableID` |  |  | `Load` 0x14031d350 | 436 |
| `representID` | `unsigned int` | `m_representID` |  |  | `Load` 0x14031d350 | 437 |
| `dungeonScaleStatID` | `unsigned int` | `m_dungeonScaleStatID` |  |  | `Load` 0x14031d350 | 438 |
| `requireScore` | `unsigned int` | `m_requireScore` |  |  | `vfunc_4` 0x14031e9a0 | 822 |
| `maxScore` | `short` | `m_maxScore` |  |  | `Load` 0x14031ea30 | 835 |
| `seasonID` | `short` | `m_seasonID` |  |  | `Load` 0x14031ed90 | 905 |
| `maxSeasonScore` | `unsigned int` | `m_maxSeasonScore` |  |  | `Load` 0x14031ed90 | 906 |
| `systemMailID` | `int` | `m_systemMailID` |  |  | `Load` 0x14031ed90 | 907 |
| `dayOfWeeks` | `int` | `m_dayOfWeeks` |  |  | `Load` 0x14031ed90 | 908 |
| `rewardCount` | `unsigned int` | `m_rewardCount` |  |  | `Load` 0x14031f1d0 | 964 |
| `rewardID` | `unsigned int` | `m_rewardID` |  |  | `Load` 0x14031f1d0 | 965 |
| `uiPosX` | `int` | `m_uiPosX` |  |  | `Load` 0x14031f1d0 | 966 |
| `uiShowBg` | `bool` | `m_uiShowBg` |  |  | `Load` 0x14031f1d0 | 967 |
| `rewardID` | `unsigned int` | `m_rewardID` |  |  | `Load` 0x14031f2b0 | 981 |
| `gearScore` | `unsigned int` | `m_gearScore` |  |  | `Load` 0x14031f2b0 | 982 |
| `id` | `unsigned int` | `m_id` |  |  | `Load` 0x14031f360 | 996 |
| `startDate` | `CMsTime` | `m_startDate` |  |  | `LoadReverseRaidConfig` 0x140322440 | 1618 |
| `periodDays` | `int` | `m_periodDays` |  |  | `LoadReverseRaidConfig` 0x140322440 | 1619 |
| `startTime` | `CMsTime` | `m_start` |  |  | `FUN_140868d60` 0x140868d60 | 194 |
| `endTime` | `CMsTime` | `m_end` |  |  | `FUN_140868d60` 0x140868d60 | 195 |

## Element `MissionRank > group`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `unsigned int` | `nId` |  |  | `LoadDungeonConfig` 0x140322370 | 1602 |

## Element `rank`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `score` | `int` | `nScore` |  |  | `Load` 0x14031ea30 | 840 |

## Element `v`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `rank` | `int` | `nRank` |  |  | `Load` 0x14031cb30 | 297 |
| `itemID` | `unsigned int` | `item.itemID` |  |  | `Load` 0x14031cb30 | 306 |
| `systemMailID` | `int` | `item.systemMailID` |  |  | `Load` 0x14031cb30 | 307 |
| `dungeonID` | `unsigned int` | `nId` |  |  | `LoadReverseRaidConfig` 0x140322440 | 1623 |
