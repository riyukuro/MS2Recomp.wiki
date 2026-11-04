# XML unit npcshopdata

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `(path passed in)` |
| Source unit | `src/ms2/commonfiles/npcshopdata.cpp` |
| Loader | no single loader; readers: `Read` (0x1406e2600), `?`, `FUN_1406e4fa0`<br>(0x1406e4fa0) |
| Category | common |
| Attributes | 12 (4 partial) |

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `resetType` | `eShopResetType` | `eResetType` |  | `eShopResetType`<br>(values not<br>recovered) | `Read`<br>0x1406e2600 | 1486 |
| `startDate` | `?` | `tmStart` |  |  | `?` | 1587 |
| `endDate` | `?` | `tmEnd` |  |  | `?` | 1588 |
| `partTime` | `?` | `strPartTime` |  |  | `?` | 1593 |
| `dayOfWeek` | `?` | `strDays` |  |  | `?` | 1597 |
| `onlyVisibleInPeriod` | `bool` | `bOnlyVisibleInPeriod` |  |  | `?` | 1606 |
| `id` | `int` | `m_nItemId` |  |  | `FUN_1406e4fa0`<br>0x1406e4fa0 | 2103 |
| `weight` | `int` | `m_nWeight` |  |  | `FUN_1406e4fa0`<br>0x1406e4fa0 | 2106 |
| `saleTag` | `int` | `m_nSaleTag` |  |  | `FUN_1406e4fa0`<br>0x1406e4fa0 | 2107 |
| `requireLevel` | `unsigned`<br>`short` | `m_nRequireLevel` |  |  | `FUN_1406e4fa0`<br>0x1406e4fa0 | 2108 |
| `achieveID` | `unsigned` | `m_nAchieveId` |  |  | `FUN_1406e4fa0`<br>0x1406e4fa0 | 2109 |
| `achieveGrade` | `int` | `m_nAchieveGrade` |  |  | `FUN_1406e4fa0`<br>0x1406e4fa0 | 2110 |

> 4 attribute(s) on this page have an unresolved C++ type (`?`). They are still listed with their XML name and output field.
