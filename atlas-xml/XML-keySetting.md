# XML table `keySetting.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `keySetting.xml` |
| Source unit | `src/ms2/client/ms2/keytable.cpp` |
| Loader | `LoadKeySettingTable` (0x14142fff0) in `src/ms2/client/ms2/`<br>`keytable.cpp` |
| Category | client |
| Attributes | 8 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > key`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |

## Element `ms2 > key`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CStringW` | `strLocale` |  |  | `LoadKeySettingTable`<br>0x14142fff0 | 2164 |
| `type` | `int` | `nType` |  |  | `LoadKeySettingTable`<br>0x14142fff0 | 2171 |
| `category` | `int` | `nCategory` |  |  | `LoadKeySettingTable`<br>0x14142fff0 | 2172 |
| `keyGuid` | `int` | `nKeyGuid` |  |  | `LoadKeySettingTable`<br>0x14142fff0 | 2173 |
| `disableprimary` | `int` | `m_nPrimaryLocked` |  |  | `LoadKeySettingTable`<br>0x14142fff0 | 2174 |
| `disablesecondary` | `int` | `m_nSecondaryLocked` |  |  | `LoadKeySettingTable`<br>0x14142fff0 | 2175 |
| `disablethirdly` | `int` | `m_nThirdlyLocked` |  |  | `LoadKeySettingTable`<br>0x14142fff0 | 2176 |
