# XML unit beameffectparam

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `(path passed in)` |
| Source unit | `src/ms2/client/ms2/beameffectparam.cpp` |
| Loader | no single loader; readers: `vfunc_1` (0x140a0c3a0), `vfunc_1`<br>(0x140a0c790) |
| Category | client |
| Attributes | 4 (0 partial) |

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `texturePath` | `ATL::`<br>`CAtlArray<`<br>`CString>` | `m_arrTexturePath` |  |  | `vfunc_1`<br>0x140a0c3a0 | 91 |
| `width` | `float` | `m_fWidth` |  |  | `vfunc_1`<br>0x140a0c3a0 | 94 |
| `quality` | `int` | `m_nQuality` |  |  | `vfunc_1`<br>0x140a0c3a0 | 95 |
| `passThroughPoint` | `efd::Point3` | `m_kPassThroughPoint` |  |  | `vfunc_1`<br>0x140a0c790 | 153 |
