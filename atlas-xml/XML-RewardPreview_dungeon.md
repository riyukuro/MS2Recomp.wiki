# XML table `RewardPreview_dungeon.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `RewardPreview_dungeon.xml` |
| Source unit | `src/ms2/client/ms2/rewardpreviewitem.cpp` |
| Loader | `LoadDungeon` (0x140dc4c60) in `src/ms2/client/ms2/`<br>`rewardpreviewitem.cpp` |
| Category | client |
| Attributes | 5 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > preview`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `reqJobs` | `ATL::`<br>`CAtlArray<`<br>`unsigned>` | `m_reqJobs` |  |  | `Load`<br>0x140dc2f80 | 74 |
| `id` | `unsigned int` | `m_id` |  |  | `Load`<br>0x140dc37b0 | 180 |
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |

## Element `ms2 > preview`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `unsigned int` | `nId` |  |  | `LoadBoss`<br>0x140dc49e0 | 401 |
| `id` | `unsigned int` | `nId` |  |  | `LoadDungeon`<br>0x140dc4c60 | 427 |
