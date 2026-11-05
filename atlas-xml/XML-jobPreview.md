# XML table `jobPreview.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `jobPreview.xml` |
| Source unit | `src/ms2/client/ms2/uijobchangedialog.cpp` |
| Loader | `LoadJobPreview` (0x1419db630) in `src/ms2/client/ms2/`<br>`uijobchangedialog.cpp` |
| Category | client |
| Attributes | 4 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > job`
- `ms2 > job > skill`

## Element `ms2 > job`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `code` | `int` | `nJob` |  |  | `LoadJobPreview`<br>0x1419db630 | 221 |
| `difficulty` | `int` | `nDifficulty` |  |  | `LoadJobPreview`<br>0x1419db630 | 222 |

## Element `ms2 > job > skill`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `int` | `nSkill` |  |  | `LoadJobPreview`<br>0x1419db630 | 230 |
| `level` | `int` | `nLevel` |  |  | `LoadJobPreview`<br>0x1419db630 | 231 |
