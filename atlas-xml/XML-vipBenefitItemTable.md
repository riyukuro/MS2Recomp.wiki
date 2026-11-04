# XML table `vipBenefitItemTable.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `vipBenefitItemTable.xml` |
| Source unit | `src/ms2/commonfiles/vipgoods.cpp` |
| Loader | `LoadBenefitItems` (0x1408f6460) in `src/ms2/commonfiles/`<br>`vipgoods.cpp` |
| Category | common |
| Attributes | 9 (0 partial) |

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |
| `feature` | `CStringW` | `strFeatureA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1058 |
| `feature` | `CStringW` | `strFeatureB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1059 |
| `locale` | `CStringW` | `strLocaleA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1070 |
| `locale` | `CStringW` | `strLocaleB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1071 |
| `id` | `unsigned`<br>`int` | `m_nId` |  |  | `LoadBenefitItems`<br>0x1408f6460 | 272 |
| `itemID` | `unsigned`<br>`int` | `m_nItemId` |  |  | `LoadBenefitItems`<br>0x1408f6460 | 273 |
| `itemCount` | `unsigned`<br>`int` | `m_nItemCount` |  |  | `LoadBenefitItems`<br>0x1408f6460 | 274 |
| `itemPeriod` | `__int64` | `m_nItemPeriod` |  |  | `LoadBenefitItems`<br>0x1408f6460 | 276 |
