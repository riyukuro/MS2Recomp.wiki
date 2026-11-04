# XML table `vipBenefitEffectTable.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `vipBenefitEffectTable.xml` |
| Source unit | `src/ms2/commonfiles/vipgoods.cpp` |
| Loader | `LoadBenefitEffects` (0x1408f68b0) in `src/ms2/commonfiles/`<br>`vipgoods.cpp` |
| Category | common |
| Attributes | 7 (0 partial) |

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |
| `feature` | `CStringW` | `strFeatureA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1058 |
| `feature` | `CStringW` | `strFeatureB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1059 |
| `locale` | `CStringW` | `strLocaleA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1070 |
| `locale` | `CStringW` | `strLocaleB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1071 |
| `effectID` | `unsigned`<br>`int` | `m_nEffectId` |  |  | `LoadBenefitEffects`<br>0x1408f68b0 | 306 |
| `effectLevel` | `unsigned`<br>`short` | `m_nEffectLevel` |  |  | `LoadBenefitEffects`<br>0x1408f68b0 | 307 |
