# XML unit stringtable

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `(path passed in)` |
| Source unit | `src/ms2/client/ms2/stringtable.cpp` |
| Loader | no single loader; readers: `LoadDescEntries` (0x141815a20),<br>`FUN_141815b30` (0x141815b30), `FUN_141814a20` (0x141814a20) |
| Category | client |
| Attributes | 4 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `key`
- `ms2 > key`

## Element `key`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `int` | `nId` |  |  | `LoadDescEntries`<br>0x141815a20 | 1317 |
| `id` | `int` | `nId` |  |  | `FUN_141815b30`<br>0x141815b30 | 1331 |
| `level` | `int` | `nLevel` |  |  | `FUN_141815b30`<br>0x141815b30 | 1333 |

## Element `ms2 > key`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `int` | `nId` |  |  | `FUN_141814a20`<br>0x141814a20 | 1168 |
