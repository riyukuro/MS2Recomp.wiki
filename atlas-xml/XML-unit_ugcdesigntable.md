# XML unit ugcdesigntable

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `(path passed in)` |
| Source unit | `src/ms2/commonfiles/ugcdesigntable.cpp` |
| Loader | no single loader; readers: `Parse` (0x14089e270), `Reload`<br>(0x14089e630) |
| Category | common |
| Attributes | 12 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > list`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `itemGrade` | `int` | `nItemGrade` |  |  | `Parse`<br>0x14089e270 | 96 |
| `visible` | `bool` | `m_bVisible` |  |  | `Parse`<br>0x14089e270 | 98 |
| `priceType` | `int` | `nPriceType` |  |  | `Parse`<br>0x14089e270 | 100 |
| `price` | `__int64` | `m_nPrice` |  |  | `Parse`<br>0x14089e270 | 102 |
| `salePrice` | `__int64` | `m_nSalePrice` |  |  | `Parse`<br>0x14089e270 | 103 |
| `marketMinPrice` | `__int64` | `m_nMarketMinPrice` |  |  | `Parse`<br>0x14089e270 | 104 |
| `marketMaxPrice` | `__int64` | `m_nMarketMaxPrice` |  |  | `Parse`<br>0x14089e270 | 105 |
| `dpOrder` | `int` | `m_nDpOrder` |  |  | `Parse`<br>0x14089e270 | 108 |
| `category` | `int` | `m_nCategory` |  |  | `Parse`<br>0x14089e270 | 109 |
| `saleTag` | `int` | `m_nSaleTag` |  |  | `Parse`<br>0x14089e270 | 110 |

## Element `ms2 > list`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CStringW` | `strLocale` |  |  | `Reload`<br>0x14089e630 | 153 |
| `itemID` | `int` | `nItemID` |  |  | `Reload`<br>0x14089e630 | 157 |
