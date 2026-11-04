# XML table `userConditionEvent.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `userConditionEvent.xml` |
| Source unit | `src/ms2/commonfiles/userconditioneventdata.cpp` |
| Loader | `Load` (0x1408d2640) in `src/ms2/commonfiles/`<br>`userconditioneventdata.cpp` |
| Category | common |
| Attributes | 16 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > event`
- `ms2 > event > mail`
- `ms2 > event > mail > attachment`
- `ms2 > event > notify`

## Element `ms2 > event`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `int` | `m_nId` |  |  | `Load`<br>0x1408d2640 | 116 |
| `gameEventID` | `int` | `m_nGameEventId` |  |  | `Load`<br>0x1408d2640 | 117 |

## Element `ms2 > event > mail`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `context` | `int` | `m_mail.m_nContext` |  |  | `Load`<br>0x1408d2640 | 147 |
| `useMail` | `int` | `m_mail.m_nUseMail` |  |  | `Load`<br>0x1408d2640 | 148 |
| `meso` | `__int64` | `m_mail.m_nMeso` |  |  | `Load`<br>0x1408d2640 | 149 |
| `merat` | `__int64` | `m_mail.m_nMerat` |  |  | `Load`<br>0x1408d2640 | 150 |

## Element `ms2 > event > mail > attachment`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `job` | `int` | `attach.m_nJob` |  |  | `Load`<br>0x1408d2640 | 136 |
| `itemID` | `int` | `attach.m_nItemId` |  |  | `Load`<br>0x1408d2640 | 137 |
| `itemCount` | `int` | `attach.m_nItemCount` |  |  | `Load`<br>0x1408d2640 | 139 |
| `job` | `int` | `attach.m_nJob` |  |  | `Load`<br>0x1408d2640 | 154 |
| `itemID` | `int` | `attach.m_nItemId` |  |  | `Load`<br>0x1408d2640 | 155 |
| `itemCount` | `int` | `attach.m_nItemCount` |  |  | `Load`<br>0x1408d2640 | 157 |

## Element `ms2 > event > notify`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `preview` | `int` | `m_notify.m_nPreview` |  |  | `Load`<br>0x1408d2640 | 129 |
| `useNotify` | `int` | `m_notify.m_nUseNotify` |  |  | `Load`<br>0x1408d2640 | 130 |
| `descKey` | `CString` | `m_strDescKey` | `(empty)` |  | `Load`<br>0x1408d2640 | 131 |
| `descArg` | `CString` | `m_strDescArg` | `(empty)` |  | `Load`<br>0x1408d2640 | 132 |
