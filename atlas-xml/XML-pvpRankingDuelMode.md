# XML table `pvpRankingDuelMode.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `pvpRankingDuelMode.xml` |
| Source unit | `src/ms2/commonfiles/rankugcmarketbuy.cpp` |
| Loader | `Load` (0x140768c90) in `src/ms2/commonfiles/rankugcmarketbuy.cpp` |
| Category | common |
| Attributes | 7 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > gradeInfo`

## Element `ms2 > gradeInfo`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `grade` | `int` | `kData.m_nGrade` |  |  | `Load`<br>0x140768c90 | 142 |
| `gradeRating` | `int` | `kData.m_nGradeRating` |  |  | `Load`<br>0x140768c90 | 147 |
| `winnerReward` | `int` | `kData.m_nWinnerReward` |  |  | `Load`<br>0x140768c90 | 148 |
| `loserReward` | `int` | `kData.m_nLoserReward` |  |  | `Load`<br>0x140768c90 | 149 |
| `weeklyRewardMax` | `int` | `kData.m_nWeeklyRewardMax` |  |  | `Load`<br>0x140768c90 | 150 |
| `winnerRating` | `int` | `kData.m_nWinnerRating` |  |  | `Load`<br>0x140768c90 | 151 |
| `loserRating` | `int` | `kData.m_nLoserRating` |  |  | `Load`<br>0x140768c90 | 152 |
