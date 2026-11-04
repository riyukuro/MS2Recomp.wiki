# XML table `itemName.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `itemName.xml` |
| Source unit | `src/ms2/commonfiles/blackmarketitemoption.cpp, src/ms2/`<br>`commonfiles/itemdatatable.cpp` |
| Loader | `LoadItemNames` (0x1401bd470) in `src/ms2/commonfiles/`<br>`blackmarketitemoption.cpp`; `LoadItemNameIds` (0x1405594b0) in<br>`src/ms2/commonfiles/itemdatatable.cpp` |
| Category | common |
| Attributes | 7 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `key`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |
| `feature` | `CStringW` | `strFeatureA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1058 |
| `feature` | `CStringW` | `strFeatureB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1059 |
| `locale` | `CStringW` | `strLocaleA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1070 |
| `locale` | `CStringW` | `strLocaleB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1071 |
| `id` | `unsigned`<br>`int` | `nId` |  |  | `LoadItemNameIds`<br>0x1405594b0 | 942 |

## Element `key`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `int` | `nId` |  |  | `LoadItemNames`<br>0x1401bd470 | 426 |
