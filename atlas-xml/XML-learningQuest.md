# XML table `learningQuest.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `learningQuest.xml` |
| Source unit | `src/ms2/commonfiles/learningquesttable.cpp` |
| Loader | `Load` (0x14064cc80) in `src/ms2/commonfiles/`<br>`learningquesttable.cpp` |
| Category | common |
| Attributes | 13 (0 partial) |

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |
| `feature` | `CStringW` | `strFeatureA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1058 |
| `feature` | `CStringW` | `strFeatureB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1059 |
| `locale` | `CStringW` | `strLocaleA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1070 |
| `locale` | `CStringW` | `strLocaleB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1071 |
| `id` | `int` | `m_nId` |  |  | `Read`<br>0x14064ca50 | 39 |
| `category` | `int` | `m_nCategory` |  |  | `Read`<br>0x14064ca50 | 40 |
| `movie` | `CStringA` | `m_strMovie` |  |  | `Read`<br>0x14064ca50 | 41 |
| `reqLevel` | `unsigned`<br>`short` | `m_nReqLevel` |  |  | `Read`<br>0x14064ca50 | 42 |
| `reqQuest` | `int` | `m_nReqQuest` |  |  | `Read`<br>0x14064ca50 | 43 |
| `reqField` | `int` | `m_nReqField` |  |  | `Read`<br>0x14064ca50 | 44 |
| `gotoField` | `int` | `m_nGotoField` |  |  | `Read`<br>0x14064ca50 | 45 |
| `gotoPortal` | `int` | `m_nGotoPortal` |  |  | `Read`<br>0x14064ca50 | 46 |
