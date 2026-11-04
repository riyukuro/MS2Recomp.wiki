# XML table `itemSocketScroll.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `itemSocketScroll.xml` |
| Source unit | `src/ms2/commonfiles/itemsocketscrolldata.cpp` |
| Loader | `Load` (0x140624cc0) in `src/ms2/commonfiles/`<br>`itemsocketscrolldata.cpp` |
| Category | common |
| Attributes | 10 (0 partial) |

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |
| `type` | `ItemSocketScrollType` | `eType` |  | `ItemSocketScrollType`<br>(ITEM_SOCKET_SCROLL_TYPE_0=0,<br>ITEM_SOCKET_SCROLL_TYPE_1=1) | `Read`<br>0x140624810 | 63 |
| `minLv` | `unsigned`<br>`short` | `m_nMinLv` |  |  | `Read`<br>0x140624810 | 65 |
| `maxLv` | `unsigned`<br>`short` | `m_nMaxLv` |  |  | `Read`<br>0x140624810 | 66 |
| `slot` | `ATL::`<br>`CAtlArray<`<br>`unsigned`<br>`int>` | `m_arrSlot` |  |  | `Read`<br>0x140624810 | 67 |
| `rank` | `ATL::`<br>`CAtlArray<`<br>`unsigned`<br>`int>` | `m_arrRank` |  |  | `Read`<br>0x140624810 | 68 |
| `tradableCountDeduction` | `bool` | `m_bTradableCountDeduction` |  |  | `Read`<br>0x140624810 | 69 |
| `usePart` | `CString` | `strUsePart` |  |  | `Read`<br>0x140624810 | 71 |
| `successProb` | `unsigned`<br>`int` | `m_nSuccessProb` |  |  | `Read`<br>0x140624ac0 | 112 |
| `openCount` | `unsigned`<br>`int` | `m_nOpenCount` |  |  | `Read`<br>0x140624ac0 | 113 |
