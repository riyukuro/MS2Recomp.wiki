# XML unit triggeractioncli

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `(path passed in)` |
| Source unit | `src/ms2/client/ms2/triggeractioncli.cpp` |
| Loader | no single loader; readers: `vfunc_2` (0x140de5010), `Create`<br>(0x140de5690), `vfunc_2` (0x140de5aa0), `Load` (0x140de9490),<br>`AddTransition` (0x140dea630) |
| Category | client |
| Attributes | 8 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `transition`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `name` | `CStringW` | `m_strName` |  |  | `vfunc_2`<br>0x140de5010 | 225 |
| `arg{0}` | `CStringW` | `str` |  |  | `vfunc_2`<br>0x140de5010 | 230 |
| `name` | `CStringW` | `strName` |  |  | `Create`<br>0x140de5690 | 269 |
| `arg{0}` | `CStringW` | `str` |  |  | `vfunc_2`<br>0x140de5aa0 | 349 |
| `name` | `CStringW` | `m_strName` |  |  | `Load` 0x140de9490 | 1054 |
| `posX` | `int` | `m_nPosX` |  |  | `Load` 0x140de9490 | 1055 |
| `posY` | `int` | `m_nPosY` |  |  | `Load` 0x140de9490 | 1056 |

## Element `transition`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `state` | `CStringW` | `strState` |  |  | `AddTransition`<br>0x140dea630 | 1283 |
