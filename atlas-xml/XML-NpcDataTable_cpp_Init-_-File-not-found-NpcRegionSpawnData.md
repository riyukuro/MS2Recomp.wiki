# XML table `NpcDataTable.cpp:Init : File not found NpcRegionSpawnData.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `NpcDataTable.cpp:Init : File not found NpcRegionSpawnData.xml` |
| Source unit | `src/ms2/commonfiles/npcdata.cpp` |
| Loader | `LoadRegionSpawn` (0x1406ce6d0) in `src/ms2/commonfiles/`<br>`npcdata.cpp` |
| Category | common |
| Attributes | 6 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > NpcRegionSpawnData`

## Element `ms2 > NpcRegionSpawnData`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `feature` | `CStringW` | `strFeature` |  |  | `LoadRegionSpawn`<br>0x1406ce6d0 | 1269 |
| `locale` | `CString` | `strLocale` |  |  | `LoadRegionSpawn`<br>0x1406ce6d0 | 1270 |
| `maxSpawnCount` | `int` | `m_nMaxSpawnCount` |  |  | `LoadRegionSpawn`<br>0x1406ce6d0 | 1285 |
| `groupSpawnCount` | `int` | `m_nGroupSpawnCount` |  |  | `LoadRegionSpawn`<br>0x1406ce6d0 | 1286 |
| `rareDegree` | `int` | `m_nRareDegree` |  |  | `LoadRegionSpawn`<br>0x1406ce6d0 | 1287 |
| `difficulty` | `int` | `m_nDifficulty` |  |  | `LoadRegionSpawn`<br>0x1406ce6d0 | 1288 |
