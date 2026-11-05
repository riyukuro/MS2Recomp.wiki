# XML table `ugcHousingLight.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `ugcHousingLight.xml` |
| Source unit | `src/ms2/client/ms2/ugchomebgdata.cpp` |
| Loader | `LoadLight` (0x140b68810) in `src/ms2/client/ms2/`<br>`ugchomebgdata.cpp` |
| Category | client |
| Attributes | 6 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > key`
- `ms2 > list`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |

## Element `ms2 > key`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `CString` | `strId` |  |  | `FUN_141813f10`<br>0x141813f10 | 1064 |
| `name` | `CStringW` | `strText` |  |  | `FUN_141813f10`<br>0x141813f10 | 1065 |
| `id` | `int` | `nId` |  |  | `FUN_141814310`<br>0x141814310 | 1100 |

## Element `ms2 > list`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `unsigned` | `nId` |  |  | `LoadLight`<br>0x140b68810 | 214 |
| `ambientcolor` | `NiPoint3` | `color` |  |  | `LoadLight`<br>0x140b68810 | 216 |
