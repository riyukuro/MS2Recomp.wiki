# XML unit gameobjecteffectnifctx

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `(path passed in)` |
| Source unit | `src/ms2/client/ms2/gameobjecteffectnifctx.cpp` |
| Loader | no single loader; readers: `LoadXml` (0x140474740) |
| Category | client |
| Attributes | 5 (0 partial) |

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `gameOID` | `unsigned` | `m_nGameOID` |  |  | `LoadXml`<br>0x140474740 | 48 |
| `nifPath` | `CString` | `m_strNifPath` |  |  | `LoadXml`<br>0x140474740 | 49 |
| `isOutline` | `bool` | `m_bOutline` |  |  | `LoadXml`<br>0x140474740 | 50 |
| `scale` | `float` | `m_fScale` |  |  | `LoadXml`<br>0x140474740 | 51 |
| `rotateZ` | `float` | `m_fRotateZ` |  |  | `LoadXml`<br>0x140474740 | 52 |
