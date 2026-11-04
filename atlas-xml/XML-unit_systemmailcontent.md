# XML unit systemmailcontent

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `(path passed in)` |
| Source unit | `src/ms2/commonfiles/systemmailcontent.cpp` |
| Loader | no single loader; readers: `FUN_140851c40` (0x140851c40) |
| Category | common |
| Attributes | 4 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `mail`

## Element `mail`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `int` | `m_nId` |  |  | `FUN_140851c40`<br>0x140851c40 | 125 |
| `sender` | `CStringW` | `m_strSender` |  |  | `FUN_140851c40`<br>0x140851c40 | 126 |
| `subject` | `CStringW` | `m_strSubject` |  |  | `FUN_140851c40`<br>0x140851c40 | 127 |
| `content` | `CStringW` | `m_strContent` |  |  | `FUN_140851c40`<br>0x140851c40 | 128 |
