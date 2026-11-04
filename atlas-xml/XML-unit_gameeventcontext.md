# XML unit gameeventcontext

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `(path passed in)` |
| Source unit | `src/ms2/commonfiles/gameeventcontext.cpp` |
| Loader | no single loader; readers: `Load` (0x1403fc6a0), `LoadRewards`<br>(0x1403fc7c0), `Load` (0x1403fd750), `Load` (0x1403fd930), `Load`<br>(0x1403fdde0) |
| Category | common |
| Attributes | 51 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `$names > $names > action`
- `$names > $names > message`
- `daily`
- `goodEndBonus`
- `item`
- `number`
- `play`
- `play > actions`
- `start`

## Element `$names > $names > action`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `anim` | `CStringW` | `strAnim` |  |  | `LoadDance`<br>0x140401070 | 1435 |

## Element `$names > $names > message`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `value` | `CStringW` | `strValue` |  |  | `LoadDance`<br>0x140401070 | 1441 |

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `arg1` | `int` | `m_arg1` |  |  | `Load`<br>0x1403fc6a0 | 567 |
| `arg2` | `int` | `m_arg2` |  |  | `Load`<br>0x1403fc6a0 | 568 |
| `consumeItemID` | `unsigned`<br>`int` | `m_consumeItemID` |  |  | `LoadRewards`<br>0x1403fc7c0 | 581 |
| `consumeItemCount` | `int` | `m_consumeItemCount` |  |  | `LoadRewards`<br>0x1403fc7c0 | 582 |
| `round` | `int` | `round` |  |  | `LoadRewards`<br>0x1403fc7c0 | 585 |
| `dungeonID` | `unsigned`<br>`int` | `m_dungeonID` |  |  | `Load`<br>0x1403fd750 | 715 |
| `count` | `unsigned`<br>`int` | `m_count` |  |  | `Load`<br>0x1403fd750 | 716 |
| `cooldownValue` | `int` | `m_cooldownValue` |  |  | `Load`<br>0x1403fd750 | 718 |
| `dungeonID` | `unsigned`<br>`int` | `m_dungeonID` |  |  | `Load`<br>0x1403fd930 | 751 |
| `groupType` | `DungeonGroupType` | `m_groupType` |  | `DungeonGroupType`<br>(values not<br>recovered) | `Load`<br>0x1403fd930 | 752 |
| `mesoRate` | `float` | `m_mesoRate` |  |  | `Load`<br>0x1403fd930 | 753 |
| `expRate` | `float` | `m_expRate` |  |  | `Load`<br>0x1403fd930 | 754 |
| `itemRolls` | `int` | `m_itemRolls` |  |  | `Load`<br>0x1403fd930 | 755 |
| `customDropBoxIds` | `std::`<br>`vector<`<br>`unsigned>` | `m_customDropBoxIds` |  |  | `Load`<br>0x1403fd930 | 756 |
| `fieldID` | `unsigned`<br>`int` | `m_fieldID` |  |  | `Load`<br>0x1403fdde0 | 834 |
| `boxItemID` | `unsigned`<br>`int` | `m_boxItemID` |  |  | `Load`<br>0x1403fdde0 | 835 |
| `bannerPath` | `CStringW` | `m_bannerPath` |  |  | `Load`<br>0x1403fdde0 | 836 |
| `title` | `CStringW` | `m_title` |  |  | `Load`<br>0x1403fdde0 | 837 |
| `desc` | `CStringW` | `m_desc` |  |  | `Load`<br>0x1403fdde0 | 838 |
| `exp` | `unsigned`<br>`int` | `m_rates` |  |  | `Load`<br>0x1403fea10 | 946 |
| `meso` | `unsigned`<br>`int` | `m_rates` |  |  | `Load`<br>0x1403fea10 | 947 |
| `guild_fund` | `unsigned`<br>`int` | `m_rates` |  |  | `Load`<br>0x1403fea10 | 948 |
| `guild_exp` | `unsigned`<br>`int` | `m_rates` |  |  | `Load`<br>0x1403fea10 | 949 |
| `guild_coin` | `unsigned`<br>`int` | `m_rates` |  |  | `Load`<br>0x1403fea10 | 950 |
| `lu` | `unsigned`<br>`int` | `m_rates` |  |  | `Load`<br>0x1403fea10 | 951 |
| `karma` | `unsigned`<br>`int` | `m_rates` |  |  | `Load`<br>0x1403fea10 | 952 |
| `menteeCoin` | `unsigned`<br>`int` | `m_rates` |  |  | `Load`<br>0x1403fea10 | 953 |
| `dungeonID` | `unsigned`<br>`int` | `m_dungeonID` |  |  | `Load`<br>0x1403ff720 | 1086 |
| `addifectGUIDs` | `std::`<br>`vector<`<br>`unsigned`<br>`__int64>` | `m_addEffectGUIDs` |  |  | `Load`<br>0x1403ff720 | 1087 |
| `isBeginner` | `bool` | `m_isBeginner` |  |  | `Load`<br>0x1403ff720 | 1088 |
| `value` | `CStringW` | `strValue` |  |  | `Load`<br>0x1404000c0 | 1230 |
| `value` | `CStringW` | `strValue` |  |  | `Load`<br>0x1404000c0 | 1253 |
| `value` | `CStringW` | `strValue` |  |  | `Load`<br>0x1404000c0 | 1263 |
| `anim` | `CStringW` | `strAnim` |  |  | `LoadDance`<br>0x140401070 | 1394 |
| `giveItemID` | `unsigned`<br>`int` | `m_giveItemId` |  |  | `Create`<br>0x140402150 | 1561 |
| `normalPercent` | `unsigned`<br>`int` | `m_normalPercent` |  |  | `Create`<br>0x140402150 | 1562 |
| `specialPercent` | `unsigned`<br>`int` | `m_specialPercent` |  |  | `Create`<br>0x140402150 | 1563 |

## Element `daily`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `order` | `int` | `order` |  |  | `LoadReward` 0x140400c00 | 1342 |

## Element `goodEndBonus`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `count` | `unsigned int` | `m_goodEndCount` |  |  | `LoadReward`<br>0x140400c00 | 1365 |

## Element `item`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `unsigned int` | `id` |  |  | `Load`<br>0x1403fea10 | 958 |
| `rate` | `unsigned int` | `itemRate` |  |  | `Load`<br>0x1403fea10 | 959 |
| `itemID` | `unsigned int` | `itemId` |  |  | `LoadItems`<br>0x140406f70 | 2466 |
| `quantity` | `int` | `quantity` |  |  | `LoadItems`<br>0x140406f70 | 2467 |

## Element `number`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `value` | `CStringW` | `value` |  |  | `LoadNumbers`<br>0x140405d70 | 2248 |

## Element `play`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `maxRound` | `unsigned int` | `m_maxRound` |  |  | `LoadDance`<br>0x140401070 | 1402 |

## Element `play > actions`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `rock` | `CStringW` | `m_play.m_actionNames` |  |  | `Load`<br>0x1404000c0 | 1220 |
| `paper` | `CStringW` | `m_play.m_actionNames` |  |  | `Load`<br>0x1404000c0 | 1221 |
| `scissors` | `CStringW` | `m_play.m_actionNames` |  |  | `Load`<br>0x1404000c0 | 1222 |

## Element `start`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `fieldID` | `unsigned int` | `m_fieldId` |  |  | `LoadDance`<br>0x140401070 | 1408 |
