# XML table `itemRemakeScroll.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `itemRemakeScroll.xml` |
| Source unit | `src/ms2/commonfiles/itemremakescrolldata.cpp` |
| Loader | `Load` (0x140615700) in `src/ms2/commonfiles/itemremakescrolldata.cpp` |
| Category | common |
| Attributes | 10 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `remakeScroll`

## Element `remakeScroll`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `int` | `nId` |  |  | `Load` 0x140615700 | 167 |
| `minLv` | `unsigned short` | `m_nLevelMin` |  |  | `Load` 0x140615700 | 173 |
| `maxLv` | `unsigned short` | `m_nLevelMax` |  |  | `Load` 0x140615700 | 174 |
| `rank` | `ATL::CAtlArray<unsigned>` | `m_arrRanks` |  |  | `Load` 0x140615700 | 175 |
| `slot` | `ATL::CAtlArray<unsigned>` | `m_arrSlots` |  |  | `Load` 0x140615700 | 176 |
| `onlyPet` | `int` | `m_nPetKind` |  |  | `Load` 0x140615700 | 177 |
| `item` | `ATL::CAtlArray<unsigned>` | `m_arrItemTypes` |  |  | `Load` 0x140615700 | 178 |
| `representOpValue` | `RemakeScrollOpValue` | `m_nLockOption` |  | `RemakeScrollOpValue` (RemakeScrollOpValueNone=0) | `Load` 0x140615700 | 179 |
| `addOpKind` | `RemakeScrollOpKind` | `m_nOptionKind` |  | `RemakeScrollOpKind` (RemakeScrollOpKindNone=0) | `Load` 0x140615700 | 180 |
| `addOpValue` | `RemakeScrollOpValue` | `m_nOptionValue` |  | `RemakeScrollOpValue` (RemakeScrollOpValueNone=0) | `Load` 0x140615700 | 181 |
