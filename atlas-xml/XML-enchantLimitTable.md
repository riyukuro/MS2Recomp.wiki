# XML table `enchantLimitTable.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `enchantLimitTable.xml` |
| Source unit | `src/ms2/commonfiles/itemenchantlimittable.cpp` |
| Loader | `Load` (0x14058dc50) in `src/ms2/commonfiles/`<br>`itemenchantlimittable.cpp` |
| Category | common |
| Attributes | 9 (0 partial) |

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |
| `feature` | `CStringW` | `strFeatureA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1058 |
| `feature` | `CStringW` | `strFeatureB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1059 |
| `locale` | `CStringW` | `strLocaleA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1070 |
| `locale` | `CStringW` | `strLocaleB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1071 |
| `minLv` | `unsigned`<br>`short` | `m_nMinLv` |  |  | `Load`<br>0x14058dc50 | 168 |
| `maxLv` | `unsigned`<br>`short` | `m_nMaxLv` |  |  | `Load`<br>0x14058dc50 | 169 |
| `maxGrade` | `int` | `m_nMaxGrade` |  |  | `Load`<br>0x14058dc50 | 170 |
| `slot` | `int` | `nSlot` |  |  | `Load`<br>0x14058dc50 | 172 |
