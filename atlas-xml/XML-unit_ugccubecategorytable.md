# XML unit ugccubecategorytable

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `(path passed in)` |
| Source unit | `src/ms2/commonfiles/ugccubecategorytable.cpp` |
| Loader | no single loader; readers: `ReadTab` (0x140887530), `LoadMenus`<br>(0x140886af0) |
| Category | common |
| Attributes | 9 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > menus > menu`
- `ms2 > sort > sort`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `name` | `int` | `nName` |  |  | `ReadTab`<br>0x140887530 | 351 |
| `delegator` | `int` | `m_nDelegator` |  |  | `ReadTab`<br>0x140887530 | 352 |
| `category` | `int` | `m_nCategory` |  |  | `ReadTab`<br>0x140887530 | 353 |

## Element `ms2 > menus > menu`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `name` | `int` | `nName` |  |  | `LoadMenus`<br>0x140886af0 | 240 |
| `category` | `int` | `nCategory` |  |  | `LoadMenus`<br>0x140886af0 | 242 |
| `filter` | `int` | `nFilter` |  |  | `LoadMenus`<br>0x140886af0 | 244 |
| `delegator` | `int` | `nDelegator` |  |  | `LoadMenus`<br>0x140886af0 | 246 |

## Element `ms2 > sort > sort`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `name` | `int` | `nName` |  |  | `LoadMenus` 0x140886af0 | 261 |
| `order` | `int` | `nOrder` |  |  | `LoadMenus` 0x140886af0 | 263 |
