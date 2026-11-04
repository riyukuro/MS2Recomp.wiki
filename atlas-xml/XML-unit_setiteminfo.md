# XML unit setiteminfo

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `(path passed in)` |
| Source unit | `src/ms2/commonfiles/setiteminfo.cpp` |
| Loader | no single loader; readers: `Load` (0x1407ad2f0) |
| Category | common |
| Attributes | 4 (0 partial) |

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `int` | `m_nId` |  |  | `Load`<br>0x1407ad2f0 | 42 |
| `showEffectIfItsSetItemMotion` | `bool` | `m_bShowEffect` |  |  | `Load`<br>0x1407ad2f0 | 43 |
| `isDisableTooltip` | `bool` | `m_bDisableTooltip` |  |  | `Load`<br>0x1407ad2f0 | 44 |
| `itemIDs` | `ATL::`<br>`CAtlArray<`<br>`MS2Ptr<`<br>`CItem> >` | `m_items` |  |  | `Load`<br>0x1407ad2f0 | 45 |
