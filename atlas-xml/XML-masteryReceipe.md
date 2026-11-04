# XML table `masteryReceipe.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `masteryReceipe.xml` |
| Source unit | `src/ms2/commonfiles/masterytable.cpp` |
| Loader | `LoadReceipes` (0x14066a300) in `src/ms2/commonfiles/`<br>`masterytable.cpp` |
| Category | common |
| Attributes | 23 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > mastery`
- `ms2 > mastery > v`
- `ms2 > receipe`
- `ms2 > v`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |
| `id` | `int` | `m_nId` |  |  | `Load`<br>0x1406694a0 | 99 |
| `masteryType` | `int` | `m_nType` |  |  | `Load`<br>0x1406694a0 | 100 |
| `requireMastery` | `unsigned` | `m_nRequireMastery` |  |  | `Load`<br>0x1406694a0 | 101 |
| `requireMeso` | `__int64` | `m_nRequireMeso` |  |  | `Load`<br>0x1406694a0 | 102 |
| `requireQuest` | `ATL::`<br>`CAtlArray<`<br>`unsigned>` | `m_requireQuest` |  |  | `Load`<br>0x1406694a0 | 103 |
| `requireLevel` | `unsigned`<br>`short` | `m_nLevel` |  |  | `Load`<br>0x1406694a0 | 104 |
| `rewardMastery` | `unsigned` | `m_nRewardMastery` |  |  | `Load`<br>0x1406694a0 | 105 |
| `gatheringTime` | `unsigned` | `m_nGatheringTime` |  |  | `Load`<br>0x1406694a0 | 106 |
| `highPropLimitCount` | `unsigned` | `m_nHighPropLimit` |  |  | `Load`<br>0x1406694a0 | 107 |
| `normalPropLimitCount` | `unsigned` | `m_nNormalPropLimit` |  |  | `Load`<br>0x1406694a0 | 108 |
| `exceptRewardExp` | `int` | `m_nExceptRewardExp` |  |  | `Load`<br>0x1406694a0 | 109 |
| `habitatMapId` | `ATL::`<br>`CAtlArray<`<br>`unsigned>` | `habitats` |  |  | `Load`<br>0x1406694a0 | 113 |

## Element `ms2 > mastery`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `type` | `int` | `nType` |  |  | `LoadMastery` 0x140669c90 | 188 |

## Element `ms2 > mastery > v`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `value` | `int` | `m_nValue` |  |  | `LoadMastery`<br>0x140669c90 | 196 |
| `grade` | `int` | `m_nGrade` |  |  | `LoadMastery`<br>0x140669c90 | 197 |
| `rewardJobItemID` | `ATL::`<br>`CAtlArray<`<br>`unsigned>` | `ids` |  |  | `LoadMastery`<br>0x140669c90 | 201 |
| `rewardJobItemRank` | `ATL::`<br>`CAtlArray<`<br>`int>` | `ranks` |  |  | `LoadMastery`<br>0x140669c90 | 202 |
| `rewardJobItemCount` | `ATL::`<br>`CAtlArray<`<br>`int>` | `counts` |  |  | `LoadMastery`<br>0x140669c90 | 203 |

## Element `ms2 > receipe`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `unsigned` | `nId` |  |  | `LoadReceipes`<br>0x14066a300 | 241 |

## Element `ms2 > v`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `differential` | `int` | `nDifference` |  |  | `LoadDifferentials`<br>0x14066a740 | 279 |
| `factor` | `unsigned` | `m_nFactor` |  |  | `LoadDifferentials`<br>0x14066a740 | 280 |
| `icon` | `CString` | `m_strIcon` |  |  | `LoadDifferentials`<br>0x14066a740 | 281 |
