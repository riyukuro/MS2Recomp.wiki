# XML table `characterCreateSelect.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `characterCreateSelect.xml` |
| Source unit | `src/ms2/client/ms2/uicharactercreateselectdialog.cpp` |
| Loader | `LoadCharacterCreateSelect` (0x140f2ef10) in `src/ms2/client/`<br>`ms2/uicharactercreateselectdialog.cpp` |
| Category | client |
| Attributes | 15 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `group`
- `list`
- `ms2 > key`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `order` | `ATL::`<br>`CAtlArray<`<br>`int>` | `arrOrder` |  |  | `LoadCharacterCreateSelect`<br>0x140f2ef10 | 338 |
| `disableJobCode` | `ATL::`<br>`CAtlArray<`<br>`int>` | `arrDisable` |  |  | `LoadCharacterCreateSelect`<br>0x140f2ef10 | 340 |
| `selectJobCode` | `int` | `nSelectJob` |  |  | `LoadCharacterCreateSelect`<br>0x140f2ef10 | 342 |
| `randomselectJobCode` | `CStringA` | `strRandom` |  |  | `LoadCharacterCreateSelect`<br>0x140f2ef10 | 344 |
| `eventJobCode` | `ATL::`<br>`CAtlArray<`<br>`int>` | `arrEvent` |  |  | `LoadCharacterCreateSelect`<br>0x140f2ef10 | 347 |
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |

## Element `group`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `name` | `CString` | `strType` |  |  | `LoadCharacterCreateSelect`<br>0x140f2ef10 | 272 |
| `locale` | `CStringW` | `strLocale` |  |  | `LoadCharacterCreateSelect`<br>0x140f2ef10 | 282 |

## Element `list`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `feature` | `CStringW` | `strFeature` |  |  | `LoadCharacterCreateSelect`<br>0x140f2ef10 | 300 |
| `jobCode` | `int` | `nJobCode` |  |  | `LoadCharacterCreateSelect`<br>0x140f2ef10 | 318 |
| `movie` | `bool` | `spJob.operator` |  |  | `LoadCharacterCreateSelect`<br>0x140f2ef10 | 327 |
| `descKey` | `int` | `nDescKey` |  |  | `LoadCharacterCreateSelect`<br>0x140f2ef10 | 329 |

## Element `ms2 > key`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `CString` | `strId` |  |  | `FUN_141813f10`<br>0x141813f10 | 1069 |
| `name` | `CStringW` | `strText` |  |  | `FUN_141813f10`<br>0x141813f10 | 1070 |
| `id` | `int` | `nId` |  |  | `FUN_141814310`<br>0x141814310 | 1105 |
