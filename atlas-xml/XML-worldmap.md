# XML table `worldmap.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `worldmap.xml` |
| Source unit | `src/ms2/guess/worldmapmanager.cpp` |
| Loader | `LoadWorldMapNames` (0x141b96f10) in `src/ms2/guess/`<br>`worldmapmanager.cpp` |
| Category | guess |
| Attributes | 2 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > xml`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |

## Element `ms2 > xml`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `name` | `CString` | `strName` |  |  | `LoadWorldMapNames`<br>0x141b96f10 | 640 |
