# XML table `gacha_info.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `gacha_info.xml` |
| Source unit | `src/ms2/commonfiles/itemgachaboxtable.cpp` |
| Loader | `Load` (0x14059dea0) in `src/ms2/commonfiles/`<br>`itemgachaboxtable.cpp` |
| Category | common |
| Attributes | 19 (0 partial) |

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |
| `feature` | `CStringW` | `strFeatureA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1058 |
| `feature` | `CStringW` | `strFeatureB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1059 |
| `locale` | `CStringW` | `strLocaleA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1070 |
| `locale` | `CStringW` | `strLocaleB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1071 |
| `randomBoxID` | `unsigned` | `m_nRandomBoxID` |  |  | `Load`<br>0x14059dea0 | 103 |
| `randomBoxGroup` | `unsigned` | `m_nRandomBoxGroup` |  |  | `Load`<br>0x14059dea0 | 104 |
| `randomBoxSeasonKR` | `unsigned` | `m_nSeason` |  |  | `Load`<br>0x14059dea0 | 105 |
| `randomBoxSeasonJP` | `unsigned` | `m_nSeason` |  |  | `Load`<br>0x14059dea0 | 106 |
| `randomBoxSeasonNA` | `unsigned` | `m_nSeason` |  |  | `Load`<br>0x14059dea0 | 107 |
| `randomBoxSeasonCN` | `unsigned` | `m_nSeason` |  |  | `Load`<br>0x14059dea0 | 108 |
| `saleEndDate` | `CMsTime` | `m_saleEndDate` |  |  | `Load`<br>0x14059dea0 | 109 |
| `ui` | `unsigned` | `m_nUi` |  |  | `Load`<br>0x14059dea0 | 110 |
| `individualDropBoxID` | `unsigned` | `m_nIndividualDropBoxID` |  |  | `Load`<br>0x14059dea0 | 111 |
| `shopID` | `unsigned` | `m_nShopID` |  |  | `Load`<br>0x14059dea0 | 112 |
| `coinItemID` | `unsigned` | `m_nCoinItemID` |  |  | `Load`<br>0x14059dea0 | 113 |
| `coinItemAmount` | `unsigned` | `m_nCoinItemAmount` |  |  | `Load`<br>0x14059dea0 | 114 |
| `seasonNumberOnIcon` | `bool` | `m_bSeasonNumberOnIcon` |  |  | `Load`<br>0x14059dea0 | 115 |
| `paymentIconTag` | `unsigned` | `m_nPaymentIconTag` |  |  | `Load`<br>0x14059dea0 | 116 |
