# XML table `itemRemakeScroll.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `itemRemakeScroll.xml` |
| Source unit | `src/ms2/commonfiles/itemremakescrolldata.cpp` |
| Loader | `Load` (0x140615700) in `src/ms2/commonfiles/`<br>`itemremakescrolldata.cpp` |
| Category | common |
| Attributes | 10 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `remakeScroll`

## Element `remakeScroll`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `int` | `nId` |  |  | `Load`<br>0x140615700 | 167 |
| `minLv` | `unsigned`<br>`short` | `m_nLevelMin` |  |  | `Load`<br>0x140615700 | 173 |
| `maxLv` | `unsigned`<br>`short` | `m_nLevelMax` |  |  | `Load`<br>0x140615700 | 174 |
| `rank` | `ATL::`<br>`CAtlArray<`<br>`unsigned>` | `m_arrRanks` |  |  | `Load`<br>0x140615700 | 175 |
| `slot` | `ATL::`<br>`CAtlArray<`<br>`unsigned>` | `m_arrSlots` |  |  | `Load`<br>0x140615700 | 176 |
| `onlyPet` | `int` | `m_nPetKind` |  |  | `Load`<br>0x140615700 | 177 |
| `item` | `ATL::`<br>`CAtlArray<`<br>`unsigned>` | `m_arrItemTypes` |  |  | `Load`<br>0x140615700 | 178 |
| `representOpValue` | `RemakeScrollOpValue` | `m_nLockOption` |  | `RemakeScrollOpValue`<br>(RemakeScrollOpValueNone=0) | `Load`<br>0x140615700 | 179 |
| `addOpKind` | `RemakeScrollOpKind` | `m_nOptionKind` |  | `RemakeScrollOpKind`<br>(RemakeScrollOpKindNone=0) | `Load`<br>0x140615700 | 180 |
| `addOpValue` | `RemakeScrollOpValue` | `m_nOptionValue` |  | `RemakeScrollOpValue`<br>(RemakeScrollOpValueNone=0) | `Load`<br>0x140615700 | 181 |
