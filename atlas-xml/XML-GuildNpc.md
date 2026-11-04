# XML table `GuildNpc.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `GuildNpc.xml` |
| Source unit | `src/ms2/commonfiles/guilddef_2.cpp` |
| Loader | `LoadGuildNpc` (0x1404d64c0) in `src/ms2/commonfiles/`<br>`guilddef_2.cpp` |
| Category | common |
| Attributes | 10 (0 partial) |

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |
| `feature` | `CStringW` | `strFeatureA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1058 |
| `feature` | `CStringW` | `strFeatureB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1059 |
| `locale` | `CStringW` | `strLocaleA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1070 |
| `locale` | `CStringW` | `strLocaleB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1071 |
| `level` | `int` | `f1c` |  |  | `FUN_1404d5270`<br>0x1404d5270 | 423 |
| `upgradeCost` | `int` | `f20` |  |  | `FUN_1404d5270`<br>0x1404d5270 | 424 |
| `requireGuildLevel` | `int` | `f28` |  |  | `FUN_1404d5270`<br>0x1404d5270 | 425 |
| `requireHouseLevel` | `int` | `f2c` |  |  | `FUN_1404d5270`<br>0x1404d5270 | 426 |
| `stringKey` | `int` | `f30` |  |  | `FUN_1404d5270`<br>0x1404d5270 | 427 |
