# XML table `specialAbilityStringTable.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `specialAbilityStringTable.xml` |
| Source unit | `src/ms2/commonfiles/specialability.cpp` |
| Loader | `LoadSpecialAbilityStringTable` (0x14081ccd0) in `src/ms2/commonfiles/specialability.cpp` |
| Category | common |
| Attributes | 7 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > key`

## Element `ms2 > key`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `int` | `nId` |  |  | `LoadSpecialAbilityStringTable` 0x14081ccd0 | 190 |
| `option` | `CStringA` | `strOption` |  |  | `LoadSpecialAbilityStringTable` 0x14081ccd0 | 191 |
| `valueType` | `int` | `nValueType` |  |  | `LoadSpecialAbilityStringTable` 0x14081ccd0 | 192 |
| `commonStringID` | `int` | `nCommonId` |  |  | `LoadSpecialAbilityStringTable` 0x14081ccd0 | 193 |
| `valueStringID` | `int` | `nValueId` |  |  | `LoadSpecialAbilityStringTable` 0x14081ccd0 | 194 |
| `id` | `int` | `nId` |  |  | `LoadStringSpecialAbilityName` 0x14081d060 | 216 |
| `name` | `CStringW` | `strName` |  |  | `LoadStringSpecialAbilityName` 0x14081d060 | 217 |
