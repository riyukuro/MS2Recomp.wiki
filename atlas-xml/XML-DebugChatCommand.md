# XML table `DebugChatCommand.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `DebugChatCommand.xml` |
| Source unit | `src/ms2/client/ms2/uimessenger.cpp` |
| Loader | `LoadDebugChatCommand` (0x141a0d930) in `src/ms2/client/ms2/`<br>`uimessenger.cpp` |
| Category | client |
| Attributes | 5 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > CommandSet`

## Element `ms2 > CommandSet`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `cmd` | `CStringW` | `strCmd` |  |  | `LoadDebugChatCommand`<br>0x141a0d930 | 921 |
| `desc` | `CStringW` | `m_strDesc` |  |  | `LoadDebugChatCommand`<br>0x141a0d930 | 927 |
| `arg` | `CStringW` | `m_strArg` |  |  | `LoadDebugChatCommand`<br>0x141a0d930 | 928 |
| `ex` | `CStringW` | `m_strEx` |  |  | `LoadDebugChatCommand`<br>0x141a0d930 | 929 |
| `searchTag` | `CStringW` | `strTags` |  |  | `LoadDebugChatCommand`<br>0x141a0d930 | 934 |
