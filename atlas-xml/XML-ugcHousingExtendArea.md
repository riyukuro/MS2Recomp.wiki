# XML table `ugcHousingExtendArea.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `ugcHousingExtendArea.xml` |
| Source unit | `src/ms2/commonfiles/masteryinteriortable.cpp` |
| Loader | `LoadArea` (0x1406626f0) in `src/ms2/commonfiles/`<br>`masteryinteriortable.cpp` |
| Category | common |
| Attributes | 3 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > v`

## Element `ms2 > v`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `area` | `int` | `m_nArea` |  |  | `LoadArea`<br>0x1406626f0 | 200 |
| `price` | `__int64` | `m_nPrice` |  |  | `LoadArea`<br>0x1406626f0 | 201 |
| `value` | `CStringA` | `strValue` | `(empty)` |  | `LoadArea`<br>0x1406626f0 | 202 |
