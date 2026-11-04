# XML table `commonExpTable.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `commonExpTable.xml` |
| Source unit | `src/ms2/commonfiles/exptable.cpp` |
| Loader | `LoadCommonExp` (0x140352ba0) in `src/ms2/commonfiles/`<br>`exptable.cpp` |
| Category | common |
| Attributes | 3 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > exp`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |

## Element `ms2 > exp`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `expTableID` | `int` | `nTableId` |  |  | `LoadCommonExp`<br>0x140352ba0 | 286 |
| `tableType` | `CStringA` | `strTableType` | `(empty)` |  | `LoadCommonExp`<br>0x140352ba0 | 287 |
