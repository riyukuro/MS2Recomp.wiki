# XML table `ObjectData.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `ObjectData.xml` |
| Source unit | `src/ms2/commonfiles/objectdatatable.cpp` |
| Loader | `Load` (0x14070c590) in `src/ms2/commonfiles/objectdatatable.cpp` |
| Category | common |
| Attributes | 3 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `display`

## Element `display`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `int` | `nId` |  |  | `LoadDisplays`<br>0x14070c800 | 103 |
| `actionkey` | `CString` | `m_strActionKey` | `(empty)` |  | `LoadDisplays`<br>0x14070c800 | 104 |
| `ui` | `CString` | `m_strUi` | `(empty)` |  | `LoadDisplays`<br>0x14070c800 | 105 |
