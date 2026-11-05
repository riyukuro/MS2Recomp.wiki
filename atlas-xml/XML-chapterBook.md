# XML table `chapterBook.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `chapterBook.xml` |
| Source unit | `src/ms2/commonfiles/chapterbooktable.cpp` |
| Loader | `Load` (0x1401d8ff0) in `src/ms2/commonfiles/chapterbooktable.cpp` |
| Category | common |
| Attributes | 8 (0 partial) |

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `int` | `m_nId` |  |  | `Read`<br>0x1401d8bc0 | 280 |
| `prologue` | `int` | `m_nPrologue` |  |  | `Read`<br>0x1401d8bc0 | 281 |
| `epilogue` | `int` | `m_nEpilogue` |  |  | `Read`<br>0x1401d8bc0 | 282 |
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |
| `feature` | `CStringW` | `strFeatureA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1058 |
| `feature` | `CStringW` | `strFeatureB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1059 |
| `locale` | `CStringW` | `strLocaleA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1070 |
| `locale` | `CStringW` | `strLocaleB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1071 |
