# XML table `weddingPackage.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `weddingPackage.xml` |
| Source unit | `src/ms2/guess/weddingrewarditem.cpp` |
| Loader | `LoadPackage` (0x140907dc0) in `src/ms2/guess/`<br>`weddingrewarditem.cpp` |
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
| `nightReward` | `bool` | `m_bNightReward` |  |  | `Read`<br>0x140906580 | 187 |
| `id` | `int` | `m_nId` |  |  | `Read`<br>0x140906740 | 206 |
| `fieldID` | `int` | `m_nFieldId` |  |  | `Read`<br>0x140906740 | 207 |
| `nightFieldID` | `unsigned`<br>`int` | `m_nNightFieldId` |  |  | `Read`<br>0x140906740 | 208 |
| `videoPath` | `CString` | `m_strVideoPath` |  |  | `Read`<br>0x140906740 | 209 |
| `desc` | `CStringW` | `m_strDesc` |  |  | `Read`<br>0x140906740 | 210 |
| `grade` | `int` | `m_nGrade` |  |  | `Read`<br>0x140906740 | 211 |
| `merat` | `__int64` | `m_nMerat` |  |  | `Read`<br>0x140906740 | 212 |
| `mcillust` | `CStringA` | `m_strIllust` |  |  | `Read`<br>0x140906740 | 213 |
| `id` | `int` | `m_nId` |  |  | `Read`<br>0x140906f80 | 302 |
| `planner` | `unsigned`<br>`int` | `m_nPlanner` |  |  | `Read`<br>0x140906f80 | 303 |
| `rewardExp` | `__int64` | `m_nRewardExp` |  |  | `Read`<br>0x140907270 | 340 |
| `grade` | `int` | `m_nGrade` |  |  | `Read`<br>0x140907390 | 360 |
| `value` | `int` | `m_nValue` |  |  | `Read`<br>0x140907390 | 361 |
| `world` | `int` | `m_nWorld` |  |  | `Read`<br>0x1409074a0 | 382 |
| `dayOfWeek` | `int` | `nDayOfWeek` |  |  | `Read`<br>0x1409074a0 | 383 |
| `time_range` | `CStringW` | `strTimeRange` |  |  | `Read`<br>0x1409074a0 | 388 |
| `id` | `int` | `m_nId` |  |  | `Read`<br>0x1409079c0 | 458 |
| `requireGrade` | `int` | `m_nRequireGrade` |  |  | `Read`<br>0x1409079c0 | 460 |
| `additionalEffectID` | `unsigned`<br>`int` | `m_nAdditionalEffectId` |  |  | `Read`<br>0x1409079c0 | 461 |
| `startValue` | `float` | `m_fStartValue` |  |  | `Read`<br>0x1409079c0 | 462 |
| `addValue` | `float` | `m_fAddValue` |  |  | `Read`<br>0x1409079c0 | 463 |
| `maxCount` | `int` | `m_nMaxCount` |  |  | `Read`<br>0x1409079c0 | 464 |
