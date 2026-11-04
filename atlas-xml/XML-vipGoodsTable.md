# XML table `vipGoodsTable.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `vipGoodsTable.xml` |
| Source unit | `src/ms2/commonfiles/vipgoods.cpp` |
| Loader | `LoadGoods` (0x1408f5a00) in `src/ms2/commonfiles/vipgoods.cpp` |
| Category | common |
| Attributes | 21 (0 partial) |

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |
| `feature` | `CStringW` | `strFeatureA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1058 |
| `feature` | `CStringW` | `strFeatureB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1059 |
| `locale` | `CStringW` | `strLocaleA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1070 |
| `locale` | `CStringW` | `strLocaleB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1071 |
| `disable` | `int` | `nDisable` |  |  | `LoadGoods`<br>0x1408f5a00 | 193 |
| `id` | `unsigned`<br>`int` | `m_nId` |  |  | `LoadGoods`<br>0x1408f5a00 | 197 |
| `salesStartDate` | `CMsTime` | `m_salesStartDate` |  |  | `LoadGoods`<br>0x1408f5a00 | 198 |
| `salesEndDate` | `CMsTime` | `m_salesEndDate` |  |  | `LoadGoods`<br>0x1408f5a00 | 199 |
| `displayOrder` | `unsigned`<br>`int` | `m_nDisplayOrder` |  |  | `LoadGoods`<br>0x1408f5a00 | 200 |
| `vipPeriod` | `__int64` | `m_nVipPeriod` |  |  | `LoadGoods`<br>0x1408f5a00 | 201 |
| `price` | `__int64` | `m_nPrice` |  |  | `LoadGoods`<br>0x1408f5a00 | 203 |
| `salePrice` | `__int64` | `m_nSalePrice` |  |  | `LoadGoods`<br>0x1408f5a00 | 204 |
| `saleTag` | `int` | `m_nSaleTag` |  |  | `LoadGoods`<br>0x1408f5a00 | 205 |
| `priceType` | `int` | `m_nPriceType` |  |  | `LoadGoods`<br>0x1408f5a00 | 206 |
| `buyLimit` | `unsigned`<br>`int` | `m_nBuyLimit` |  |  | `LoadGoods`<br>0x1408f5a00 | 207 |
| `buyLimitResetType` | `int` | `m_nBuyLimitResetType` |  |  | `LoadGoods`<br>0x1408f5a00 | 208 |
| `bonusItemID` | `CString` | `strIds` |  |  | `LoadGoods`<br>0x1408f5a00 | 210 |
| `bonusItemRank` | `CString` | `strRanks` |  |  | `LoadGoods`<br>0x1408f5a00 | 213 |
| `bonusItemCount` | `CString` | `strCounts` |  |  | `LoadGoods`<br>0x1408f5a00 | 227 |
| `bonusItemPeriod` | `CString` | `strPeriods` |  |  | `LoadGoods`<br>0x1408f5a00 | 235 |
