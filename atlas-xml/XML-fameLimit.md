# XML table `fameLimit.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `fameLimit.xml` |
| Source unit | `src/ms2/commonfiles/famegradedata.cpp` |
| Loader | `LoadFameLimit` (0x140359e60) in `src/ms2/commonfiles/`<br>`famegradedata.cpp` |
| Category | common |
| Attributes | 19 (0 partial) |

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |
| `grade` | `int` | `m_nGrade` |  |  | `Read`<br>0x140358970 | 296 |
| `requirePoint` | `int` | `m_nRequirePoint` |  |  | `Read`<br>0x140358970 | 297 |
| `additionalEffectID` | `unsigned`<br>`int` | `m_nAdditionalEffectId` |  |  | `Read`<br>0x140358970 | 298 |
| `additionalEffectLevel` | `unsigned`<br>`short` | `m_nAdditionalEffectLevel` |  |  | `Read`<br>0x140358970 | 299 |
| `id` | `int` | `m_nId` |  |  | `Read`<br>0x140358ad0 | 321 |
| `grade` | `int` | `m_nGrade` |  |  | `Read`<br>0x140358ad0 | 322 |
| `requireAlliance` | `ATL::`<br>`CAtlArray<`<br>`CStringA>` | `aAlliance` |  |  | `Read`<br>0x140358c10 | 347 |
| `requireGrade` | `ATL::`<br>`CAtlArray<`<br>`int>` | `aGrade` |  |  | `Read`<br>0x140358c10 | 348 |
| `maxCount` | `int` | `m_nMaxCount` |  |  | `Read`<br>0x140358e60 | 379 |
| `pickCountByRank` | `ATL::`<br>`CAtlArray<`<br>`int>` | `m_aPickCountByRank` |  |  | `Read`<br>0x140358ff0 | 399 |
| `reloadOnAccept` | `unsigned` | `m_nReloadOnAccept` |  |  | `Read`<br>0x140358ff0 | 401 |
| `reloadOnComplete` | `unsigned` | `m_nReloadOnComplete` |  |  | `Read`<br>0x140358ff0 | 402 |
| `officerNpcKind` | `int` | `m_nOfficerNpcKind` |  |  | `Read`<br>0x1403592f0 | 435 |
| `symbol` | `CStringA` | `m_strSymbol` |  |  | `Read`<br>0x1403592f0 | 436 |
| `isExped` | `int` | `m_nIsExped` |  |  | `Read`<br>0x1403592f0 | 437 |
| `requireQuest` | `unsigned` | `m_nRequireQuest` |  |  | `Read`<br>0x140359460 | 457 |
| `requireLv` | `unsigned`<br>`short` | `m_nRequireLv` |  |  | `Read`<br>0x140359460 | 458 |
| `limitNpcScriptTag` | `CStringA` | `m_strLimitNpcScriptTag` |  |  | `Read`<br>0x140359460 | 459 |
