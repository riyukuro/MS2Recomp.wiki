# XML table `shop_specialRandom_info.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `shop_specialRandom_info.xml` |
| Source unit | `src/ms2/commonfiles/npcshopdata.cpp` |
| Loader | `FUN_1406df690` (0x1406df690) in `src/ms2/commonfiles/`<br>`npcshopdata.cpp` |
| Category | common |
| Attributes | 65 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > item`
- `ms2 > shop`
- `ms2 > shop > item`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `itemLifeValue` | `unsigned` | `m_value` |  |  | `FUN_14026ebc0`<br>0x14026ebc0 | 467 |
| `itemLifeValue` | `unsigned` | `m_value` |  |  | `FUN_14026ebc0`<br>0x14026ebc0 | 472 |
| `itemLifeDateTime` | `CString` | `text` |  |  | `FUN_14026ebc0`<br>0x14026ebc0 | 477 |
| `onlyVisibleInLifePeriod` | `bool` | `m_onlyVisible` |  |  | `FUN_14026ebc0`<br>0x14026ebc0 | 490 |
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |
| `feature` | `CStringW` | `strFeatureA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1058 |
| `feature` | `CStringW` | `strFeatureB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1059 |
| `locale` | `CStringW` | `strLocaleA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1070 |
| `locale` | `CStringW` | `strLocaleB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1071 |

## Element `ms2 > item`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `unsigned int` | `nId` |  |  | `LoadItemDataFile`<br>0x140558260 | 762 |

## Element `ms2 > shop`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `shopID` | `unsigned` | `m_nShopId` |  |  | `FUN_1406e0390`<br>0x1406e0390 | 1112 |
| `shopVersion` | `unsigned` | `m_nShopVersion` |  |  | `FUN_1406e0390`<br>0x1406e0390 | 1113 |
| `categoryID` | `int` | `m_nCategoryId` |  |  | `FUN_1406e0390`<br>0x1406e0390 | 1114 |
| `resetEnable` | `int` | `nResetEnable` |  |  | `FUN_1406e0390`<br>0x1406e0390 | 1115 |
| `isOpenTokenPocket` | `int` | `m_nOpenTokenPocket` |  |  | `FUN_1406e0390`<br>0x1406e0390 | 1116 |
| `meratItemGroupID` | `int` | `m_nMeratItemGroupId` |  |  | `FUN_1406e0390`<br>0x1406e0390 | 1117 |
| `isOnlySell` | `bool` | `m_bOnlySell` |  |  | `FUN_1406e0390`<br>0x1406e0390 | 1118 |
| `useLuaPremiumItemRandomCount` | `int` | `m_nUseLuaPremiumItemRandomCount` |  |  | `FUN_1406e0390`<br>0x1406e0390 | 1119 |
| `disableDisplayOrderSort` | `int` | `m_nDisableDisplayOrderSort` |  |  | `FUN_1406e0390`<br>0x1406e0390 | 1120 |
| `isSmartShopItemList` | `int` | `m_nSmartShopItemList` |  |  | `FUN_1406e0390`<br>0x1406e0390 | 1121 |
| `uiFrameType` | `eShopFrameType` | `m_eUIFrameType` |  | `eShopFrameType`<br>(values not<br>recovered) | `FUN_1406e0390`<br>0x1406e0390 | 1122 |
| `showOnlyUsableItem` | `bool` | `m_bShowOnlyUsableItem` |  |  | `FUN_1406e0390`<br>0x1406e0390 | 1123 |
| `hideOptionInfo` | `bool` | `m_bHideOptionInfo` |  |  | `FUN_1406e0390`<br>0x1406e0390 | 1124 |
| `showProbInfo` | `bool` | `m_bShowProbInfo` |  |  | `FUN_1406e0390`<br>0x1406e0390 | 1125 |
| `iconName` | `CString` | `m_strIconName` |  |  | `FUN_1406e0390`<br>0x1406e0390 | 1126 |
| `resetPaymentType` | `ePaymentType` | `m_eResetPaymentType` |  | `ePaymentType`<br>(values not<br>recovered) | `FUN_1406e0390`<br>0x1406e0390 | 1132 |
| `resetPaymentItemID` | `unsigned` | `m_nResetPaymentItemId` |  |  | `FUN_1406e0390`<br>0x1406e0390 | 1133 |
| `resetPrice` | `__int64` | `m_nResetPrice` |  |  | `FUN_1406e0390`<br>0x1406e0390 | 1134 |
| `resetListMax` | `int` | `m_nResetListMax` |  |  | `FUN_1406e0390`<br>0x1406e0390 | 1135 |
| `resetListMin` | `int` | `m_nResetListMin` |  |  | `FUN_1406e0390`<br>0x1406e0390 | 1136 |
| `useLuaResetPayment` | `int` | `m_nUseLuaResetPayment` |  |  | `FUN_1406e0390`<br>0x1406e0390 | 1137 |
| `resetIntervalTime` | `unsigned` | `m_nResetIntervalTime` |  |  | `FUN_1406e0390`<br>0x1406e0390 | 1138 |
| `resetType` | `eShopResetType` | `m_eResetType` |  | `eShopResetType`<br>(values not<br>recovered) | `FUN_1406e0390`<br>0x1406e0390 | 1139 |
| `resetButtonHide` | `bool` | `m_bResetButtonHide` |  |  | `FUN_1406e0390`<br>0x1406e0390 | 1140 |
| `resetFixedTime` | `CMsTime` | `m_tmResetFixed` |  |  | `FUN_1406e0390`<br>0x1406e0390 | 1141 |
| `resetByAccount` | `int` | `m_nResetByAccount` |  |  | `FUN_1406e0390`<br>0x1406e0390 | 1142 |
| `shopID` | `unsigned` | `nShopId` |  |  | `FUN_1406e0bd0`<br>0x1406e0bd0 | 1173 |
| `shopID` | `unsigned` | `nShopId` |  |  | `FUN_1406e1a50`<br>0x1406e1a50 | 1317 |
| `categoryID` | `int` | `m_nNewCategoryId` |  |  | `FUN_1406e1a50`<br>0x1406e1a50 | 1332 |

## Element `ms2 > shop > item`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `sn` | `int` | `m_nSn` |  |  | `FUN_1406e0bd0`<br>0x1406e0bd0 | 1203 |
| `id` | `int` | `m_nItemId` |  |  | `FUN_1406e0bd0`<br>0x1406e0bd0 | 1204 |
| `paymentType` | `ePaymentType` | `m_ePaymentType` |  | `ePaymentType`<br>(values<br>not<br>recovered) | `FUN_1406e0bd0`<br>0x1406e0bd0 | 1205 |
| `paymentItemID` | `CString` | `strPayment` |  |  | `FUN_1406e0bd0`<br>0x1406e0bd0 | 1207 |
| `paymentIconTag` | `CString` | `m_strPaymentIconTag` |  |  | `FUN_1406e0bd0`<br>0x1406e0bd0 | 1216 |
| `price` | `__int64` | `m_nPrice` |  |  | `FUN_1406e0bd0`<br>0x1406e0bd0 | 1217 |
| `OriginalPrice` | `unsigned` | `m_nOriginalPrice` |  |  | `FUN_1406e0bd0`<br>0x1406e0bd0 | 1218 |
| `prob` | `unsigned` | `m_nProb` |  |  | `FUN_1406e0bd0`<br>0x1406e0bd0 | 1219 |
| `grade` | `int` | `m_nGrade` |  |  | `FUN_1406e0bd0`<br>0x1406e0bd0 | 1220 |
| `sellCount` | `unsigned` | `m_nSellCount` |  |  | `FUN_1406e0bd0`<br>0x1406e0bd0 | 1221 |
| `requireGuildTrophy` | `unsigned` | `m_nRequireGuildTrophy` |  |  | `FUN_1406e0bd0`<br>0x1406e0bd0 | 1222 |
| `premiumItem` | `int` | `m_nPremiumItem` |  |  | `FUN_1406e0bd0`<br>0x1406e0bd0 | 1223 |
| `checkGameEvent` | `bool` | `m_bCheckGameEvent` |  |  | `FUN_1406e0bd0`<br>0x1406e0bd0 | 1224 |
| `sellUnit` | `unsigned` | `m_nSellUnit` |  |  | `FUN_1406e0bd0`<br>0x1406e0bd0 | 1225 |
| `requireAllianceGrade` | `int` | `m_nRequireAllianceGrade` |  |  | `FUN_1406e0bd0`<br>0x1406e0bd0 | 1227 |
| `frameType` | `eItemFrameType` | `m_eFrameType` |  | `eItemFrameType`<br>(values<br>not<br>recovered) | `FUN_1406e0bd0`<br>0x1406e0bd0 | 1228 |
| `saleTag` | `eShopSaleTag` | `m_eSaleTag` |  | `eShopSaleTag`<br>(values<br>not<br>recovered) | `FUN_1406e0bd0`<br>0x1406e0bd0 | 1229 |
| `wearForPreview` | `bool` | `m_bWearForPreview` |  |  | `FUN_1406e0bd0`<br>0x1406e0bd0 | 1230 |
| `requireAchieve` | `CString` | `strValue` |  |  | `FUN_1406e0bd0`<br>0x1406e0bd0 | 1237 |
| `requireChampionshipInfo` | `CString` | `strValue` |  |  | `FUN_1406e0bd0`<br>0x1406e0bd0 | 1248 |
| `requireGuildNpc` | `CString` | `strValue` |  |  | `FUN_1406e0bd0`<br>0x1406e0bd0 | 1259 |
| `category` | `CStringA` | `m_strCategory` | `(empty)` |  | `FUN_1406e0bd0`<br>0x1406e0bd0 | 1278 |
| `id` | `unsigned` | `nItemId` |  |  | `FUN_1406e1a50`<br>0x1406e1a50 | 1338 |
| `premiumItem` | `bool` | `m_bFlag` |  |  | `FUN_1406e1a50`<br>0x1406e1a50 | 1344 |
| `frameType` | `eItemFrameType` | `m_nProductType` |  | `eItemFrameType`<br>(values<br>not<br>recovered) | `FUN_1406e1a50`<br>0x1406e1a50 | 1345 |
| `category` | `CStringW` | `m_strName` | `(empty)` |  | `FUN_1406e1a50`<br>0x1406e1a50 | 1355 |
