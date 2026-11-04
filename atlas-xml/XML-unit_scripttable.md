# XML unit scripttable

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `(path passed in)` |
| Source unit | `src/ms2/client/ms2/scripttable.cpp` |
| Loader | no single loader; readers: `Load` (0x141020ce0) |
| Category | client |
| Attributes | 2 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > key`

## Element `ms2 > key`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `unsigned`<br>`__int64` | `nId` |  |  | `Load`<br>0x141020ce0 | 87 |
| `name` | `CStringW` | `strName` |  |  | `Load`<br>0x141020ce0 | 88 |
