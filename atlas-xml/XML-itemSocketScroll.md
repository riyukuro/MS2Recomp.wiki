# XML table `itemSocketScroll.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `itemSocketScroll.xml` |
| Source unit | `src/ms2/commonfiles/itemsocketscrolldata.cpp` |
| Loader | `Load` (0x140624cc0) in `src/ms2/commonfiles/itemsocketscrolldata.cpp` |
| Category | common |
| Attributes | 10 (0 partial) |

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710` 0x14028f710 | 1048 |
| `type` | `ItemSocketScrollType` | `eType` |  | `ItemSocketScrollType` (ITEM_SOCKET_SCROLL_TYPE_0=0, ITEM_SOCKET_SCROLL_TYPE_1=1) | `Read` 0x140624810 | 63 |
| `minLv` | `unsigned short` | `m_nMinLv` |  |  | `Read` 0x140624810 | 65 |
| `maxLv` | `unsigned short` | `m_nMaxLv` |  |  | `Read` 0x140624810 | 66 |
| `slot` | `ATL::CAtlArray<unsigned int>` | `m_arrSlot` |  |  | `Read` 0x140624810 | 67 |
| `rank` | `ATL::CAtlArray<unsigned int>` | `m_arrRank` |  |  | `Read` 0x140624810 | 68 |
| `tradableCountDeduction` | `bool` | `m_bTradableCountDeduction` |  |  | `Read` 0x140624810 | 69 |
| `usePart` | `CString` | `strUsePart` |  |  | `Read` 0x140624810 | 71 |
| `successProb` | `unsigned int` | `m_nSuccessProb` |  |  | `Read` 0x140624ac0 | 112 |
| `openCount` | `unsigned int` | `m_nOpenCount` |  |  | `Read` 0x140624ac0 | 113 |
