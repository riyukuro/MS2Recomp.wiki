# XML table `jobConditionTable.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `jobConditionTable.xml` |
| Source unit | `src/ms2/commonfiles/jobconditiontable.cpp` |
| Loader | `Load` (0x140636000) in `src/ms2/commonfiles/jobconditiontable.cpp` |
| Category | common |
| Attributes | 4 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > condition`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710` 0x14028f710 | 1048 |

## Element `ms2 > condition`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `npcID` | `int` | `nNpcId` |  |  | `LoadFile` 0x1406360a0 | 75 |
| `moveFieldID` | `unsigned int` | `m_nMoveFieldId` |  |  | `LoadFile` 0x1406360a0 | 79 |
| `movePortalID` | `int` | `m_nMovePortalId` |  |  | `LoadFile` 0x1406360a0 | 80 |
