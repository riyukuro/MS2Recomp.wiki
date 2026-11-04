# XML table `itemOptionSkillTier.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `itemOptionSkillTier.xml` |
| Source unit | `src/ms2/client/ms2/skilltieroptionmanager.cpp` |
| Loader | `LoadItemOptionSkillTier` (0x14080bc00) in `src/ms2/client/`<br>`ms2/skilltieroptionmanager.cpp` |
| Category | client |
| Attributes | 3 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > skillTier`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |

## Element `ms2 > skillTier`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `unsigned` | `nId` |  |  | `LoadItemOptionSkillTier`<br>0x14080bc00 | 187 |
| `skillIDs` | `CString` | `strSkills` |  |  | `LoadItemOptionSkillTier`<br>0x14080bc00 | 188 |
