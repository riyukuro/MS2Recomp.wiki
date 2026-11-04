# XML unit blackmarketitemoption

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `(path passed in)` |
| Source unit | `src/ms2/commonfiles/blackmarketitemoption.cpp` |
| Loader | no single loader; readers: `Load` (0x1401c3da0), `ReadTabs`<br>(0x1401c4670) |
| Category | common |
| Attributes | 11 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `option`
- `stat_table`
- `stat_table > stat`
- `tab`

## Element `option`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `unsigned int` | `nId` |  |  | `Load` 0x1401c3da0 | 1122 |

## Element `stat_table`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `unsigned int` | `nId` |  |  | `Load` 0x1401c3da0 | 1085 |

## Element `stat_table > stat`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `percent` | `int` | `m_nPercent` |  |  | `Load` 0x1401c3da0 | 1096 |
| `default` | `float` | `m_fDefault` |  |  | `Load` 0x1401c3da0 | 1097 |

## Element `tab`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `name` | `int` | `nName` |  |  | `ReadTabs`<br>0x1401c4670 | 1187 |
| `category` | `CStringA` | `m_strCategory` | `(empty)` |  | `ReadTabs`<br>0x1401c4670 | 1199 |
| `priority` | `int` | `m_nPriority` |  |  | `ReadTabs`<br>0x1401c4670 | 1200 |
| `id` | `int` | `m_nId` |  |  | `ReadTabs`<br>0x1401c4670 | 1201 |
| `option_id` | `int` | `m_nOptionId` |  |  | `ReadTabs`<br>0x1401c4670 | 1202 |
| `auto_complete_name` | `bool` | `m_bAutoCompleteName` |  |  | `ReadTabs`<br>0x1401c4670 | 1203 |
| `showIncludeLowTab` | `bool` | `m_bShowIncludeLowTab` |  |  | `ReadTabs`<br>0x1401c4670 | 1204 |
