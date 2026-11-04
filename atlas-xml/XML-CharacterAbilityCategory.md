# XML table `CharacterAbilityCategory.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `CharacterAbilityCategory.xml` |
| Source unit | `src/ms2/commonfiles/characterability.cpp` |
| Loader | `LoadCharacterAbilityCategory` (0x1401df860) in `src/ms2/`<br>`commonfiles/characterability.cpp` |
| Category | common |
| Attributes | 5 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > category`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |

## Element `ms2 > category`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CStringW` | `strLocale` |  |  | `LoadCharacterAbilityCategory`<br>0x1401df860 | 145 |
| `id` | `int` | `m_nId` |  |  | `LoadCharacterAbilityCategory`<br>0x1401df860 | 150 |
| `name` | `CStringW` | `m_strName` |  |  | `LoadCharacterAbilityCategory`<br>0x1401df860 | 151 |
| `tooltip` | `CStringW` | `m_strTooltip` |  |  | `LoadCharacterAbilityCategory`<br>0x1401df860 | 152 |
