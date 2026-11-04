# XML table `fieldMission.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `fieldMission.xml` |
| Source unit | `src/ms2/commonfiles/fieldmissiontable.cpp` |
| Loader | `Load` (0x14037c010) in `src/ms2/commonfiles/`<br>`fieldmissiontable.cpp` |
| Category | common |
| Attributes | 4 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > round`

## Element `ms2 > round`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `mission` | `int` | `nRound` |  |  | `Load`<br>0x14037c010 | 111 |
| `value` | `CStringW` | `strValue` |  |  | `Load`<br>0x14037c010 | 116 |
| `value` | `int` | `m_nValue` |  |  | `Load`<br>0x14037c010 | 121 |
| `subJobLevel` | `int` | `nSubJob` |  |  | `Load`<br>0x14037c010 | 123 |
