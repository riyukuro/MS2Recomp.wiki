# XML table `UGCMapSetItem.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `UGCMapSetItem.xml` |
| Source unit | `src/ms2/commonfiles/ugcmapsetiteminfo.cpp` |
| Loader | `LoadUGCMapSetItem` (0x140b9e100) in `src/ms2/commonfiles/`<br>`ugcmapsetiteminfo.cpp` |
| Category | common |
| Attributes | 8 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > UGCMapSetItem`

## Element `ms2 > UGCMapSetItem`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `group` | `int` | `m_nGroup` |  |  | `LoadUGCMapSetItem`<br>0x140b9e100 | 146 |
| `itemID` | `CString` | `strItemId` | `(empty)` |  | `LoadUGCMapSetItem`<br>0x140b9e100 | 148 |
| `itemCount` | `CString` | `strItemCount` | `(empty)` |  | `LoadUGCMapSetItem`<br>0x140b9e100 | 151 |
| `minCount` | `unsigned` | `m_nMinCount` |  |  | `LoadUGCMapSetItem`<br>0x140b9e100 | 158 |
| `aniIdle` | `CString` | `strAniIdle` | `(empty)` |  | `LoadUGCMapSetItem`<br>0x140b9e100 | 160 |
| `aniWork` | `CString` | `strAniWork` | `(empty)` |  | `LoadUGCMapSetItem`<br>0x140b9e100 | 168 |
| `effect` | `CString` | `strEffect` | `(empty)` |  | `LoadUGCMapSetItem`<br>0x140b9e100 | 176 |
| `effectNode` | `CString` | `strEffectNode` | `(empty)` |  | `LoadUGCMapSetItem`<br>0x140b9e100 | 179 |
