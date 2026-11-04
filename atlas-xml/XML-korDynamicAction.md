# XML table `korDynamicAction.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `korDynamicAction.xml` |
| Source unit | `src/ms2/commonfiles/dynamicactiondata.cpp` |
| Loader | `Load` (0x140347180) in `src/ms2/commonfiles/`<br>`dynamicactiondata.cpp` |
| Category | common |
| Attributes | 7 (0 partial) |

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |
| `skillID` | `int` | `m_nSkillId` |  |  | `Load`<br>0x140347180 | 158 |
| `default` | `int` | `m_nDefault` |  |  | `Load`<br>0x140347180 | 159 |
| `feature` | `CStringW` | `strFeatureA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1058 |
| `feature` | `CStringW` | `strFeatureB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1059 |
| `locale` | `CStringW` | `strLocaleA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1070 |
| `locale` | `CStringW` | `strLocaleB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1071 |
