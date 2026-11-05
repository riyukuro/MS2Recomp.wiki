# XML table `ItemChangeBeauty.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `ItemChangeBeauty.xml` |
| Source unit | `src/ms2/commonfiles/itemdata.cpp` |
| Loader | `Load` (0x1405394c0) in `src/ms2/commonfiles/itemdata.cpp` |
| Category | common |
| Attributes | 22 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `AdditionalEffect`
- `PCBang`
- `basic`
- `environment`
- `material`
- `ms2 > $strBeauty`
- `ms2 > $strBeauty > $strItem`
- `ms2 > item`
- `option`
- `property`
- `tool`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |

## Element `AdditionalEffect`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `CString` | `strIds` | `(empty)` |  | `FUN_140549c00`<br>0x140549c00 | 1692 |
| `level` | `CString` | `strLevels` | `(empty)` |  | `FUN_140549c00`<br>0x140549c00 | 1694 |
| `dropEffect` | `int` | `dropEffect` |  |  | `FUN_140549c00`<br>0x140549c00 | 1696 |

## Element `PCBang`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `PCBang` | `bool` | `bPCBang` |  |  | `Load` 0x14053b830 | 375 |

## Element `basic`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `originID` | `int` | `originID` |  |  | `Load`<br>0x14053b830 | 335 |
| `stringTag` | `CString` | `strStringTag` |  |  | `Load`<br>0x14053b830 | 337 |

## Element `environment`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `feature` | `CStringW` | `strFeature` |  |  | `FUN_14028f8d0`<br>0x14028f8d0 | 1070 |
| `locale` | `CString` | `strLocale` |  |  | `FUN_14028f8d0`<br>0x14028f8d0 | 1071 |

## Element `material`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `ui` | `int` | `unknown0` |  |  | `FUN_1405473c0`<br>0x1405473c0 | 1091 |
| `attack` | `int` | `attack` |  |  | `FUN_1405473c0`<br>0x1405473c0 | 1092 |

## Element `ms2 > $strBeauty`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `int` | `nId` |  |  | `Load` 0x1405394c0 | 210 |

## Element `ms2 > $strBeauty > $strItem`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `itemID` | `int` | `nItemId` |  |  | `Load` 0x1405394c0 | 223 |

## Element `ms2 > item`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `unsigned int` | `nId` |  |  | `LoadItemDataFile`<br>0x140558260 | 762 |

## Element `option`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `constantID` | `int` | `constantID` |  |  | `Load`<br>0x14053b830 | 368 |
| `randomID` | `int` | `randomID` |  |  | `Load`<br>0x14053b830 | 369 |
| `optionLevel` | `int` | `optionLevel` |  |  | `Load`<br>0x14053b830 | 370 |
| `optionLevelFactor` | `int` | `optionLevelFactor` |  |  | `Load`<br>0x14053b830 | 371 |

## Element `property`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `subtype` | `int` | `subtype` |  |  | `Load` 0x14053b830 | 343 |
| `param1` | `int` | `param1` |  |  | `Load` 0x14053b830 | 348 |
| `param2` | `int` | `param2` |  |  | `Load` 0x14053b830 | 349 |

## Element `tool`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `itemPreset` | `int` | `itemPreset` |  |  | `Load`<br>0x14053b830 | 364 |
