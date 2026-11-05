# XML table `stringSkillDescription.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `stringSkillDescription.xml` |
| Source unit | `src/ms2/client/ms2/stringtable.cpp` |
| Loader | `Load` (0x141810f70) in `src/ms2/client/ms2/stringtable.cpp`;<br>`GetSkillDescription` (0x141811e50) in `src/ms2/client/ms2/`<br>`stringtable.cpp` |
| Category | client |
| Attributes | 16 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > key`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `int` | `nId` |  |  | `FUN_141814cf0`<br>0x141814cf0 | 1196 |
| `level` | `int` | `nLevel` |  |  | `FUN_141814cf0`<br>0x141814cf0 | 1198 |
| `name` | `CStringW` | `strText` |  |  | `FUN_141815650`<br>0x141815650 | 1264 |
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |
| `feature` | `CStringW` | `strFeatureA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1058 |
| `feature` | `CStringW` | `strFeatureB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1059 |
| `locale` | `CStringW` | `strLocaleA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1070 |
| `locale` | `CStringW` | `strLocaleB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1071 |

## Element `ms2 > key`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `int` | `nId` |  |  | `Load`<br>0x141810f70 | 621 |
| `name` | `CString` | `strName` |  |  | `Load`<br>0x141810f70 | 622 |
| `parser` | `CString` | `strParser` |  |  | `Load`<br>0x141810f70 | 623 |
| `parserValue` | `CString` | `strParserValue` |  |  | `Load`<br>0x141810f70 | 624 |
| `id` | `CString` | `strId` |  |  | `FUN_141813f10`<br>0x141813f10 | 1064 |
| `name` | `CStringW` | `strText` |  |  | `FUN_141813f10`<br>0x141813f10 | 1065 |
| `id` | `int` | `nId` |  |  | `FUN_141814310`<br>0x141814310 | 1100 |
| `id` | `int` | `nId` |  |  | `FUN_141814750`<br>0x141814750 | 1134 |
