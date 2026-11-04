# XML unit meratmarketbasketinfo

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `(path passed in)` |
| Source unit | `src/ms2/commonfiles/meratmarketbasketinfo.cpp` |
| Loader | no single loader; readers: `LoadXml` (0x1406a12a0), `LoadXml`<br>(0x1406a2900), `LoadUgcXml` (0x1406a2c50), `FUN_1406a4b50`<br>(0x1406a4b50) |
| Category | common |
| Attributes | 15 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > item`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `sn` | `int` | `m_nId` |  |  | `LoadXml`<br>0x1406a12a0 | 1172 |
| `id` | `unsigned`<br>`int` | `m_nItemId` |  |  | `LoadXml`<br>0x1406a12a0 | 1173 |
| `grade` | `int` | `m_nGrade` |  |  | `LoadXml`<br>0x1406a12a0 | 1174 |
| `saleTag` | `int` | `m_nSaleTag` |  |  | `LoadXml`<br>0x1406a12a0 | 1175 |
| `startDate` | `CStringA` | `strStart` |  |  | `LoadXml`<br>0x1406a12a0 | 1178 |
| `endDate` | `CStringA` | `strEnd` |  |  | `LoadXml`<br>0x1406a12a0 | 1193 |
| `chartOrder` | `int` | `m_nChartOrder` |  |  | `LoadXml`<br>0x1406a12a0 | 1206 |
| `visible` | `bool` | `bVisible` |  |  | `LoadXml`<br>0x1406a12a0 | 1208 |
| `buyLimit` | `int` | `nBuyLimit` |  |  | `LoadXml`<br>0x1406a12a0 | 1211 |
| `buyLimitMax` | `int` | `m_nBuyLimitMax` |  |  | `LoadXml`<br>0x1406a12a0 | 1215 |

## Element `ms2 > item`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `category` | `CStringA` | `strCategory` |  |  | `LoadXml`<br>0x1406a2900 | 1606 |
| `id` | `unsigned int` | `m_nId` |  |  | `LoadUgcXml`<br>0x1406a2c50 | 1644 |
| `sn` | `int` | `m_nSn` |  |  | `LoadUgcXml`<br>0x1406a2c50 | 1645 |
| `price` | `unsigned int` | `m_nPrice` |  |  | `LoadUgcXml`<br>0x1406a2c50 | 1646 |
| `sn` | `CStringA` | `strSn` |  |  | `FUN_1406a4b50`<br>0x1406a4b50 | 2267 |
