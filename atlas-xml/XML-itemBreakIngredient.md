# XML table `itemBreakIngredient.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `itemBreakIngredient.xml` |
| Source unit | `src/ms2/commonfiles/item.cpp` |
| Loader | `LoadBreakItems` (0x14052e010) in `src/ms2/commonfiles/item.cpp` |
| Category | common |
| Attributes | 2 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > item`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |

## Element `ms2 > item`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `ItemID` | `unsigned` | `nItemId` |  |  | `LoadBreakItems`<br>0x14052e010 | 2937 |
