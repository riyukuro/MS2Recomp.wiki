# XML table `ItemExchangeScrollTable.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `ItemExchangeScrollTable.xml` |
| Source unit | `src/ms2/commonfiles/itemexchangescrolltable.cpp` |
| Loader | `Load` (0x1405951f0) in `src/ms2/commonfiles/`<br>`itemexchangescrolltable.cpp` |
| Category | common |
| Attributes | 12 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > exchange`
- `ms2 > exchange > exchange`
- `ms2 > exchange > receipe`
- `ms2 > exchange > require`
- `ms2 > exchange > require > item`
- `ms2 > exchange > requireEquip`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |

## Element `ms2 > exchange`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `int` | `nId` |  |  | `Load`<br>0x1405951f0 | 105 |
| `maxGrade` | `int` | `m_nMaxGrade` |  |  | `Load`<br>0x1405951f0 | 109 |
| `tradableCountDeduction` | `int` | `m_nTradableCountDeduction` |  |  | `Load`<br>0x1405951f0 | 110 |

## Element `ms2 > exchange > exchange`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `int` | `m_exchange.m_nId` |  |  | `Load`<br>0x1405951f0 | 121 |
| `count` | `int` | `m_exchange.m_nCount` |  |  | `Load`<br>0x1405951f0 | 123 |

## Element `ms2 > exchange > receipe`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `int` | `m_receipe.m_nId` |  |  | `Load`<br>0x1405951f0 | 114 |
| `count` | `int` | `m_receipe.m_nCount` |  |  | `Load`<br>0x1405951f0 | 116 |

## Element `ms2 > exchange > require`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `meso` | `__int64` | `m_nMeso` |  |  | `Load` 0x1405951f0 | 135 |

## Element `ms2 > exchange > require > item`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `CStringW` | `strItem` |  |  | `Load` 0x1405951f0 | 139 |

## Element `ms2 > exchange > requireEquip`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `int` | `m_requireEquip.m_nId` |  |  | `Load`<br>0x1405951f0 | 128 |
| `count` | `int` | `m_requireEquip.m_nCount` |  |  | `Load`<br>0x1405951f0 | 130 |
