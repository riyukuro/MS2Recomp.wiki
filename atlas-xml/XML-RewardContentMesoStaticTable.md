# XML table `RewardContentMesoStaticTable.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `RewardContentMesoStaticTable.xml` |
| Source unit | `src/ms2/commonfiles/rewardcontentstable.cpp` |
| Loader | `Load` (0x140770d30) in `src/ms2/commonfiles/`<br>`rewardcontentstable.cpp` |
| Category | common |
| Attributes | 15 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > table`
- `ms2 > table > v`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |
| `prob` | `unsigned` | `m_nProb` |  |  | `vfunc_2`<br>0x1407703f0 | 74 |
| `minLevel` | `int` | `m_levelRange.m_nLow` |  |  | `Load`<br>0x1407704a0 | 85 |
| `maxLevel` | `int` | `m_levelRange.m_nHigh` |  |  | `Load`<br>0x1407704a0 | 86 |
| `itemTableID` | `unsigned` | `m_nItemTableId` |  |  | `Load`<br>0x140770810 | 126 |
| `rewardID` | `unsigned` | `m_nRewardId` |  |  | `Load`<br>0x140770af0 | 168 |
| `mesoTableID` | `unsigned` | `m_nMesoTableId` |  |  | `Load`<br>0x140770af0 | 169 |
| `mesoFactor` | `double` | `m_dMesoFactor` |  |  | `Load`<br>0x140770af0 | 170 |
| `expTableID` | `unsigned` | `m_nExpTableId` |  |  | `Load`<br>0x140770af0 | 171 |
| `expFactor` | `double` | `m_dExpFactor` |  |  | `Load`<br>0x140770af0 | 172 |
| `itemTableID` | `unsigned` | `m_nItemTableId` |  |  | `Load`<br>0x140770af0 | 173 |
| `adventureExpTableID` | `unsigned` | `m_nAdventureExpTableId` |  |  | `Load`<br>0x140770af0 | 174 |

## Element `ms2 > table`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `mesoTableID` | `unsigned` | `nId` |  |  | `ReadMesoTable`<br>0x140771030 | 245 |

## Element `ms2 > table > v`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `level` | `unsigned short` | `nLevel` |  |  | `ReadMesoTable`<br>0x140771030 | 260 |
| `meso` | `__int64` | `nMeso` |  |  | `ReadMesoTable`<br>0x140771030 | 261 |
