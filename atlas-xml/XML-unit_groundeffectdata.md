# XML unit groundeffectdata

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `(path passed in)` |
| Source unit | `src/ms2/client/ms2/groundeffectdata.cpp` |
| Loader | no single loader; readers: `Load` (0x141377760) |
| Category | client |
| Attributes | 1 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > action > effects > effect`

## Element `ms2 > action > effects > effect`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `percent` | `int` | `nPercent` |  |  | `Load` 0x141377760 | 218 |
