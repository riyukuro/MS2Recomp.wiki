# XML table `bankType.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `bankType.xml` |
| Source unit | `src/ms2/commonfiles/banktable.cpp` |
| Loader | `LoadBankType` (0x1401b47a0) in `src/ms2/commonfiles/`<br>`banktable.cpp` |
| Category | common |
| Attributes | 4 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > bankType`

## Element `ms2 > bankType`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `unsigned` | `m_nId` |  |  | `LoadBankType`<br>0x1401b47a0 | 280 |
| `useCash` | `int` | `m_nUseCash` |  |  | `LoadBankType`<br>0x1401b47a0 | 281 |
| `slotCount` | `int` | `m_nSlotCount` |  |  | `LoadBankType`<br>0x1401b47a0 | 282 |
| `storeItemType` | `CString` | `strStore` | `(empty)` |  | `LoadBankType`<br>0x1401b47a0 | 283 |
