# XML table `SeasonReward_mapleSurvival.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `SeasonReward_mapleSurvival.xml` |
| Source unit | `src/ms2/commonfiles/seasondatatable.cpp` |
| Loader | `ReadRewards` (0x140793990) in `src/ms2/commonfiles/`<br>`seasondatatable.cpp` |
| Category | common |
| Attributes | 9 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `SeasonReward`

## Element `SeasonReward`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `rewardID` | `int` | `m_nRewardID` |  |  | `ReadRewards`<br>0x140793990 | 705 |
| `rankType` | `int` | `m_nRankType` |  |  | `ReadRewards`<br>0x140793990 | 706 |
| `rewardType` | `int` | `m_nRewardType` |  |  | `ReadRewards`<br>0x140793990 | 707 |
| `value` | `int` | `m_nValue` |  |  | `ReadRewards`<br>0x140793990 | 708 |
| `startdate` | `CMsTime` | `m_startDate` |  |  | `ReadRewards`<br>0x140793990 | 709 |
| `systemMailSender` | `CStringW` | `m_strMailSender` |  |  | `ReadRewards`<br>0x140793990 | 710 |
| `systemMailSubject` | `CStringW` | `m_strMailSubject` |  |  | `ReadRewards`<br>0x140793990 | 711 |
| `systemMailContent` | `CStringW` | `m_strMailContent` |  |  | `ReadRewards`<br>0x140793990 | 712 |
| `rewardMeso` | `__int64` | `m_nRewardMeso` |  |  | `ReadRewards`<br>0x140793990 | 713 |
