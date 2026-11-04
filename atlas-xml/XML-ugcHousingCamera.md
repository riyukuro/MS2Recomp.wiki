# XML table `ugcHousingCamera.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `ugcHousingCamera.xml` |
| Source unit | `src/ms2/client/ms2/ugchomebgdata.cpp` |
| Loader | `LoadCamera` (0x140b68b20) in `src/ms2/client/ms2/`<br>`ugchomebgdata.cpp` |
| Category | client |
| Attributes | 7 (0 partial) |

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
| `id` | `CString` | `strId` |  |  | `FUN_141813f10`<br>0x141813f10 | 1069 |
| `name` | `CStringW` | `strText` |  |  | `FUN_141813f10`<br>0x141813f10 | 1070 |
| `id` | `int` | `nId` |  |  | `FUN_141814310`<br>0x141814310 | 1105 |

## Element `ms2 > list`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `unsigned` | `nId` |  |  | `LoadCamera`<br>0x140b68b20 | 237 |
| `offset` | `NiPoint3` | `offset` |  |  | `LoadCamera`<br>0x140b68b20 | 239 |
| `upAxis` | `NiPoint3` | `upAxis` |  |  | `LoadCamera`<br>0x140b68b20 | 241 |
