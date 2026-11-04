# XML table `shop_meratGroup.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `shop_meratGroup.xml` |
| Source unit | `src/ms2/commonfiles/npcshopdata.cpp` |
| Loader | `LoadShopMeratGroup` (0x1406df1f0) in `src/ms2/commonfiles/`<br>`npcshopdata.cpp` |
| Category | common |
| Attributes | 4 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > shop`
- `ms2 > shop > $strItemTag`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |

## Element `ms2 > shop`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `groupID` | `int` | `nGroupId` |  |  | `LoadShopMeratGroup`<br>0x1406df1f0 | 976 |

## Element `ms2 > shop > $strItemTag`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `sn` | `int` | `nSn` |  |  | `LoadShopMeratGroup`<br>0x1406df1f0 | 987 |
| `displayOrder` | `int` | `nOrder` |  |  | `LoadShopMeratGroup`<br>0x1406df1f0 | 994 |
