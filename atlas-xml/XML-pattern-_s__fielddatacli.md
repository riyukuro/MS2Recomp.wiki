# XML file pattern `./Data/Xml/MapXblock/%s.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `./Data/Xml/MapXblock/%s.xml` |
| Source unit | `src/ms2/client/ms2/fielddatacli.cpp` |
| Loader | `LoadXBlock` (0x140a56690) in `src/ms2/client/ms2/`<br>`fielddatacli.cpp` |
| Category | client |
| Attributes | 21 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `edit`
- `frustum`
- `image`
- `ms2 > clientProperty`
- `ms2 > fog`
- `ms2 > heightfog`
- `screen`

## Element `edit`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `zoomfactor` | `float` | `m_fZoomFactor` |  |  | `FUN_140a55df0`<br>0x140a55df0 | 382 |

## Element `frustum`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `left` | `float` | `m_frustum.m_fLeft` |  |  | `FUN_140a55df0`<br>0x140a55df0 | 334 |
| `right` | `float` | `m_frustum.m_fRight` |  |  | `FUN_140a55df0`<br>0x140a55df0 | 335 |
| `top` | `float` | `m_frustum.m_fTop` |  |  | `FUN_140a55df0`<br>0x140a55df0 | 336 |
| `bottom` | `float` | `m_frustum.m_fBottom` |  |  | `FUN_140a55df0`<br>0x140a55df0 | 337 |
| `near` | `float` | `m_frustum.m_fNear` |  |  | `FUN_140a55df0`<br>0x140a55df0 | 338 |
| `far` | `float` | `m_frustum.m_fFar` |  |  | `FUN_140a55df0`<br>0x140a55df0 | 339 |

## Element `image`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `left` | `float` | `m_rcImage.l` |  |  | `FUN_140a55df0`<br>0x140a55df0 | 359 |
| `right` | `Matrix4x4` | `m_rcImage.r` |  |  | `FUN_140a55df0`<br>0x140a55df0 | 360 |
| `top` | `ValueType` | `m_rcImage.t` |  | `ValueType`<br>(VT_Undefined=0x00,<br>VT_Null=0x01,<br>VT_Boolean=0x02,<br>VT_Int=0x03,<br>VT_UInt=0x04,<br>VT_Number=0x05,<br>VT_String=0x06,<br>VT_StringW=0x07,<br>...) | `FUN_140a55df0`<br>0x140a55df0 | 361 |
| `bottom` | `__int64` | `m_rcImage.b` |  |  | `FUN_140a55df0`<br>0x140a55df0 | 362 |

## Element `ms2 > clientProperty`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `bgDay` | `CString` | `m_strBgDay` |  |  | `LoadXBlock`<br>0x140a56690 | 429 |

## Element `ms2 > fog`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `near` | `float` | `m_fFogNear` |  |  | `LoadXBlock`<br>0x140a56690 | 407 |
| `far` | `float` | `m_fFogFar` |  |  | `LoadXBlock`<br>0x140a56690 | 408 |

## Element `ms2 > heightfog`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `upper` | `float` | `m_fHeightFogUpper` |  |  | `LoadXBlock`<br>0x140a56690 | 417 |
| `lower` | `float` | `m_fHeightFogLower` |  |  | `LoadXBlock`<br>0x140a56690 | 418 |
| `percentage` | `float` | `m_fHeightFogPercentage` |  |  | `LoadXBlock`<br>0x140a56690 | 419 |

## Element `screen`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `left` | `float` | `m_rcScreen.l` |  |  | `FUN_140a55df0`<br>0x140a55df0 | 348 |
| `right` | `Matrix4x4` | `m_rcScreen.r` |  |  | `FUN_140a55df0`<br>0x140a55df0 | 349 |
| `top` | `ValueType` | `m_rcScreen.t` |  | `ValueType`<br>(VT_Undefined=0x00,<br>VT_Null=0x01,<br>VT_Boolean=0x02,<br>VT_Int=0x03,<br>VT_UInt=0x04,<br>VT_Number=0x05,<br>VT_String=0x06,<br>VT_StringW=0x07,<br>...) | `FUN_140a55df0`<br>0x140a55df0 | 350 |
| `bottom` | `__int64` | `m_rcScreen.b` |  |  | `FUN_140a55df0`<br>0x140a55df0 | 351 |
