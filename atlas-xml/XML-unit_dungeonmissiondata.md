# XML unit dungeonmissiondata

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `(path passed in)` |
| Source unit | `src/ms2/commonfiles/dungeonmissiondata.cpp` |
| Loader | no single loader; readers: `Load` (0x140314960), `Create`<br>(0x140314d60), `Load` (0x140314fd0), `Load` (0x140315110), `Load`<br>(0x140315220) |
| Category | common |
| Attributes | 19 (0 partial) |

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `int` | `m_id` |  |  | `Load`<br>0x140314960 | 96 |
| `type` | `int` | `m_type` |  |  | `Load`<br>0x140314960 | 97 |
| `maxScore` | `short` | `m_maxScore` |  |  | `Load`<br>0x140314960 | 98 |
| `applyCount` | `short` | `m_applyCount` |  |  | `Load`<br>0x140314960 | 99 |
| `isPenaltyType` | `bool` | `m_isPenaltyType` |  |  | `Load`<br>0x140314960 | 100 |
| `type` | `CStringW` | `strType` |  |  | `Create`<br>0x140314d60 | 159 |
| `value1` | `int` | `m_value1` |  |  | `Load`<br>0x140314fd0 | 193 |
| `value2` | `int` | `m_value2` |  |  | `Load`<br>0x140314fd0 | 194 |
| `value1` | `std::set<`<br>`unsigned>` | `m_value1` |  |  | `Load`<br>0x140315110 | 227 |
| `value1` | `std::set<`<br>`unsigned>` | `m_value1` |  |  | `Load`<br>0x140315220 | 253 |
| `value2` | `int` | `m_value2` |  |  | `Load`<br>0x140315220 | 254 |
| `value1` | `std::set<`<br>`unsigned>` | `m_value1` |  |  | `Load`<br>0x1403153c0 | 284 |
| `value2` | `int` | `m_value2` |  |  | `Load`<br>0x1403153c0 | 285 |
| `value1` | `std::set<`<br>`unsigned>` | `m_value1` |  |  | `Load`<br>0x1403154e0 | 311 |
| `value1` | `std::set<`<br>`unsigned>` | `m_value1` |  |  | `Load`<br>0x1403155f0 | 336 |
| `value1` | `std::set<`<br>`unsigned>` | `m_value1` |  |  | `Load`<br>0x1403156f0 | 361 |
| `value1` | `int` | `m_value1` |  |  | `Load`<br>0x1403157f0 | 387 |
| `value1` | `__int64` | `m_value1` |  |  | `Load`<br>0x140315900 | 412 |
| `value2` | `int` | `m_value2` |  |  | `Load`<br>0x140315900 | 413 |
