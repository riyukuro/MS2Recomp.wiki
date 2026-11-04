# XML unit decoeditservice

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `(path passed in)` |
| Source unit | `src/ms2/client/ms2/decoeditservice.cpp` |
| Loader | no single loader; readers: `LoadXml` (0x14116fef0) |
| Category | client |
| Attributes | 2 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > layer`

## Element `ms2 > layer`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `name` | `CString` | `strName` |  |  | `LoadXml`<br>0x14116fef0 | 306 |
| `asset` | `CString` | `strAsset` |  |  | `LoadXml`<br>0x14116fef0 | 307 |
