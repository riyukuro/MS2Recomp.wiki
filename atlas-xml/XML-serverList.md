# XML table `serverList.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `serverList.xml` |
| Source unit | `src/ms2/client/ms2/serverlisttable.cpp` |
| Loader | `Load` (0x1417517e0) in `src/ms2/client/ms2/serverlisttable.cpp` |
| Category | client |
| Attributes | 2 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > server`

## Element `ms2 > server`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `int` | `m_nId` |  |  | `Load` 0x1417517e0 | 69 |
| `icon` | `CString` | `m_strIcon` | `(empty)` |  | `Load` 0x1417517e0 | 72 |
