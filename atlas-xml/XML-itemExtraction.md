# XML table `itemExtraction.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `itemExtraction.xml` |
| Source unit | `src/ms2/commonfiles/itemextractiontable.cpp` |
| Loader | `Load` (0x140597150) in `src/ms2/commonfiles/`<br>`itemextractiontable.cpp` |
| Category | common |
| Attributes | 3 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > key`

## Element `ms2 > key`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `ScrollCount` | `unsigned`<br>`int` | `m_nScrollCount` |  |  | `Load`<br>0x140597150 | 68 |
| `TargetItemID` | `unsigned`<br>`int` | `m_nTargetItemId` |  |  | `Load`<br>0x140597150 | 69 |
| `ResultItemID` | `unsigned`<br>`int` | `m_nResultItemId` |  |  | `Load`<br>0x140597150 | 70 |
