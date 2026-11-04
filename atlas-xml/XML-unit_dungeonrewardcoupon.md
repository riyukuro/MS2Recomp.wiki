# XML unit dungeonrewardcoupon

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `(path passed in)` |
| Source unit | `src/ms2/commonfiles/dungeonrewardcoupon.cpp` |
| Loader | no single loader; readers: `Load` (0x14031c5b0), `ReadValueList`<br>(0x14031c740) |
| Category | common |
| Attributes | 5 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `$pszName`

## Element `$pszName`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `v` | `unsigned int` | `nValue` |  |  | `ReadValueList`<br>0x14031c740 | 53 |

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `unsigned`<br>`int` | `m_id` |  |  | `Load`<br>0x14031c5b0 | 76 |
| `baseItemID` | `unsigned`<br>`int` | `m_baseItemID` |  |  | `Load`<br>0x14031c5b0 | 78 |
| `maxExtraCount` | `unsigned`<br>`int` | `m_maxExtraCount` |  |  | `Load`<br>0x14031c5b0 | 79 |
| `canBuyInMeratMarket` | `bool` | `m_canBuyInMeratMarket` |  |  | `Load`<br>0x14031c5b0 | 81 |
