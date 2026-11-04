# XML table `itemSocket.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `itemSocket.xml` |
| Source unit | `src/ms2/commonfiles/itemsocketsystemutil.cpp` |
| Loader | `Load` (0x14062cbc0) in `src/ms2/commonfiles/itemsocketsystemutil.cpp` |
| Category | common |
| Attributes | 6 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > $strItemSocket`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710` 0x14028f710 | 1048 |

## Element `ms2 > $strItemSocket`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `int` | `nItemId` |  |  | `Load` 0x14062cbc0 | 1393 |
| `maxCount` | `int` | `m_nMaxCount` |  |  | `Load` 0x14062cbc0 | 1403 |
| `openType` | `int` | `nOpenType` |  |  | `Load` 0x14062cbc0 | 1405 |
| `randomOpenRange` | `ATL::CAtlArray<`<br>`unsigned>` | `range` |  |  | `Load` 0x14062cbc0 | 1410 |
| `fixOpenCount` | `int` | `nCount` |  |  | `Load` 0x14062cbc0 | 1417 |
