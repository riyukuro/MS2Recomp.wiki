# XML table `arcadeReward.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `arcadeReward.xml` |
| Source unit | `src/ms2/commonfiles/arcademaindata.cpp` |
| Loader | `LoadReward` (0x1401a31a0) in `src/ms2/commonfiles/`<br>`arcademaindata.cpp` |
| Category | common |
| Attributes | 5 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > arcadeGame`
- `ms2 > arcadeGame > reward`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |

## Element `ms2 > arcadeGame`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `arcadeId` | `int` | `nArcadeId` |  |  | `LoadReward`<br>0x1401a31a0 | 146 |

## Element `ms2 > arcadeGame > reward`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `round` | `int` | `m_nRound` |  |  | `LoadReward`<br>0x1401a31a0 | 157 |
| `expRate` | `float` | `m_fExpRate` |  |  | `LoadReward`<br>0x1401a31a0 | 158 |
| `meso` | `__int64` | `m_nMeso` |  |  | `LoadReward`<br>0x1401a31a0 | 159 |
