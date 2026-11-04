# XML unit conditionutil

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `(path passed in)` |
| Source unit | `src/ms2/commonfiles/conditionutil.cpp` |
| Loader | no single loader; readers: `Load` (0x14029ea20) |
| Category | common |
| Attributes | 6 (0 partial) |

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `type` | `CString` | `strType` | `(empty)` |  | `Load`<br>0x14029ea20 | 324 |
| `value` | `__int64` | `m_nGoal` |  |  | `Load`<br>0x14029ea20 | 330 |
| `code` | `CString` | `strCode` |  |  | `Load`<br>0x14029ea20 | 331 |
| `target` | `CString` | `strTarget` |  |  | `Load`<br>0x14029ea20 | 332 |
| `partyCount` | `int` | `m_nPartyCount` |  |  | `Load`<br>0x14029ea20 | 333 |
| `guildPartyCount` | `int` | `m_nGuildPartyCount` |  |  | `Load`<br>0x14029ea20 | 334 |
