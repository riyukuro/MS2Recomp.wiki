# XML table `smartPush.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `smartPush.xml` |
| Source unit | `src/ms2/client/ms2/smartpushtable.cpp` |
| Loader | `Load` (0x140810730) in `src/ms2/client/ms2/smartpushtable.cpp` |
| Category | client |
| Attributes | 12 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > package`
- `ms2 > push`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |

## Element `ms2 > package`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `content` | `CStringW` | `m_strContent` |  |  | `LoadPackages`<br>0x140810d30 | 166 |
| `id` | `int` | `m_nId` |  |  | `LoadPackages`<br>0x140810d30 | 167 |
| `duration` | `unsigned` | `m_nDuration` |  |  | `LoadPackages`<br>0x140810d30 | 168 |
| `merat` | `__int64` | `m_nMerat` |  |  | `LoadPackages`<br>0x140810d30 | 169 |
| `meso` | `__int64` | `m_nMeso` |  |  | `LoadPackages`<br>0x140810d30 | 170 |

## Element `ms2 > push`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `int` | `m_nId` |  |  | `Load`<br>0x140810730 | 121 |
| `content` | `CStringW` | `m_strContent` |  |  | `Load`<br>0x140810730 | 122 |
| `actionValue` | `unsigned` | `m_nActionValue` |  |  | `Load`<br>0x140810730 | 124 |
| `requireMerat` | `__int64` | `m_nRequireMerat` |  |  | `Load`<br>0x140810730 | 125 |
| `imgPath` | `CStringA` | `m_strImgPath` |  |  | `Load`<br>0x140810730 | 126 |
| `requireItem` | `CString` | `strItem` |  |  | `Load`<br>0x140810730 | 128 |
