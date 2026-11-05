# XML unit uiarcademaindialog

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `(path passed in)` |
| Source unit | `src/ms2/client/ms2/uiarcademaindialog.cpp` |
| Loader | no single loader; readers: `FUN_140ef80f0` (0x140ef80f0) |
| Category | client |
| Attributes | 4 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `arcade`
- `arcade > info`

## Element `arcade`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `int` | `nId` |  |  | `FUN_140ef80f0`<br>0x140ef80f0 | 639 |

## Element `arcade > info`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `name` | `CStringW` | `strName` |  |  | `FUN_140ef80f0`<br>0x140ef80f0 | 647 |
| `score` | `int` | `nScore` |  |  | `FUN_140ef80f0`<br>0x140ef80f0 | 648 |
| `rank` | `int` | `nRank` |  |  | `FUN_140ef80f0`<br>0x140ef80f0 | 649 |
