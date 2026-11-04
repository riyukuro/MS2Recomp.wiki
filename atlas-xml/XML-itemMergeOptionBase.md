# XML table `itemMergeOptionBase.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `itemMergeOptionBase.xml` |
| Source unit | `src/ms2/commonfiles/itemmergeoptiontable.cpp` |
| Loader | `LoadItemMergeOptionBase` (0x1405bfc70) in `src/ms2/commonfiles/`<br>`itemmergeoptiontable.cpp` |
| Category | common |
| Attributes | 12 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `option`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |
| `feature` | `CStringW` | `strFeatureA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1058 |
| `feature` | `CStringW` | `strFeatureB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1059 |
| `locale` | `CStringW` | `strLocaleA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1070 |
| `locale` | `CStringW` | `strLocaleB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1071 |
| `probVer` | `unsigned`<br>`int` | `m_nProbVer` |  |  | `Load`<br>0x1405bf470 | 294 |
| `part` | `int` | `m_nId` |  |  | `Load`<br>0x1405bf470 | 295 |
| `partLimit` | `ATL::`<br>`CAtlArray<`<br>`unsigned>` | `m_aPartLimit` |  |  | `Load`<br>0x1405bf470 | 296 |
| `id` | `int` | `nItemType` |  |  | `LoadItemMergeOptionBase`<br>0x1405bfc70 | 416 |

## Element `option`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `optionName` | `CString` | `strName` |  |  | `Load`<br>0x1405bf470 | 303 |
| `min` | `unsigned int` | `nPrev` |  |  | `Load`<br>0x1405bf470 | 304 |
| `idx{0}_max` | `unsigned int` | `nMax` |  |  | `Load`<br>0x1405bf470 | 325 |
