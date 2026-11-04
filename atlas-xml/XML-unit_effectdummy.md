# XML unit effectdummy

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `(path passed in)` |
| Source unit | `src/ms2/client/ms2/effectdummy.cpp` |
| Loader | no single loader; readers: `Parse` (0x140a511b0) |
| Category | client |
| Attributes | 7 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `attachInfo`
- `transform`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `name` | `CStringW` | `m_strName` |  |  | `Parse` 0x140a511b0 | 81 |

## Element `attachInfo`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `parentNode` | `CString` | `m_strParentNode` |  |  | `Parse`<br>0x140a511b0 | 85 |
| `applyWorldTransform` | `bool` | `m_bApplyWorldTransform` |  |  | `Parse`<br>0x140a511b0 | 86 |
| `applyLocalScale` | `bool` | `m_bApplyLocalScale` |  |  | `Parse`<br>0x140a511b0 | 87 |

## Element `transform`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `translate` | `NiPoint3` | `m_vTranslate` |  |  | `Parse`<br>0x140a511b0 | 92 |
| `rotation` | `NiPoint3` | `m_vRotation` |  |  | `Parse`<br>0x140a511b0 | 93 |
| `scale` | `float` | `m_fScale` |  |  | `Parse`<br>0x140a511b0 | 94 |
