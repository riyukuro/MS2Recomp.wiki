# XML table `achieveCategory.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `achieveCategory.xml` |
| Source unit | `src/ms2/client/ms2/achievemanager.cpp` |
| Loader | `Load` (0x14093e610) in `src/ms2/client/ms2/achievemanager.cpp` |
| Category | client |
| Attributes | 12 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `child`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `int` | `m_nId` |  |  | `Load`<br>0x14093e610 | 1309 |
| `categoryTag` | `CStringA` | `m_strCategoryTag` |  |  | `Load`<br>0x14093e610 | 1312 |
| `contentsTag` | `CStringA` | `m_strContentsTag` |  |  | `Load`<br>0x14093e610 | 1313 |
| `eventFilter` | `CStringW` | `m_strEventFilter` |  |  | `Load`<br>0x14093e610 | 1314 |
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |
| `feature` | `CStringW` | `strFeatureA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1058 |
| `feature` | `CStringW` | `strFeatureB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1059 |
| `locale` | `CStringW` | `strLocaleA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1070 |
| `locale` | `CStringW` | `strLocaleB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1071 |

## Element `child`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `int` | `m_nId` |  |  | `Load`<br>0x14093e610 | 1318 |
| `categoryTag` | `CStringA` | `m_strCategoryTag` |  |  | `Load`<br>0x14093e610 | 1320 |
| `contentsTag` | `CStringA` | `m_strContentsTag` |  |  | `Load`<br>0x14093e610 | 1321 |
