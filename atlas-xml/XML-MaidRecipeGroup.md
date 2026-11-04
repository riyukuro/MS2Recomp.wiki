# XML table `MaidRecipeGroup.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `MaidRecipeGroup.xml` |
| Source unit | `src/ms2/commonfiles/maidgradejockpottable.cpp` |
| Loader | `Load` (0x140685760) in `src/ms2/commonfiles/`<br>`maidgradejockpottable.cpp` |
| Category | common |
| Attributes | 28 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > Grade`
- `ms2 > group`
- `ms2 > recipe`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |

## Element `ms2 > Grade`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `Grade` | `int` | `nGrade` |  |  | `Load`<br>0x1406847c0 | 111 |
| `JackpotRate` | `double` | `dJackpot` |  |  | `Load`<br>0x1406847c0 | 112 |
| `FeelNormalRate` | `double` | `dNormal` |  |  | `Load`<br>0x1406847c0 | 116 |
| `FeelGoodRate` | `double` | `dGood` |  |  | `Load`<br>0x1406847c0 | 119 |
| `FeelVeryGoodRate` | `double` | `dVeryGood` |  |  | `Load`<br>0x1406847c0 | 122 |

## Element `ms2 > group`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CStringW` | `strLocale` |  |  | `Load`<br>0x140685760 | 316 |
| `GroupID` | `int` | `nGroupId` |  |  | `Load`<br>0x140685760 | 320 |
| `RecipeIDs` | `CStringA` | `strRecipeIds` |  |  | `Load`<br>0x140685760 | 323 |
| `RequireLevels` | `CStringA` | `strLevels` |  |  | `Load`<br>0x140685760 | 327 |

## Element `ms2 > recipe`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CStringW` | `strLocale` |  |  | `Load`<br>0x140684ea0 | 219 |
| `Id` | `int` | `id` |  |  | `Load`<br>0x140684ea0 | 223 |
| `FirstIngredientItemID` | `CStringA` | `strItem` |  |  | `Load`<br>0x140684ea0 | 226 |
| `FirstIngredientCount` | `unsigned` | `count` |  |  | `Load`<br>0x140684ea0 | 227 |
| `SecondIngredientItemID` | `CStringA` | `strItem` |  |  | `Load`<br>0x140684ea0 | 232 |
| `SecondIngredientCount` | `unsigned` | `count` |  |  | `Load`<br>0x140684ea0 | 233 |
| `ThirdIngredientItemID` | `CStringA` | `strItem` |  |  | `Load`<br>0x140684ea0 | 238 |
| `ThirdIngredientCount` | `unsigned` | `count` |  |  | `Load`<br>0x140684ea0 | 239 |
| `WorkbenchType` | `int` | `workbenchType` |  |  | `Load`<br>0x140684ea0 | 243 |
| `LeadTimeNormal` | `unsigned` | `leadTimes` |  |  | `Load`<br>0x140684ea0 | 244 |
| `LeadTimeGood` | `unsigned` | `leadTimes` |  |  | `Load`<br>0x140684ea0 | 245 |
| `LeadTimeVeryGood` | `unsigned` | `leadTimes` |  |  | `Load`<br>0x140684ea0 | 246 |
| `MaidExp` | `int` | `maidExp` |  |  | `Load`<br>0x140684ea0 | 247 |
| `MaidMood` | `int` | `maidMood` |  |  | `Load`<br>0x140684ea0 | 248 |
| `ProductItemID` | `unsigned` | `productItemId` |  |  | `Load`<br>0x140684ea0 | 249 |
| `ProductCount` | `int` | `productCount` |  |  | `Load`<br>0x140684ea0 | 250 |
| `ProductsocketDataID` | `unsigned` | `productSocketDataId` |  |  | `Load`<br>0x140684ea0 | 251 |
| `ProductRank` | `int` | `nRank` |  |  | `Load`<br>0x140684ea0 | 253 |
