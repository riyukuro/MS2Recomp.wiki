# XML table `specialAbilityStringTable.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `specialAbilityStringTable.xml` |
| Source unit | `src/ms2/commonfiles/specialability.cpp` |
| Loader | `LoadSpecialAbilityStringTable` (0x14081ccd0) in `src/ms2/`<br>`commonfiles/specialability.cpp` |
| Category | common |
| Attributes | 7 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > key`

## Element `ms2 > key`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `int` | `nId` |  |  | `LoadSpecialAbilityStringTable`<br>0x14081ccd0 | 190 |
| `option` | `CStringA` | `strOption` |  |  | `LoadSpecialAbilityStringTable`<br>0x14081ccd0 | 191 |
| `valueType` | `int` | `nValueType` |  |  | `LoadSpecialAbilityStringTable`<br>0x14081ccd0 | 192 |
| `commonStringID` | `int` | `nCommonId` |  |  | `LoadSpecialAbilityStringTable`<br>0x14081ccd0 | 193 |
| `valueStringID` | `int` | `nValueId` |  |  | `LoadSpecialAbilityStringTable`<br>0x14081ccd0 | 194 |
| `id` | `int` | `nId` |  |  | `LoadStringSpecialAbilityName`<br>0x14081d060 | 216 |
| `name` | `CStringW` | `strName` |  |  | `LoadStringSpecialAbilityName`<br>0x14081d060 | 217 |
