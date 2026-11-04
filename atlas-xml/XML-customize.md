# XML table `./data/xml/camera/customize.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `./data/xml/camera/customize.xml` |
| Source unit | `src/ms2/client/ms2/uicameraeditdialog.cpp` |
| Loader | `LoadCustomizeCamera` (0x1418de2b0) in `src/ms2/client/ms2/`<br>`uicameraeditdialog.cpp` |
| Category | client |
| Attributes | 6 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > camera`

## Element `ms2 > camera`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `fov` | `float` | `m_fFov` |  |  | `LoadCustomizeCamera`<br>0x1418de2b0 | 459 |
| `distance` | `float` | `m_fDistance` |  |  | `LoadCustomizeCamera`<br>0x1418de2b0 | 460 |
| `zoomIn` | `float` | `m_fZoomIn` |  |  | `LoadCustomizeCamera`<br>0x1418de2b0 | 461 |
| `zoomOut` | `float` | `m_fZoomOut` |  |  | `LoadCustomizeCamera`<br>0x1418de2b0 | 462 |
| `direction` | `NiPoint3` | `m_vDirection` |  |  | `LoadCustomizeCamera`<br>0x1418de2b0 | 463 |
| `rotation` | `NiPoint3` | `m_vRotation` |  |  | `LoadCustomizeCamera`<br>0x1418de2b0 | 464 |
