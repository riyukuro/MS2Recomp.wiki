# XML table `Eff_AfterImage.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `Eff_AfterImage.xml` |
| Source unit | `src/ms2/client/ms2/usercommandcli.cpp` |
| Loader | `ShowEffectAfterimage` (0x1413687d0) in `src/ms2/client/ms2/`<br>`usercommandcli.cpp` |
| Category | client |
| Attributes | 6 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > adaptive`
- `ms2 > default`
- `ms2 > e`
- `ms2 > effects > unit`

## Element `ms2 > adaptive`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `baseframe` | `int` | `m_nBaseFrame` |  |  | `LoadLimitCount`<br>0x1411b8d20 | 232 |

## Element `ms2 > default`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `maxcount` | `int` | `m_nMaxCount` |  |  | `LoadLimitCount`<br>0x1411b8d20 | 228 |

## Element `ms2 > e`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `p` | `CString` | `strName` |  |  | `LoadBenchmark`<br>0x1411b9900 | 379 |
| `t` | `int` | `nTime` |  |  | `LoadBenchmark`<br>0x1411b9900 | 380 |

## Element `ms2 > effects > unit`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `CString` | `strName` |  |  | `LoadLimitCount`<br>0x1411b8d20 | 243 |
| `count` | `int` | `nCount` |  |  | `LoadLimitCount`<br>0x1411b8d20 | 244 |
