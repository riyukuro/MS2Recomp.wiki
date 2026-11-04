# XML table `IndividualArena.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `IndividualArena.xml` |
| Source unit | `src/ms2/client/ms2/individualarenadata.cpp` |
| Loader | `Load` (0x14051a360) in `src/ms2/client/ms2/individualarenadata.cpp` |
| Category | client |
| Attributes | 13 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > individualArena`

## Element `ms2 > individualArena`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `arenaType` | `int` | `nType` |  |  | `Load` 0x14051a360 | 94 |
| `arenaType` | `int` | `m_nArenaType` |  |  | `Load` 0x14051a360 | 98 |
| `arenaName` | `CStringW` | `strName` |  |  | `Load` 0x14051a360 | 100 |
| `arenaDetail` | `CStringW` | `strDetail` |  |  | `Load` 0x14051a360 | 109 |
| `bannerPath` | `CString` | `m_strBannerPath` |  |  | `Load` 0x14051a360 | 117 |
| `fieldID` | `unsigned int` | `m_nFieldID` |  |  | `Load` 0x14051a360 | 118 |
| `playerCount` | `int` | `m_nPlayerCount` |  |  | `Load` 0x14051a360 | 119 |
| `rewardItemId1` | `unsigned int` | `m_nRewardItemId1` |  |  | `Load` 0x14051a360 | 120 |
| `reward1Winner` | `int` | `m_nReward1Winner` |  |  | `Load` 0x14051a360 | 121 |
| `reward1Loser` | `int` | `m_nReward1Loser` |  |  | `Load` 0x14051a360 | 122 |
| `rewardItemId2` | `unsigned int` | `m_nRewardItemId2` |  |  | `Load` 0x14051a360 | 123 |
| `reward2Winner` | `int` | `m_nReward2Winner` |  |  | `Load` 0x14051a360 | 124 |
| `reward2Loser` | `int` | `m_nReward2Loser` |  |  | `Load` 0x14051a360 | 125 |
