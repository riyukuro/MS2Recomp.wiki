# XML table `DropIcon.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `DropIcon.xml` |
| Source unit | `src/ms2/client/ms2/dropitemdata.cpp` |
| Loader | `Get` (0x1411929e0) in `src/ms2/client/ms2/dropitemdata.cpp` |
| Category | client |
| Attributes | 3 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > dropitem`

## Element `ms2 > dropitem`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `int` | `nRowId` |  |  | `Get`<br>0x1411929e0 | 80 |
| `shadowscale` | `float` | `m_shadow.m_fScale` |  |  | `Get`<br>0x1411929e0 | 82 |
| `shadowbias` | `float` | `m_shadow.m_fBias` |  |  | `Get`<br>0x1411929e0 | 83 |
