# XML unit itemdatatable

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `(path passed in)` |
| Source unit | `src/ms2/commonfiles/itemdatatable.cpp` |
| Loader | no single loader; readers: `LoadModelFile` (0x14055f970),<br>`LoadItemFile` (0x140558060) |
| Category | common |
| Attributes | 2 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > ItemModel`
- `ms2 > item`

## Element `ms2 > ItemModel`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `unsigned int` | `nId` |  |  | `LoadModelFile`<br>0x14055f970 | 1588 |

## Element `ms2 > item`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `unsigned int` | `nId` |  |  | `LoadItemFile`<br>0x140558060 | 732 |
