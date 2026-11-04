# XML table `petProperty.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `petProperty.xml` |
| Source unit | `src/ms2/unnamed/unit_140728140.cpp` |
| Loader | `LoadProperties` (0x140728a70) in `src/ms2/unnamed/unit_140728140.cpp` |
| Category | unnamed |
| Attributes | 23 (0 partial) |

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |
| `feature` | `CStringW` | `strFeatureA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1058 |
| `feature` | `CStringW` | `strFeatureB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1059 |
| `locale` | `CStringW` | `strLocaleA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1070 |
| `locale` | `CStringW` | `strLocaleB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1071 |
| `code` | `int` | `m_nId` |  |  | `Load` 0x140728320 | 111 |
| `slotNum` | `unsigned int` | `m_nSlotNum` |  |  | `Load` 0x140728320 | 113 |
| `collectGroupId` | `unsigned int` | `m_nCollectGroupId` |  |  | `Load` 0x140728320 | 114 |
| `isCollectPreview` | `bool` | `m_bCollectPreview` |  |  | `Load` 0x140728320 | 115 |
| `tamingGroupID` | `unsigned int` | `m_nTamingGroupId` |  |  | `Load` 0x140728320 | 116 |
| `enablePetExtraction` | `bool` | `m_bEnablePetExtraction` |  |  | `Load` 0x140728320 | 117 |
| `itemIDs` | `unsigned int` | `m_nItemIds` |  |  | `Load` 0x140728320 | 118 |
| `tamingAiPresets` | `CString` |  | `(empty)` |  | `Load` 0x140728320 | 119 |
| `passiveSkillId` | `unsigned int` | `nSkillId` |  |  | `Load` 0x140728320 | 122 |
| `passiveSkillLevel` | `unsigned short` | `nSkillLevel` |  |  | `Load` 0x140728320 | 123 |
| `warpDistance` | `float` | `m_fWarpDistance` |  |  | `Load` 0x140728320 | 125 |
| `traceDistance` | `float` | `m_fTraceDistance` |  |  | `Load` 0x140728320 | 126 |
| `battleTraceDistance` | `float` | `m_fBattleTraceDistance` |  |  | `Load` 0x140728320 | 127 |
| `nameTagOffsetY` | `float` | `m_fNameTagOffsetY` |  |  | `Load` 0x140728320 | 128 |
| `optionLevel` | `unsigned short` | `m_nOptionLevel` |  |  | `Load` 0x140728320 | 129 |
| `constantOptionFactor` | `float` | `m_fConstantOptionFactor` |  |  | `Load` 0x140728320 | 130 |
| `additionalEffectID` | `CStringW` | `strIds` |  |  | `Load` 0x140728320 | 134 |
| `additionalEffectLevel` | `CStringW` | `strLevels` |  |  | `Load` 0x140728320 | 135 |
