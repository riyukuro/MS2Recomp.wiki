# XML table `fishingSpot.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `fishingSpot.xml` |
| Source unit | `src/ms2/commonfiles/fishsimultedata.cpp` |
| Loader | `LoadSpots` (0x1403b22a0) in `src/ms2/commonfiles/`<br>`fishsimultedata.cpp` |
| Category | common |
| Attributes | 24 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > fish`
- `ms2 > rod`
- `ms2 > spot`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |
| `id` | `int` | `m_nId` |  |  | `Load`<br>0x1403b1100 | 98 |
| `fishMastery` | `unsigned` | `m_nMastery` |  |  | `Load`<br>0x1403b1100 | 99 |
| `ignoreSpotMastery` | `int` | `m_nIgnoreSpotMastery` |  |  | `Load`<br>0x1403b1100 | 101 |
| `fishingBook` | `int` | `m_nFishingBook` |  |  | `Load`<br>0x1403b1100 | 102 |
| `companion` | `unsigned` | `m_nCompanion` |  |  | `Load`<br>0x1403b1100 | 103 |
| `habitat` | `CStringW` | `strHabitat` |  |  | `Load`<br>0x1403b1100 | 105 |
| `smallSize` | `CString` | `strSmall` |  |  | `Load`<br>0x1403b1100 | 109 |
| `bigSize` | `CString` | `strBig` |  |  | `Load`<br>0x1403b1100 | 120 |
| `rodCode` | `unsigned` | `m_nRodCode` |  |  | `Load`<br>0x1403b1a20 | 209 |
| `fishMasteryLimit` | `unsigned` | `m_nMasteryLimit` |  |  | `Load`<br>0x1403b1a20 | 210 |
| `addFishMastery` | `unsigned` | `m_nAddMastery` |  |  | `Load`<br>0x1403b1a20 | 211 |
| `reduceFishingTime` | `unsigned` | `m_nReduceTime` |  |  | `Load`<br>0x1403b1a20 | 212 |
| `chair` | `CString` | `m_strChair` |  |  | `Load`<br>0x1403b1a20 | 213 |
| `fishLureEffect` | `CString` | `m_strLureEffect` |  |  | `Load`<br>0x1403b1a20 | 214 |
| `fishingChairEffect` | `CString` | `m_strChairEffect` |  |  | `Load`<br>0x1403b1a20 | 215 |
| `id` | `int` | `m_nId` |  |  | `Load`<br>0x1403b1b90 | 232 |
| `minMastery` | `unsigned` | `m_nMinMastery` |  |  | `Load`<br>0x1403b1b90 | 233 |
| `maxMastery` | `unsigned` | `m_nMaxMastery` |  |  | `Load`<br>0x1403b1b90 | 234 |

## Element `ms2 > fish`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `unsigned` | `nId` |  |  | `LoadFish`<br>0x1403b2540 | 375 |
| `id` | `unsigned` | `nId` |  |  | `LoadHabitats`<br>0x1403b2a80 | 426 |
| `habitat` | `CStringW` | `strHabitat` |  |  | `LoadHabitats`<br>0x1403b2a80 | 427 |

## Element `ms2 > rod`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `rodCode` | `unsigned` | `nId` |  |  | `LoadRods` 0x1403b27e0 | 401 |

## Element `ms2 > spot`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `unsigned` | `nId` |  |  | `LoadSpots` 0x1403b22a0 | 349 |
