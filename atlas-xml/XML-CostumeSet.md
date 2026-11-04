# XML table `CostumeSet.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `CostumeSet.xml` |
| Source unit | `src/ms2/unnamed/unit_140535bc0_costumesettable.cpp` |
| Loader | `LoadXml` (0x1405361e0) in `src/ms2/unnamed/`<br>`unit_140535bc0_costumesettable.cpp` |
| Category | unnamed |
| Attributes | 7 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `environment`
- `ms2 > costumeSet`
- `ms2 > costumeSet > set`
- `ms2 > item`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |

## Element `environment`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `feature` | `CStringW` | `strFeature` |  |  | `FUN_14028f8d0`<br>0x14028f8d0 | 1070 |
| `locale` | `CString` | `strLocale` |  |  | `FUN_14028f8d0`<br>0x14028f8d0 | 1071 |

## Element `ms2 > costumeSet`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `unsigned` | `nSetId` |  |  | `LoadXml` 0x1405361e0 | 190 |

## Element `ms2 > costumeSet > set`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `gender` | `int` | `nGender` |  |  | `LoadXml`<br>0x1405361e0 | 196 |
| `transparencySlots` | `CString` | `strSlots` |  |  | `LoadXml`<br>0x1405361e0 | 201 |

## Element `ms2 > item`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `unsigned int` | `nId` |  |  | `LoadItemDataFile`<br>0x140558260 | 762 |
