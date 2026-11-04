# XML table `RewardContentExpStaticTable.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `RewardContentExpStaticTable.xml` |
| Source unit | `src/ms2/commonfiles/exptable.cpp` |
| Loader | `LoadReward` (0x140352ac0) in `src/ms2/commonfiles/exptable.cpp` |
| Category | common |
| Attributes | 2 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > table`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |

## Element `ms2 > table`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `expTableID` | `int` | `nTableId` |  |  | `ReadExpTable`<br>0x140353ae0 | 382 |
