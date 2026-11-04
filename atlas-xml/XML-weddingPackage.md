# XML table `weddingPackage.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `weddingPackage.xml` |
| Source unit | `src/ms2/guess/weddingrewarditem.cpp` |
| Loader | `LoadPackage` (0x140907dc0) in `src/ms2/guess/weddingrewarditem.cpp` |
| Category | guess |
| Attributes | 28 (0 partial) |

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |
| `feature` | `CStringW` | `strFeatureA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1058 |
| `feature` | `CStringW` | `strFeatureB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1059 |
| `locale` | `CStringW` | `strLocaleA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1070 |
| `locale` | `CStringW` | `strLocaleB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1071 |
| `nightReward` | `bool` | `m_bNightReward` |  |  | `Read` 0x140906580 | 187 |
| `id` | `int` | `m_nId` |  |  | `Read` 0x140906740 | 206 |
| `fieldID` | `int` | `m_nFieldId` |  |  | `Read` 0x140906740 | 207 |
| `nightFieldID` | `unsigned int` | `m_nNightFieldId` |  |  | `Read` 0x140906740 | 208 |
| `videoPath` | `CString` | `m_strVideoPath` |  |  | `Read` 0x140906740 | 209 |
| `desc` | `CStringW` | `m_strDesc` |  |  | `Read` 0x140906740 | 210 |
| `grade` | `int` | `m_nGrade` |  |  | `Read` 0x140906740 | 211 |
| `merat` | `__int64` | `m_nMerat` |  |  | `Read` 0x140906740 | 212 |
| `mcillust` | `CStringA` | `m_strIllust` |  |  | `Read` 0x140906740 | 213 |
| `id` | `int` | `m_nId` |  |  | `Read` 0x140906f80 | 302 |
| `planner` | `unsigned int` | `m_nPlanner` |  |  | `Read` 0x140906f80 | 303 |
| `rewardExp` | `__int64` | `m_nRewardExp` |  |  | `Read` 0x140907270 | 340 |
| `grade` | `int` | `m_nGrade` |  |  | `Read` 0x140907390 | 360 |
| `value` | `int` | `m_nValue` |  |  | `Read` 0x140907390 | 361 |
| `world` | `int` | `m_nWorld` |  |  | `Read` 0x1409074a0 | 382 |
| `dayOfWeek` | `int` | `nDayOfWeek` |  |  | `Read` 0x1409074a0 | 383 |
| `time_range` | `CStringW` | `strTimeRange` |  |  | `Read` 0x1409074a0 | 388 |
| `id` | `int` | `m_nId` |  |  | `Read` 0x1409079c0 | 458 |
| `requireGrade` | `int` | `m_nRequireGrade` |  |  | `Read` 0x1409079c0 | 460 |
| `additionalEffectID` | `unsigned int` | `m_nAdditionalEffectId` |  |  | `Read` 0x1409079c0 | 461 |
| `startValue` | `float` | `m_fStartValue` |  |  | `Read` 0x1409079c0 | 462 |
| `addValue` | `float` | `m_fAddValue` |  |  | `Read` 0x1409079c0 | 463 |
| `maxCount` | `int` | `m_nMaxCount` |  |  | `Read` 0x1409079c0 | 464 |
