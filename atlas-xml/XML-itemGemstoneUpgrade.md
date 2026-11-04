# XML table `itemGemstoneUpgrade.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `itemGemstoneUpgrade.xml` |
| Source unit | `src/ms2/commonfiles/itemgemstonedata.cpp` |
| Loader | `Load` (0x1405b0dc0) in `src/ms2/commonfiles/itemgemstonedata.cpp` |
| Category | common |
| Attributes | 9 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `$strKey`
- `environment`
- `ms2 > item`

## Element `$strKey`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `ItemId` | `unsigned` | `nItemId` |  |  | `Load`<br>0x1405b0dc0 | 132 |
| `GemLevel` | `int` | `m_nSlot` |  |  | `Load`<br>0x1405b0dc0 | 138 |
| `NextItemID` | `unsigned` | `m_nLinked` |  |  | `Load`<br>0x1405b0dc0 | 139 |
| `IconId` | `CStringW` | `m_strName` |  |  | `Load`<br>0x1405b0dc0 | 140 |
| `EquipPart` | `CStringA` | `strParts` |  |  | `Load`<br>0x1405b0dc0 | 188 |

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |

## Element `environment`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `feature` | `CStringW` | `strFeature` |  |  | `FUN_14028f8d0`<br>0x14028f8d0 | 1070 |
| `locale` | `CString` | `strLocale` |  |  | `FUN_14028f8d0`<br>0x14028f8d0 | 1071 |

## Element `ms2 > item`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `unsigned int` | `nId` |  |  | `LoadItemDataFile`<br>0x140558260 | 762 |
