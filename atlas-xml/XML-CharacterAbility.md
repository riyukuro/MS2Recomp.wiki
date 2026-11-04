# XML table `CharacterAbility.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `CharacterAbility.xml` |
| Source unit | `src/ms2/commonfiles/characterability.cpp` |
| Loader | `LoadCharacterAbility` (0x1401dfd40) in `src/ms2/commonfiles/`<br>`characterability.cpp` |
| Category | common |
| Attributes | 7 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > ability`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |

## Element `ms2 > ability`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CStringW` | `strLocale` |  |  | `LoadCharacterAbility`<br>0x1401dfd40 | 187 |
| `id` | `int` | `m_nId` |  |  | `LoadCharacterAbility`<br>0x1401dfd40 | 192 |
| `categoryID` | `int` | `m_nCategoryId` |  |  | `LoadCharacterAbility`<br>0x1401dfd40 | 193 |
| `requireLevel` | `unsigned`<br>`short` | `m_nRequireLevel` |  |  | `LoadCharacterAbility`<br>0x1401dfd40 | 194 |
| `additionalEffectID` | `unsigned`<br>`int` | `m_nAdditionalEffectId` |  |  | `LoadCharacterAbility`<br>0x1401dfd40 | 195 |
| `additionalEffectLevel` | `unsigned`<br>`short` | `m_nAdditionalEffectLevel` |  |  | `LoadCharacterAbility`<br>0x1401dfd40 | 196 |
