# XML table `gameRankingCategory.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `gameRankingCategory.xml` |
| Source unit | `src/ms2/client/ms2/uigamerankingdialog.cpp` |
| Loader | `LoadGameRankingCategory` (0x140e2e1d0) in `src/ms2/client/`<br>`ms2/uigamerankingdialog.cpp` |
| Category | client |
| Attributes | 8 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > gameRankingCategory`
- `ms2 > key`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |

## Element `ms2 > gameRankingCategory`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `feature` | `CStringW` | `strFeature` |  |  | `LoadGameRankingCategory`<br>0x140e2e1d0 | 521 |
| `categoryid` | `int` | `m_nId` |  |  | `LoadGameRankingCategory`<br>0x140e2e1d0 | 525 |
| `type` | `int` | `m_nType` |  |  | `LoadGameRankingCategory`<br>0x140e2e1d0 | 526 |
| `url` | `CString` | `m_strUrl` |  |  | `LoadGameRankingCategory`<br>0x140e2e1d0 | 527 |

## Element `ms2 > key`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `CString` | `strId` |  |  | `FUN_141813f10`<br>0x141813f10 | 1069 |
| `name` | `CStringW` | `strText` |  |  | `FUN_141813f10`<br>0x141813f10 | 1070 |
| `id` | `int` | `nId` |  |  | `FUN_141814310`<br>0x141814310 | 1105 |
