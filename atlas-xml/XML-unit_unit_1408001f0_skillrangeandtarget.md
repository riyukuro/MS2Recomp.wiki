# XML unit unit_1408001f0_skillrangeandtarget

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `(path passed in)` |
| Source unit | `src/ms2/unnamed/unit_1408001f0_skillrangeandtarget.cpp` |
| Loader | no single loader; readers: `Load` (0x1408003b0), `LoadElement`<br>(0x140800b50) |
| Category | unnamed |
| Attributes | 21 (0 partial) |

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `rangeType` | `CString` | `m_str` |  |  | `Load`<br>0x1408003b0 | 69 |
| `distance` | `float` | `m_f10` |  |  | `Load`<br>0x1408003b0 | 78 |
| `height` | `float` | `m_f14` |  |  | `Load`<br>0x1408003b0 | 79 |
| `width` | `float` | `m_f18` |  |  | `Load`<br>0x1408003b0 | 80 |
| `endWidth` | `float` | `m_f1c` |  |  | `Load`<br>0x1408003b0 | 81 |
| `rangeAdd` | `efd::Point3` | `m_pt20` |  |  | `Load`<br>0x1408003b0 | 82 |
| `rangeOffset` | `efd::Point3` | `m_pt2c` |  |  | `Load`<br>0x1408003b0 | 83 |
| `rangeZRotateDegree` | `float` | `m_f38` |  |  | `Load`<br>0x1408003b0 | 84 |
| `includeCaster` | `int` | `m_n40` |  |  | `LoadElement`<br>0x140800b50 | 157 |
| `applyTarget` | `int` | `m_n44` |  |  | `LoadElement`<br>0x140800b50 | 158 |
| `castTarget` | `int` | `m_n48` |  |  | `LoadElement`<br>0x140800b50 | 159 |
| `targetSelectType` | `int` | `m_n5c` |  |  | `LoadElement`<br>0x140800b50 | 160 |
| `targetHasBuffID` | `int` | `m_n4c` |  |  | `LoadElement`<br>0x140800b50 | 163 |
| `targetHasBuffOverlapCount` | `int` | `m_n50` |  |  | `LoadElement`<br>0x140800b50 | 164 |
| `targetHasNotBuffID` | `int` | `m_n54` |  |  | `LoadElement`<br>0x140800b50 | 165 |
| `targetHasBuffOwner` | `int` | `m_n58` |  |  | `LoadElement`<br>0x140800b50 | 166 |
| `targetSelectParty` | `__int64` | `m_n60` |  |  | `LoadElement`<br>0x140800b50 | 167 |
| `targetSelectGuild` | `int` | `m_n64` |  |  | `LoadElement`<br>0x140800b50 | 168 |
| `targetStatCompare` | `__int64` | `m_n68` |  |  | `LoadElement`<br>0x140800b50 | 170 |
| `targetStatCompareFunction` | `int` | `m_n6c` |  |  | `LoadElement`<br>0x140800b50 | 171 |
| `applyTargetIgnoreNpcRanks` | `ATL::`<br>`CAtlArray<`<br>`unsigned>` | `arrRank` |  |  | `LoadElement`<br>0x140800b50 | 173 |
