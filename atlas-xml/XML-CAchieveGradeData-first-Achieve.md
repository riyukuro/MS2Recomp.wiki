# XML table `CAchieveGradeData first Achieve.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `CAchieveGradeData first Achieve.xml` |
| Source unit | `src/ms2/commonfiles/achievedata.cpp` |
| Loader | `Load` (0x14015c270) in `src/ms2/commonfiles/achievedata.cpp` |
| Category | common |
| Attributes | 19 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `grade`
- `grade > reward`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `int` | `m_nId` |  |  | `Load`<br>0x14015c270 | 898 |
| `noticePercent` | `int` | `m_nNoticePercent` |  |  | `Load`<br>0x14015c270 | 899 |
| `account` | `int` | `m_nAccount` |  |  | `Load`<br>0x14015c270 | 900 |
| `feature` | `CStringW` | `m_strFeature` |  |  | `Load`<br>0x14015c270 | 901 |
| `locale` | `CString` | `m_strLocale` |  |  | `Load`<br>0x14015c270 | 902 |
| `locking` | `int` | `m_nLocking` |  |  | `Load`<br>0x14015c270 | 903 |
| `contentsTag` | `CStringA` | `m_strContentsTag` |  |  | `Load`<br>0x14015c270 | 904 |
| `categoryTag` | `CStringA` | `m_strCategoryTag` |  |  | `Load`<br>0x14015c270 | 905 |
| `icon` | `CString` | `m_strIcon` | `(empty)` |  | `Load`<br>0x14015c270 | 914 |
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |
| `feature` | `CStringW` | `strFeatureA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1058 |
| `feature` | `CStringW` | `strFeatureB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1059 |
| `locale` | `CStringW` | `strLocaleA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1070 |
| `locale` | `CStringW` | `strLocaleB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1071 |

## Element `grade`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `value` | `int` | `m_nGrade` |  |  | `Load` 0x14015c270 | 919 |

## Element `grade > reward`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `code` | `unsigned` | `m_reward.m_nCode` |  |  | `Load`<br>0x14015c270 | 934 |
| `value` | `int` | `m_reward.m_nValue` |  |  | `Load`<br>0x14015c270 | 935 |
| `subJobLevel` | `int` | `nSubJob` |  |  | `Load`<br>0x14015c270 | 938 |
| `extra` | `CString` | `strExtra` |  |  | `Load`<br>0x14015c270 | 944 |
