# XML unit uimaidrecipelistdialog

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `(path passed in)` |
| Source unit | `src/ms2/client/ms2/uimaidrecipelistdialog.cpp` |
| Loader | no single loader; readers: `FUN_1412e1bd0` (0x1412e1bd0),<br>`FUN_1412dffb0` (0x1412dffb0), `FUN_1412dfc40` (0x1412dfc40) |
| Category | client |
| Attributes | 9 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > category`
- `ms2 > item`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `sn` | `CStringA` | `strSn` |  |  | `FUN_1412e1bd0`<br>0x1412e1bd0 | 1004 |
| `index` | `int` | `m_index` |  |  | `FUN_1412e1bd0`<br>0x1412e1bd0 | 1006 |
| `visible` | `bool` | `m_visible` |  |  | `FUN_1412e1bd0`<br>0x1412e1bd0 | 1007 |
| `category` | `bool` | `m_category` |  |  | `FUN_1412e1bd0`<br>0x1412e1bd0 | 1008 |

## Element `ms2 > category`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `name` | `CStringW` | `strName` |  |  | `FUN_1412dffb0`<br>0x1412dffb0 | 1221 |
| `indexes` | `CString` | `strIndexes` |  |  | `FUN_1412dffb0`<br>0x1412dffb0 | 1224 |
| `colorIndex` | `unsigned` | `nColorIndex` |  |  | `FUN_1412dffb0`<br>0x1412dffb0 | 1227 |
| `stringId` | `int` | `nStringId` |  |  | `FUN_1412dffb0`<br>0x1412dffb0 | 1229 |

## Element `ms2 > item`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `visible` | `bool` | `bVisible` |  |  | `FUN_1412dfc40`<br>0x1412dfc40 | 1151 |
