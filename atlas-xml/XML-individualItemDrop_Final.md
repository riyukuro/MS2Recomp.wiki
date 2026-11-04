# XML table `individualItemDrop_Final.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `individualItemDrop_Final.xml` |
| Source unit | `src/ms2/commonfiles/itemdroptable.cpp` |
| Loader | `LoadIndividualBoxes` (0x1402ed0a0) in `src/ms2/commonfiles/`<br>`itemdroptable.cpp` |
| Category | common |
| Attributes | 46 (0 partial) |

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `itemLifeValue` | `unsigned` | `m_value` |  |  | `FUN_14026f290`<br>0x14026f290 | 579 |
| `itemLifeValue` | `unsigned` | `m_value` |  |  | `FUN_14026f290`<br>0x14026f290 | 584 |
| `itemLifeDateTime` | `CString` | `text` |  |  | `FUN_14026f290`<br>0x14026f290 | 589 |
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |
| `itemID` | `unsigned` | `m_itemID` |  |  | `Load`<br>0x1402e6d60 | 212 |
| `itemID2` | `unsigned` | `m_itemID2` |  |  | `Load`<br>0x1402e6d60 | 213 |
| `weight` | `unsigned` | `m_weight` |  |  | `Load`<br>0x1402e6d60 | 214 |
| `assistBonus` | `bool` | `m_assistBonus` |  |  | `Load`<br>0x1402e6d60 | 216 |
| `constraintsQuest` | `bool` | `m_constraintsQuest` |  |  | `Load`<br>0x1402e6d60 | 217 |
| `enchantLevel` | `int` | `m_enchantLevel` |  |  | `Load`<br>0x1402e6d60 | 218 |
| `socketDataID` | `unsigned` | `m_socketDataID` |  |  | `Load`<br>0x1402e6d60 | 219 |
| `tradableCountDeduction` | `bool` | `m_tradableCountDeduction` |  |  | `Load`<br>0x1402e6d60 | 220 |
| `rePackingLimitCountDeduction` | `bool` | `m_rePackingLimitCountDeduction` |  |  | `Load`<br>0x1402e6d60 | 221 |
| `disableBreak` | `bool` | `m_disableBreak` |  |  | `Load`<br>0x1402e6d60 | 222 |
| `isBindCharacter` | `bool` | `m_isBindCharacter` |  |  | `Load`<br>0x1402e6d60 | 223 |
| `showIconOnGachaUI` | `bool` | `m_showIconOnGachaUI` |  |  | `Load`<br>0x1402e6d60 | 224 |
| `minCount` | `unsigned` | `nMinCount` |  |  | `Load`<br>0x1402e6d60 | 227 |
| `maxCount` | `unsigned` | `nMaxCount` |  |  | `Load`<br>0x1402e6d60 | 228 |
| `mapDependency` | `std::`<br>`set<`<br>`unsigned>` | `m_mapDependency` |  |  | `Load`<br>0x1402e6d60 | 231 |
| `grade` | `std::`<br>`vector<`<br>`unsigned>` | `grades` |  |  | `Load`<br>0x1402e6d60 | 235 |
| `gradeProbability` | `std::`<br>`vector<`<br>`unsigned>` | `probabilities` |  |  | `Load`<br>0x1402e6d60 | 236 |
| `minLevel` | `unsigned`<br>`short` | `m_minLevel` |  |  | `Load`<br>0x1402e7750 | 478 |
| `maxLevel` | `unsigned`<br>`short` | `m_maxLevel` |  |  | `Load`<br>0x1402e7750 | 479 |
| `properJobWeight` | `unsigned` | `m_properJobWeight` |  |  | `Load`<br>0x1402e78f0 | 513 |
| `imProperJobWeight` | `unsigned` | `m_imProperJobWeight` |  |  | `Load`<br>0x1402e78f0 | 514 |
| `isAnnounce` | `bool` | `m_isAnnounce` |  |  | `Load`<br>0x1402e78f0 | 515 |
| `showTooltip` | `ItemDropTooltip` | `m_showTooltip` |  | `ItemDropTooltip`<br>(values<br>not<br>recovered) | `Load`<br>0x1402e78f0 | 516 |
| `dropGroupID` | `unsigned` | `m_dropGroupID` |  |  | `Load`<br>0x1402e7ad0 | 564 |
| `dropGroupIDs` | `unsigned` | `m_dropGroupIDs` |  |  | `Load`<br>0x1402e7dc0 | 610 |
| `isOwnerDrop` | `bool` | `m_isOwnerDrop` |  |  | `Load`<br>0x1402e7dc0 | 611 |
| `continentCondition` | `int` | `m_continentCondition` |  |  | `Load`<br>0x1402e7dc0 | 612 |
| `mapTypeCondition` | `ItemDropMapType` | `m_mapTypeCondition` |  | `ItemDropMapType`<br>(values<br>not<br>recovered) | `Load`<br>0x1402e7dc0 | 613 |
| `minLevel` | `unsigned`<br>`short` | `m_minLevel` |  |  | `Load`<br>0x1402e7dc0 | 614 |
| `maxLevel` | `unsigned`<br>`short` | `m_maxLevel` |  |  | `Load`<br>0x1402e7dc0 | 615 |
| `dropCount` | `std::`<br>`vector<`<br>`unsigned>` | `counts` |  |  | `Load`<br>0x1402e7dc0 | 618 |
| `dropCountProbability` | `std::`<br>`vector<`<br>`unsigned>` | `probabilities` |  |  | `Load`<br>0x1402e7dc0 | 619 |
| `dropBoxID` | `unsigned` | `m_dropBoxID` |  |  | `Load`<br>0x1402e86f0 | 751 |
| `dropGroupID` | `unsigned` | `m_dropGroupID` |  |  | `Load`<br>0x1402e8a20 | 810 |
| `smartDropRate` | `unsigned` | `m_smartDropRate` |  |  | `Load`<br>0x1402e8a20 | 811 |
| `isApplySmartGenderDrop` | `bool` | `m_isApplySmartGenderDrop` |  |  | `Load`<br>0x1402e8a20 | 812 |
| `dropGroupMinLevel` | `unsigned` | `m_dropGroupMinLevel` |  |  | `Load`<br>0x1402e8a20 | 813 |
| `serverDrop` | `bool` | `m_serverDrop` |  |  | `Load`<br>0x1402e8a20 | 814 |
| `dropCount` | `std::`<br>`vector<`<br>`unsigned>` | `counts` |  |  | `Load`<br>0x1402e8a20 | 817 |
| `dropCountProbability` | `std::`<br>`vector<`<br>`unsigned>` | `probabilities` |  |  | `Load`<br>0x1402e8a20 | 818 |
| `dropBoxID` | `unsigned` | `m_dropBoxID` |  |  | `Load`<br>0x1402e8f80 | 888 |
| `probVer` | `unsigned` | `m_probVer` |  |  | `Load`<br>0x1402e8f80 | 889 |
