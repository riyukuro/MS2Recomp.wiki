# XML table `itemRePackingScroll.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `itemRePackingScroll.xml` |
| Source unit | `src/ms2/commonfiles/itemrepackingscrolldata.cpp` |
| Loader | `Load` (0x14061d130) in `src/ms2/commonfiles/itemrepackingscrolldata.cpp` |
| Category | common |
| Attributes | 7 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > rePackingScroll`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710` 0x14028f710 | 1048 |

## Element `ms2 > rePackingScroll`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `int` | `m_nId` |  |  | `Load` 0x14061d130 | 103 |
| `minLv` | `unsigned short` | `m_nMinLv` |  |  | `Load` 0x14061d130 | 104 |
| `maxLv` | `unsigned short` | `m_nMaxLv` |  |  | `Load` 0x14061d130 | 105 |
| `rank` | `ATL::CAtlArray<unsigned`<br>`int>` | `m_arrRank` |  |  | `Load` 0x14061d130 | 106 |
| `slot` | `ATL::CAtlArray<unsigned`<br>`int>` | `m_arrSlot` |  |  | `Load` 0x14061d130 | 107 |
| `petType` | `int` | `nPetType` |  |  | `Load` 0x14061d130 | 109 |
