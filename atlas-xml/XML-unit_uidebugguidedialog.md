# XML unit uidebugguidedialog

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `(path passed in)` |
| Source unit | `src/ms2/client/ms2/uidebugguidedialog.cpp` |
| Loader | no single loader; readers: `Read` (0x1412864c0), `Read`<br>(0x141286520), `Read` (0x141286780) |
| Category | client |
| Attributes | 8 (0 partial) |

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `cmd` | `CStringW` | `m_strCmd` |  |  | `Read`<br>0x1412864c0 | 132 |
| `useArg` | `bool` | `m_bUseArg` |  |  | `Read`<br>0x1412864c0 | 133 |
| `name` | `CStringW` | `m_strName` |  |  | `Read`<br>0x141286520 | 154 |
| `desc` | `CStringW` | `m_strDesc` |  |  | `Read`<br>0x141286520 | 155 |
| `cmd` | `CStringW` | `strCmd` |  |  | `Read`<br>0x141286520 | 158 |
| `useArg` | `bool` | `bUseArg` |  |  | `Read`<br>0x141286520 | 159 |
| `name` | `CStringW` | `m_strName` |  |  | `Read`<br>0x141286780 | 186 |
| `charOnlyName` | `CStringW` | `m_strCharOnly` |  |  | `Read`<br>0x141286780 | 187 |
