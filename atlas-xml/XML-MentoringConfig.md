# XML table `MentoringConfig.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `MentoringConfig.xml` |
| Source unit | `src/ms2/commonfiles/mentoringdatatable.cpp` |
| Loader | `Load` (0x14069bd90) in `src/ms2/commonfiles/`<br>`mentoringdatatable.cpp` |
| Category | common |
| Attributes | 5 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `$pszName`
- `MentorReward`

## Element `$pszName`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `v` | `unsigned int` | `nCoin` |  |  | `LoadRewardCoins`<br>0x14069c150 | 138 |

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `maxMentorDailyRewardCoin` | `unsigned`<br>`int` | `m_nMaxMentorDailyRewardCoin` |  |  | `LoadConfig`<br>0x14069bf00 | 75 |
| `maxMenteeDailyRewardCoin` | `unsigned`<br>`int` | `m_nMaxMenteeDailyRewardCoin` |  |  | `LoadConfig`<br>0x14069bf00 | 76 |
| `isShowIcon` | `bool` | `m_bShowIcon` |  |  | `LoadConfig`<br>0x14069bf00 | 77 |

## Element `MentorReward`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `coin` | `unsigned int` | `m_nMentorRewardCoin` |  |  | `LoadConfig`<br>0x14069bf00 | 80 |
