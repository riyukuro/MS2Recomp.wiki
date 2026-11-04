# XML table `itemLapenshardUpgrade.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `itemLapenshardUpgrade.xml` |
| Source unit | `src/ms2/commonfiles/itemlapensharddata.cpp` |
| Loader | `Load` (0x1405b4880) in `src/ms2/commonfiles/`<br>`itemlapensharddata.cpp` |
| Category | common |
| Attributes | 11 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `environment`
- `ms2 > $strKey`
- `ms2 > item`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |

## Element `environment`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `feature` | `CStringW` | `strFeature` |  |  | `FUN_14028f8d0`<br>0x14028f8d0 | 1070 |
| `locale` | `CString` | `strLocale` |  |  | `FUN_14028f8d0`<br>0x14028f8d0 | 1071 |

## Element `ms2 > $strKey`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `ItemId` | `unsigned` | `nItemId` |  |  | `Load`<br>0x1405b4880 | 217 |
| `LapenGroupID` | `unsigned` | `m_nGroup` |  |  | `Load`<br>0x1405b4880 | 223 |
| `LapenLevel` | `unsigned`<br>`short` | `m_nLevel` |  |  | `Load`<br>0x1405b4880 | 224 |
| `NextItemID` | `unsigned` | `m_nNext` |  |  | `Load`<br>0x1405b4880 | 225 |
| `GroupLapenshardMinCount` | `unsigned` | `m_nMinCount` |  |  | `Load`<br>0x1405b4880 | 226 |
| `meso` | `__int64` | `m_nMeso` |  |  | `Load`<br>0x1405b4880 | 227 |
| `EquipPart` | `CStringA` | `strParts` |  |  | `Load`<br>0x1405b4880 | 274 |

## Element `ms2 > item`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `unsigned int` | `nId` |  |  | `LoadItemDataFile`<br>0x140558260 | 762 |
