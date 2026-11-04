# XML unit nigfxlocalizemanager

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `(path passed in)` |
| Source unit | `src/ms2/gfxui/nigfxlocalizemanager.cpp` |
| Loader | no single loader; readers: `ParseStringXml` (0x1422ebc80) |
| Category | other |
| Attributes | 2 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > key`

## Element `ms2 > key`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `ParseStringXml`<br>0x1422ebc80 | 170 |
| `id` | `CString` | `strKey` |  |  | `ParseStringXml`<br>0x1422ebc80 | 173 |
