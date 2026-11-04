# XML table `AutoActionPricePackage.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `AutoActionPricePackage.xml` |
| Source unit | `src/ms2/client/ms2/smartpushtable.cpp` |
| Loader | `LoadPackages` (0x140810d30) in `src/ms2/client/ms2/`<br>`smartpushtable.cpp` |
| Category | client |
| Attributes | 5 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > package`

## Element `ms2 > package`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `content` | `CStringW` | `m_strContent` |  |  | `LoadPackages`<br>0x140810d30 | 166 |
| `id` | `int` | `m_nId` |  |  | `LoadPackages`<br>0x140810d30 | 167 |
| `duration` | `unsigned` | `m_nDuration` |  |  | `LoadPackages`<br>0x140810d30 | 168 |
| `merat` | `__int64` | `m_nMerat` |  |  | `LoadPackages`<br>0x140810d30 | 169 |
| `meso` | `__int64` | `m_nMeso` |  |  | `LoadPackages`<br>0x140810d30 | 170 |
