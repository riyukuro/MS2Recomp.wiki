# XML unit itemoptiondata_2

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `(path passed in)` |
| Source unit | `src/ms2/commonfiles/itemoptiondata_2.cpp` |
| Loader | no single loader; readers: `FUN_1405d2590` (0x1405d2590), `Load`<br>(0x1405d3d00) |
| Category | common |
| Attributes | 9 (0 partial) |

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `name` | `CString` | `strName` |  |  | `FUN_1405d2590`<br>0x1405d2590 | 1381 |
| `weight` | `unsigned`<br>`int` | `m_nWeight` |  |  | `FUN_1405d2590`<br>0x1405d2590 | 1382 |
| `statID` | `unsigned`<br>`int` | `m_nStatId` |  |  | `FUN_1405d2590`<br>0x1405d2590 | 1383 |
| `code` | `unsigned`<br>`int` | `m_nCode` |  |  | `Load`<br>0x1405d3d00 | 1739 |
| `probVer` | `unsigned`<br>`int` | `m_nProbVer` |  |  | `Load`<br>0x1405d3d00 | 1742 |
| `statGroup` | `ItemOptionStatGroup` | `m_eStatGroup` |  | `ItemOptionStatGroup`<br>(values not<br>recovered) | `Load`<br>0x1405d3d00 | 1743 |
| `levelGroupID` | `int` | `m_nLevelGroupId` |  |  | `Load`<br>0x1405d3d00 | 1744 |
| `pickCount` | `unsigned`<br>`int` | `m_nPickCount` |  |  | `Load`<br>0x1405d3d00 | 1745 |
| `isRarePickOne` | `bool` | `m_bRarePickOne` |  |  | `Load`<br>0x1405d3d00 | 1746 |
