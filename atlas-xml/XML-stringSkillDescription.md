# XML table `stringSkillDescription.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `stringSkillDescription.xml` |
| Source unit | `src/ms2/client/ms2/stringtable.cpp` |
| Loader | `Load` (0x141810f70) in `src/ms2/client/ms2/stringtable.cpp`; `GetSkillDescription`<br>(0x141811e50) in `src/ms2/client/ms2/stringtable.cpp` |
| Category | client |
| Attributes | 16 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > key`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `int` | `nId` |  |  | `FUN_141814cf0` 0x141814cf0 | 1201 |
| `level` | `int` | `nLevel` |  |  | `FUN_141814cf0` 0x141814cf0 | 1203 |
| `name` | `CStringW` | `strText` |  |  | `FUN_141815650` 0x141815650 | 1269 |
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710` 0x14028f710 | 1048 |
| `feature` | `CStringW` | `strFeatureA` |  |  | `FUN_14036e160` 0x14036e160 | 1058 |
| `feature` | `CStringW` | `strFeatureB` |  |  | `FUN_14036e160` 0x14036e160 | 1059 |
| `locale` | `CStringW` | `strLocaleA` |  |  | `FUN_14036e160` 0x14036e160 | 1070 |
| `locale` | `CStringW` | `strLocaleB` |  |  | `FUN_14036e160` 0x14036e160 | 1071 |

## Element `ms2 > key`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `int` | `nId` |  |  | `Load` 0x141810f70 | 626 |
| `name` | `CString` | `strName` |  |  | `Load` 0x141810f70 | 627 |
| `parser` | `CString` | `strParser` |  |  | `Load` 0x141810f70 | 628 |
| `parserValue` | `CString` | `strParserValue` |  |  | `Load` 0x141810f70 | 629 |
| `id` | `CString` | `strId` |  |  | `FUN_141813f10` 0x141813f10 | 1069 |
| `name` | `CStringW` | `strText` |  |  | `FUN_141813f10` 0x141813f10 | 1070 |
| `id` | `int` | `nId` |  |  | `FUN_141814310` 0x141814310 | 1105 |
| `id` | `int` | `nId` |  |  | `FUN_141814750` 0x141814750 | 1139 |
