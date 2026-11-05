# XML table `QuestGroupTable.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `QuestGroupTable.xml` |
| Source unit | `src/ms2/commonfiles/questdata.cpp` |
| Loader | `LoadQuestGroupTable` (0x140750120) in `src/ms2/commonfiles/`<br>`questdata.cpp` |
| Category | common |
| Attributes | 3 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > group`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |

## Element `ms2 > group`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `int` | `m_18` |  |  | `LoadQuestGroupTable`<br>0x140750120 | 2560 |
| `pickCount` | `int` | `m_count` |  |  | `LoadQuestGroupTable`<br>0x140750120 | 2561 |
