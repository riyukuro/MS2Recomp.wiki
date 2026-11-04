# XML table `skillSet.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `skillSet.xml` |
| Source unit | `src/ms2/commonfiles/skillset.cpp` |
| Loader | `Load` (0x140809930) in `src/ms2/commonfiles/skillset.cpp` |
| Category | common |
| Attributes | 9 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > skillSet`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |

## Element `ms2 > skillSet`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `int` | `m_nId` |  |  | `Load`<br>0x140809930 | 152 |
| `version` | `int` | `m_nVersion` |  |  | `Load`<br>0x140809930 | 153 |
| `slotLock` | `int` | `m_nSlotLock` |  |  | `Load`<br>0x140809930 | 154 |
| `skillIDs` | `CString` | `strSkillIds` | `(empty)` |  | `Load`<br>0x140809930 | 155 |
| `skillLevels` | `CString` | `strSkillLevels` | `(empty)` |  | `Load`<br>0x140809930 | 156 |
| `learnSkillIDs` | `CString` | `strLearnIds` | `(empty)` |  | `Load`<br>0x140809930 | 157 |
| `learnSkillLevels` | `CString` | `strLearnLevels` | `(empty)` |  | `Load`<br>0x140809930 | 158 |
| `itemIDs` | `CString` | `strItemIds` | `(empty)` |  | `Load`<br>0x140809930 | 159 |
