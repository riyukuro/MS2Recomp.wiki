# XML table `ugcCubeDefaultCategory.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `ugcCubeDefaultCategory.xml` |
| Source unit | `src/ms2/commonfiles/ugccubecategorytable.cpp` |
| Loader | `LoadInteriors` (0x140886fc0) in `src/ms2/commonfiles/`<br>`ugccubecategorytable.cpp` |
| Category | common |
| Attributes | 4 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > list`

## Element `ms2 > list`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `categoryIndex` | `int` | `nCategory` |  |  | `LoadInteriors`<br>0x140886fc0 | 298 |
| `requireHousingLevel` | `unsigned`<br>`short` | `m_nRequireLevel` |  |  | `LoadInteriors`<br>0x140886fc0 | 299 |
| `housingBonusCount` | `int` | `m_nBonusCount` |  |  | `LoadInteriors`<br>0x140886fc0 | 300 |
| `housingBonusPoint` | `int` | `m_nBonusPoint` |  |  | `LoadInteriors`<br>0x140886fc0 | 301 |
