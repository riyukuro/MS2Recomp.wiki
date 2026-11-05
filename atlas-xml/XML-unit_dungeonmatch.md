# XML unit dungeonmatch

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `(path passed in)` |
| Source unit | `src/ms2/commonfiles/dungeonmatch.cpp` |
| Loader | no single loader; readers: `Load` (0x140314350) |
| Category | common |
| Attributes | 8 (0 partial) |

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `gender` | `int` | `gender` |  |  | `Load`<br>0x140314350 | 38 |
| `sequence` | `CString` | `sequence` |  |  | `Load`<br>0x140314350 | 39 |
| `targetnode` | `CString` | `targetnode` |  |  | `Load`<br>0x140314350 | 40 |
| `worldmode` | `bool` | `worldmode` |  |  | `Load`<br>0x140314350 | 41 |
| `worldlerp` | `bool` | `worldlerp` |  |  | `Load`<br>0x140314350 | 42 |
| `step` | `float` | `step` |  |  | `Load`<br>0x140314350 | 43 |
| `rotation` | `efd::Point3` | `rotation` |  |  | `Load`<br>0x140314350 | 44 |
| `translation` | `efd::Point3` | `translation` |  |  | `Load`<br>0x140314350 | 45 |
