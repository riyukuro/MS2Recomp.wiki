# XML table `UnlimitedEnchantOption.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `UnlimitedEnchantOption.xml` |
| Source unit | `src/ms2/commonfiles/unlimitedenchantoption.cpp` |
| Loader | `Load` (0x1408c37f0) in `src/ms2/commonfiles/`<br>`unlimitedenchantoption.cpp` |
| Category | common |
| Attributes | 8 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `option`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |

## Element `option`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `slot` | `int` | `nSlot` |  |  | `Load`<br>0x1408c37f0 | 154 |
| `grade` | `CString` | `strGrade` |  |  | `Load`<br>0x1408c37f0 | 155 |
| `option{0}` | `UnlimitedEnchantInfo::`<br>`OptionKey` | `nOption` |  |  | `Load`<br>0x1408c37f0 | 187 |
| `value{0}` | `__int64` | `nValue` |  |  | `Load`<br>0x1408c37f0 | 188 |
| `rate{0}` | `float` | `fRate` |  |  | `Load`<br>0x1408c37f0 | 189 |
| `sa_option{0}` | `Unk_SocketSpecialStat` | `nSpecial` |  | `Unk_SocketSpecialStat`<br>(values not<br>recovered) | `Load`<br>0x1408c37f0 | 201 |
| `sa_rate{0}` | `float` | `fSpecialRate` |  |  | `Load`<br>0x1408c37f0 | 202 |
