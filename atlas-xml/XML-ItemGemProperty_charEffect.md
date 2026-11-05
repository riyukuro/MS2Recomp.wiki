# XML table `ItemGemProperty_charEffect.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `ItemGemProperty_charEffect.xml` |
| Source unit | `src/ms2/commonfiles/itemgempropertytable.cpp` |
| Loader | `Load` (0x1405abe50) in `src/ms2/commonfiles/`<br>`itemgempropertytable.cpp` |
| Category | common |
| Attributes | 13 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > $strTag`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |
| `rotation` | `efd::`<br>`Point3` | `m_ptRotation` |  |  | `vfunc_1`<br>0x1405ac760 | 177 |
| `kf` | `CString` | `m_strKf` |  |  | `vfunc_1`<br>0x1405ac860 | 186 |
| `idleEffect` | `CString` | `m_strIdleEffect` |  |  | `vfunc_1`<br>0x1405ac860 | 187 |
| `runEffect` | `CString` | `m_strRunEffect` |  |  | `vfunc_1`<br>0x1405ac860 | 188 |
| `dashEffect` | `CString` | `m_strDashEffect` |  |  | `vfunc_1`<br>0x1405ac860 | 189 |
| `EffectMale` | `CString` | `m_strMale` |  |  | `vfunc_1`<br>0x1405acb20 | 239 |
| `EffectFemale` | `CString` | `m_strFemale` |  |  | `vfunc_1`<br>0x1405acb20 | 240 |
| `EffectCouple_Diff` | `CString` | `m_strCoupleDiff` |  |  | `vfunc_1`<br>0x1405acb20 | 241 |
| `EffectCouple_Same_M` | `CString` | `m_strCoupleSameM` |  |  | `vfunc_1`<br>0x1405acb20 | 242 |
| `EffectCouple_Same_F` | `CString` | `m_strCoupleSameF` |  |  | `vfunc_1`<br>0x1405acb20 | 243 |
| `Effect` | `CString` | `m_strEffect` |  |  | `vfunc_1`<br>0x1405acd40 | 270 |

## Element `ms2 > $strTag`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `unsigned` | `nId` |  |  | `LoadGems` | 328 |
