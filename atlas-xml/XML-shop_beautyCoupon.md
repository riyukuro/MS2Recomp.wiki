# XML table `shop_beautyCoupon.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `shop_beautyCoupon.xml` |
| Source unit | `src/ms2/commonfiles/npcshopdata.cpp` |
| Loader | `LoadShopBeautyCoupon` (0x1406e55b0) in `src/ms2/commonfiles/`<br>`npcshopdata.cpp` |
| Category | common |
| Attributes | 4 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > item`
- `ms2 > shop`
- `ms2 > shop > item`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |

## Element `ms2 > item`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `unsigned int` | `nId` |  |  | `LoadItemDataFile`<br>0x140558260 | 762 |

## Element `ms2 > shop`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `shopID` | `unsigned` | `nShopId` |  |  | `FUN_1406e56d0`<br>0x1406e56d0 | 2187 |

## Element `ms2 > shop > item`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `unsigned` | `nItemId` |  |  | `FUN_1406e56d0`<br>0x1406e56d0 | 2197 |
