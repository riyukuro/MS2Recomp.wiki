# XML table `introMovie.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `introMovie.xml` |
| Source unit | `src/ms2/client/ms2/uiintromovie.cpp` |
| Loader | `LoadIntroMovie` (0x141995880) in `src/ms2/client/ms2/`<br>`uiintromovie.cpp` |
| Category | client |
| Attributes | 7 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > introMovie`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |

## Element `ms2 > introMovie`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `feature` | `CStringW` | `strFeature` |  |  | `LoadIntroMovie`<br>0x141995880 | 215 |
| `startDate` | `CMsTime` | `start` |  |  | `LoadIntroMovie`<br>0x141995880 | 219 |
| `endDate` | `CMsTime` | `end` |  |  | `LoadIntroMovie`<br>0x141995880 | 220 |
| `url` | `CString` | `m_strUrl` |  |  | `LoadIntroMovie`<br>0x141995880 | 225 |
| `seekTime` | `CStringW` | `strSeek` |  |  | `LoadIntroMovie`<br>0x141995880 | 227 |
| `endTime` | `float` | `m_fEndTime` |  |  | `LoadIntroMovie`<br>0x141995880 | 230 |
