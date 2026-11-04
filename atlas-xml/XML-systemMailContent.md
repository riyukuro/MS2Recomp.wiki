# XML table `systemMailContent.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `systemMailContent.xml` |
| Source unit | `src/ms2/commonfiles/systemmailcontent.cpp` |
| Loader | `LoadSystemMailContent` (0x140851750) in `src/ms2/commonfiles/`<br>`systemmailcontent.cpp` |
| Category | common |
| Attributes | 4 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > mail`

## Element `ms2 > mail`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `int` | `m_nId` |  |  | `LoadSystemMailContent`<br>0x140851750 | 99 |
| `sender` | `CStringW` | `m_strSender` |  |  | `LoadSystemMailContent`<br>0x140851750 | 100 |
| `subject` | `CStringW` | `m_strSubject` |  |  | `LoadSystemMailContent`<br>0x140851750 | 101 |
| `content` | `CStringW` | `m_strContent` |  |  | `LoadSystemMailContent`<br>0x140851750 | 102 |
