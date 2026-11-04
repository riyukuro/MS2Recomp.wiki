# XML table `individualItemDrop_Final.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `individualItemDrop_Final.xml` |
| Source unit | `src/ms2/commonfiles/itemdroptable.cpp` |
| Loader | `LoadIndividualBoxes` (0x1402ed0a0) in `src/ms2/commonfiles/itemdroptable.cpp` |
| Category | common |
| Attributes | 46 (0 partial) |

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `itemLifeValue` | `unsigned` | `m_value` |  |  | `FUN_14026f290` 0x14026f290 | 579 |
| `itemLifeValue` | `unsigned` | `m_value` |  |  | `FUN_14026f290` 0x14026f290 | 584 |
| `itemLifeDateTime` | `CString` | `text` |  |  | `FUN_14026f290` 0x14026f290 | 589 |
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710` 0x14028f710 | 1048 |
| `itemID` | `unsigned` | `m_itemID` |  |  | `Load` 0x1402e6d60 | 212 |
| `itemID2` | `unsigned` | `m_itemID2` |  |  | `Load` 0x1402e6d60 | 213 |
| `weight` | `unsigned` | `m_weight` |  |  | `Load` 0x1402e6d60 | 214 |
| `assistBonus` | `bool` | `m_assistBonus` |  |  | `Load` 0x1402e6d60 | 216 |
| `constraintsQuest` | `bool` | `m_constraintsQuest` |  |  | `Load` 0x1402e6d60 | 217 |
| `enchantLevel` | `int` | `m_enchantLevel` |  |  | `Load` 0x1402e6d60 | 218 |
| `socketDataID` | `unsigned` | `m_socketDataID` |  |  | `Load` 0x1402e6d60 | 219 |
| `tradableCountDeduction` | `bool` | `m_tradableCountDeduction` |  |  | `Load` 0x1402e6d60 | 220 |
| `rePackingLimitCountDeduction` | `bool` | `m_rePackingLimitCountDeduction` |  |  | `Load` 0x1402e6d60 | 221 |
| `disableBreak` | `bool` | `m_disableBreak` |  |  | `Load` 0x1402e6d60 | 222 |
| `isBindCharacter` | `bool` | `m_isBindCharacter` |  |  | `Load` 0x1402e6d60 | 223 |
| `showIconOnGachaUI` | `bool` | `m_showIconOnGachaUI` |  |  | `Load` 0x1402e6d60 | 224 |
| `minCount` | `unsigned` | `nMinCount` |  |  | `Load` 0x1402e6d60 | 227 |
| `maxCount` | `unsigned` | `nMaxCount` |  |  | `Load` 0x1402e6d60 | 228 |
| `mapDependency` | `std::set<unsigned>` | `m_mapDependency` |  |  | `Load` 0x1402e6d60 | 231 |
| `grade` | `std::vector<unsigned>` | `grades` |  |  | `Load` 0x1402e6d60 | 235 |
| `gradeProbability` | `std::vector<unsigned>` | `probabilities` |  |  | `Load` 0x1402e6d60 | 236 |
| `minLevel` | `unsigned short` | `m_minLevel` |  |  | `Load` 0x1402e7750 | 478 |
| `maxLevel` | `unsigned short` | `m_maxLevel` |  |  | `Load` 0x1402e7750 | 479 |
| `properJobWeight` | `unsigned` | `m_properJobWeight` |  |  | `Load` 0x1402e78f0 | 513 |
| `imProperJobWeight` | `unsigned` | `m_imProperJobWeight` |  |  | `Load` 0x1402e78f0 | 514 |
| `isAnnounce` | `bool` | `m_isAnnounce` |  |  | `Load` 0x1402e78f0 | 515 |
| `showTooltip` | `ItemDropTooltip` | `m_showTooltip` |  | `ItemDropTooltip` (values not recovered) | `Load` 0x1402e78f0 | 516 |
| `dropGroupID` | `unsigned` | `m_dropGroupID` |  |  | `Load` 0x1402e7ad0 | 564 |
| `dropGroupIDs` | `unsigned` | `m_dropGroupIDs` |  |  | `Load` 0x1402e7dc0 | 610 |
| `isOwnerDrop` | `bool` | `m_isOwnerDrop` |  |  | `Load` 0x1402e7dc0 | 611 |
| `continentCondition` | `int` | `m_continentCondition` |  |  | `Load` 0x1402e7dc0 | 612 |
| `mapTypeCondition` | `ItemDropMapType` | `m_mapTypeCondition` |  | `ItemDropMapType` (values not recovered) | `Load` 0x1402e7dc0 | 613 |
| `minLevel` | `unsigned short` | `m_minLevel` |  |  | `Load` 0x1402e7dc0 | 614 |
| `maxLevel` | `unsigned short` | `m_maxLevel` |  |  | `Load` 0x1402e7dc0 | 615 |
| `dropCount` | `std::vector<unsigned>` | `counts` |  |  | `Load` 0x1402e7dc0 | 618 |
| `dropCountProbability` | `std::vector<unsigned>` | `probabilities` |  |  | `Load` 0x1402e7dc0 | 619 |
| `dropBoxID` | `unsigned` | `m_dropBoxID` |  |  | `Load` 0x1402e86f0 | 751 |
| `dropGroupID` | `unsigned` | `m_dropGroupID` |  |  | `Load` 0x1402e8a20 | 810 |
| `smartDropRate` | `unsigned` | `m_smartDropRate` |  |  | `Load` 0x1402e8a20 | 811 |
| `isApplySmartGenderDrop` | `bool` | `m_isApplySmartGenderDrop` |  |  | `Load` 0x1402e8a20 | 812 |
| `dropGroupMinLevel` | `unsigned` | `m_dropGroupMinLevel` |  |  | `Load` 0x1402e8a20 | 813 |
| `serverDrop` | `bool` | `m_serverDrop` |  |  | `Load` 0x1402e8a20 | 814 |
| `dropCount` | `std::vector<unsigned>` | `counts` |  |  | `Load` 0x1402e8a20 | 817 |
| `dropCountProbability` | `std::vector<unsigned>` | `probabilities` |  |  | `Load` 0x1402e8a20 | 818 |
| `dropBoxID` | `unsigned` | `m_dropBoxID` |  |  | `Load` 0x1402e8f80 | 888 |
| `probVer` | `unsigned` | `m_probVer` |  |  | `Load` 0x1402e8f80 | 889 |
