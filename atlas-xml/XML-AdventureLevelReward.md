# XML table `AdventureLevelReward.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `AdventureLevelReward.xml` |
| Source unit | `src/ms2/commonfiles/adventureleveltablehelper.cpp` |
| Loader | `LoadReward` (0x1401961c0) in `src/ms2/commonfiles/`<br>`adventureleveltablehelper.cpp` |
| Category | common |
| Attributes | 2 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > reward`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |

## Element `ms2 > reward`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `type` | `int` | `m_nType` | `(empty)` |  | `LoadReward`<br>0x1401961c0 | 430 |
