# XML table `reactorState.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `reactorState.xml` |
| Source unit | `src/ms2/commonfiles/reactordata.cpp` |
| Loader | `Load` (0x14076b7f0) in `src/ms2/commonfiles/reactordata.cpp` |
| Category | common |
| Attributes | 11 (0 partial) |

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |
| `id` | `int` | `m_nId` |  |  | `Load`<br>0x14076a550 | 135 |
| `kfmName` | `CStringA` | `m_strKfmName` | `(empty)` |  | `Load`<br>0x14076a550 | 139 |
| `startAni` | `CStringA` | `m_strStartAni` | `(empty)` |  | `Load`<br>0x14076a550 | 140 |
| `idleAni` | `CStringA` | `m_strIdleAni` | `(empty)` |  | `Load`<br>0x14076a550 | 141 |
| `id` | `int` | `m_nId` |  |  | `Load`<br>0x14076ab40 | 173 |
| `createAnimation` | `ATL::`<br>`CAtlArray<`<br>`CStringA>` | `m_createAnims` |  |  | `Load`<br>0x14076ab40 | 174 |
| `reactAnimation` | `ATL::`<br>`CAtlArray<`<br>`CStringA>` | `m_reactAnims` |  |  | `Load`<br>0x14076ab40 | 175 |
| `reactorStateList` | `CStringA` | `strStates` | `(empty)` |  | `Load`<br>0x14076ab40 | 179 |
| `connectedEffect` | `CStringA` | `m_strConnectedEffect` | `(empty)` |  | `Load`<br>0x14076ab40 | 181 |
| `rewardItemListXml` | `CStringW` | `strXml` |  |  | `Load`<br>0x14076ab40 | 197 |
