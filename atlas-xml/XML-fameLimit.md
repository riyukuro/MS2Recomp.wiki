# XML table `fameLimit.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `fameLimit.xml` |
| Source unit | `src/ms2/commonfiles/famegradedata.cpp` |
| Loader | `LoadFameLimit` (0x140359e60) in `src/ms2/commonfiles/famegradedata.cpp` |
| Category | common |
| Attributes | 19 (0 partial) |

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710` 0x14028f710 | 1048 |
| `grade` | `int` | `m_nGrade` |  |  | `Read` 0x140358970 | 296 |
| `requirePoint` | `int` | `m_nRequirePoint` |  |  | `Read` 0x140358970 | 297 |
| `additionalEffectID` | `unsigned int` | `m_nAdditionalEffectId` |  |  | `Read` 0x140358970 | 298 |
| `additionalEffectLevel` | `unsigned short` | `m_nAdditionalEffectLevel` |  |  | `Read` 0x140358970 | 299 |
| `id` | `int` | `m_nId` |  |  | `Read` 0x140358ad0 | 321 |
| `grade` | `int` | `m_nGrade` |  |  | `Read` 0x140358ad0 | 322 |
| `requireAlliance` | `ATL::CAtlArray<CStringA>` | `aAlliance` |  |  | `Read` 0x140358c10 | 347 |
| `requireGrade` | `ATL::CAtlArray<int>` | `aGrade` |  |  | `Read` 0x140358c10 | 348 |
| `maxCount` | `int` | `m_nMaxCount` |  |  | `Read` 0x140358e60 | 379 |
| `pickCountByRank` | `ATL::CAtlArray<int>` | `m_aPickCountByRank` |  |  | `Read` 0x140358ff0 | 399 |
| `reloadOnAccept` | `unsigned` | `m_nReloadOnAccept` |  |  | `Read` 0x140358ff0 | 401 |
| `reloadOnComplete` | `unsigned` | `m_nReloadOnComplete` |  |  | `Read` 0x140358ff0 | 402 |
| `officerNpcKind` | `int` | `m_nOfficerNpcKind` |  |  | `Read` 0x1403592f0 | 435 |
| `symbol` | `CStringA` | `m_strSymbol` |  |  | `Read` 0x1403592f0 | 436 |
| `isExped` | `int` | `m_nIsExped` |  |  | `Read` 0x1403592f0 | 437 |
| `requireQuest` | `unsigned` | `m_nRequireQuest` |  |  | `Read` 0x140359460 | 457 |
| `requireLv` | `unsigned short` | `m_nRequireLv` |  |  | `Read` 0x140359460 | 458 |
| `limitNpcScriptTag` | `CStringA` | `m_strLimitNpcScriptTag` |  |  | `Read` 0x140359460 | 459 |
