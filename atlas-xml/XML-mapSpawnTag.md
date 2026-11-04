# XML table `./data/xml/table/mapSpawnTag.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `./data/xml/table/mapSpawnTag.xml` |
| Source unit | `src/ms2/commonfiles/fielddata.cpp` |
| Loader | `LoadMapSpawnTag` (0x140373340) in `src/ms2/commonfiles/`<br>`fielddata.cpp` |
| Category | common |
| Attributes | 14 (5 partial) |

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |
| `feature` | `CStringW` | `strFeatureA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1058 |
| `feature` | `CStringW` | `strFeatureB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1059 |
| `locale` | `CStringW` | `strLocaleA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1070 |
| `locale` | `CStringW` | `strLocaleB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1071 |
| `mapCode` | `unsigned` | `mapCode` |  |  | `LoadMapSpawnTag`<br>0x140373340 | 504 |
| `spawnPointID` | `int` | `spawnPointId` |  |  | `LoadMapSpawnTag`<br>0x140373340 | 505 |
| `difficulty` | `?` | `difficulty` |  |  | `LoadMapSpawnTag`<br>0x140373340 | 506 |
| `difficultyMin` | `?` | `difficultyMin` |  |  | `LoadMapSpawnTag`<br>0x140373340 | 507 |
| `population` | `?` | `population` |  |  | `LoadMapSpawnTag`<br>0x140373340 | 508 |
| `coolTime` | `?` | `coolTime` |  |  | `LoadMapSpawnTag`<br>0x140373340 | 509 |
| `tag` | `TPtr<`<br>`CFieldSpawnTag>` | `tag` |  |  | `LoadMapSpawnTag`<br>0x140373340 | 510 |
| `petPopulation` | `?` | `petPopulation` |  |  | `LoadMapSpawnTag`<br>0x140373340 | 511 |
| `petSpawnProbability` | `unsigned` | `petSpawnProbability` |  |  | `LoadMapSpawnTag`<br>0x140373340 | 512 |

> 5 attribute(s) on this page have an unresolved C++ type (`?`). They are still listed with their XML name and output field.
