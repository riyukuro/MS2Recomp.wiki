# XML unit guideaction

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `(path passed in)` |
| Source unit | `src/ms2/client/ms2/guideaction.cpp` |
| Loader | no single loader; readers: `vfunc_2` (0x141382ea0), `vfunc_2`<br>(0x141383000), `vfunc_2` (0x1413831b0), `vfunc_2` (0x141383910),<br>`vfunc_2` (0x141383cb0) |
| Category | client |
| Attributes | 41 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `$pszName`
- `cube`
- `text`

## Element `$pszName`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `v` | `int` | `nValue` |  |  | `ReadValueList`<br>0x141386ab0 | 201 |
| `v` | `CStringA` | `strValue` |  |  | `ReadValueList`<br>0x141386b50 | 214 |

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `isOn` | `int` | `m_isOn` |  |  | `vfunc_2`<br>0x141382ea0 | 328 |
| `dialogID` | `unsigned` | `m_dialogID` |  |  | `vfunc_2`<br>0x141383000 | 371 |
| `dialogName` | `CStringA` | `m_dialogName` |  |  | `vfunc_2`<br>0x141383000 | 372 |
| `path` | `ATL::`<br>`CAtlArray<`<br>`CString>` | `m_path` |  |  | `vfunc_2`<br>0x1413831b0 | 416 |
| `dialogName` | `CStringA` | `m_dialogName` |  |  | `vfunc_2`<br>0x141383910 | 554 |
| `entityId` | `int` | `m_entityId` |  |  | `vfunc_2`<br>0x141383cb0 | 620 |
| `entityId` | `int` | `m_entityId` |  |  | `vfunc_2`<br>0x141384130 | 705 |
| `textId` | `unsigned` | `m_textId` |  |  | `vfunc_2`<br>0x141384130 | 706 |
| `isNotClose` | `int` | `m_isNotClose` |  |  | `vfunc_2`<br>0x141384130 | 707 |
| `offset` | `efd::Point3` | `m_offset` |  |  | `vfunc_2`<br>0x141384560 | 805 |
| `direction` | `Vector3` | `m_direction` |  |  | `vfunc_2`<br>0x141384560 | 806 |
| `align` | `int` | `m_align` |  |  | `vfunc_2`<br>0x141384560 | 807 |
| `dialogID` | `unsigned` | `m_dialogID` |  |  | `vfunc_2`<br>0x141384a70 | 900 |
| `dialogName` | `CStringA` | `m_dialogName` |  |  | `vfunc_2`<br>0x141384a70 | 901 |
| `customPosType` | `CStringA` | `m_customPosType` |  |  | `vfunc_2`<br>0x141384a70 | 903 |
| `customPosValue` | `int` | `m_customPosValue` |  |  | `vfunc_2`<br>0x141384a70 | 904 |
| `childName` | `CStringA` | `strChildName` |  |  | `vfunc_2`<br>0x141384a70 | 906 |
| `childIndex` | `int` | `m_childIndex` |  |  | `vfunc_2`<br>0x141384a70 | 908 |
| `entityId` | `unsigned`<br>`__int64` | `m_entityId` |  |  | `vfunc_2`<br>0x141384e80 | 956 |
| `isAtOpen` | `int` | `m_isAtOpen` |  |  | `vfunc_2`<br>0x141384e80 | 957 |
| `isUse` | `int` | `m_isUse` |  |  | `vfunc_2`<br>0x141385400 | 1073 |
| `id` | `int` | `m_id` |  |  | `vfunc_2`<br>0x141385570 | 1113 |
| `isUseCinematicCutScene` | `int` | `m_isUseCinematicCutScene` |  |  | `vfunc_2`<br>0x1413856d0 | 1147 |
| `endInterpolationTime` | `float` | `m_endInterpolationTime` |  |  | `vfunc_2`<br>0x1413856d0 | 1148 |
| `recommendCode` | `unsigned` | `m_recommendCode` |  |  | `vfunc_2`<br>0x141385c70 | 1232 |
| `eventID` | `unsigned` | `m_eventID` |  |  | `vfunc_2`<br>0x141385e00 | 1267 |
| `menuID` | `unsigned` | `m_menuID` |  |  | `vfunc_2`<br>0x141385f80 | 1302 |
| `enabled` | `int` | `m_enabled` |  |  | `vfunc_2`<br>0x141385f80 | 1303 |
| `usm` | `CStringA` | `m_usm` |  |  | `vfunc_2`<br>0x141386250 | 1369 |
| `scriptID` | `unsigned` | `m_scriptID` |  |  | `vfunc_2`<br>0x141386250 | 1370 |
| `illust` | `CStringA` | `m_illust` |  |  | `vfunc_2`<br>0x141386250 | 1371 |
| `duration` | `unsigned`<br>`long` | `m_duration` |  |  | `vfunc_2`<br>0x141386250 | 1372 |
| `voice` | `CStringA` | `m_voice` |  |  | `vfunc_2`<br>0x141386250 | 1373 |
| `sound` | `int` | `m_sound` |  |  | `vfunc_2`<br>0x141386250 | 1374 |

## Element `cube`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `pos` | `efd::Point3` | `cube.m_pos` |  |  | `vfunc_2`<br>0x1413831b0 | 424 |
| `rotate` | `efd::Point3` | `cube.m_rotate` |  |  | `vfunc_2`<br>0x1413831b0 | 425 |
| `scale` | `float` | `cube.m_scale` |  |  | `vfunc_2`<br>0x1413831b0 | 426 |

## Element `text`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `textId` | `unsigned` | `step.m_textId` |  |  | `vfunc_2`<br>0x141383cb0 | 624 |
| `waitTick` | `unsigned` | `step.m_waitTick` |  |  | `vfunc_2`<br>0x141383cb0 | 625 |
