# XML table `petExp.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `petExp.xml` |
| Source unit | `src/ms2/commonfiles/exptable.cpp` |
| Loader | `LoadPetExp` (0x140352e90) in `src/ms2/commonfiles/exptable.cpp` |
| Category | common |
| Attributes | 7 (0 partial) |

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
| `normal` | `int` | `nLevel` |  |  | `LoadPetExp`<br>0x140352e90 | 316 |
| `rare` | `int` | `nLevel` |  |  | `LoadPetExp`<br>0x140352e90 | 318 |
| `elite` | `int` | `nLevel` |  |  | `LoadPetExp`<br>0x140352e90 | 320 |
| `excellent` | `int` | `nLevel` |  |  | `LoadPetExp`<br>0x140352e90 | 322 |
| `legendary` | `int` | `nLevel` |  |  | `LoadPetExp`<br>0x140352e90 | 324 |
| `artifact` | `int` | `nLevel` |  |  | `LoadPetExp`<br>0x140352e90 | 326 |
