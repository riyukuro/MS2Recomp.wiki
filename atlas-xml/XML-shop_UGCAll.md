# XML table `shop_UGCAll.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `shop_UGCAll.xml` |
| Source unit | `src/ms2/commonfiles/pricetable.cpp` |
| Loader | `Load` (0x140738ba0) in `src/ms2/commonfiles/pricetable.cpp` |
| Category | common |
| Attributes | 7 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > key`

## Element `ms2 > key`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `unsigned` | `nId` |  |  | `LoadHousing`<br>0x140738e60 | 125 |
| `ugcHousingBuy` | `bool` | `bBuy` |  |  | `LoadHousing`<br>0x140738e60 | 127 |
| `ugcHousingDefaultPrice` | `__int64` | `nPrice` |  |  | `LoadHousing`<br>0x140738e60 | 129 |
| `ugcHousingMoneyType` | `unsigned` | `nMoneyType` |  |  | `LoadHousing`<br>0x140738e60 | 131 |
| `id` | `int` | `nId` |  |  | `LoadSalary`<br>0x1407390e0 | 158 |
| `SalaryType` | `int` | `salary.m_nType` |  |  | `LoadSalary`<br>0x1407390e0 | 160 |
| `SalaryAmount` | `int` | `salary.m_nAmount` |  |  | `LoadSalary`<br>0x1407390e0 | 161 |
