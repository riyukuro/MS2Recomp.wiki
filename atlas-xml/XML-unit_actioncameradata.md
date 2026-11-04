# XML unit actioncameradata

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `(path passed in)` |
| Source unit | `src/ms2/client/ms2/actioncameradata.cpp` |
| Loader | no single loader; readers: `Load` (0x140943890) |
| Category | client |
| Attributes | 1 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > actionCamera`

## Element `ms2 > actionCamera`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `interpolationTime` | `float` | `m_fInterpolationTime` |  |  | `Load`<br>0x140943890 | 94 |
