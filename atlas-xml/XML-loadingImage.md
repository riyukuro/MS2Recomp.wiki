# XML table `loadingImage.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `loadingImage.xml` |
| Source unit | `src/ms2/client/ms2/loadingimagetable.cpp` |
| Loader | `Load` (0x140d44590) in `src/ms2/client/ms2/`<br>`loadingimagetable.cpp` |
| Category | client |
| Attributes | 7 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > image`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `code` | `unsigned`<br>`int` | `m_nCode` |  |  | `Load`<br>0x140d44100 | 104 |
| `startTime` | `CMsTime` | `m_startTime` |  |  | `Load`<br>0x140d44100 | 105 |
| `endTime` | `__int64` | `m_endTime` |  |  | `Load`<br>0x140d44100 | 106 |
| `bgLoading` | `CString` | `strBg` |  |  | `Load`<br>0x140d44100 | 109 |
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |

## Element `ms2 > image`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `movieFileName` | `CString` | `strMovie` |  |  | `Load`<br>0x140d44590 | 196 |
| `playOneTime` | `int` | `spMovie.get` |  |  | `Load`<br>0x140d44590 | 219 |
