# XML table `defaultItems.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `defaultItems.xml` |
| Source unit | `src/ms2/commonfiles/itemdefaultdata.cpp` |
| Loader | `Load` (0x140583fa0) in `src/ms2/commonfiles/itemdefaultdata.cpp` |
| Category | common |
| Attributes | 9 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `environment`
- `ms2 > item`
- `ms2 > key`
- `ms2 > key > slot > item`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |

## Element `environment`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `feature` | `CStringW` | `strFeature` |  |  | `FUN_14028f8d0`<br>0x14028f8d0 | 1070 |
| `locale` | `CString` | `strLocale` |  |  | `FUN_14028f8d0`<br>0x14028f8d0 | 1071 |

## Element `ms2 > item`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `unsigned int` | `nId` |  |  | `LoadItemDataFile`<br>0x140558260 | 762 |

## Element `ms2 > key`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `jobCode` | `int` | `nJobCode` |  |  | `Load` 0x140583fa0 | 101 |

## Element `ms2 > key > slot > item`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `visible` | `bool` | `bVisible` |  |  | `Load` 0x140583fa0 | 117 |
| `base` | `bool` | `bBase` |  |  | `Load` 0x140583fa0 | 119 |
| `saleTag` | `int` | `nSaleTag` |  |  | `Load` 0x140583fa0 | 121 |
| `select` | `bool` | `bSelect` |  |  | `Load` 0x140583fa0 | 123 |
