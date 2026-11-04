# XML table `chatCommand.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `chatCommand.xml` |
| Source unit | `src/ms2/client/ms2/usercommandcli.cpp` |
| Loader | `Load` (0x141362920) in `src/ms2/client/ms2/usercommandcli.cpp` |
| Category | client |
| Attributes | 8 (1 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > chatCommand`
- `ms2 > key`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |

## Element `ms2 > chatCommand`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `?` | `stringId` |  |  | `Load`<br>0x141362920 | 744 |
| `function` | `ItemFunction` | `function` |  |  | `Load`<br>0x141362920 | 751 |
| `stringOrder` | `int` | `order` |  |  | `Load`<br>0x141362920 | 759 |
| `stringSuffix` | `CStringW` | `suffix` |  |  | `Load`<br>0x141362920 | 762 |

## Element `ms2 > key`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `CString` | `strId` |  |  | `FUN_141813f10`<br>0x141813f10 | 1069 |
| `name` | `CStringW` | `strText` |  |  | `FUN_141813f10`<br>0x141813f10 | 1070 |
| `id` | `int` | `nId` |  |  | `FUN_141814310`<br>0x141814310 | 1105 |

> 1 attribute(s) on this page have an unresolved C++ type (`?`). They are still listed with their XML name and output field.
