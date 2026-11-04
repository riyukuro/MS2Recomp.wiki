# XML table `tailEffect.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `tailEffect.xml` |
| Source unit | `src/ms2/commonfiles/taileffectdatatable.cpp` |
| Loader | `Load` (0x1408534b0) in `src/ms2/commonfiles/`<br>`taileffectdatatable.cpp` |
| Category | common |
| Attributes | 5 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > tailEffect`

## Element `ms2 > tailEffect`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `int` | `m_nId` |  |  | `Load`<br>0x1408534b0 | 60 |
| `effectPath` | `CString` | `m_strEffectPath` |  |  | `Load`<br>0x1408534b0 | 61 |
| `endEffectPath` | `CString` | `m_strEndEffectPath` |  |  | `Load`<br>0x1408534b0 | 62 |
| `distance` | `float` | `m_fDistance` |  |  | `Load`<br>0x1408534b0 | 63 |
| `speed` | `float` | `m_fSpeed` |  |  | `Load`<br>0x1408534b0 | 64 |
