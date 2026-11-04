# XML table `MapContinentTable.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `MapContinentTable.xml` |
| Source unit | `src/ms2/commonfiles/continentregiontable.cpp` |
| Loader | `Load` (0x1402c52b0) in `src/ms2/commonfiles/`<br>`continentregiontable.cpp` |
| Category | common |
| Attributes | 4 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > continent`

## Element `ms2 > continent`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `int` | `m_nId` |  |  | `Load`<br>0x1402c52b0 | 62 |
| `hideOtherWorldQuest` | `int` | `m_nHideOtherWorldQuest` |  |  | `Load`<br>0x1402c52b0 | 63 |
| `shadowContinent` | `int` | `m_nShadowContinent` |  |  | `Load`<br>0x1402c52b0 | 64 |
| `representWorldmapContinent` | `int` | `m_nRepresentWorldmapContinent` |  |  | `Load`<br>0x1402c52b0 | 65 |
