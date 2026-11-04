# XML table `gameOptionLocale.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `gameOptionLocale.xml` |
| Source unit | `src/ms2/commonfiles/localepath.cpp` |
| Loader | `LoadGameOptionLocale` (0x14064f390) in `src/ms2/commonfiles/`<br>`localepath.cpp` |
| Category | common |
| Attributes | 4 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > gameoptionlocale`

## Element `ms2 > gameoptionlocale`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `m_strLocale` |  |  | `LoadGameOptionLocale`<br>0x14064f390 | 230 |
| `language` | `CString` | `strLanguage` |  |  | `LoadGameOptionLocale`<br>0x14064f390 | 231 |
| `region` | `CString` | `strRegion` |  |  | `LoadGameOptionLocale`<br>0x14064f390 | 232 |
| `voice` | `CString` | `strVoice` |  |  | `LoadGameOptionLocale`<br>0x14064f390 | 233 |
