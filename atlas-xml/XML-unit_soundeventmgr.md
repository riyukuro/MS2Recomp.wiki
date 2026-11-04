# XML unit soundeventmgr

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `(path passed in)` |
| Source unit | `src/ms2/client/ms2/soundeventmgr.cpp` |
| Loader | no single loader; readers: `vfunc_1` (0x141775af0), `FUN_141776330` (0x141776330),<br>`FUN_1417764c0` (0x1417764c0) |
| Category | client |
| Attributes | 12 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `attachInfo`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `event` | `CStringW` | `m_strEvent` |  |  | `vfunc_1`<br>0x141775af0 | 286 |
| `group` | `CString` | `m_strGroup` |  |  | `vfunc_1`<br>0x141775af0 | 287 |
| `byJob` | `bool` | `m_bByJob` |  |  | `vfunc_1`<br>0x141775af0 | 290 |
| `isSkipMusicConcert` | `bool` | `m_bSkipMusicConcert` |  |  | `vfunc_1`<br>0x141775af0 | 291 |
| `forceHearDistance` | `float` | `m_fViewDistance` |  |  | `vfunc_1`<br>0x141775af0 | 297 |
| `doNotStop` | `bool` | `m_bDoNotStop` |  |  | `vfunc_1`<br>0x141775af0 | 298 |
| `cooltimeID` | `unsigned` | `m_nCooltimeId` |  |  | `vfunc_1`<br>0x141775af0 | 299 |
| `jobEvent` | `CString` | `strList` |  |  | `FUN_141776330`<br>0x141776330 | 411 |
| `byJobStartDelay` | `CString` | `strList` |  |  | `FUN_1417764c0`<br>0x1417764c0 | 430 |

## Element `attachInfo`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `attachToNode` | `bool` | `m_bAttachToNode` |  |  | `vfunc_1`<br>0x141775af0 | 303 |
| `applyNodeTransform` | `bool` | `m_bApplyNodeTransform` |  |  | `vfunc_1`<br>0x141775af0 | 304 |
| `parentNode` | `CString` | `m_strParentNode` |  |  | `vfunc_1`<br>0x141775af0 | 305 |
