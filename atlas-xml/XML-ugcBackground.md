# XML table `ugcBackground.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `ugcBackground.xml` |
| Source unit | `src/ms2/client/ms2/ugchomebgdata.cpp` |
| Loader | `LoadBg` (0x140b684a0) in `src/ms2/client/ms2/ugchomebgdata.cpp` |
| Category | client |
| Attributes | 10 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > key`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `unsigned` | `nId` |  |  | `LoadBg`<br>0x140b684a0 | 192 |
| `path` | `CString` | `strPath` |  |  | `LoadBg`<br>0x140b684a0 | 194 |
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |
| `feature` | `CStringW` | `strFeatureA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1058 |
| `feature` | `CStringW` | `strFeatureB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1059 |
| `locale` | `CStringW` | `strLocaleA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1070 |
| `locale` | `CStringW` | `strLocaleB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1071 |

## Element `ms2 > key`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `CString` | `strId` |  |  | `FUN_141813f10`<br>0x141813f10 | 1064 |
| `name` | `CStringW` | `strText` |  |  | `FUN_141813f10`<br>0x141813f10 | 1065 |
| `id` | `int` | `nId` |  |  | `FUN_141814310`<br>0x141814310 | 1100 |
