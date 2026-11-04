# XML file pattern `keySetting_{0}.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `keySetting_{0}.xml` |
| Source unit | `src/ms2/client/ms2/keytable.cpp` |
| Loader | `SaveKeySetting` (0x14142f8b0) in `src/ms2/client/ms2/`<br>`keytable.cpp`; `LoadKeySetting` (0x14142fc10) in `src/ms2/`<br>`client/ms2/keytable.cpp` |
| Category | client |
| Attributes | 3 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `environment`
- `ms2 > item`

## Element `environment`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `feature` | `CStringW` | `strFeature` |  |  | `FUN_14028f8d0`<br>0x14028f8d0 | 1070 |
| `locale` | `CString` | `strLocale` |  |  | `FUN_14028f8d0`<br>0x14028f8d0 | 1071 |

## Element `ms2 > item`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `unsigned int` | `nId` |  |  | `LoadItemDataFile`<br>0x140558260 | 762 |
