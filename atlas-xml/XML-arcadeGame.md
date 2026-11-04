# XML table `arcadeGame.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `arcadeGame.xml` |
| Source unit | `src/ms2/commonfiles/arcademaindata.cpp` |
| Loader | `LoadMain` (0x1401a2e90) in `src/ms2/commonfiles/`<br>`arcademaindata.cpp` |
| Category | common |
| Attributes | 5 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > arcadeGame`

## Element `ms2 > arcadeGame`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `int` | `nId` |  |  | `LoadMain`<br>0x1401a2e90 | 119 |
| `sortingOrder` | `int` | `m_nSortingOrder` |  |  | `LoadMain`<br>0x1401a2e90 | 121 |
| `arcadeBanner` | `CStringW` | `m_strArcadeBanner` |  |  | `LoadMain`<br>0x1401a2e90 | 122 |
| `targetField` | `unsigned` | `m_nTargetField` |  |  | `LoadMain`<br>0x1401a2e90 | 123 |
| `isEventArcade` | `bool` | `m_bIsEventArcade` |  |  | `LoadMain`<br>0x1401a2e90 | 124 |
