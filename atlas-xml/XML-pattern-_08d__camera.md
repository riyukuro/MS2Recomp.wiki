# XML file pattern `%s/%08d.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `%s/%08d.xml` |
| Source unit | `src/ms2/client/ms2/camera.cpp` |
| Loader | `LoadMapLocalTargetCamera` (0x140aec0e0) in `src/ms2/client/`<br>`ms2/camera.cpp`; `LoadMapCamera` (0x140aebb30) in `src/ms2/`<br>`client/ms2/camera.cpp` |
| Category | client |
| Attributes | 18 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > localTargetCamera`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `distance` | `float` | `m_distance` |  |  | `vfunc_1`<br>0x140ae8d40 | 569 |
| `hAngle` | `float` | `m_hAngle` |  |  | `vfunc_1`<br>0x140ae8d40 | 570 |
| `vAngle` | `float` | `m_vAngle` |  |  | `vfunc_1`<br>0x140ae8d40 | 571 |
| `zoomOutHeightOffset` | `float` | `m_zoomOutHeightOffset` |  |  | `vfunc_1`<br>0x140ae8d40 | 572 |
| `zoomInHeightOffset` | `float` | `m_zoomInHeightOffset` |  |  | `vfunc_1`<br>0x140ae8d40 | 573 |
| `distanceOffset` | `float` | `m_distanceOffset` |  |  | `vfunc_1`<br>0x140ae9070 | 619 |
| `detachDistance` | `float` | `m_detachDistance` |  |  | `vfunc_1`<br>0x140ae9070 | 620 |
| `viewOffsetZ` | `float` | `m_viewOffsetZ` |  |  | `vfunc_1`<br>0x140ae9070 | 621 |
| `zoomOut` | `float` | `m_zoomOut` |  |  | `vfunc_1`<br>0x140ae9070 | 622 |
| `lerpSpeedMin` | `float` | `m_lerpSpeedMin` |  |  | `vfunc_1`<br>0x140ae9070 | 623 |
| `lerpSpeedMax` | `float` | `m_lerpSpeedMax` |  |  | `vfunc_1`<br>0x140ae9070 | 624 |
| `lerpDelayDistanceMin` | `float` | `m_lerpDelayDistanceMin` |  |  | `vfunc_1`<br>0x140ae9070 | 625 |
| `lerpDelayDistanceMax` | `float` | `m_lerpDelayDistanceMax` |  |  | `vfunc_1`<br>0x140ae9070 | 626 |

## Element `ms2 > localTargetCamera`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `DWORD` | `nId` |  |  | `LoadMapLocalTargetCamera`<br>0x140aec0e0 | 1781 |
| `fov` | `void*` | `setup.m_setting.m_0` |  |  | `LoadMapLocalTargetCamera`<br>0x140aec0e0 | 1800 |
| `rotation` | `efd::`<br>`Point3` | `setup.m_setting.m_18` |  |  | `LoadMapLocalTargetCamera`<br>0x140aec0e0 | 1801 |
| `targetDistance` | `int` | `setup.m_38` |  |  | `LoadMapLocalTargetCamera`<br>0x140aec0e0 | 1802 |
| `offsetPosition` | `efd::`<br>`Point3` | `setup.m_40` |  |  | `LoadMapLocalTargetCamera`<br>0x140aec0e0 | 1803 |
