# XML table `titleTag.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `titleTag.xml` |
| Source unit | `src/ms2/commonfiles/titletable.cpp` |
| Loader | `Load` (0x14087a4e0) in `src/ms2/commonfiles/titletable.cpp` |
| Category | common |
| Attributes | 4 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > key`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |

## Element `ms2 > key`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `int` | `m_nId` |  |  | `Load` 0x14087a4e0 | 60 |
| `tag` | `CStringW` | `m_strTag` |  |  | `Load` 0x14087a4e0 | 61 |
| `account` | `int` | `m_nAccount` |  |  | `Load` 0x14087a4e0 | 62 |
