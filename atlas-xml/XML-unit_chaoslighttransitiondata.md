# XML unit chaoslighttransitiondata

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `(path passed in)` |
| Source unit | `src/ms2/client/ms2/chaoslighttransitiondata.cpp` |
| Loader | no single loader; readers: `vfunc_1` (0x141045a60) |
| Category | client |
| Attributes | 10 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `transition`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `node` | `CString` | `m_strNode` |  |  | `vfunc_1`<br>0x141045a60 | 117 |
| `fresnelBoost` | `float` | `m_fFresnelBoost` |  |  | `vfunc_1`<br>0x141045a60 | 118 |
| `fresnelExponent` | `float` | `m_fFresnelExponent` |  |  | `vfunc_1`<br>0x141045a60 | 119 |
| `dimmer` | `float` | `m_fDimmer` |  |  | `vfunc_1`<br>0x141045a60 | 120 |
| `blink` | `bool` | `m_bBlink` |  |  | `vfunc_1`<br>0x141045a60 | 121 |
| `blinkBoostStart` | `int` | `m_nBlinkBoostStart` |  |  | `vfunc_1`<br>0x141045a60 | 122 |
| `layer` | `int` | `m_nLayer` |  |  | `vfunc_1`<br>0x141045a60 | 123 |

## Element `transition`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `fresnelBoost` | `bool` | `spData.operator` |  |  | `vfunc_1`<br>0x141045a60 | 157 |
| `fresnelExponent` | `bool` | `spData.operator` |  |  | `vfunc_1`<br>0x141045a60 | 158 |
| `dimmer` | `bool` | `spData.operator` |  |  | `vfunc_1`<br>0x141045a60 | 159 |
