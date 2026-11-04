# XML table `itemRePackingScroll.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `itemRePackingScroll.xml` |
| Source unit | `src/ms2/commonfiles/itemrepackingscrolldata.cpp` |
| Loader | `Load` (0x14061d130) in `src/ms2/commonfiles/`<br>`itemrepackingscrolldata.cpp` |
| Category | common |
| Attributes | 7 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > rePackingScroll`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |

## Element `ms2 > rePackingScroll`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `int` | `m_nId` |  |  | `Load`<br>0x14061d130 | 103 |
| `minLv` | `unsigned`<br>`short` | `m_nMinLv` |  |  | `Load`<br>0x14061d130 | 104 |
| `maxLv` | `unsigned`<br>`short` | `m_nMaxLv` |  |  | `Load`<br>0x14061d130 | 105 |
| `rank` | `ATL::`<br>`CAtlArray<`<br>`unsigned int>` | `m_arrRank` |  |  | `Load`<br>0x14061d130 | 106 |
| `slot` | `ATL::`<br>`CAtlArray<`<br>`unsigned int>` | `m_arrSlot` |  |  | `Load`<br>0x14061d130 | 107 |
| `petType` | `int` | `nPetType` |  |  | `Load`<br>0x14061d130 | 109 |
