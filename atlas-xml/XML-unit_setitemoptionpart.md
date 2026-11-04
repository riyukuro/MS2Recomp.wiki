# XML unit setitemoptionpart

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `(path passed in)` |
| Source unit | `src/ms2/commonfiles/setitemoptionpart.cpp` |
| Loader | no single loader; readers: `Load` (0x1407bc580) |
| Category | common |
| Attributes | 6 (0 partial) |

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `count` | `int` | `m_nCount` |  |  | `Load`<br>0x1407bc580 | 33 |
| `additionalEffectID` | `ATL::`<br>`CAtlArray<`<br>`unsigned`<br>`int>` | `m_effectIds` |  |  | `Load`<br>0x1407bc580 | 39 |
| `additionalEffectLevel` | `ATL::`<br>`CAtlArray<`<br>`unsigned`<br>`short>` | `m_effectLevels` |  |  | `Load`<br>0x1407bc580 | 40 |
| `animationPrefix` | `CStringA` | `m_animationPrefix` |  |  | `Load`<br>0x1407bc580 | 46 |
| `setEffect` | `CStringA` | `m_setEffect` |  |  | `Load`<br>0x1407bc580 | 47 |
| `groundAttribute` | `CStringA` | `m_groundAttribute` |  |  | `Load`<br>0x1407bc580 | 48 |
