# XML table `masteryDifferentialFactor.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `masteryDifferentialFactor.xml` |
| Source unit | `src/ms2/commonfiles/masterytable.cpp` |
| Loader | `LoadDifferentials` (0x14066a740) in `src/ms2/commonfiles/`<br>`masterytable.cpp` |
| Category | common |
| Attributes | 3 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > v`

## Element `ms2 > v`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `differential` | `int` | `nDifference` |  |  | `LoadDifferentials`<br>0x14066a740 | 279 |
| `factor` | `unsigned` | `m_nFactor` |  |  | `LoadDifferentials`<br>0x14066a740 | 280 |
| `icon` | `CString` | `m_strIcon` |  |  | `LoadDifferentials`<br>0x14066a740 | 281 |
