# XML file pattern `%s/%08u.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `%s/%08u.xml` |
| Source unit | `src/ms2/client/ms2/emotiondata.cpp` |
| Loader | `ReadEmotionGroup` (0x1411be610) in `src/ms2/client/ms2/`<br>`emotiondata.cpp` |
| Category | client |
| Attributes | 17 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `effect`
- `ms2 > import`
- `texture`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `name` | `CStringW` | `m_strName` |  |  | `Load`<br>0x1411bccd0 | 67 |
| `faceName` | `CString` | `m_strFaceName` |  |  | `Load`<br>0x1411bccd0 | 68 |
| `equiphide` | `bool` | `m_bEquipHide` |  |  | `Load`<br>0x1411bccd0 | 69 |
| `isTool` | `bool` | `m_bTool` |  |  | `Load`<br>0x1411bccd0 | 70 |
| `file` | `CString` | `m_strFile` |  |  | `Load`<br>0x141847560 | 92 |
| `control` | `CString` | `m_strControl` |  |  | `Load`<br>0x141847560 | 93 |
| `delay` | `int` | `m_nDelay` |  |  | `Load`<br>0x141847560 | 94 |
| `target` | `CStringW` | `m_strTarget` |  |  | `FUN_141847e30`<br>0x141847e30 | 220 |
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |
| `feature` | `CStringW` | `strFeatureA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1058 |
| `feature` | `CStringW` | `strFeatureB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1059 |
| `locale` | `CStringW` | `strLocaleA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1070 |
| `locale` | `CStringW` | `strLocaleB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1071 |

## Element `effect`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `file` | `CString&` | `strFile` |  |  | `Load` 0x1411bccd0 | 101 |

## Element `ms2 > import`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `name` | `CString` | `strName` |  |  | `ReadEmotionGroup`<br>0x1411be610 | 370 |
| `itemCode` | `CString` | `strItemCode` |  |  | `ReadEmotionGroup`<br>0x1411be610 | 371 |

## Element `texture`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `loop` | `int` | `nLoop` |  |  | `FUN_141847e30`<br>0x141847e30 | 230 |
