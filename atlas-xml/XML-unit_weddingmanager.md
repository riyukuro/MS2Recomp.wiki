# XML unit weddingmanager

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `(path passed in)` |
| Source unit | `src/ms2/client/ms2/weddingmanager.cpp` |
| Loader | no single loader; readers: `ReadTicketMail` (0x141b873c0) |
| Category | client |
| Attributes | 6 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > wedding`

## Element `ms2 > wedding`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `groom` | `CStringW` | `ticket.m_strGroom` |  |  | `ReadTicketMail`<br>0x141b873c0 | 1105 |
| `bride` | `CStringW` | `ticket.m_strBride` |  |  | `ReadTicketMail`<br>0x141b873c0 | 1106 |
| `date` | `__int64` | `ticket.m_nTime` |  |  | `ReadTicketMail`<br>0x141b873c0 | 1107 |
| `package` | `int` | `ticket.m_nPackageId` |  |  | `ReadTicketMail`<br>0x141b873c0 | 1108 |
| `hall` | `int` | `ticket.m_nHallId` |  |  | `ReadTicketMail`<br>0x141b873c0 | 1109 |
| `cancelMail` | `bool` | `cancelMail` |  |  | `ReadTicketMail`<br>0x141b873c0 | 1110 |
