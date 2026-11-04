# XML table `ugcHousingPointReward.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `ugcHousingPointReward.xml` |
| Source unit | `src/ms2/commonfiles/masteryinteriortable.cpp` |
| Loader | `LoadRewards` (0x140662ae0) in `src/ms2/commonfiles/`<br>`masteryinteriortable.cpp` |
| Category | common |
| Attributes | 4 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > v`

## Element `ms2 > v`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `housingPoint` | `__int64` | `m_nPoint` |  |  | `LoadRewards`<br>0x140662ae0 | 238 |
| `individualDropBoxId` | `unsigned` | `m_nDropBox` |  |  | `LoadRewards`<br>0x140662ae0 | 239 |
| `icon` | `CString` | `m_strIcon` | `(empty)` |  | `LoadRewards`<br>0x140662ae0 | 240 |
| `stringKey` | `CString` | `m_strKey` | `(empty)` |  | `LoadRewards`<br>0x140662ae0 | 241 |
