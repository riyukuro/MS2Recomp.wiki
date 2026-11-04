# XML table `enchantScroll.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `enchantScroll.xml` |
| Source unit | `src/ms2/commonfiles/enchantscrolldata.cpp` |
| Loader | `LoadScrolls` (0x14034de20) in `src/ms2/commonfiles/enchantscrolldata.cpp` |
| Category | common |
| Attributes | 17 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > item`
- `ms2 > scroll`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |
| `minLv` | `unsigned short` | `m_nMinLv` |  |  | `Read` 0x14034d190 | 83 |
| `maxLv` | `unsigned short` | `m_nMaxLv` |  |  | `Read` 0x14034d190 | 84 |
| `isLockTrade` | `bool` | `m_bLockTrade` |  |  | `Read` 0x14034d190 | 85 |
| `disableBreak` | `bool` | `m_bDisableBreak` |  |  | `Read` 0x14034d190 | 86 |
| `grade` | `int` | `m_nGrade` |  |  | `Read` 0x14034d190 | 90 |
| `minGrade` | `int` | `m_nMinGrade` |  |  | `Read` 0x14034d190 | 93 |
| `maxGrade` | `int` | `m_nMaxGrade` |  |  | `Read` 0x14034d190 | 94 |
| `slot` | `CString` | `strSlot` |  |  | `Read` 0x14034d190 | 98 |
| `rank` | `CString` | `strRank` |  |  | `Read` 0x14034d190 | 99 |
| `id` | `int` | `m_nId` |  |  | `Read` 0x14034d660 | 159 |
| `recipeType` | `int` | `m_nRecipeType` |  |  | `Read` 0x14034d660 | 160 |
| `slot` | `int` | `m_nSlot` |  |  | `Read` 0x14034d660 | 161 |
| `rewardScroll` | `CStringW` | `strScroll` |  |  | `Read` 0x14034d660 | 163 |
| `requireMeso` | `__int64` | `m_nMeso` |  |  | `Read` 0x14034d660 | 180 |

## Element `ms2 > item`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `unsigned int` | `nId` |  |  | `LoadItemDataFile` 0x140558260 | 762 |

## Element `ms2 > scroll`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `int` | `nId` |  |  | `LoadScrolls` 0x14034de20 | 256 |
