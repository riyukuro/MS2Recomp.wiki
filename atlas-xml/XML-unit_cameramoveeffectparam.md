# XML unit cameramoveeffectparam

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `(path passed in)` |
| Source unit | `src/ms2/client/ms2/cameramoveeffectparam.cpp` |
| Loader | no single loader; readers: `vfunc_1` (0x140afe8f0) |
| Category | client |
| Attributes | 7 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `attachInfo`
- `transform`
- `update`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `filePath` | `CString` | `m_strFilePath` |  |  | `vfunc_1`<br>0x140afe8f0 | 54 |

## Element `attachInfo`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `applyNodeTransform` | `bool` | `m_bApplyNodeTransform` |  |  | `vfunc_1`<br>0x140afe8f0 | 76 |
| `parentNode` | `CString` | `m_strParentNode` |  |  | `vfunc_1`<br>0x140afe8f0 | 77 |

## Element `transform`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `translate` | `efd::Point3` | `m_kTranslate` |  |  | `vfunc_1`<br>0x140afe8f0 | 60 |
| `rotation` | `efd::Point3` | `m_kRotation` |  |  | `vfunc_1`<br>0x140afe8f0 | 61 |

## Element `update`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `translate` | `bool` | `bUpdateTranslate` |  |  | `vfunc_1`<br>0x140afe8f0 | 82 |
| `rotation` | `bool` | `bUpdateRotation` |  |  | `vfunc_1`<br>0x140afe8f0 | 83 |
