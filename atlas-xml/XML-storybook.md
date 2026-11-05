# XML table `storybook.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `storybook.xml` |
| Source unit | `src/ms2/client/ms2/storybooktable.cpp` |
| Loader | `Load` (0x14180bd40) in `src/ms2/client/ms2/storybooktable.cpp` |
| Category | client |
| Attributes | 10 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `page`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `int` | `nId` |  |  | `Load`<br>0x14180bd40 | 111 |
| `type` | `CString` | `strType` | `(empty)` |  | `Load`<br>0x14180bd40 | 112 |
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |
| `feature` | `CStringW` | `strFeatureA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1058 |
| `feature` | `CStringW` | `strFeatureB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1059 |
| `locale` | `CStringW` | `strLocaleA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1070 |
| `locale` | `CStringW` | `strLocaleB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1071 |

## Element `page`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `number` | `int` | `nNumber` |  |  | `Load`<br>0x14180bd40 | 125 |
| `string` | `CStringW` | `m_strText` |  |  | `Load`<br>0x14180bd40 | 126 |
| `valign` | `CStringA` | `m_strVAlign` |  |  | `Load`<br>0x14180bd40 | 127 |
