# XML table `mastery.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `mastery.xml` |
| Source unit | `src/ms2/commonfiles/masterytable.cpp` |
| Loader | `LoadMastery` (0x140669c90) in `src/ms2/commonfiles/masterytable.cpp` |
| Category | common |
| Attributes | 7 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > mastery`
- `ms2 > mastery > v`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710` 0x14028f710 | 1048 |

## Element `ms2 > mastery`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `type` | `int` | `nType` |  |  | `LoadMastery` 0x140669c90 | 188 |

## Element `ms2 > mastery > v`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `value` | `int` | `m_nValue` |  |  | `LoadMastery`<br>0x140669c90 | 196 |
| `grade` | `int` | `m_nGrade` |  |  | `LoadMastery`<br>0x140669c90 | 197 |
| `rewardJobItemID` | `ATL::CAtlArray<`<br>`unsigned>` | `ids` |  |  | `LoadMastery`<br>0x140669c90 | 201 |
| `rewardJobItemRank` | `ATL::CAtlArray<`<br>`int>` | `ranks` |  |  | `LoadMastery`<br>0x140669c90 | 202 |
| `rewardJobItemCount` | `ATL::CAtlArray<`<br>`int>` | `counts` |  |  | `LoadMastery`<br>0x140669c90 | 203 |
