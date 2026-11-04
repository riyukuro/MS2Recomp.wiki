# XML file pattern `SeasonData_{0}.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `SeasonData_{0}.xml` |
| Source unit | `src/ms2/commonfiles/seasondatatable.cpp` |
| Loader | `Load` (0x140791c30) in `src/ms2/commonfiles/seasondatatable.cpp` |
| Category | common |
| Attributes | 7 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `Season`
- `season`

## Element `Season`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `seasonID` | `int` | `m_nSeasonID` |  |  | `ReadData`<br>0x1407927d0 | 522 |
| `seasonName` | `CStringW` | `m_strSeasonName` |  |  | `ReadData`<br>0x1407927d0 | 523 |
| `eventStart` | `CMsTime` | `m_start` |  |  | `ReadData`<br>0x1407927d0 | 524 |
| `eventEnd` | `CMsTime` | `m_end` |  |  | `ReadData`<br>0x1407927d0 | 525 |

## Element `season`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `type` | `CStringA` | `strKind` |  |  | `ReadNames`<br>0x1407931f0 | 620 |
| `id` | `int` | `nSeason` |  |  | `ReadNames`<br>0x1407931f0 | 622 |
| `name` | `CStringW` | `strText` |  |  | `ReadNames`<br>0x1407931f0 | 625 |
