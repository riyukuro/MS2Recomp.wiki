# XML table `worldMapFieldNameInfo.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `worldMapFieldNameInfo.xml` |
| Source unit | `src/ms2/guess/worldmapmanager.cpp` |
| Loader | `LoadFieldNameInfo` (0x141b96930) in `src/ms2/guess/`<br>`worldmapmanager.cpp` |
| Category | guess |
| Attributes | 6 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > key`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |

## Element `ms2 > key`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `mapCode` | `unsigned` | `nId` |  |  | `LoadFieldNameInfo`<br>0x141b96930 | 576 |
| `align` | `CString` | `strAlign` |  |  | `LoadFieldNameInfo`<br>0x141b96930 | 583 |
| `tagMovie` | `CString` | `strMovie` |  |  | `LoadFieldNameInfo`<br>0x141b96930 | 586 |
| `alignOffsetX` | `int` | `m_68` |  |  | `LoadFieldNameInfo`<br>0x141b96930 | 588 |
| `alignOffsetY` | `int` | `m_6c` |  |  | `LoadFieldNameInfo`<br>0x141b96930 | 589 |
