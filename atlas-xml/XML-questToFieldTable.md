# XML table `questToFieldTable.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `questToFieldTable.xml` |
| Source unit | `src/ms2/client/ms2/questtable.cpp` |
| Loader | `LoadQuestToField` (0x1416e3910) in `src/ms2/client/ms2/`<br>`questtable.cpp` |
| Category | client |
| Attributes | 2 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > quest`

## Element `ms2 > quest`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `unsigned int` | `nId` |  |  | `LoadQuestToField`<br>0x1416e3910 | 64 |
| `fields` | `CString` | `strFields` | `(empty)` |  | `LoadQuestToField`<br>0x1416e3910 | 65 |
