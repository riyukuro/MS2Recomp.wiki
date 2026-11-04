# XML table `CooltimeTable.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `CooltimeTable.xml` |
| Source unit | `src/ms2/commonfiles/cooltimemanager.cpp` |
| Loader | `Load` (0x140a40a40) in `src/ms2/commonfiles/cooltimemanager.cpp` |
| Category | common |
| Attributes | 7 (0 partial) |

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |
| `cooltimeID` | `unsigned` | `nId` |  |  | `Load`<br>0x140a40a40 | 151 |
| `cooltimeTick` | `unsigned`<br>`long` | `nTick` |  |  | `Load`<br>0x140a40a40 | 152 |
| `feature` | `CStringW` | `strFeatureA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1058 |
| `feature` | `CStringW` | `strFeatureB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1059 |
| `locale` | `CStringW` | `strLocaleA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1070 |
| `locale` | `CStringW` | `strLocaleB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1071 |
