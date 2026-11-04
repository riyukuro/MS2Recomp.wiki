# XML unit uialignwidget

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `(path passed in)` |
| Source unit | `src/ms2/gfxui/uialignwidget.cpp` |
| Loader | no single loader; readers: `FUN_1422e6960` (0x1422e6960) |
| Category | other |
| Attributes | 4 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > widget`
- `ms2 > widget > entity`

## Element `ms2 > widget`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `offsetX` | `int` | `nOffsetX` |  |  | `FUN_1422e6960`<br>0x1422e6960 | 164 |
| `offsetY` | `int` | `nOffsetY` |  |  | `FUN_1422e6960`<br>0x1422e6960 | 166 |
| `alignType` | `int` | `nAlignType` |  |  | `FUN_1422e6960`<br>0x1422e6960 | 168 |

## Element `ms2 > widget > entity`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `name` | `CString` | `strName` |  |  | `FUN_1422e6960`<br>0x1422e6960 | 176 |
