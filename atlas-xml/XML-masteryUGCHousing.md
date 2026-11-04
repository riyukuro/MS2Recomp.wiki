# XML table `masteryUGCHousing.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `masteryUGCHousing.xml` |
| Source unit | `src/ms2/commonfiles/masteryinteriortable.cpp` |
| Loader | `LoadMastery` (0x140661df0) in `src/ms2/commonfiles/`<br>`masteryinteriortable.cpp` |
| Category | common |
| Attributes | 3 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > masteryUGCHousing > v`

## Element `ms2 > masteryUGCHousing > v`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `value` | `int` | `m_nValue` |  |  | `LoadMastery`<br>0x140661df0 | 132 |
| `grade` | `int` | `m_nGrade` |  |  | `LoadMastery`<br>0x140661df0 | 133 |
| `rewardJobItemID` | `ATL::`<br>`CAtlArray<`<br>`unsigned>` | `ids` |  |  | `LoadMastery`<br>0x140661df0 | 137 |
