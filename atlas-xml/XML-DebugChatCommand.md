# XML table `DebugChatCommand.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `DebugChatCommand.xml` |
| Source unit | `src/ms2/client/ms2/uimessenger.cpp` |
| Loader | `LoadDebugChatCommand` (0x141a0d930) in `src/ms2/client/ms2/uimessenger.cpp` |
| Category | client |
| Attributes | 5 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > CommandSet`

## Element `ms2 > CommandSet`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `cmd` | `CStringW` | `strCmd` |  |  | `LoadDebugChatCommand` 0x141a0d930 | 929 |
| `desc` | `CStringW` | `m_strDesc` |  |  | `LoadDebugChatCommand` 0x141a0d930 | 935 |
| `arg` | `CStringW` | `m_strArg` |  |  | `LoadDebugChatCommand` 0x141a0d930 | 936 |
| `ex` | `CStringW` | `m_strEx` |  |  | `LoadDebugChatCommand` 0x141a0d930 | 937 |
| `searchTag` | `CStringW` | `strTags` |  |  | `LoadDebugChatCommand` 0x141a0d930 | 942 |
