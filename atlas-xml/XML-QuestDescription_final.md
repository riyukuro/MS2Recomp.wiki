# XML table `QuestDescription_final.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `QuestDescription_final.xml` |
| Source unit | `src/ms2/client/ms2/questuidata.cpp` |
| Loader | `LoadQuestDescription` (0x1416e4340) in `src/ms2/client/ms2/`<br>`questuidata.cpp` |
| Category | client |
| Attributes | 3 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > chapter`
- `ms2 > quest`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |

## Element `ms2 > chapter`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `isTutorial` | `int` | `m_bTutorial` |  |  | `FUN_1416e7c00`<br>0x1416e7c00 | 710 |

## Element `ms2 > quest`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `questID` | `int` | `m_nQuestId` | `(empty)` |  | `FUN_1416e4590`<br>0x1416e4590 | 200 |
